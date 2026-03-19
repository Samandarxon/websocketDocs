# 📘 Lesson 12: Ping/Pong va Heartbeat (Chuqur Tahlil)

> **Darajasi:** Senior / Architect
> **Mavzu:** WebSocket ulanishini tirik saqlash — ghost connection'larni aniqlash
> **Zarur bilimlar:** Lesson 1–11, goroutine, context, TCP asoslari

---

## 🧠 1. Tushuncha (Concept)

### Ghost Connection muammosi (Призрачное соединение / Ghost Connection)

TCP — ishonchli protokol. Lekin ba'zan ulanish haqiqatda uzilgan bo'lsa ham, ikkala tomon bu haqda bilmaydi:

```
NORMAL UZILISH:
Client ──FIN──► Server
Client ◄──FIN── Server
(Har ikki tomon biladi)

GHOST CONNECTION:
Client ──[tarmoq kabeli uzildi]──✂──── Server

Client: "Men hali ulangan deb o'ylayapman"
Server: "Men hali ulangan deb o'ylayapman"

Hech kim FIN yubormadi!
TCP connection OS darajasida "ESTABLISHED" holida turibdi.
```

**Bu qachon yuzaga keladi:**
```
┌─────────────────────────────────────────────────────────────┐
│  GHOST CONNECTION SABABLARI                                 │
├─────────────────────────────────────────────────────────────┤
│  1. NAT Timeout (Таймаут NAT / NAT Timeout)                 │
│     Router'lar NAT jadvalini 30–300s dan keyin o'chiradi    │
│     → paket yo'qoladi, lekin TCP bilmaydi                   │
│                                                             │
│  2. Firewall (Брандмауэр / Firewall)                        │
│     Idle connection'larni 60–120s dan keyin kesadi          │
│                                                             │
│  3. Load Balancer (Балансировщик / Load Balancer)           │
│     Nginx default: 75s idle timeout                         │
│     AWS ELB: 60s idle timeout                               │
│                                                             │
│  4. Mobile (Мобильный / Mobile)                             │
│     WiFi → 4G o'tish                                        │
│     Telefon lock → OS TCP connection'ni "yotqizadi"         │
│                                                             │
│  5. Process crash (Аварийное завершение / Crash)            │
│     Server process kill -9 → FIN yuborilmaydi               │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

### Ping/Pong WebSocket protokolida (RFC 6455)

WebSocket standarti Ping/Pong'ni protokol darajasida belgilaydi:

```
WebSocket Frame tuzilmasi:
┌────────────────────────────────────────────────────┐
│  FIN │ RSV │ Opcode │ Mask │    Payload Length      │
│   1  │ 000 │  0x9   │  0   │         0–125          │
└────────────────────────────────────────────────────┘
                   ↑
            Opcode = 0x9 → PING frame
            Opcode = 0xA → PONG frame

PING xususiyatlari:
├── Payload: 0–125 byte (ixtiyoriy ma'lumot)
├── Server PING yuborganida Client MAJBURIY PONG qaytaradi
├── Otomatik: nhooyr.io/websocket kutubxonasi avtomatik PONG qaytaradi
└── Manual: biz faqat PING yuboramiz, PONG'ni kutamiz
```

---

### Ping/Pong vs Application-level Heartbeat

```
┌──────────────────────────────────────────────────────────────┐
│         PING/PONG VS APPLICATION HEARTBEAT                   │
├───────────────────────┬──────────────────────────────────────┤
│  WebSocket Ping/Pong  │  Application Heartbeat               │
│  (протокол / protocol)│  (прикладной / application-level)    │
├───────────────────────┼──────────────────────────────────────┤
│ Frame: 0x9 / 0xA      │ Frame: 0x1 (text) yoki 0x2 (binary) │
│ Payload: max 125 byte │ Payload: cheksiz (JSON, binary)      │
│ Client avtomatik pong │ Client manualPONG yozishi kerak      │
│ Browser ichki boshqar.│ Browser ham ko'radi                  │
│ Faqat liveness check  │ Liveness + business logic            │
│ Overhead: ~2 byte     │ Overhead: 50–200+ byte               │
├───────────────────────┼──────────────────────────────────────┤
│ Qachon ishlatish:     │ Qachon ishlatish:                    │
│ Oddiy ghost detection │ Stats yuborish kerak bo'lsa          │
│ Library boshqaradi    │ Latency o'lchash kerak bo'lsa        │
│                       │ Custom data (user count, etc)        │
└───────────────────────┴──────────────────────────────────────┘
```

---

### nhooyr.io/websocket'da Ping/Pong

```
nhooyr.io/websocket'da:
├── conn.Ping(ctx) → PING frame yuboradi, PONG'ni kutadi
│     └── Kutish vaqti ctx timeout'ga bog'liq
│         Agar ctx expire bo'lsa → ulanish o'lgan deb hisoblanadi
├── PONG'ni kutubxona avtomatik boshqaradi
│     └── Siz PONG'ni qo'lda olmaysiz
└── conn.SetReadLimit(n) → maksimal frame hajmi
```

---

### Heartbeat strategiyasi

```
OPTIMAL HEARTBEAT INTERVAL HISOBLASH:

Omillar:
├── NAT Timeout: 30–300s (eng qisqasi 30s)
├── Load Balancer: 60–75s (Nginx default)
├── Tarmoq overhead: kamroq bo'lsin
└── Ghost detection tezligi: qanchalik tez bilmoqchimiz?

Formula:
  Ping interval = min(NAT timeout, LB timeout) / 2

Masalan:
  NAT = 30s, Nginx = 75s
  Ping interval = 30 / 2 = 15s

Amaliyotda:
  ├── 15–30 sekund: ideal (ko'pchilik production)
  ├── 5–10 sekund: real-time gaming (tez ghost detection)
  └── 60+ sekund: IoT (batareya tejash)

TIMEOUT hisoblash:
  Ping timeout = Ping interval × 2 + network_latency
  Masalan: 30s × 2 + 5s = 65s idle → ghost deb e'lon qilish
```

---

### Round-Trip Time (RTT) o'lchash

```
Application-level heartbeat bilan latency o'lchash:

Client                         Server
  │                               │
  │──── {type:"ping", t:1000} ───►│
  │                               │  t_server = 1010ms
  │◄─── {type:"pong", t:1000} ────│
  │  t_received = 1020ms          │
  │                               │
  RTT = t_received - t = 1020 - 1000 = 20ms
  One-way latency ≈ RTT / 2 = 10ms
```

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### Loyiha strukturasi

```
heartbeat/
├── server/
│   ├── main.go
│   ├── hub.go
│   └── conn.go      ← Ping/Pong va heartbeat
└── client/
    ├── main.go
    └── heartbeat.go ← Application-level heartbeat
```

---

### `server/conn.go` — Production Heartbeat Implementation

```go
package server

import (
	"context"
	"log"
	"sync"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

// HeartbeatConfig (Конфигурация / Config) — heartbeat sozlamalari
type HeartbeatConfig struct {
	// PingInterval — qancha vaqtda bir PING yuborish
	PingInterval time.Duration
	// PingTimeout — PONG'ni qancha vaqt kutish
	PingTimeout time.Duration
	// MaxMissedPings — qancha PING javobsiz qolsa uzish
	MaxMissedPings int
}

// DefaultHeartbeatConfig — production sozlamalari
func DefaultHeartbeatConfig() HeartbeatConfig {
	return HeartbeatConfig{
		PingInterval:   30 * time.Second,
		PingTimeout:    10 * time.Second,
		MaxMissedPings: 2, // 2 ta javobsiz → ghost
	}
}

// ConnStats (Статистика / Stats) — ulanish statistikasi
type ConnStats struct {
	ConnectedAt    time.Time
	LastPingAt     time.Time
	LastPongAt     time.Time
	PingsSent      int
	PongsReceived  int
	MissedPings    int
	RTTSamples     []time.Duration // Oxirgi 10 ta RTT
	mu             sync.Mutex
}

func (s *ConnStats) RecordPing() {
	s.mu.Lock()
	defer s.mu.Unlock()
	s.PingsSent++
	s.LastPingAt = time.Now()
}

func (s *ConnStats) RecordPong(rtt time.Duration) {
	s.mu.Lock()
	defer s.mu.Unlock()
	s.PongsReceived++
	s.LastPongAt = time.Now()
	s.MissedPings = 0 // Reset
	// Oxirgi 10 ta RTT
	s.RTTSamples = append(s.RTTSamples, rtt)
	if len(s.RTTSamples) > 10 {
		s.RTTSamples = s.RTTSamples[1:]
	}
}

func (s *ConnStats) AverageRTT() time.Duration {
	s.mu.Lock()
	defer s.mu.Unlock()
	if len(s.RTTSamples) == 0 {
		return 0
	}
	var total time.Duration
	for _, rtt := range s.RTTSamples {
		total += rtt
	}
	return total / time.Duration(len(s.RTTSamples))
}

// Client (Клиент / Client) — WebSocket ulanishi
type Client struct {
	ID      string
	conn    *websocket.Conn
	hub     *Hub
	send    chan interface{}
	stats   ConnStats
	config  HeartbeatConfig
	once    sync.Once
	ctx     context.Context
	cancel  context.CancelFunc
}

func NewClient(id string, conn *websocket.Conn, hub *Hub) *Client {
	ctx, cancel := context.WithCancel(context.Background())
	return &Client{
		ID:     id,
		conn:   conn,
		hub:    hub,
		send:   make(chan interface{}, 64),
		config: DefaultHeartbeatConfig(),
		stats:  ConnStats{ConnectedAt: time.Now()},
		ctx:    ctx,
		cancel: cancel,
	}
}

func (c *Client) Close(code websocket.StatusCode, reason string) {
	c.once.Do(func() {
		c.cancel()
		c.conn.Close(code, reason)
		log.Printf("[%s] Closed: %s", c.ID, reason)
	})
}

// ═══════════════════════════════════════════════════
// HEARTBEAT — asosiy funksiya
// ═══════════════════════════════════════════════════

// HeartbeatPump — WebSocket Ping/Pong orqali ghost connection aniqlash
// Bu goroutine mustaqil ishlaydi va ulanishni nazorat qiladi
func (c *Client) HeartbeatPump() {
	defer c.Close(websocket.StatusNormalClosure, "heartbeat pump stopped")

	ticker := time.NewTicker(c.config.PingInterval)
	defer ticker.Stop()

	missedPings := 0

	for {
		select {
		case <-ticker.C:
			// PING yuborish
			pingStart := time.Now()
			c.stats.RecordPing()

			pingCtx, cancel := context.WithTimeout(c.ctx, c.config.PingTimeout)
			err := c.conn.Ping(pingCtx)
			cancel()

			if err != nil {
				missedPings++
				log.Printf("[%s] Ping failed (%d/%d): %v",
					c.ID, missedPings, c.config.MaxMissedPings, err)

				if missedPings >= c.config.MaxMissedPings {
					log.Printf("[%s] Ghost connection detected! Closing.", c.ID)
					c.Close(websocket.StatusPolicyViolation, "ping timeout")
					return
				}
			} else {
				// PONG keldi (Ping() muvaffaqiyatli bo'lsa PONG kelgan demak)
				rtt := time.Since(pingStart)
				c.stats.RecordPong(rtt)
				missedPings = 0 // Reset

				log.Printf("[%s] Pong received | RTT: %v | Avg RTT: %v",
					c.ID, rtt, c.stats.AverageRTT())
			}

		case <-c.ctx.Done():
			return
		}
	}
}

// ReadPump — xabarlarni o'qiydi
func (c *Client) ReadPump() {
	defer func() {
		c.hub.Unregister(c)
		c.Close(websocket.StatusNormalClosure, "read pump stopped")
	}()

	// Maksimal xabar hajmi (Максимальный размер / Max size)
	c.conn.SetReadLimit(512 * 1024) // 512KB

	for {
		_, data, err := c.conn.Read(c.ctx)
		if err != nil {
			if websocket.CloseStatus(err) == websocket.StatusNormalClosure ||
				websocket.CloseStatus(err) == websocket.StatusGoingAway {
				log.Printf("[%s] Normal disconnect", c.ID)
			} else {
				log.Printf("[%s] Read error: %v", c.ID, err)
			}
			return
		}

		// Xabarni hub orqali qayta ishlash
		c.hub.Broadcast(c, data)
	}
}

// WritePump — xabarlarni yuboradi
func (c *Client) WritePump() {
	defer c.Close(websocket.StatusNormalClosure, "write pump stopped")

	for {
		select {
		case msg, ok := <-c.send:
			if !ok {
				return
			}

			writeCtx, cancel := context.WithTimeout(c.ctx, 10*time.Second)
			err := wsjson.Write(writeCtx, c.conn, msg)
			cancel()

			if err != nil {
				log.Printf("[%s] Write error: %v", c.ID, err)
				return
			}

		case <-c.ctx.Done():
			return
		}
	}
}
```

---

### `server/hub.go`

```go
package server

import (
	"log"
	"sync"
)

type Hub struct {
	mu      sync.RWMutex
	clients map[string]*Client
}

func NewHub() *Hub {
	return &Hub{clients: make(map[string]*Client)}
}

func (h *Hub) Register(c *Client) {
	h.mu.Lock()
	h.clients[c.ID] = c
	h.mu.Unlock()
	log.Printf("Registered: %s | Total: %d", c.ID, h.Count())
}

func (h *Hub) Unregister(c *Client) {
	h.mu.Lock()
	delete(h.clients, c.ID)
	h.mu.Unlock()
	log.Printf("Unregistered: %s | Total: %d", c.ID, h.Count())
}

func (h *Hub) Broadcast(sender *Client, data []byte) {
	h.mu.RLock()
	snapshot := make([]*Client, 0, len(h.clients))
	for _, c := range h.clients {
		if c.ID != sender.ID {
			snapshot = append(snapshot, c)
		}
	}
	h.mu.RUnlock()

	for _, c := range snapshot {
		select {
		case c.send <- map[string]interface{}{
			"from":    sender.ID,
			"message": string(data),
		}:
		default:
		}
	}
}

func (h *Hub) Count() int {
	h.mu.RLock()
	defer h.mu.RUnlock()
	return len(h.clients)
}

// StatsAll — barcha clientlar statistikasi
func (h *Hub) StatsAll() []map[string]interface{} {
	h.mu.RLock()
	snapshot := make([]*Client, 0, len(h.clients))
	for _, c := range h.clients {
		snapshot = append(snapshot, c)
	}
	h.mu.RUnlock()

	result := make([]map[string]interface{}, 0, len(snapshot))
	for _, c := range snapshot {
		result = append(result, map[string]interface{}{
			"id":             c.ID,
			"connected_at":   c.stats.ConnectedAt,
			"uptime":         time.Since(c.stats.ConnectedAt).String(),
			"pings_sent":     c.stats.PingsSent,
			"pongs_received": c.stats.PongsReceived,
			"avg_rtt":        c.stats.AverageRTT().String(),
		})
	}
	return result
}
```

---

### `server/main.go`

```go
package main

import (
	"encoding/json"
	"fmt"
	"log"
	"net/http"
	"time"

	"nhooyr.io/websocket"
	"yourapp/server"
)

var hub = server.NewHub()

func wsHandler(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		OriginPatterns: []string{"*"},
	})
	if err != nil {
		log.Printf("Accept error: %v", err)
		return
	}

	clientID := fmt.Sprintf("client-%d", time.Now().UnixNano()%100000)
	client := server.NewClient(clientID, conn, hub)
	hub.Register(client)

	// 3 ta goroutine: Read + Write + Heartbeat
	go client.WritePump()
	go client.HeartbeatPump() // ← Ghost connection detector
	client.ReadPump()          // Blocking
}

func statsHandler(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]interface{}{
		"total_clients": hub.Count(),
		"clients":       hub.StatsAll(),
	})
}

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("/ws", wsHandler)
	mux.HandleFunc("/stats", statsHandler)
	mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		http.ServeFile(w, r, "index.html")
	})

	log.Println("Heartbeat server :8080 da ishlamoqda")
	log.Println("Stats: http://localhost:8080/stats")
	log.Fatal(http.ListenAndServe(":8080", mux))
}
```

---

### Application-level Heartbeat — `client/heartbeat.go`

```go
package client

import (
	"context"
	"encoding/json"
	"log"
	"sync"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

// HeartbeatMessage — ilovaviy darajada ping/pong xabari
type HeartbeatMessage struct {
	Type      string    `json:"type"`
	Timestamp int64     `json:"timestamp"` // Client vaqti (millisekund)
	ClientID  string    `json:"client_id"`
}

// PongMessage — server'dan qaytgan pong
type PongMessage struct {
	Type          string `json:"type"`
	EchoTimestamp int64  `json:"echo_timestamp"` // Client yuborgan vaqt
	ServerTime    int64  `json:"server_time"`     // Server vaqti
}

// AppHeartbeat — ilovaviy heartbeat + RTT o'lchash
type AppHeartbeat struct {
	conn     *websocket.Conn
	clientID string

	mu          sync.RWMutex
	rttSamples  []time.Duration
	lastPong    time.Time
	pingCount   int
	pongCount   int

	pingInterval time.Duration
	pongTimeout  time.Duration
	maxMissed    int

	onDead func(reason string) // Ulanish o'lganda
}

func NewAppHeartbeat(conn *websocket.Conn, clientID string) *AppHeartbeat {
	return &AppHeartbeat{
		conn:         conn,
		clientID:     clientID,
		pingInterval: 15 * time.Second,
		pongTimeout:  5 * time.Second,
		maxMissed:    3,
		lastPong:     time.Now(),
	}
}

// Start — heartbeat'ni ishga tushiradi
func (h *AppHeartbeat) Start(ctx context.Context) {
	go h.pingLoop(ctx)
	go h.monitorLoop(ctx)
}

// pingLoop — muntazam ping yuboradi
func (h *AppHeartbeat) pingLoop(ctx context.Context) {
	ticker := time.NewTicker(h.pingInterval)
	defer ticker.Stop()

	for {
		select {
		case <-ticker.C:
			msg := HeartbeatMessage{
				Type:      "ping",
				Timestamp: time.Now().UnixMilli(),
				ClientID:  h.clientID,
			}

			writeCtx, cancel := context.WithTimeout(ctx, h.pongTimeout)
			err := wsjson.Write(writeCtx, h.conn, msg)
			cancel()

			if err != nil {
				log.Printf("Heartbeat send error: %v", err)
				if h.onDead != nil {
					h.onDead("ping send failed")
				}
				return
			}

			h.mu.Lock()
			h.pingCount++
			h.mu.Unlock()

			log.Printf("→ Ping sent #%d", h.pingCount)

		case <-ctx.Done():
			return
		}
	}
}

// monitorLoop — pong kelmasa ghost deb belgilaydi
func (h *AppHeartbeat) monitorLoop(ctx context.Context) {
	checkInterval := h.pingInterval + h.pongTimeout
	ticker := time.NewTicker(checkInterval)
	defer ticker.Stop()

	for {
		select {
		case <-ticker.C:
			h.mu.RLock()
			lastPong := h.lastPong
			missed := h.pingCount - h.pongCount
			h.mu.RUnlock()

			idleTime := time.Since(lastPong)
			maxIdle := time.Duration(h.maxMissed) * h.pingInterval

			if idleTime > maxIdle && missed > h.maxMissed {
				log.Printf("Ghost connection! Last pong: %v ago, missed: %d",
					idleTime.Round(time.Second), missed)
				if h.onDead != nil {
					h.onDead("pong timeout")
				}
				return
			}

		case <-ctx.Done():
			return
		}
	}
}

// HandlePong — server'dan pong kelganda chaqiriladi
func (h *AppHeartbeat) HandlePong(pong PongMessage) {
	sentAt := time.UnixMilli(pong.EchoTimestamp)
	rtt := time.Since(sentAt)

	h.mu.Lock()
	h.pongCount++
	h.lastPong = time.Now()
	h.rttSamples = append(h.rttSamples, rtt)
	if len(h.rttSamples) > 20 {
		h.rttSamples = h.rttSamples[1:]
	}
	h.mu.Unlock()

	log.Printf("← Pong received | RTT: %v | Avg: %v",
		rtt, h.AverageRTT())
}

// AverageRTT — o'rtacha round-trip time
func (h *AppHeartbeat) AverageRTT() time.Duration {
	h.mu.RLock()
	defer h.mu.RUnlock()

	if len(h.rttSamples) == 0 {
		return 0
	}
	var total time.Duration
	for _, s := range h.rttSamples {
		total += s
	}
	return total / time.Duration(len(h.rttSamples))
}

// Stats — statistika
func (h *AppHeartbeat) Stats() map[string]interface{} {
	h.mu.RLock()
	defer h.mu.RUnlock()

	missed := h.pingCount - h.pongCount
	return map[string]interface{}{
		"ping_count":   h.pingCount,
		"pong_count":   h.pongCount,
		"missed_pongs": missed,
		"avg_rtt_ms":   h.AverageRTT().Milliseconds(),
		"last_pong":    time.Since(h.lastPong).String() + " ago",
	}
}
```

---

### Server tomonida Application-level Pong handler

```go
// server/pong_handler.go
package server

import (
	"context"
	"encoding/json"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

// AppPingHandler — application-level ping'ga pong qaytaradi
// Bu ReadPump ichida chaqiriladi
func (c *Client) HandleAppPing(data []byte) error {
	var ping struct {
		Type      string `json:"type"`
		Timestamp int64  `json:"timestamp"`
		ClientID  string `json:"client_id"`
	}

	if err := json.Unmarshal(data, &ping); err != nil {
		return err
	}

	if ping.Type != "ping" {
		return nil // Ping emas, boshqa xabar
	}

	// Pong yuborish
	pong := map[string]interface{}{
		"type":           "pong",
		"echo_timestamp": ping.Timestamp, // Client vaqtini qaytarish
		"server_time":    time.Now().UnixMilli(),
	}

	writeCtx, cancel := context.WithTimeout(c.ctx, 5*time.Second)
	defer cancel()

	return wsjson.Write(writeCtx, c.conn, pong)
}
```

---

### Adaptive Heartbeat — tarmoq latency'ga moslashish

```go
package server

import (
	"time"
)

// AdaptiveHeartbeat — RTT asosida ping intervalini moslaydi
// Yaxshi tarmoq → kamroq ping (resurs tejash)
// Yomon tarmoq → ko'proq ping (tez ghost detection)
type AdaptiveHeartbeat struct {
	baseInterval time.Duration
	minInterval  time.Duration
	maxInterval  time.Duration
	currentRTT   time.Duration
}

func NewAdaptiveHeartbeat() *AdaptiveHeartbeat {
	return &AdaptiveHeartbeat{
		baseInterval: 30 * time.Second,
		minInterval:  5 * time.Second,
		maxInterval:  120 * time.Second,
	}
}

// NextInterval — keyingi ping intervalini hisoblaydi
func (ah *AdaptiveHeartbeat) NextInterval(rtt time.Duration) time.Duration {
	ah.currentRTT = rtt

	// RTT kategoriyalari:
	switch {
	case rtt < 50*time.Millisecond:
		// Ajoyib tarmoq → kamroq ping (60s)
		return ah.maxInterval

	case rtt < 200*time.Millisecond:
		// Yaxshi tarmoq → standart ping (30s)
		return ah.baseInterval

	case rtt < 500*time.Millisecond:
		// O'rtacha tarmoq → tezroq ping (15s)
		return ah.baseInterval / 2

	case rtt < 1000*time.Millisecond:
		// Yomon tarmoq → tez ping (10s)
		return 10 * time.Second

	default:
		// Juda yomon tarmoq → eng tez ping (5s)
		// Ehtimol tez uziladi
		return ah.minInterval
	}
}
```

---

### Browser Client — Heartbeat UI

```html
<!DOCTYPE html>
<html>
<head>
<title>Heartbeat Monitor</title>
<style>
body { font-family: monospace; background: #0a0a1a; color: #00ff88; padding: 20px; margin: 0; }
.card { background: #1a1a2e; border: 1px solid #333; padding: 20px; margin: 10px 0; border-radius: 8px; }
.metric { display: inline-block; text-align: center; margin: 0 15px; }
.value { font-size: 2em; font-weight: bold; color: #00ff88; }
.label { color: #666; font-size: 0.8em; }
.pulse { width: 12px; height: 12px; border-radius: 50%; display: inline-block; }
.alive { background: #00ff88; animation: pulse 1s infinite; }
.dead { background: #ff4444; }
@keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.3; } }
#log { height: 200px; overflow-y: auto; font-size: 11px; background: #050510; padding: 10px; }
.ping { color: #4488ff; }
.pong { color: #00ff88; }
.miss { color: #ff4444; }
</style>
</head>
<body>
<h1>💓 Heartbeat Monitor</h1>

<div class="card">
  <span id="pulse-dot" class="pulse dead"></span>
  <span id="status-text" style="margin-left:10px;">Ulanmagan</span>
  <button onclick="connect()" style="float:right;background:#1a3a1a;color:#00ff88;border:1px solid #00ff88;padding:8px 16px;border-radius:4px;cursor:pointer;">Ulaning</button>
  <button onclick="disconnect()" style="float:right;background:#3a1a1a;color:#ff4444;border:1px solid #ff4444;padding:8px 16px;border-radius:4px;cursor:pointer;margin-right:5px;">Uzish</button>
</div>

<div class="card">
  <div class="metric">
    <div class="value" id="rtt">-</div>
    <div class="label">RTT (ms)</div>
  </div>
  <div class="metric">
    <div class="value" id="avg-rtt">-</div>
    <div class="label">O'rtacha RTT</div>
  </div>
  <div class="metric">
    <div class="value" id="pings">0</div>
    <div class="label">Ping yuborildi</div>
  </div>
  <div class="metric">
    <div class="value" id="pongs">0</div>
    <div class="label">Pong keldi</div>
  </div>
  <div class="metric">
    <div class="value" id="missed" style="color:#ff4444">0</div>
    <div class="label">Miss</div>
  </div>
</div>

<div class="card">
  <h3>RTT Grafigi</h3>
  <canvas id="rtt-chart" width="760" height="100" style="background:#050510;border:1px solid #333;"></canvas>
</div>

<div class="card">
  <h3>Log</h3>
  <div id="log"></div>
</div>

<script>
let ws = null;
let pingCount = 0, pongCount = 0;
let rttHistory = [];
const maxHistory = 60;
let pingTimer = null;

function connect() {
  ws = new WebSocket('ws://localhost:8080/ws');

  ws.onopen = () => {
    setStatus(true, 'Ulandi — Heartbeat faol');
    startPingLoop();
  };

  ws.onmessage = (event) => {
    const msg = JSON.parse(event.data);
    if (msg.type === 'pong') {
      handlePong(msg);
    } else {
      addLog('pong', `Xabar: ${JSON.stringify(msg)}`);
    }
  };

  ws.onclose = (e) => {
    setStatus(false, `Uzildi: ${e.reason || e.code}`);
    stopPingLoop();
  };
}

function disconnect() {
  if (ws) ws.close(1000, 'Manual');
  stopPingLoop();
}

function startPingLoop() {
  pingTimer = setInterval(sendPing, 5000); // 5 sekund (test uchun)
  sendPing(); // Darhol bir ping
}

function stopPingLoop() {
  if (pingTimer) clearInterval(pingTimer);
}

function sendPing() {
  if (!ws || ws.readyState !== WebSocket.OPEN) return;

  const ts = Date.now();
  ws.send(JSON.stringify({ type: 'ping', timestamp: ts, client_id: 'browser-1' }));
  pingCount++;
  document.getElementById('pings').textContent = pingCount;
  addLog('ping', `→ Ping #${pingCount} yuborildi (t=${ts})`);

  // Missed ping tekshirish
  setTimeout(() => {
    if (pongCount < pingCount) {
      const missed = pingCount - pongCount;
      document.getElementById('missed').textContent = missed;
      addLog('miss', `⚠️ Miss #${missed}: Ping #${pingCount} javobsiz`);
    }
  }, 6000);
}

function handlePong(msg) {
  const rtt = Date.now() - msg.echo_timestamp;
  pongCount++;

  rttHistory.push(rtt);
  if (rttHistory.length > maxHistory) rttHistory.shift();

  const avgRtt = Math.round(rttHistory.reduce((a, b) => a + b, 0) / rttHistory.length);

  document.getElementById('rtt').textContent = rtt + 'ms';
  document.getElementById('avg-rtt').textContent = avgRtt + 'ms';
  document.getElementById('pongs').textContent = pongCount;

  addLog('pong', `← Pong #${pongCount} | RTT: ${rtt}ms | Avg: ${avgRtt}ms`);
  drawChart();
}

function drawChart() {
  const canvas = document.getElementById('rtt-chart');
  const ctx = canvas.getContext('2d');
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  if (rttHistory.length < 2) return;

  const max = Math.max(...rttHistory, 100);
  const w = canvas.width / maxHistory;

  ctx.strokeStyle = '#00ff88';
  ctx.lineWidth = 2;
  ctx.beginPath();

  rttHistory.forEach((rtt, i) => {
    const x = i * w;
    const y = canvas.height - (rtt / max) * (canvas.height - 10) - 5;
    i === 0 ? ctx.moveTo(x, y) : ctx.lineTo(x, y);
  });
  ctx.stroke();

  // O'rtacha chiziq
  const avg = rttHistory.reduce((a, b) => a + b, 0) / rttHistory.length;
  const avgY = canvas.height - (avg / max) * (canvas.height - 10) - 5;
  ctx.strokeStyle = '#ff880044';
  ctx.lineWidth = 1;
  ctx.setLineDash([5, 5]);
  ctx.beginPath();
  ctx.moveTo(0, avgY);
  ctx.lineTo(canvas.width, avgY);
  ctx.stroke();
  ctx.setLineDash([]);
}

function setStatus(connected, text) {
  document.getElementById('pulse-dot').className = 'pulse ' + (connected ? 'alive' : 'dead');
  document.getElementById('status-text').textContent = text;
}

function addLog(type, msg) {
  const log = document.getElementById('log');
  const time = new Date().toLocaleTimeString('uz', {hour:'2-digit', minute:'2-digit', second:'2-digit', fractionalSecondDigits: 3});
  log.innerHTML += `<div class="${type}">[${time}] ${msg}</div>`;
  log.scrollTop = log.scrollHeight;
  if (log.children.length > 100) log.removeChild(log.firstChild);
}
</script>
</body>
</html>
```

---

## 🔍 3. Kodni Tahlil qilish

### WebSocket Ping/Pong mexanizmi (nhooyr.io/websocket)

```
conn.Ping(ctx) ichida nima bo'ladi:

1. Library PING frame yuboradi:
   [FIN=1, RSV=000, Opcode=0x9, Mask=0, Payload=0]
   (atigi 2 byte!)

2. ctx.Done() yoki PONG kelguncha kutadi

3. Masofadagi tomon PONG frame yuboradi:
   [FIN=1, RSV=000, Opcode=0xA, Mask=1, Payload=0]

4. Library PONG'ni qabul qiladi → Ping() return nil

5. Agar ctx muddati o'tsa → Ping() return ctx.Err()
   Bu ghost connection degani!

MUHIM: nhooyr.io/websocket Ping'ni
       Read() loop bilan parallel boshqaradi.
       PONG framelar Read() ga ko'rinmaydi —
       library o'zi tutadi.
```

### 3 ta goroutine modeli

```
NewClient()
    │
    ├─── go WritePump()      ← xabar yuborish
    │         │
    │    sendCh ◄── hub.send()
    │         │
    │    wsjson.Write(conn)
    │
    ├─── go HeartbeatPump()  ← ghost detector
    │         │
    │    ticker (30s)
    │         │
    │    conn.Ping(ctx+10s)  ← PING yubor, PONG kut
    │         │
    │    ├── ok: RecordPong(rtt)
    │         └── fail: missedPings++
    │              └── maxMissed → Close()
    │
    └─── ReadPump()          ← xabar o'qish (blocking)
              │
         conn.Read()
              │
         ├── data: hub.Broadcast()
         └── error: return → Unregister → Close()
```

### RTT o'lchash nima uchun muhim?

```
RTT (Round-Trip Time) — xabar u yoqdan bu yoqqa borish vaqti

RTT < 50ms   → Ajoyib (bir shahar, bir DC)
RTT 50-200ms → Yaxshi (boshqa shahar)
RTT 200-500ms→ O'rtacha (boshqa mamlakat)
RTT > 500ms  → Yomon (global, + tarmoq muammolari)
RTT > 1000ms → Juda yomon (ehtimol uziladi)

Adaptive ping interval uchun ishlatamiz:
RTT yaxshi → kamroq ping (tarmoq tejash)
RTT yomon  → ko'proq ping (tez ghost aniqlash)
```

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: Read loop yo'q paytida Ping ishlamaydi

```go
// ❌ XATO — Read loop yo'q
func (c *Client) serve() {
    for {
        time.Sleep(30 * time.Second)
        c.conn.Ping(ctx) // Bu HECH QACHON ishlamaydi!
    }
}

// SABABI: nhooyr.io/websocket'da Ping() ishlashi uchun
// Read() loop parallel ishlashi MAJBURIY.
// PONG frame'ni Read() loop tutadi va Ping()'ga signal beradi.
// Read() yo'q bo'lsa → PONG hech qachon qabul qilinmaydi.

// ✅ TO'G'RI — 3 goroutine: Read + Write + Heartbeat
go client.ReadPump()      // MAJBURIY!
go client.WritePump()
go client.HeartbeatPump() // Ping() mana bu yerda ishlaydi
```

### Xato 2: Ping timeout juda qisqa

```go
// ❌ XATO — 100ms timeout (real tarmoqda ishlamaydi)
pingCtx, cancel := context.WithTimeout(ctx, 100*time.Millisecond)
err := conn.Ping(pingCtx)

// Muammo: Hatto yaxshi tarmoqda ham 100ms yetmasligi mumkin
// (server busy, packet jitter)
// → Ko'p yolg'on "ghost" aniqlashlari

// ✅ TO'G'RI — 5–15 sekund timeout
pingCtx, cancel := context.WithTimeout(ctx, 10*time.Second)
err := conn.Ping(pingCtx)
```

### Xato 3: Heartbeat'ni yagona goroutine'da qilish

```go
// ❌ XATO — ReadPump ichida ping
func (c *Client) ReadPump() {
    ticker := time.NewTicker(30 * time.Second)
    for {
        select {
        case <-ticker.C:
            c.conn.Ping(ctx) // ReadPump bloklanadi!
            // Bu paytda xabarlar o'qilmaydi
        case ...:
            // xabar o'qish
        }
    }
}

// ✅ TO'G'RI — alohida goroutine
go client.HeartbeatPump() // Mustaqil ishlaydi
client.ReadPump()
```

### Xato 4: Missed ping hisobini noto'g'ri boshqarish

```go
// ❌ XATO — Ping muvaffaqiyatli bo'lsa ham missedPings saqlanib qoladi
missedPings := 0
for {
    err := conn.Ping(ctx)
    if err != nil {
        missedPings++
    }
    // Reset yo'q!
}

// ✅ TO'G'RI — Muvaffaqiyatli bo'lsa reset
for {
    err := conn.Ping(ctx)
    if err != nil {
        missedPings++
        if missedPings >= maxMissedPings {
            conn.Close(...)
            return
        }
    } else {
        missedPings = 0 // ← RESET!
    }
}
```

### Xato 5: Application ping vs WebSocket ping aralashtirib yuborish

```go
// ❌ XATO — application ping + WebSocket ping bir vaqtda
// Bu ikki xil narsa, aralashtirilsa chalkash bo'ladi

// ✅ TO'G'RI — faqat bittasini tanlash:
// VARIANT A: faqat WebSocket Ping/Pong (conn.Ping())
//   → Oddiy, library boshqaradi, RTT o'lchashsiz
// VARIANT B: faqat Application Heartbeat (JSON ping/pong)
//   → Ko'proq kod, lekin RTT o'lchash, stats mumkin
// VARIANT C: ikkalasi (advanced)
//   → WebSocket Ping: ghost detection
//   → App Heartbeat: latency monitoring + custom data
```

---

## 🧪 5. Mashqlar (Tasks)

### Mashq 1 — Ping/Pong statistikasi
`ConnStats`'ga quyidagilarni qo'shing:
- Min RTT (eng tez pong)
- Max RTT (eng sekin pong)
- P95 RTT (95-percentil)
- Packet loss % (missed / sent × 100)

### Mashq 2 — Dynamic ping interval
`AdaptiveHeartbeat`'ni to'liq implement qiling. RTT 50ms dan pastga tushganda ping intervalini 60s'ga, 1s'dan oshganda 5s'ga o'zgartiring. O'zgarishlarni log'ga yozing.

### Mashq 3 — Heartbeat'ni test qilish
`net.Pipe()` yordamida in-memory WebSocket connection yarating. Ghost connection'ni simulate qiling (pipe'ni yoping) va heartbeat'ning qancha vaqtda aniqlaganini o'lchang.

### Mashq 4 — Idle timeout
Foydalanuvchi 5 daqiqa hech narsa yubormasa (faqat ping/pong emas, haqiqiy xabar), server "idle disconnect" xabari bilan uzsin. Chat ilovalarida bu muhim — "away" holatini avtomatik belgilash uchun.

### Mashq 5 — Heartbeat dashboard
`/stats` endpoint'ini to'ldirib, barcha clientlarning RTT grafiklarini real-time ko'rsatadigan admin panel yarating (Server-Sent Events yoki WebSocket orqali).

---

## 🚀 6. Mini Project: Network Quality Monitor

### Vazifa:
WebSocket orqali tarmoq sifatini real-time o'lchaydigan monitoring tizimi yarating.

**Ko'rsatkichlar:**
- RTT (real-time + tarix)
- Packet loss %
- Jitter (RTT o'zgaruvchanligi)
- Connection score (0–100)

```
Connection Score formula:
  rtt_score = max(0, 100 - rtt_ms / 10)      // 0ms=100, 1000ms=0
  loss_score = max(0, 100 - loss_pct * 5)    // 0%=100, 20%=0
  jitter_score = max(0, 100 - jitter_ms * 2) // 0ms=100, 50ms=0
  total = (rtt_score + loss_score + jitter_score) / 3

Kategoriyalar:
  90–100: Excellent 🟢
  70–89:  Good      🟡
  50–69:  Fair      🟠
  < 50:   Poor      🔴
```

### Server kodi:

```go
package main

import (
	"context"
	"encoding/json"
	"log"
	"math"
	"net/http"
	"sync"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

type NetworkStats struct {
	mu          sync.Mutex
	rttSamples  []float64
	pingsSent   int
	pongsReceived int
}

func (ns *NetworkStats) AddRTT(rtt time.Duration) {
	ns.mu.Lock()
	defer ns.mu.Unlock()
	ns.pongsReceived++
	ns.rttSamples = append(ns.rttSamples, float64(rtt.Milliseconds()))
	if len(ns.rttSamples) > 30 {
		ns.rttSamples = ns.rttSamples[1:]
	}
}

func (ns *NetworkStats) Calculate() map[string]interface{} {
	ns.mu.Lock()
	defer ns.mu.Unlock()

	if len(ns.rttSamples) == 0 {
		return map[string]interface{}{"status": "collecting..."}
	}

	// O'rtacha RTT
	var sum float64
	for _, r := range ns.rttSamples { sum += r }
	avg := sum / float64(len(ns.rttSamples))

	// Jitter (standart og'ish)
	var variance float64
	for _, r := range ns.rttSamples {
		diff := r - avg
		variance += diff * diff
	}
	jitter := math.Sqrt(variance / float64(len(ns.rttSamples)))

	// Packet loss
	loss := 0.0
	if ns.pingsSent > 0 {
		loss = float64(ns.pingsSent-ns.pongsReceived) / float64(ns.pingsSent) * 100
	}

	// Connection score
	rttScore := math.Max(0, 100-avg/10)
	lossScore := math.Max(0, 100-loss*5)
	jitterScore := math.Max(0, 100-jitter*2)
	score := (rttScore + lossScore + jitterScore) / 3

	quality := "Poor 🔴"
	switch {
	case score >= 90: quality = "Excellent 🟢"
	case score >= 70: quality = "Good 🟡"
	case score >= 50: quality = "Fair 🟠"
	}

	return map[string]interface{}{
		"avg_rtt_ms":    math.Round(avg*10) / 10,
		"jitter_ms":     math.Round(jitter*10) / 10,
		"packet_loss_pct": math.Round(loss*10) / 10,
		"connection_score": math.Round(score),
		"quality":         quality,
		"samples":         len(ns.rttSamples),
	}
}

func networkMonitorHandler(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		OriginPatterns: []string{"*"},
	})
	if err != nil { return }
	defer conn.CloseNow()

	ctx := r.Context()
	stats := &NetworkStats{}

	// Ping loop (her 2 sekund)
	go func() {
		ticker := time.NewTicker(2 * time.Second)
		defer ticker.Stop()
		for {
			select {
			case <-ticker.C:
				stats.mu.Lock()
				stats.pingsSent++
				stats.mu.Unlock()

				pingCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
				start := time.Now()
				err := conn.Ping(pingCtx)
				cancel()

				if err == nil {
					stats.AddRTT(time.Since(start))
				}

				// Statistika yuborish
				writeCtx, wCancel := context.WithTimeout(ctx, 3*time.Second)
				wsjson.Write(writeCtx, conn, stats.Calculate())
				wCancel()

			case <-ctx.Done():
				return
			}
		}
	}()

	// Read loop (Ping ishlashi uchun majburiy)
	for {
		_, _, err := conn.Read(ctx)
		if err != nil { return }
	}
}

func main() {
	http.HandleFunc("/ws/network", networkMonitorHandler)
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		http.ServeFile(w, r, "monitor.html")
	})
	log.Println("Network Monitor :8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

---

## 🔁 Prompt 2: Production Tahlil

### Production-ready qilish uchun o'zgarishlar

**1. OS-level TCP Keepalive sozlash**

```go
// WebSocket Ping/Pong'dan OLDIN TCP keepalive ishlaydi
// OS darajasida ghost connection aniqlash

import "net"

func configureTCPKeepalive(conn net.Conn) {
    tcpConn, ok := conn.(*net.TCPConn)
    if !ok { return }

    // Keepalive'ni yoqish
    tcpConn.SetKeepAlive(true)

    // 30 sekund idle → keepalive probe yuborish
    tcpConn.SetKeepAlivePeriod(30 * time.Second)
    // Linux'da qo'shimcha sozlamalar:
    // /proc/sys/net/ipv4/tcp_keepalive_time    = 30
    // /proc/sys/net/ipv4/tcp_keepalive_intvl   = 10
    // /proc/sys/net/ipv4/tcp_keepalive_probes  = 3
    // 30s idle + 3×10s probe = 60s ghost detection
}

// nhooyr.io/websocket'da:
// Dial() vaqtida net.Dialer sozlash mumkin
conn, _, err := websocket.Dial(ctx, url, &websocket.DialOptions{
    HTTPClient: &http.Client{
        Transport: &http.Transport{
            DialContext: (&net.Dialer{
                KeepAlive: 30 * time.Second,
            }).DialContext,
        },
    },
})
```

**2. Prometheus metrics integration**

```go
import "github.com/prometheus/client_golang/prometheus"

var (
    pingsSent = prometheus.NewCounterVec(
        prometheus.CounterOpts{Name: "ws_pings_total"},
        []string{"client_id"},
    )
    pongsReceived = prometheus.NewCounterVec(
        prometheus.CounterOpts{Name: "ws_pongs_total"},
        []string{"client_id"},
    )
    rttHistogram = prometheus.NewHistogramVec(
        prometheus.HistogramOpts{
            Name:    "ws_rtt_seconds",
            Buckets: []float64{.001, .005, .01, .05, .1, .25, .5, 1},
        },
        []string{"client_id"},
    )
    ghostDetected = prometheus.NewCounter(
        prometheus.CounterOpts{Name: "ws_ghost_connections_total"},
    )
)

// HeartbeatPump ichida:
pingsSent.WithLabelValues(c.ID).Inc()
// PONG kelganda:
pongsReceived.WithLabelValues(c.ID).Inc()
rttHistogram.WithLabelValues(c.ID).Observe(rtt.Seconds())
// Ghost aniqlanganda:
ghostDetected.Inc()
```

**3. Ping payload bilan server-side diagnostika**

```go
// Ping payload'iga vaqt qo'shish (max 125 byte!)
// nhooyr.io/websocket'da conn.Ping() payload qabul qilmaydi
// Shuning uchun application-level heartbeat + WebSocket ping ikkalasini ishlatish

// WebSocket Ping → ghost detection
// App Heartbeat → RTT + server diagnostika

type PingPayload struct {
    SequenceNo int64  `json:"seq"`
    ClientTime int64  `json:"ct"`   // Client time (unix ms)
    // + boshqa diagnostika ma'lumotlar
}
// 125 byte chegarasiga e'tibor berish
```

---

### Ichki oqim — Step-by-Step

```
HeartbeatPump() boshlandi:

1. ticker := time.NewTicker(30s)

2. ticker.C keldi (30 sekund o'tdi):
   ├─ pingStart = time.Now()
   ├─ stats.RecordPing()
   │
   ├─ pingCtx, cancel = context.WithTimeout(clientCtx, 10s)
   │
   ├─ conn.Ping(pingCtx):
   │   ├─ [library] PING frame yaratish: [0x89, 0x00] (2 byte)
   │   ├─ [library] TCP socket'ga yozish
   │   ├─ [library] internal channel'da PONG kutish
   │   │
   │   │  (parallel, ReadPump ishlayapti)
   │   │
   │   ├─ ReadPump: conn.Read() → PONG frame (0x8A) keldi
   │   ├─ ReadPump: library PONG'ni tutadi → internal channel signal
   │   │
   │   └─ [library] signal keldi → Ping() return nil
   │
   ├─ cancel() (defer)
   ├─ rtt = time.Since(pingStart) = 23ms
   ├─ stats.RecordPong(23ms)
   └─ missedPings = 0

3. Keyingi 30 sekund o'tdi (yana ticker.C)...

GHOST SCENARIO:
2. ticker.C keldi:
   ├─ conn.Ping(pingCtx) chaqirildi
   │
   │  (tarmoq uzilgan, PING keta olmadi)
   │
   ├─ pingCtx 10 sekund o'tdi → ctx.Err() = DeadlineExceeded
   ├─ Ping() return error
   ├─ missedPings++ (= 1)
   └─ log: "Ping failed (1/2)"

3. Yana 30 sekund:
   ├─ Ping() → timeout (10s) → error
   ├─ missedPings++ (= 2)
   ├─ 2 >= MaxMissedPings(2) → TRUE
   ├─ log: "Ghost connection detected!"
   └─ conn.Close(StatusPolicyViolation, "ping timeout")
       └─ client.once.Do() → cancel() → conn.Close()
           └─ ReadPump return → hub.Unregister()
```

---

### 100k Concurrent Connection Muammolari

```
100,000 ta ulanish + 30s ping interval:

MUAMMO 1: PING GOROUTINE OVERHEAD
──────────────────────────────────
Har connection'da 3 goroutine: Read + Write + Heartbeat
100,000 × 3 = 300,000 goroutine
Har goroutine: ~8KB stack (boshlang'ich)
300,000 × 8KB = 2.4GB RAM faqat stack uchun!

Yechim 1: Goroutine stack rejasi
  runtime.GOMAXPROCS() optimal sozlash
  Goroutine har xabar kelganda ~8KB'dan 4MB'gacha o'sishi mumkin

Yechim 2: Centralized Heartbeat Timer
  Har connection uchun alohida ticker yo'q
  Bitta timer wheel bilan barcha connectionlarni boshqarish:

type TimerWheel struct {
    slots    [3600]*[]*Client // 3600 sekund = 1 soat
    current  int
    mu       sync.Mutex
}

func (tw *TimerWheel) Schedule(c *Client, after int) {
    tw.mu.Lock()
    slot := (tw.current + after) % 3600
    tw.slots[slot] = append(tw.slots[slot], c)
    tw.mu.Unlock()
}

// Har sekund bir slot tekshiriladi
// Goroutine soni: 1 ta (timer wheel) + 2 ta per connection
// = 1 + 200,000 = 200,001 goroutine
// Tejash: 100,000 goroutine kamaydi!

MUAMMO 2: PING STORM (Шторм пинга / Ping Storm)
─────────────────────────────────────────────────
30s intervalda 100k connection boshlanadi
t=0: 100,000 ticker yaratildi
t=30s: 100,000 PING bir vaqtda! → Network spike

Yechim: Staggered start (Smещённый старт / Staggered)
  client.StartHeartbeat(baseInterval + randomOffset)
  randomOffset = rand.Duration(0, pingInterval)
  → Pinglar tarqaladi: t=30s–60s orasida

MUAMMO 3: WRITE LOCK CONTENTION
─────────────────────────────────
Ping ham write lock talab qiladi (TLS layer'da)
Agar WritePump va HeartbeatPump bir vaqtda yozsa → race

Yechim: Heartbeat signalini sendCh orqali jo'natish
  HeartbeatPump → sendCh ← WritePump yozadi
  (faqat bitta goroutine conn'ga yozadi)

MUAMMO 4: RTT SPIKE DETECTION
───────────────────────────────
100k connection, ba'zilari RTT spike qiladi
Normal: 20ms → Spike: 800ms (lekin alive)
Ghost: 800ms → Timeout (dead)

Yechim: Spike vs Ghost ajratish
  Agar RTT > threshold lekin pong keldi → alive (spike)
  Agar pong kelmadi (timeout) → dead (ghost)

  Bonus: P99 RTT monitoring
  Agar P99 RTT ko'tarilsa → server/network muammo
  Alert: "P99 RTT > 500ms: investigate!"
```

---

### Murakkab Real-World Project

**"Distributed Heartbeat Health Check System"**

Microservice arxitekturasida 500 ta servis bor. Har servis WebSocket orqali central health monitor'ga ulangan. Maqsad: har servis'ning "health" holatini real-time kuzatish.

```
TALABLAR:
├── 500 servis × 3 instance = 1500 WebSocket connection
├── Har connection uchun: RTT, uptime, missed heartbeats
├── Servis "down" bo'lsa → PagerDuty alert
├── Dashboard: real-time health map
└── Historical: 7 kunlik RTT tarixi (InfluxDB)

MUAMMOLAR:
├── Heartbeat loop'da connection pool'ni boshqarish
├── "Flapping" (tez-tez on/off) → alert spam oldini olish
│   Yechim: Consecutive failures (3 ta ketma-ket fail → alert)
├── Network partition vs service down farqlash
│   Yechim: Multiple probe paths (TCP + HTTP + WebSocket)
└── Rolling deploy paytida false positive
    Yechim: Deployment event'ini oldindan bilish
            "maintenance mode" 30s → heartbeat ogohlantirmaslik

ARXITEKTURA:
Service A ──►┐
Service B ──►│ WebSocket ──► Health Monitor Server ──► Dashboard
Service C ──►│                        │
             │                   InfluxDB (history)
             │                   PagerDuty (alerts)
             │                   Slack (notifications)
```

---

## 🧠 Senior Insight

### Productionda qayerda ishlatiladi?

**Discord** — WebSocket heartbeat interval: 41.25 sekund (random jitter bilan). Miss → 2 ta → reconnect. RTT O'rtacha: 15–50ms.

**Slack** — Ping interval: 30s. Pong kutish: 5s. 3 ta miss → reconnect va alert.

**Binance** — Market data WebSocket. Ping interval: 3 daqiqa. Client javob bermasa → server 10 daqiqadan keyin uzadi.

**GitHub Copilot** — VS Code extension'da WebSocket. Heartbeat + reconnect combined. Offline code'da hali ishlaydi, online bo'lganda sync.

### Katta tizimlarda uchraydigan xatolar

**1. Ping'ni yutib yuborish (Swallowing)**
```
Muammo: Proxy (Nginx, HAProxy) Ping/Pong frame'larini to'xtatib qo'yadi
        → Client ping yuboradi, proxy "o'zining pong"ini qaytaradi
        → Server haqiqiy ghost aniqlolmaydi
Yechim: Application-level heartbeat (JSON) + WebSocket ping ikkalasi
        App heartbeat'ni proxy to'xtata olmaydi (payload ichida)
```

**2. Clock skew muammosi**
```
Muammo: Client va Server soatlari farq qiladi (NTP delay)
        RTT o'lchovi noto'g'ri: -50ms yoki 200ms ko'p ko'rinadi
Yechim: Relative timestamp (muqobil):
        Client: ping_sent_at = performance.now() (monotonic)
        Server: echo qiladi
        Client: RTT = performance.now() - ping_sent_at
        (soat farqi ta'sir qilmaydi!)
```

**3. Memory leak — timer'lar to'planishi**
```
Muammo: Har reconnect'da yangi ticker yaratiladi, eskisi bekor qilinmaydi
        100k reconnect × ticker = 100k goroutine leak
Belgi: runtime.NumGoroutine() tez o'sadi
Yechim: defer ticker.Stop() va ctx.Done() → goroutine to'xtashi
        pprof /debug/pprof/goroutine bilan tekshirish
```

**4. Thundering ping storm deploy paytida**
```
Muammo: Blue-green deploy:
        - Green server ko'tarildi
        - Blue server o'chirildi
        - 100k client bir vaqtda reconnect → ping storm
Yechim: Graceful shutdown + slow drain:
        1. Blue'ga yangi connection qabul qilmasligi signali
        2. Ping interval oshirish: 30s → 120s (load kamaytirish)
        3. Foydalanuvchilarni asta-sekin Green'ga ko'chirish
        4. Faqat barcha client'lar ko'chgandan keyin Blue o'chirish
```

---

*Keyingi dars: **Lesson 13 — Backpressure va Rate Limiting (Chuqur Tahlil)***

*Davom etish uchun: **NEXT** yozing*
