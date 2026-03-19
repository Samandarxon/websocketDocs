# 📘 Lesson 17: Load Balancing va Sticky Sessions

> **Darajasi:** Senior / Architect
> **Mavzu:** WebSocket uchun load balancing strategiyalari, Nginx/HAProxy sozlash
> **Zarur bilimlar:** Lesson 1–16, Docker, Nginx asoslari

---

## 🧠 1. Tushuncha (Concept)

### WebSocket load balancing nima uchun qiyin?

HTTP REST bilan Load Balancing oddiy:
```
HTTP REST:
Client → LB → Server 1 (request 1)
Client → LB → Server 2 (request 2)  ← Har request alohida
Client → LB → Server 3 (request 3)
Stateless → har request istalgan serverga ketishi mumkin
```

WebSocket bilan muammo:
```
WebSocket:
Client → LB → Server 1 (ulanish OCHIQ — soatlab!)
               │
               Keyingi request (HTTP upgrade YOKI reconnect):
Client → LB → Server 2 ← YANGI SERVER, lekin ulanish Server 1'da!
               HTTP 400: WebSocket upgrade failed (session yo'q)
```

**Muammo:** WebSocket — persistent connection. Bir marta ulangan server bilan soatlab muloqot.

---

### Load Balancing algoritmlari

```
┌─────────────────────────────────────────────────────────────┐
│           LOAD BALANCING ALGORITMLARI                       │
├──────────────────────┬──────────────────────────────────────┤
│  Algoritm            │  Tavsif                              │
├──────────────────────┼──────────────────────────────────────┤
│  Round Robin         │  1→2→3→1→2→3...                      │
│  (Циклический)       │  ✅ Oddiy  ⚠️ WS'da muammo           │
├──────────────────────┼──────────────────────────────────────┤
│  IP Hash             │  hash(client_ip) % servers           │
│  (Хеш IP)           │  ✅ Bir IP → har doim bir server      │
│                      │  ⚠️ Mobile: IP o'zgaradi             │
│                      │  ⚠️ NAT: Ko'p user bir IP'da         │
├──────────────────────┼──────────────────────────────────────┤
│  Least Connections   │  Eng kam ulanish bo'lgan serverga    │
│  (Наименьшее число   │  ✅ WS uchun ideal                   │
│   соединений)        │  ✅ Teng taqsimlanish                │
├──────────────────────┼──────────────────────────────────────┤
│  Cookie-based Sticky │  SERVERID cookie → har doim bir      │
│  (Липкий куки)      │  server                               │
│                      │  ✅ HTTP+WS uchun yaxshi             │
│                      │  ⚠️ Server o'chsa → muammo           │
├──────────────────────┼──────────────────────────────────────┤
│  Consistent Hashing  │  userID → deterministik server       │
│  (Консистентное      │  ✅ Server qo'shilsa/o'chsa          │
│   хеширование)       │  minimal rehash                      │
└──────────────────────┴──────────────────────────────────────┘
```

---

### Sticky Session muammosi va yechimi

```
MUAMMO 1 — Server o'chsa:
  Alice → Server 1 (sticky) → Server 1 CRASH!
  Alice reconnect → LB → Server 2 (stick yo'q)
  Server 2'da Alice'ning session'i yo'q → 401!

MUAMMO 2 — Mobile IP o'zgarishi:
  Alice (WiFi: 192.168.1.100) → Server 1
  Alice (4G: 10.0.0.50) → IP Hash boshqa server → muammo!

MUAMMO 3 — NAT / Shared IP:
  Korporativ ofis: 1000 xodim, 1 ta tashqi IP
  hash(IP) → hammasi bir serverga → unbalanced!

YECHIM — Stateless WebSocket:
  WebSocket state'ni serverda emas, Redis'da saqlash
  Har qanday server har qanday clientga xizmat qila oladi
  LB: Round Robin yoki Least Connections (sticky kerak emas!)

  Alice → Server 1 → Redis (session data)
  Alice reconnect → Server 2 → Redis (same session data) ✓
```

---

### WebSocket va L4 vs L7 Load Balancing

```
L4 LOAD BALANCER (TCP darajasida):
  ┌─────────────────────────────────────────┐
  │  Faqat IP:Port ko'radi                  │
  │  HTTP header'larni ko'rmaydi            │
  │  WebSocket upgrade'ni tushunmaydi       │
  │  ✅ Tez (kernel darajasida)             │
  │  ✅ TLS termination bo'lishi mumkin     │
  │  Misol: HAProxy TCP mode, AWS NLB       │
  └─────────────────────────────────────────┘

L7 LOAD BALANCER (HTTP darajasida):
  ┌─────────────────────────────────────────┐
  │  HTTP header'larni o'qiydi              │
  │  WebSocket upgrade'ni tushunadi         │
  │  URL-based routing mumkin               │
  │  SSL/TLS termination                    │
  │  Health check (HTTP endpoint)           │
  │  ✅ WebSocket uchun ideal               │
  │  Misol: Nginx, HAProxy HTTP, AWS ALB    │
  └─────────────────────────────────────────┘

WebSocket uchun L7 tavsiya etiladi:
  - Upgrade header'larini to'g'ri uzatish
  - WebSocket-specific health check
  - Graceful shutdown (connection drain)
```

---

### Consistent Hashing (Консистентное хеширование)

```
MUAMMO: 3 server, user → server mapping
  Server 1: user 0–333k
  Server 2: user 334k–666k
  Server 3: user 667k–1M

Server 4 qo'shilganda:
  Barcha mapping'lar o'zgaradi → 75% connection disruption!

CONSISTENT HASHING YECHIMI:
  Hash ring (360 deraja)
  Serverlar ring'da taqsimlanadi
  User → eng yaqin server (clockwise)

  Server 1: 30°, 150°, 270°
  Server 2: 90°, 210°, 330°
  Server 3: 60°, 180°, 300°

  Server 4 qo'shilganda (45°):
  Faqat 45° yaqinidagi userlar o'tadi
  O'rtacha: 25% (N serverdan 1/N) connection o'zgaradi

Virtual nodes (Виртуальные узлы):
  Har server uchun K ta virtual node
  Teng taqsimlanish → "hot spot" oldini olish
```

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### Loyiha strukturasi

```
loadbalancer/
├── nginx/
│   ├── nginx.conf           ← L7 LB, WebSocket support
│   └── nginx-least-conn.conf← Least Connections
├── haproxy/
│   └── haproxy.cfg          ← HAProxy WebSocket config
├── consistent_hash/
│   └── ring.go              ← Consistent Hash Ring
├── ws/
│   ├── server.go            ← WebSocket server
│   └── session.go           ← Redis'da session
├── health/
│   └── checker.go           ← Health check + circuit breaker
└── docker-compose.yml
```

---

### `docker-compose.yml`

```yaml
version: '3.8'

services:
  # Nginx Load Balancer
  nginx:
    image: nginx:1.25-alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/certs:/etc/nginx/certs:ro
    depends_on:
      - ws-server-1
      - ws-server-2
      - ws-server-3
    restart: unless-stopped

  # HAProxy (alternative)
  haproxy:
    image: haproxy:2.8-alpine
    ports:
      - "8090:80"
    volumes:
      - ./haproxy/haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro
    depends_on:
      - ws-server-1
      - ws-server-2
      - ws-server-3

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  ws-server-1:
    build: .
    environment:
      - SERVER_ID=server-1
      - PORT=8081
      - REDIS_URL=redis:6379
    expose:
      - "8081"

  ws-server-2:
    build: .
    environment:
      - SERVER_ID=server-2
      - PORT=8082
      - REDIS_URL=redis:6379
    expose:
      - "8082"

  ws-server-3:
    build: .
    environment:
      - SERVER_ID=server-3
      - PORT=8083
      - REDIS_URL=redis:6379
    expose:
      - "8083"
```

---

### `nginx/nginx.conf` — Production-ready WebSocket LB

```nginx
# Worker sozlamalari
worker_processes auto;  # CPU core soni
worker_rlimit_nofile 100000;  # Max open files

events {
    worker_connections 10000;
    use epoll;           # Linux'da eng samarali
    multi_accept on;
}

http {
    # ═══════════════════════════════════════════
    # UPSTREAM — Backend serverlar
    # ═══════════════════════════════════════════
    upstream ws_backend {
        # Least Connections — WS uchun ideal
        # Ko'p ulanish bo'lgan server'ga yangi ulanish yubormaslik
        least_conn;

        server ws-server-1:8081 weight=1 max_fails=3 fail_timeout=30s;
        server ws-server-2:8082 weight=1 max_fails=3 fail_timeout=30s;
        server ws-server-3:8083 weight=1 max_fails=3 fail_timeout=30s;

        # Keepalive — upstream TCP connectionlarni qayta ishlatish
        # WebSocket uchun muhim (har request uchun yangi TCP yo'q)
        keepalive 100;
        keepalive_requests 1000;
        keepalive_timeout 60s;
    }

    # IP Hash variant (sticky):
    # upstream ws_backend_sticky {
    #     ip_hash;
    #     server ws-server-1:8081;
    #     server ws-server-2:8082;
    #     server ws-server-3:8083;
    # }

    # ═══════════════════════════════════════════
    # MAP — WebSocket connection upgrade
    # ═══════════════════════════════════════════
    map $http_upgrade $connection_upgrade {
        default upgrade;
        ''      close;
    }

    # ═══════════════════════════════════════════
    # Rate Limiting (Lesson 13 bilan birlashtirish)
    # ═══════════════════════════════════════════
    limit_req_zone $binary_remote_addr zone=ws_connect:10m rate=10r/s;
    limit_conn_zone $binary_remote_addr zone=ws_conn:10m;

    # Logging
    log_format ws_log '$remote_addr [$time_local] '
                      '"$request" $status $body_bytes_sent '
                      '"$http_upgrade" upstream=$upstream_addr '
                      'rt=$request_time';

    access_log /var/log/nginx/ws_access.log ws_log;
    error_log  /var/log/nginx/ws_error.log warn;

    server {
        listen 80;
        server_name example.com;

        # HTTP → HTTPS redirect
        # return 301 https://$host$request_uri;

        # ═══════════════════════════════════════
        # WebSocket endpoint
        # ═══════════════════════════════════════
        location /ws {
            # Rate limiting
            limit_req zone=ws_connect burst=20 nodelay;
            limit_conn ws_conn 5;  # IP'dan max 5 concurrent WS

            proxy_pass http://ws_backend;

            # WebSocket upgrade headers (MAJBURIY!)
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection $connection_upgrade;

            # Real IP uzatish
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;

            # Timeout sozlamalari (WebSocket uchun katta!)
            proxy_read_timeout 3600s;    # 1 soat — idle connection
            proxy_send_timeout 3600s;
            proxy_connect_timeout 5s;

            # Buffer o'chirish — real-time uchun muhim
            # (буферизация отключена / buffering disabled)
            proxy_buffering off;
            proxy_cache off;

            # WebSocket frame'larni bufferlamaslik
            tcp_nodelay on;
        }

        # ═══════════════════════════════════════
        # REST API endpoint
        # ═══════════════════════════════════════
        location /api {
            proxy_pass http://ws_backend;
            proxy_http_version 1.1;
            proxy_set_header Connection "";  # Keepalive uchun
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;

            proxy_read_timeout 30s;
            proxy_connect_timeout 5s;
        }

        # Health check (load balancer o'zi uchun)
        location /nginx-health {
            return 200 "healthy\n";
            access_log off;
        }
    }

    # HTTPS (WSS) server
    server {
        listen 443 ssl http2;
        server_name example.com;

        # TLS (Transport Layer Security / TLS)
        ssl_certificate     /etc/nginx/certs/server.crt;
        ssl_certificate_key /etc/nginx/certs/server.key;
        ssl_protocols       TLSv1.2 TLSv1.3;
        ssl_ciphers         ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256;
        ssl_prefer_server_ciphers off;

        # HSTS (HTTP Strict Transport Security)
        add_header Strict-Transport-Security "max-age=63072000" always;

        # WebSocket (WSS)
        location /ws {
            proxy_pass http://ws_backend;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection $connection_upgrade;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_read_timeout 3600s;
            proxy_buffering off;
        }
    }
}
```

---

### `haproxy/haproxy.cfg` — HAProxy WebSocket

```
global
    maxconn 100000
    log /dev/log local0
    log /dev/log local1 notice
    tune.ssl.default-dh-param 2048

defaults
    log     global
    mode    http
    option  httplog
    option  dontlognull
    timeout connect 5s
    timeout client  3600s   # WebSocket: uzoq idle
    timeout server  3600s
    timeout tunnel  3600s   # WebSocket tunnel uchun MAJBURIY!

# ═══════════════════════════════════════════
# FRONTEND — Kiruvchi ulanishlar
# ═══════════════════════════════════════════
frontend ws_frontend
    bind *:80
    bind *:443 ssl crt /etc/ssl/certs/server.pem alpn h2,http/1.1

    # ACL — WebSocket so'rovlarini aniqlash
    acl is_websocket hdr(Upgrade) -i WebSocket
    acl is_ws_path   path_beg /ws

    # WebSocket → ws_backend
    use_backend ws_servers if is_websocket is_ws_path

    # API → api_backend
    default_backend api_servers

# ═══════════════════════════════════════════
# BACKEND — WebSocket serverlar
# ═══════════════════════════════════════════
backend ws_servers
    balance leastconn    # Least connections — WS uchun ideal

    # Cookie-based sticky session
    # cookie SERVERID insert indirect nocache

    # Health check
    option httpchk GET /health
    http-check expect status 200

    server ws-1 ws-server-1:8081 check inter 5s rise 2 fall 3
    server ws-2 ws-server-2:8082 check inter 5s rise 2 fall 3
    server ws-3 ws-server-3:8083 check inter 5s rise 2 fall 3

    # Retry sozlamalari
    retries 3
    option redispatch   # Health check fail bo'lsa boshqa serverga

# ═══════════════════════════════════════════
# STATS — HAProxy monitoring
# ═══════════════════════════════════════════
listen stats
    bind *:8404
    stats enable
    stats uri /haproxy-stats
    stats refresh 5s
    stats auth admin:password
    stats show-legends
    stats show-node
```

---

### `consistent_hash/ring.go`

```go
package consistent_hash

import (
	"crypto/sha256"
	"encoding/binary"
	"fmt"
	"sort"
	"sync"
)

// VirtualNode — ring'dagi virtual tugun
// (Виртуальный узел / Virtual Node)
type VirtualNode struct {
	hash     uint32
	serverID string
}

// Ring — Consistent Hash Ring
// (Кольцо согласованного хеширования / Consistent Hash Ring)
type Ring struct {
	mu           sync.RWMutex
	nodes        []VirtualNode // Sorted by hash
	serverLoads  map[string]int // serverID → active connections
	virtualNodes int            // Har server uchun virtual node soni
}

// NewRing — yangi ring yaratadi
// virtualNodes: Har server uchun nechta virtual node
// Ko'proq virtual node → teng taqsimlanish
func NewRing(virtualNodes int) *Ring {
	return &Ring{
		nodes:        make([]VirtualNode, 0),
		serverLoads:  make(map[string]int),
		virtualNodes: virtualNodes,
	}
}

// AddServer — ring'ga server qo'shish
func (r *Ring) AddServer(serverID string) {
	r.mu.Lock()
	defer r.mu.Unlock()

	for i := 0; i < r.virtualNodes; i++ {
		// Virtual node key: "server-1:0", "server-1:1", ...
		key := fmt.Sprintf("%s:%d", serverID, i)
		hash := r.hashKey(key)
		r.nodes = append(r.nodes, VirtualNode{hash: hash, serverID: serverID})
	}

	// Sortlash (binary search uchun)
	sort.Slice(r.nodes, func(i, j int) bool {
		return r.nodes[i].hash < r.nodes[j].hash
	})

	r.serverLoads[serverID] = 0
}

// RemoveServer — ring'dan server olib tashlash
// (Minimal rehash — faqat ushbu serverdagi connectionlar o'tadi)
func (r *Ring) RemoveServer(serverID string) {
	r.mu.Lock()
	defer r.mu.Unlock()

	filtered := r.nodes[:0]
	for _, node := range r.nodes {
		if node.serverID != serverID {
			filtered = append(filtered, node)
		}
	}
	r.nodes = filtered
	delete(r.serverLoads, serverID)
}

// GetServer — userID uchun server topish
func (r *Ring) GetServer(userID string) string {
	r.mu.RLock()
	defer r.mu.RUnlock()

	if len(r.nodes) == 0 {
		return ""
	}

	hash := r.hashKey(userID)

	// Binary search: hash'dan katta bo'lgan birinchi node
	idx := sort.Search(len(r.nodes), func(i int) bool {
		return r.nodes[i].hash >= hash
	})

	// Wrap around (ring!)
	if idx == len(r.nodes) {
		idx = 0
	}

	return r.nodes[idx].serverID
}

// GetServerWithLoad — load-aware server tanlash
// Consistent hash + load balancing kombinatsiyasi
func (r *Ring) GetServerWithLoad(userID string, maxLoad int) string {
	r.mu.RLock()
	defer r.mu.RUnlock()

	if len(r.nodes) == 0 {
		return ""
	}

	hash := r.hashKey(userID)
	idx := sort.Search(len(r.nodes), func(i int) bool {
		return r.nodes[i].hash >= hash
	})
	if idx == len(r.nodes) {
		idx = 0
	}

	// Consistent hash'dan boshlab, overloaded bo'lmagan birinchi server
	seen := make(map[string]bool)
	for i := 0; i < len(r.nodes); i++ {
		node := r.nodes[(idx+i)%len(r.nodes)]
		serverID := node.serverID

		if seen[serverID] {
			continue
		}
		seen[serverID] = true

		if r.serverLoads[serverID] < maxLoad {
			return serverID
		}
	}

	// Barcha serverlar overloaded → consistent hash'dan olish
	return r.nodes[idx].serverID
}

// UpdateLoad — server yukini yangilash
func (r *Ring) UpdateLoad(serverID string, delta int) {
	r.mu.Lock()
	defer r.mu.Unlock()
	r.serverLoads[serverID] += delta
	if r.serverLoads[serverID] < 0 {
		r.serverLoads[serverID] = 0
	}
}

// hashKey — deterministik hash
func (r *Ring) hashKey(key string) uint32 {
	h := sha256.Sum256([]byte(key))
	return binary.BigEndian.Uint32(h[:4])
}

// Distribution — serverlar bo'yicha node taqsimoti
func (r *Ring) Distribution() map[string]int {
	r.mu.RLock()
	defer r.mu.RUnlock()

	dist := make(map[string]int)
	for _, node := range r.nodes {
		dist[node.serverID]++
	}
	return dist
}

// Loads — serverlar yukini qaytaradi
func (r *Ring) Loads() map[string]int {
	r.mu.RLock()
	defer r.mu.RUnlock()

	result := make(map[string]int, len(r.serverLoads))
	for k, v := range r.serverLoads {
		result[k] = v
	}
	return result
}
```

---

### `health/checker.go` — Health Check + Circuit Breaker

```go
package health

import (
	"context"
	"log"
	"net/http"
	"sync"
	"time"
)

// ServerState — server holati
type ServerState int

const (
	StateHealthy   ServerState = iota // Normal ishlayapti
	StateDegraded                     // Muammo bor, lekin ishlayapti
	StateUnhealthy                    // Ishlamayapti
)

func (s ServerState) String() string {
	switch s {
	case StateHealthy:
		return "HEALTHY"
	case StateDegraded:
		return "DEGRADED"
	case StateUnhealthy:
		return "UNHEALTHY"
	default:
		return "UNKNOWN"
	}
}

// ServerHealth — server health ma'lumotlari
type ServerHealth struct {
	ServerID    string
	URL         string
	State       ServerState
	LastCheck   time.Time
	FailCount   int
	SuccessCount int
	ResponseTime time.Duration
	mu          sync.RWMutex
}

// HealthChecker — barcha serverlarni kuzatadi
// (Проверщик состояния / Health Checker)
type HealthChecker struct {
	servers    map[string]*ServerHealth
	mu         sync.RWMutex
	interval   time.Duration
	httpClient *http.Client

	// Circuit Breaker sozlamalari
	maxFails      int           // Nechta fail → UNHEALTHY
	recoveryTime  time.Duration // Necha vaqt keyin qayta sinash

	// Hodisalar
	onStateChange func(serverID string, old, new ServerState)
}

func NewHealthChecker(interval time.Duration) *HealthChecker {
	return &HealthChecker{
		servers:  make(map[string]*ServerHealth),
		interval: interval,
		httpClient: &http.Client{
			Timeout: 5 * time.Second,
		},
		maxFails:     3,
		recoveryTime: 30 * time.Second,
	}
}

// AddServer — kuzatiladigan server qo'shish
func (hc *HealthChecker) AddServer(serverID, healthURL string) {
	hc.mu.Lock()
	defer hc.mu.Unlock()

	hc.servers[serverID] = &ServerHealth{
		ServerID:  serverID,
		URL:       healthURL,
		State:     StateHealthy,
		LastCheck: time.Now(),
	}
}

// Start — health check'larni boshlash
func (hc *HealthChecker) Start(ctx context.Context) {
	ticker := time.NewTicker(hc.interval)
	defer ticker.Stop()

	for {
		select {
		case <-ticker.C:
			hc.checkAll(ctx)
		case <-ctx.Done():
			return
		}
	}
}

// checkAll — barcha serverlarni parallel tekshirish
func (hc *HealthChecker) checkAll(ctx context.Context) {
	hc.mu.RLock()
	servers := make([]*ServerHealth, 0, len(hc.servers))
	for _, s := range hc.servers {
		servers = append(servers, s)
	}
	hc.mu.RUnlock()

	var wg sync.WaitGroup
	for _, server := range servers {
		wg.Add(1)
		server := server
		go func() {
			defer wg.Done()
			hc.checkServer(ctx, server)
		}()
	}
	wg.Wait()
}

// checkServer — bitta serverni tekshirish
func (hc *HealthChecker) checkServer(ctx context.Context, server *ServerHealth) {
	start := time.Now()

	checkCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
	defer cancel()

	req, err := http.NewRequestWithContext(checkCtx, http.MethodGet, server.URL, nil)
	if err != nil {
		hc.recordFailure(server, "request create error")
		return
	}

	resp, err := hc.httpClient.Do(req)
	duration := time.Since(start)

	server.mu.Lock()
	server.LastCheck = time.Now()
	server.ResponseTime = duration
	server.mu.Unlock()

	if err != nil || resp.StatusCode != http.StatusOK {
		hc.recordFailure(server, "HTTP error")
		return
	}
	defer resp.Body.Close()

	hc.recordSuccess(server)
}

func (hc *HealthChecker) recordFailure(server *ServerHealth, reason string) {
	server.mu.Lock()
	defer server.mu.Unlock()

	server.FailCount++
	server.SuccessCount = 0

	oldState := server.State
	var newState ServerState

	if server.FailCount >= hc.maxFails {
		newState = StateUnhealthy
	} else {
		newState = StateDegraded
	}

	server.State = newState

	if oldState != newState {
		log.Printf("[Health] Server %s: %s → %s (%s)",
			server.ServerID, oldState, newState, reason)
		if hc.onStateChange != nil {
			go hc.onStateChange(server.ServerID, oldState, newState)
		}
	}
}

func (hc *HealthChecker) recordSuccess(server *ServerHealth) {
	server.mu.Lock()
	defer server.mu.Unlock()

	server.SuccessCount++
	server.FailCount = 0

	oldState := server.State
	server.State = StateHealthy

	if oldState != StateHealthy {
		log.Printf("[Health] Server %s recovered: %s → HEALTHY",
			server.ServerID, oldState)
		if hc.onStateChange != nil {
			go hc.onStateChange(server.ServerID, oldState, StateHealthy)
		}
	}
}

// GetHealthy — sog'lom serverlar ro'yxati
func (hc *HealthChecker) GetHealthy() []string {
	hc.mu.RLock()
	defer hc.mu.RUnlock()

	result := make([]string, 0)
	for _, s := range hc.servers {
		s.mu.RLock()
		if s.State == StateHealthy {
			result = append(result, s.ServerID)
		}
		s.mu.RUnlock()
	}
	return result
}

// Report — barcha serverlar holati
func (hc *HealthChecker) Report() map[string]interface{} {
	hc.mu.RLock()
	defer hc.mu.RUnlock()

	report := make(map[string]interface{})
	for id, s := range hc.servers {
		s.mu.RLock()
		report[id] = map[string]interface{}{
			"state":         s.State.String(),
			"last_check":    s.LastCheck.Format(time.RFC3339),
			"fail_count":    s.FailCount,
			"success_count": s.SuccessCount,
			"response_time_ms": s.ResponseTime.Milliseconds(),
		}
		s.mu.RUnlock()
	}
	return report
}
```

---

### `ws/session.go` — Redis'da Stateless Session

```go
package ws

import (
	"context"
	"encoding/json"
	"fmt"
	"time"

	"github.com/redis/go-redis/v9"
)

// Session — WebSocket sessiyasi ma'lumotlari
// (Сессия / Session)
type Session struct {
	UserID    string    `json:"user_id"`
	Username  string    `json:"username"`
	ServerID  string    `json:"server_id"`  // Hozir qaysi serverda
	Rooms     []string  `json:"rooms"`       // A'zo bo'lgan xonalar
	CreatedAt time.Time `json:"created_at"`
	UpdatedAt time.Time `json:"updated_at"`
	Metadata  map[string]string `json:"metadata"` // Custom ma'lumotlar
}

// SessionStore — Redis'da session'larni saqlaydi
// (Хранилище сессий / Session Store)
type SessionStore struct {
	redis    *redis.Client
	ttl      time.Duration
	serverID string
}

func NewSessionStore(redisClient *redis.Client, serverID string) *SessionStore {
	return &SessionStore{
		redis:    redisClient,
		ttl:      24 * time.Hour,
		serverID: serverID,
	}
}

func sessionKey(userID string) string {
	return fmt.Sprintf("session:%s", userID)
}

// Create — yangi session yaratish
func (ss *SessionStore) Create(ctx context.Context, userID, username string) (*Session, error) {
	session := &Session{
		UserID:    userID,
		Username:  username,
		ServerID:  ss.serverID,
		Rooms:     make([]string, 0),
		CreatedAt: time.Now(),
		UpdatedAt: time.Now(),
		Metadata:  make(map[string]string),
	}

	return session, ss.save(ctx, session)
}

// Get — session olish
func (ss *SessionStore) Get(ctx context.Context, userID string) (*Session, error) {
	data, err := ss.redis.Get(ctx, sessionKey(userID)).Bytes()
	if err == redis.Nil {
		return nil, nil // Session yo'q
	}
	if err != nil {
		return nil, err
	}

	var session Session
	if err := json.Unmarshal(data, &session); err != nil {
		return nil, err
	}

	return &session, nil
}

// Update — session'ni yangilash
func (ss *SessionStore) Update(ctx context.Context, session *Session) error {
	session.UpdatedAt = time.Now()
	session.ServerID = ss.serverID // Server'ni yangilash
	return ss.save(ctx, session)
}

// AddRoom — session'ga xona qo'shish
func (ss *SessionStore) AddRoom(ctx context.Context, userID, roomID string) error {
	session, err := ss.Get(ctx, userID)
	if err != nil || session == nil {
		return fmt.Errorf("session not found: %s", userID)
	}

	// Takror qo'shmaslik
	for _, r := range session.Rooms {
		if r == roomID {
			return nil
		}
	}

	session.Rooms = append(session.Rooms, roomID)
	return ss.Update(ctx, session)
}

// Delete — session o'chirish
func (ss *SessionStore) Delete(ctx context.Context, userID string) error {
	return ss.redis.Del(ctx, sessionKey(userID)).Err()
}

// Refresh — TTL'ni yangilash (heartbeat bilan)
func (ss *SessionStore) Refresh(ctx context.Context, userID string) error {
	return ss.redis.Expire(ctx, sessionKey(userID), ss.ttl).Err()
}

func (ss *SessionStore) save(ctx context.Context, session *Session) error {
	data, err := json.Marshal(session)
	if err != nil {
		return err
	}
	return ss.redis.Set(ctx, sessionKey(session.UserID), data, ss.ttl).Err()
}

// GetOrCreate — session olish yoki yaratish
func (ss *SessionStore) GetOrCreate(ctx context.Context, userID, username string) (*Session, bool, error) {
	session, err := ss.Get(ctx, userID)
	if err != nil {
		return nil, false, err
	}

	if session != nil {
		// Mavjud session — server'ni yangilash
		session.ServerID = ss.serverID
		ss.Update(ctx, session)
		return session, false, nil // false = yangi emas
	}

	// Yangi session
	session, err = ss.Create(ctx, userID, username)
	return session, true, err // true = yangi
}
```

---

### `ws/server.go` — Stateless WebSocket Server

```go
package ws

import (
	"context"
	"encoding/json"
	"fmt"
	"log"
	"net/http"
	"sync"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
	"github.com/redis/go-redis/v9"
)

// Server — stateless WebSocket server
type Server struct {
	serverID string
	sessions *SessionStore

	mu      sync.RWMutex
	clients map[string]*Client

	redisClient *redis.Client
}

// Client — WebSocket connection
type Client struct {
	Session  *Session
	conn     *websocket.Conn
	server   *Server
	send     chan interface{}
	once     sync.Once
	ctx      context.Context
	cancel   context.CancelFunc
}

func NewServer(serverID string, redisClient *redis.Client) *Server {
	return &Server{
		serverID:    serverID,
		sessions:    NewSessionStore(redisClient, serverID),
		clients:     make(map[string]*Client),
		redisClient: redisClient,
	}
}

func (s *Server) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	userID := r.URL.Query().Get("user_id")
	username := r.URL.Query().Get("username")

	if userID == "" {
		http.Error(w, "user_id required", http.StatusBadRequest)
		return
	}

	// Session'ni Redis'dan olish (yoki yaratish)
	// Bu ISTALGAN serverda ishlaydi!
	session, isNew, err := s.sessions.GetOrCreate(r.Context(), userID, username)
	if err != nil {
		log.Printf("Session error: %v", err)
		http.Error(w, "session error", http.StatusInternalServerError)
		return
	}

	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		OriginPatterns: []string{"*"},
	})
	if err != nil {
		return
	}

	ctx, cancel := context.WithCancel(context.Background())
	client := &Client{
		Session: session,
		conn:    conn,
		server:  s,
		send:    make(chan interface{}, 128),
		ctx:     ctx,
		cancel:  cancel,
	}

	s.mu.Lock()
	s.clients[userID] = client
	s.mu.Unlock()

	log.Printf("[%s] User %s connected (new=%v, prev_server=%s)",
		s.serverID, userID, isNew, session.ServerID)

	// Welcome xabari
	client.send <- map[string]interface{}{
		"type":      "welcome",
		"server_id": s.serverID,
		"session":   session,
		"is_new":    isNew,
	}

	// Session TTL yangilash (heartbeat)
	go s.sessionHeartbeat(ctx, userID)

	go client.writePump()
	client.readPump()

	// Cleanup
	s.mu.Lock()
	delete(s.clients, userID)
	s.mu.Unlock()

	s.sessions.Delete(r.Context(), userID)
}

func (s *Server) sessionHeartbeat(ctx context.Context, userID string) {
	ticker := time.NewTicker(5 * time.Minute)
	defer ticker.Stop()

	for {
		select {
		case <-ticker.C:
			s.sessions.Refresh(ctx, userID)
		case <-ctx.Done():
			return
		}
	}
}

func (c *Client) readPump() {
	defer func() {
		c.cancel()
		c.conn.Close(websocket.StatusNormalClosure, "done")
	}()

	for {
		var msg map[string]interface{}
		if err := wsjson.Read(c.ctx, c.conn, &msg); err != nil {
			return
		}

		msgType, _ := msg["type"].(string)

		switch msgType {
		case "join_room":
			roomID, _ := msg["room_id"].(string)
			c.server.sessions.AddRoom(c.ctx, c.Session.UserID, roomID)
			c.send <- map[string]interface{}{
				"type":    "joined",
				"room_id": roomID,
			}

		case "ping":
			c.send <- map[string]interface{}{
				"type": "pong",
				"ts":   time.Now().UnixMilli(),
			}
		}
	}
}

func (c *Client) writePump() {
	defer func() {
		c.cancel()
	}()

	for {
		select {
		case msg, ok := <-c.send:
			if !ok {
				return
			}
			ctx, cancel := context.WithTimeout(c.ctx, 10*time.Second)
			wsjson.Write(ctx, c.conn, msg)
			cancel()
		case <-c.ctx.Done():
			return
		}
	}
}

func (s *Server) HealthHandler(w http.ResponseWriter, r *http.Request) {
	s.mu.RLock()
	count := len(s.clients)
	s.mu.RUnlock()

	w.Header().Set("Content-Type", "application/json")
	fmt.Fprintf(w, `{"status":"ok","server_id":"%s","connections":%d}`,
		s.serverID, count)
}
```

---

### Consistent Hash demo va test

```go
// consistent_hash/demo_test.go
package consistent_hash

import (
	"fmt"
	"testing"
)

func TestConsistentHash(t *testing.T) {
	ring := NewRing(150) // 150 virtual node per server

	// 3 server qo'shish
	ring.AddServer("server-1")
	ring.AddServer("server-2")
	ring.AddServer("server-3")

	// 1000 user qanday taqsimlanganini tekshirish
	counts := map[string]int{}
	for i := 0; i < 1000; i++ {
		userID := fmt.Sprintf("user-%d", i)
		server := ring.GetServer(userID)
		counts[server]++
	}

	fmt.Printf("Distribution (1000 users, 3 servers, 150 vnodes):\n")
	for server, count := range counts {
		fmt.Printf("  %s: %d users (%.1f%%)\n", server, count, float64(count)/10)
	}
	// Kutilayotgan: ~333 per server ±10%

	// Server qo'shilganda minimal disruption
	fmt.Printf("\nAdding server-4...\n")
	before := map[string]string{}
	for i := 0; i < 100; i++ {
		userID := fmt.Sprintf("user-%d", i)
		before[userID] = ring.GetServer(userID)
	}

	ring.AddServer("server-4")

	moved := 0
	for i := 0; i < 100; i++ {
		userID := fmt.Sprintf("user-%d", i)
		after := ring.GetServer(userID)
		if before[userID] != after {
			moved++
		}
	}
	fmt.Printf("Moved users: %d/100 (%.0f%%)\n", moved, float64(moved))
	// Kutilayotgan: ~25 (25%)
}
```

---

## 🔍 3. Kodni Tahlil qilish

### Nginx WebSocket proxy oqimi

```
Client → Nginx → Backend Server

1. Client HTTP so'rovi:
   GET /ws HTTP/1.1
   Host: example.com
   Upgrade: websocket
   Connection: Upgrade
   Sec-WebSocket-Key: dGhlIHNhbXBsZQ==

2. Nginx proxy_pass:
   ├─ upstream ws_backend → least_conn → ws-server-2 (70 conn)
   │   (vs ws-server-1: 85 conn, ws-server-3: 60 conn → server-3 tanlandi!)
   │
   ├─ Nginx → ws-server-3:8083 so'rov:
   │   GET /ws HTTP/1.1
   │   Upgrade: websocket
   │   Connection: upgrade
   │   X-Real-IP: 203.0.113.42
   │   X-Forwarded-For: 203.0.113.42
   │
   └─ ws-server-3 javob:
       HTTP/1.1 101 Switching Protocols
       Upgrade: websocket
       Connection: Upgrade
       Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=

3. Nginx 101 ni client'ga uzatadi

4. Tunnel ochildi:
   Client ←──── WebSocket frames ────► ws-server-3
          Nginx "shaffof" o'tkazgich sifatida

5. proxy_read_timeout=3600s:
   1 soat idle bo'lsa → Nginx ulanishni yopadi
   (Connection-level keepalive emas, idle timeout!)
```

### Least Connections qanday ishlaydi

```
Boshlang'ich holat:
  server-1: 100 connections
  server-2:  85 connections  ← ENG KAM
  server-3:  95 connections

Yangi ulanish keldi → server-2 tanlandi

Holat:
  server-1: 100 connections
  server-2:  86 connections  ← +1
  server-3:  95 connections

Yana yangi ulanish → server-2 (86) yoki server-3 (95)?
  server-2: 86 → TANLANDI

Vs Round Robin:
  server-1: 100 → TANLANGAN (uning navbati)
  Holat: server-1 101, server-2 85, server-3 95
  → server-1 hali ham eng ko'p! Teng taqsimlanish yo'q
```

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: proxy_read_timeout kichik

```nginx
# ❌ XATO — 60 sekund (Nginx default!)
proxy_read_timeout 60s;

# Muammo: 60 sekund idle WebSocket → 504 Gateway Timeout
# Foydalanuvchi "connection lost" ko'radi

# ✅ TO'G'RI — WebSocket uchun katta timeout
proxy_read_timeout 3600s;    # 1 soat
proxy_send_timeout 3600s;

# Yoki: Nginx tunnel timeout
proxy_connect_timeout 5s;    # TCP connect uchun kichik
proxy_read_timeout 0;        # Cheksiz (heartbeat bilan)
```

### Xato 2: proxy_buffering WebSocket bilan

```nginx
# ❌ XATO — buffering yoqliq (default)
# Nginx xabarlarni buffer qiladi → real-time emas!
location /ws {
    proxy_pass http://ws_backend;
    # proxy_buffering yoqilmagan → default: on
}

# ✅ TO'G'RI — buffering o'chirish
location /ws {
    proxy_pass http://ws_backend;
    proxy_buffering off;   # Real-time uchun MAJBURIY
    proxy_cache off;
    tcp_nodelay on;        # TCP_NODELAY socket option
}
```

### Xato 3: HTTP keepalive upstream'da yo'q

```nginx
# ❌ XATO — Har request uchun yangi TCP connection
upstream ws_backend {
    server ws-server-1:8081;
    server ws-server-2:8082;
    # keepalive yo'q
}

# Muammo: WebSocket upgrade uchun HTTP connection ochiladi
# Har yangi WebSocket = yangi TCP handshake → latency ortadi

# ✅ TO'G'RI
upstream ws_backend {
    server ws-server-1:8081;
    server ws-server-2:8082;
    keepalive 100;  # 100 ta idle connection saqlash
}

location /ws {
    proxy_http_version 1.1;     # HTTP/1.1 keepalive uchun
    proxy_set_header Connection "";  # Connection header tozalash
    proxy_pass http://ws_backend;
}
```

### Xato 4: Health check yo'q → dead server'ga traffic

```nginx
# ❌ XATO — Health check yo'q
upstream ws_backend {
    server ws-server-1:8081;
    server ws-server-2:8082;  # Bu server o'chsa ham traffic ketadi!
}

# ✅ TO'G'RI — passive health check
upstream ws_backend {
    server ws-server-1:8081 max_fails=3 fail_timeout=30s;
    server ws-server-2:8082 max_fails=3 fail_timeout=30s;
}

# ✅✅ YAXSHIROQ — active health check (Nginx Plus yoki opensource modul)
# Nginx Plus:
# health_check interval=5s fails=2 passes=3 uri=/health;

# Opensource muqobil: HAProxy bilan (bepul active health check)
```

### Xato 5: Graceful shutdown yo'q

```go
// ❌ XATO — Server to'satdan o'chdi → 10k WebSocket uzildi
os.Exit(0) // BRUTAL shutdown!

// ✅ TO'G'RI — Graceful drain
func gracefulShutdown(srv *http.Server, hub *Hub) {
    // 1. LB'ga "taking offline" signal (health check fail)
    atomic.StoreInt32(&isShuttingDown, 1)

    // 2. Yangi ulanishlarni qabul qilmaslik
    ctx, cancel := context.WithTimeout(context.Background(), 60*time.Second)
    defer cancel()

    // 3. Mavjud ulanishlarga xabar
    hub.NotifyAll("server_shutdown", map[string]string{
        "message": "Server restarting, please reconnect",
        "retry_after": "5",
    })

    // 4. HTTP server'ni yopish (yangi request yo'q)
    srv.Shutdown(ctx)

    // 5. Mavjud WebSocket'lar o'zini-o'zi yopadi (notification orqali)
    time.Sleep(10 * time.Second) // Clientlarga reconnect vaqti
}
```

---

## 🧪 5. Mashqlar (Tasks)

### Mashq 1 — Consistent Hash test
`TestConsistentHash`'ni kengaytiring: 1, 10, 50, 100, 200 virtual node bilan taqsimotni solishtiring. Qaysi qiymatda standart og'ish < 5% bo'ladi?

### Mashq 2 — Nginx metrics
Nginx stub_status module'ini yoqib, Prometheus format'iga o'giradigan exporter yozing:
- `nginx_connections_active`
- `nginx_requests_total`
- `nginx_upstream_response_time`

### Mashq 3 — Health check yaxshilash
`HealthChecker`'ga quyidagilarni qo'shing:
- P50/P95/P99 response time tracking
- "Degraded" state: 1-2 fail → degraded (lekin traffic davom etadi, weight kamaytirish)
- Slack/webhook alert

### Mashq 4 — Session migration
Server A'dan Server B'ga session migratsiya qilish. Foydalanuvchi Server A'da ulangan, reconnect'da Server B'ga tushdi. Session Redis'dan olinsin va xona a'zoliklari tiklansın.

### Mashq 5 — Blue-Green deployment
Docker Compose bilan Blue-Green deployment simulatsiyasi:
1. Blue (v1) ishlayapti, 100 WebSocket client ulangan
2. Green (v2) ishga tushiriladi
3. Nginx slowly traffic'ni Green'ga o'tkazadi
4. Blue drain bo'ladi (zero downtime!)

---

## 🚀 6. Mini Project: Smart Load Balancer with Consistent Hashing

### Vazifa:
Consistent Hashing + Health Check + Metrics — to'liq custom load balancer (Nginx o'rniga).

```
FUNKSIONALLIK:
├── Consistent hash ring (150 virtual node)
├── Real-time health check (5s interval)
├── Automatic failover (server o'chsa → ring'dan olib tashlash)
├── Slow server detection (p99 > 500ms → weight kamaytirish)
├── Admin UI: server'larni qo'shish/o'chirish
└── Metrics: Prometheus format

PROXY OQIMI:
Client ──► Smart LB ──► [Hash Ring + Health] ──► Backend Server
                              │
                         Redis (session affinity)
```

### Smart LB kodi:

```go
package main

import (
	"context"
	"fmt"
	"log"
	"net/http"
	"net/http/httputil"
	"net/url"
	"sync/atomic"
	"time"

	ch "yourapp/consistent_hash"
	"yourapp/health"
)

// SmartLB — Consistent Hash + Health Check bilan proxy
type SmartLB struct {
	ring    *ch.Ring
	checker *health.HealthChecker
	proxies map[string]*httputil.ReverseProxy
	healthy atomic.Value // []string — sog'lom serverlar

	// Metrics
	totalRequests  atomic.Int64
	totalErrors    atomic.Int64
}

func NewSmartLB() *SmartLB {
	lb := &SmartLB{
		ring:    ch.NewRing(150),
		checker: health.NewHealthChecker(5 * time.Second),
		proxies: make(map[string]*httputil.ReverseProxy),
	}

	lb.checker.SetOnStateChange(func(serverID string, old, new health.ServerState) {
		switch new {
		case health.StateUnhealthy:
			lb.ring.RemoveServer(serverID)
			log.Printf("[LB] Removed unhealthy server: %s", serverID)
		case health.StateHealthy:
			if old == health.StateUnhealthy {
				lb.ring.AddServer(serverID)
				log.Printf("[LB] Re-added recovered server: %s", serverID)
			}
		}
	})

	return lb
}

func (lb *SmartLB) AddBackend(serverID, addr string) {
	backendURL, _ := url.Parse("http://" + addr)
	proxy := httputil.NewSingleHostReverseProxy(backendURL)

	// WebSocket support
	proxy.ModifyResponse = func(resp *http.Response) error {
		return nil
	}

	lb.ring.AddServer(serverID)
	lb.proxies[serverID] = proxy
	lb.checker.AddServer(serverID, "http://"+addr+"/health")
	log.Printf("[LB] Added backend: %s → %s", serverID, addr)
}

func (lb *SmartLB) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	lb.totalRequests.Add(1)

	// User ID'ni URL'dan olish (consistent routing uchun)
	userID := r.URL.Query().Get("user_id")
	if userID == "" {
		userID = r.RemoteAddr // Fallback
	}

	// Consistent hash → server tanlash
	serverID := lb.ring.GetServer(userID)
	if serverID == "" {
		lb.totalErrors.Add(1)
		http.Error(w, "no backend available", http.StatusServiceUnavailable)
		return
	}

	proxy, ok := lb.proxies[serverID]
	if !ok {
		lb.totalErrors.Add(1)
		http.Error(w, "proxy not found", http.StatusInternalServerError)
		return
	}

	// WebSocket header'larini to'g'rilash
	if r.Header.Get("Upgrade") == "websocket" {
		r.Header.Set("X-Forwarded-For", r.RemoteAddr)
		r.Header.Set("X-Selected-Server", serverID)
	}

	// Ulanish yukini yangilash
	lb.ring.UpdateLoad(serverID, +1)
	defer lb.ring.UpdateLoad(serverID, -1)

	proxy.ServeHTTP(w, r)
}

func main() {
	lb := NewSmartLB()

	lb.AddBackend("server-1", "localhost:8081")
	lb.AddBackend("server-2", "localhost:8082")
	lb.AddBackend("server-3", "localhost:8083")

	ctx := context.Background()
	go lb.checker.Start(ctx)

	mux := http.NewServeMux()
	mux.Handle("/ws", lb)
	mux.Handle("/api/", lb)
	mux.HandleFunc("/lb/stats", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "Requests: %d\nErrors: %d\nRing dist: %v\nLoads: %v",
			lb.totalRequests.Load(),
			lb.totalErrors.Load(),
			lb.ring.Distribution(),
			lb.ring.Loads(),
		)
	})
	mux.HandleFunc("/lb/health", func(w http.ResponseWriter, r *http.Request) {
		report := lb.checker.Report()
		fmt.Fprintf(w, "%+v", report)
	})

	log.Println("Smart LB :8080 da ishlamoqda")
	log.Fatal(http.ListenAndServe(":8080", mux))
}
```

---

## 🔁 Prompt 2: Production Tahlil

### Production-ready qilish uchun o'zgarishlar

**1. Nginx active health check (Nginx Plus yoki ngx_upstream_check)**

```nginx
# Nginx Plus (to'lov):
upstream ws_backend {
    server ws-server-1:8081;
    server ws-server-2:8082;
    server ws-server-3:8083;

    health_check interval=5s fails=2 passes=3 uri=/health;
    health_check_timeout 3s;
}

# Opensource muqobil: nginx_upstream_check_module
upstream ws_backend {
    server ws-server-1:8081;
    server ws-server-2:8082;

    check interval=5000 rise=2 fall=3 timeout=3000 type=http;
    check_http_send "GET /health HTTP/1.0\r\n\r\n";
    check_http_expect_alive http_2xx;
}
```

**2. Zero-downtime rolling deploy**

```bash
#!/bin/bash
# rolling_deploy.sh

SERVERS=("ws-server-1:8081" "ws-server-2:8082" "ws-server-3:8083")
NEW_IMAGE="ws-app:v2"

for server in "${SERVERS[@]}"; do
    container=$(echo $server | cut -d: -f1)

    echo "=== Deploying $container ==="

    # 1. Nginx'dan olib tashlash (weight=0)
    # nginx -s reload bilan yangi config
    sed -i "s/$container.*$/server ${container}:8081 down;/" nginx.conf
    nginx -s reload
    sleep 5  # LB yangi ulanish yubormasini kutish

    # 2. Mavjud connectionlar drain bo'lishini kutish
    echo "Waiting for connections to drain..."
    sleep 30

    # 3. Container'ni yangilash
    docker stop $container
    docker run -d --name $container-new $NEW_IMAGE

    # 4. Health check — yangi container tayyor
    until curl -sf "http://${server}/health"; do
        sleep 2
    done

    # 5. Nginx'ga qaytarish
    sed -i "s/$container.*down.*$/server ${container}:8081;/" nginx.conf
    nginx -s reload

    echo "$container deployed successfully"
    sleep 10  # Stabilization
done

echo "Rolling deploy complete!"
```

**3. WebSocket connection draining**

```go
// Server SIGTERM olganda:
// 1. Health check endpoint'i unhealthy qaytaradi
// 2. LB yangi ulanish yubormasini kutadi
// 3. Mavjud ulanishlar sekin-asta yopiladi

type GracefulServer struct {
    *http.Server
    isShuttingDown atomic.Bool
    activeConns    sync.WaitGroup
}

func (s *GracefulServer) HealthHandler(w http.ResponseWriter, r *http.Request) {
    if s.isShuttingDown.Load() {
        w.WriteHeader(http.StatusServiceUnavailable)
        w.Write([]byte(`{"status":"shutting_down"}`))
        return
    }
    w.Write([]byte(`{"status":"ok"}`))
}

func (s *GracefulServer) Shutdown(ctx context.Context) error {
    // 1. Health check → unhealthy
    s.isShuttingDown.Store(true)

    // 2. LB'ga signal berish vaqti (health check interval)
    time.Sleep(15 * time.Second)

    // 3. Yangi ulanishlar kelmayapti endi
    // HTTP server'ni yopish
    return s.Server.Shutdown(ctx)
    // Mavjud WebSocket'lar o'z-o'zidan yopiladi (client reconnect qiladi)
}
```

---

### Ichki oqim — Consistent Hash Request Routing

```
1. Client: WebSocket connect → ws://lb.example.com/ws?user_id=alice123

2. Nginx (least_conn):
   ├─ Server 1: 1234 connections
   ├─ Server 2: 1198 connections  ← ENG KAM
   └─ Server 3: 1256 connections
   → Server 2 tanlandi

3. Nginx → Server 2:
   GET /ws?user_id=alice123 HTTP/1.1
   Upgrade: websocket
   X-Real-IP: 203.0.113.42

4. Server 2 WebSocket accept:
   session = Redis.GetOrCreate("alice123") → {userID:"alice123", rooms:["general"]}
   session.ServerID = "server-2" → Redis.Save()

5. 1 soat keyinroq — Server 2 restart:
   Alice reconnect → LB → Server 1 (Server 2 down)

6. Server 1:
   session = Redis.Get("alice123") → {rooms:["general"], serverID:"server-2"}
   session.ServerID = "server-1" → Redis.Update()
   JoinRoom("general") → xona a'zoligi tiklandi ✓

Smart LB bilan (Consistent Hash):
   user_id=alice123 → hash(alice123) % ring → Server 1 (deterministik)
   Reconnect → ham Server 1 → session affinity ✓

Agar Server 1 o'chsa:
   ring.RemoveServer("server-1")
   alice123 → Server 3 (ring'dagi keyingi)
   Server 3: Redis'dan session olish ✓
```

---

### 100k Concurrent Connection — LB muammolari

```
Nginx: 100k WebSocket connection

MUAMMO 1: FILE DESCRIPTOR LIMIT
──────────────────────────────────
Default: ulimit -n = 1024
100k connection → 100k fd → EXCEEDS LIMIT!

Yechim:
  # /etc/security/limits.conf
  nginx soft nofile 200000
  nginx hard nofile 200000

  # Nginx config
  worker_rlimit_nofile 200000;
  events { worker_connections 50000; }  # Per worker

MUAMMO 2: TIME_WAIT SOCKET EXHAUSTION
───────────────────────────────────────
Nginx → backend: har connection TCP 4-tuple
Keepalive yo'q → har WebSocket upgrade yangi TCP
100k conn = 100k upstream TCP = port exhaustion!

Yechim: upstream keepalive
  keepalive 200;  # 200 ta idle upstream connection saqlash
  Yangi WebSocket → mavjud TCP'ni qayta ishlatish

MUAMMO 3: NGINX SINGLE POINT OF FAILURE
─────────────────────────────────────────
Nginx o'chsa → 100k ulanish yo'qoladi

Yechim: Nginx HA (Keepalived + Virtual IP)
  Nginx 1 (active)  ─── VIP: 192.168.1.100 ─── Client
  Nginx 2 (standby) ←── Keepalived VRRP ──────►
  Nginx 1 o'chsa → VIP → Nginx 2'ga ko'chadi
  Client reconnect → Nginx 2 ✓

MUAMMO 4: LB BOTTLENECK
─────────────────────────
100k conn → barcha traffic Nginx'dan
Nginx bandwidth: 10Gbps
100k × 10KB/s = 1 GB/s → Nginx to'lib ketishi mumkin!

Yechim: Anycast + DNS LB
  DNS: ws.example.com → multiple IPs (round-robin)
  Har IP → alohida Nginx cluster
  Geo-based: US → US Nginx, EU → EU Nginx

MUAMMO 5: CONSISTENT HASH IMBALANCE
──────────────────────────────────────
100 virtual node per server:
  Server 1: 32k users
  Server 2: 41k users (hot! userID cluster)
  Server 3: 27k users

Yechim: Ko'proq virtual node (300–500)
  + Load-aware selection (overloaded → skip)
```

---

### Murakkab Real-World Project

**"Global Edge WebSocket Network"**

Cloudflare Workers-ga o'xshash: 50 ta PoP (Point of Presence) dunyoda. Foydalanuvchi eng yaqin PoP'ga ulanadi.

```
ARXITEKTURA:
User (Tokyo) → Tokyo PoP (Consistent Hash → WS Server)
                    │ (agar target Tokyo'da yo'q)
                    ▼
              Regional mesh (gRPC)
                    │
User (London) → London PoP (Consistent Hash → WS Server)

ROUTING STRATEGIYASI:
1. Anycast IP → eng yaqin PoP
2. PoP ichida Consistent Hash → WS Server
3. WS Server'da: local delivery yoki region-to-region relay

FAILOVER CHAIN:
Tokyo PoP down →
  DNS failover → Singapore PoP (next closest)
  Consistent Hash → Singapore'dagi server
  Redis: session ma'lumotlari global sync

LATENCY MAQSADLARI:
  Bir PoP ichida: < 1ms
  Asia PoP ↔ Asia PoP: < 20ms
  Asia PoP ↔ EU PoP: < 100ms (Kafka async, acceptable)

STACK:
├── Anycast: BGP announcement per PoP
├── PoP LB: Nginx (L7) + Keepalived (HA)
├── WS Servers: Go (3-5 per PoP)
├── PoP Bus: Redis (regional, < 1ms)
├── Global Bus: Kafka (cross-region, 20-150ms)
└── Session: Redis Cluster (global, tiered cache)
```

---

## 🧠 Senior Insight

### Productionda qayerda ishlatiladi?

**Cloudflare** — Anycast + L4 LB (Unimog, katran). WebSocket → nearest PoP. DDoS mitigation. 100+ PoP.

**AWS** — ALB (Application LB): WebSocket sticky sessions. NLB: TCP-level, ultra-low latency. Global Accelerator: Anycast routing.

**Discord** — Nginx → Go WS servers. Least connections. 1M+ concurrent WebSocket. Session'lar Redis'da (any server can serve any user).

**Slack** — HAProxy (L7). Cookie-based sticky. Graceful drain on deploy. Blue-green za rolling deploy'lar.

### Katta tizimlarda uchraydigan xatolar

**1. Nginx timeout — "random" disconnect'lar**
```
Muammo: Foydalanuvchilar "connection drops every hour"
Sabab: proxy_read_timeout = 3600s → aynan bir soatda!
Fix: proxy_read_timeout 0; (yoki juda katta)
     + WebSocket heartbeat (Lesson 12)
```

**2. Sticky session + deploy = downtime**
```
Muammo: ip_hash sticky session
        Server B deploy → IP hash o'zgarmaydi
        Lekin A ulanishlar B'da session'siz tushadi!
Fix: Cookie-based sticky (SERVERID) + session migration
     Yoki: Stateless (Redis session) — eng yaxshi
```

**3. LB health check vs WebSocket health**
```
Muammo: Server HTTP /health → 200 ✓
        Lekin WebSocket handling buzilgan
        LB "healthy" deb belgilab traffic yuboraveradi!
Fix: WebSocket-specific health check:
     Ulanib, ping/pong qilib, javob kutib, yopish
     Faqat muvaffaqiyatli bo'lsa healthy
```

**4. Consistent hash ring rebalance storm**
```
Muammo: Server qo'shildi → 25% ulanish boshqa serverga
        25% = 25,000 disconnect (100k ulanish)
        Hammasi bir vaqtda reconnect → storm!
Fix: Gradual rebalance:
     Server qo'shilganda: weight=1 (100% normal)
     Slowly: weight o'sadi 0→100 (10 daqiqada)
     Har 10 sekund: 10% traffic yangi serverga
```

---

*Keyingi dars: **Lesson 18 — Logging, Monitoring va Observability***

*Davom etish uchun: **NEXT** yozing*
