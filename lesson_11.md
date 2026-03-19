# 📘 Lesson 11: Reconnect Logic (Avtomatik Qayta Ulanish)

> **Darajasi:** Senior / Architect
> **Mavzu:** WebSocket ulanishi uzilganda avtomatik qayta ulanish strategiyalari
> **Zarur bilimlar:** Lesson 1–10, goroutine, context, JWT

---

## 🧠 1. Tushuncha (Concept)

### Nima uchun reconnect kerak?

Real dunyoda tarmoq har doim ishonchli emas:

```
ULANISH UZILISH SABABLARI:
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  🌐 Tarmoq (Сеть / Network):                                │
│     ├─ WiFi o'chib-yonishi                                  │
│     ├─ Mobile (4G → 3G o'tish)                             │
│     ├─ ISP muammolari                                       │
│     └─ Packet loss (yo'qotish / loss) > 30%                 │
│                                                             │
│  🖥️ Server (Сервер / Server):                               │
│     ├─ Deploy (yangi versiya)                               │
│     ├─ Server restart                                       │
│     ├─ Load balancer timeout                                │
│     └─ Nginx/proxy idle timeout (75 sekund!)               │
│                                                             │
│  📱 Client (Клиент / Client):                               │
│     ├─ Telefon lock (uyqu rejimi)                           │
│     ├─ Tab background (Chrome throttling)                   │
│     └─ Memory pressure (OS process kill)                    │
│                                                             │
│  ⚡ Infrastruktura (Инфраструктура / Infrastructure):        │
│     ├─ Kubernetes pod restart                               │
│     ├─ Auto-scaling (eski pod o'chiriladi)                  │
│     └─ Redis/DB timeout → server panic → restart           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

### Reconnect strategiyalari (Стратегии / Strategies)

```
┌─────────────────────────────────────────────────────────────┐
│           RECONNECT STRATEGIYALARI TAQQOSLASH               │
├──────────────────────┬──────────────────────────────────────┤
│ Strategiya           │ Ishlash prinsipi                     │
├──────────────────────┼──────────────────────────────────────┤
│ Fixed Interval       │ Har 5 soniyada urinish               │
│ (Фиксированный)      │ ⚠️ Server restart'da hammasi bir     │
│                      │ vaqtda urinadi (Thundering Herd!)    │
├──────────────────────┼──────────────────────────────────────┤
│ Linear Backoff       │ 1s → 2s → 3s → 4s → ...             │
│ (Линейный)           │ ⚠️ Tez o'sadi, server haddan         │
│                      │ ko'p urinishlarga duch keladi        │
├──────────────────────┼──────────────────────────────────────┤
│ Exponential Backoff  │ 1s → 2s → 4s → 8s → 16s → 32s      │
│ (Экспоненциальный)   │ ✅ Eng keng tarqalgan yondashuv      │
│                      │ ✅ Server'ga bosim kamaytiradi       │
├──────────────────────┼──────────────────────────────────────┤
│ Exp Backoff + Jitter │ 1s±0.5 → 2s±1 → 4s±2 → 8s±4        │
│ (Дрожание / Jitter)  │ ✅ Thundering Herd muammosini hal    │
│                      │ ✅ Production standart               │
└──────────────────────┴──────────────────────────────────────┘
```

### Thundering Herd muammosi (Стадо / Herd)

```
Server restart:
                  ┌──────────────────────────────────────┐
Fixed Interval:   │ t=5s: 10,000 client BIR VAQTDA! 💥  │
                  └──────────────────────────────────────┘

                  ┌──────────────────────────────────────┐
Jitter:           │ t=4.2s: 234 client                  │
                  │ t=4.7s: 189 client                  │
                  │ t=5.1s: 312 client    ✅ Tarqalgan   │
                  │ t=5.8s: 278 client                  │
                  └──────────────────────────────────────┘
```

---

### Reconnect davomida state saqlash

```
Muammo: Ulanish uzildi → qayta ulandi
         Lekin foydalanuvchi qaysi xonada edi?
         Yubormoqchi bo'lgan xabar qani?
         O'qilmagan xabarlar qancha?

Yechim: Client-side state machine (Конечный автомат / State Machine)

CONNECTING ──► OPEN ──► CLOSING ──► CLOSED
    ▲              │                   │
    │   uzildi     ▼                   │
    └──────── RECONNECTING ◄───────────┘
                   │
              max_retries?
                   │
                   ▼
              FAILED (manual reconnect kerak)
```

---

### Message queue (Очередь / Queue) reconnect paytida

```
Ulanish bor:    Client → [send] → Server ✅

Ulanish yo'q:   Client → [queue] → (ulanish tiklanguncha saqlash)
                                        │
                             ┌──────────▼──────────┐
                             │   Pending Queue      │
                             │  ["Salom!", "Ha",   │
                             │   "Keyinroq yozaman"]│
                             └──────────┬──────────┘
                                        │
                             Ulanish qayta tiklandida:
                                        │
                                        ▼
                             Server'ga yuborish ✅
```

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### Loyiha strukturasi

```
reconnect/
├── server/
│   └── main.go          ← WebSocket server (echo + disconnect simulation)
└── client/
    ├── reconnect.go     ← Reconnect manager (core logic)
    ├── backoff.go       ← Exponential backoff + jitter
    └── main.go          ← Client ishga tushirish
```

---

### `client/backoff.go`

```go
package client

import (
	"math"
	"math/rand"
	"time"
)

// BackoffConfig (Конфигурация / Config) — backoff sozlamalari
type BackoffConfig struct {
	InitialInterval time.Duration // Birinchi kutish (1 sekund)
	MaxInterval     time.Duration // Maksimal kutish (60 sekund)
	Multiplier      float64       // Ko'paytiruvchi (2.0)
	JitterFactor    float64       // Tasodifiylik (0.0–1.0)
	MaxRetries      int           // 0 = cheksiz
}

// DefaultBackoff — ishlab sinovdan o'tgan sozlamalar
func DefaultBackoff() BackoffConfig {
	return BackoffConfig{
		InitialInterval: 1 * time.Second,
		MaxInterval:     60 * time.Second,
		Multiplier:      2.0,
		JitterFactor:    0.3, // ±30% tasodifiylik
		MaxRetries:      0,   // Cheksiz
	}
}

// AggressiveBackoff — tez qayta urinish (mobil ilovalar uchun)
func AggressiveBackoff() BackoffConfig {
	return BackoffConfig{
		InitialInterval: 500 * time.Millisecond,
		MaxInterval:     30 * time.Second,
		Multiplier:      1.5,
		JitterFactor:    0.5,
		MaxRetries:      20,
	}
}

// Backoff (Задержка / Backoff) — kutish vaqtini hisoblaydi
type Backoff struct {
	config  BackoffConfig
	attempt int
}

func NewBackoff(config BackoffConfig) *Backoff {
	return &Backoff{config: config}
}

// Next — keyingi kutish vaqtini qaytaradi
// (false = maksimal urinishlar tugadi)
func (b *Backoff) Next() (time.Duration, bool) {
	if b.config.MaxRetries > 0 && b.attempt >= b.config.MaxRetries {
		return 0, false
	}

	// Eksponensial hisoblash
	// interval = InitialInterval * Multiplier^attempt
	interval := float64(b.config.InitialInterval) *
		math.Pow(b.config.Multiplier, float64(b.attempt))

	// Maksimaldan oshmasin
	if interval > float64(b.config.MaxInterval) {
		interval = float64(b.config.MaxInterval)
	}

	// Jitter qo'shish: ±JitterFactor foizi
	// Masalan: 4s ± 30% → 2.8s dan 5.2s gacha
	if b.config.JitterFactor > 0 {
		jitter := interval * b.config.JitterFactor
		// [-jitter, +jitter] oralig'ida tasodifiy son
		interval += (rand.Float64()*2 - 1) * jitter
		if interval < 0 {
			interval = float64(b.config.InitialInterval)
		}
	}

	b.attempt++
	return time.Duration(interval), true
}

// Reset — ulanish muvaffaqiyatli bo'lganda qayta boshlash
func (b *Backoff) Reset() {
	b.attempt = 0
}

// Attempt — hozirgi urinish raqami
func (b *Backoff) Attempt() int {
	return b.attempt
}
```

---

### `client/reconnect.go`

```go
package client

import (
	"context"
	"encoding/json"
	"fmt"
	"log"
	"sync"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

// State (Состояние / State) — ulanish holati
type State int

const (
	StateDisconnected State = iota
	StateConnecting
	StateConnected
	StateReconnecting
	StateFailed
)

func (s State) String() string {
	switch s {
	case StateDisconnected:
		return "DISCONNECTED"
	case StateConnecting:
		return "CONNECTING"
	case StateConnected:
		return "CONNECTED"
	case StateReconnecting:
		return "RECONNECTING"
	case StateFailed:
		return "FAILED"
	default:
		return "UNKNOWN"
	}
}

// Message — yuborish uchun xabar
type Message struct {
	Type    string      `json:"type"`
	Payload interface{} `json:"payload"`
}

// ReconnectManager (Менеджер переподключения / Reconnect Manager)
// WebSocket ulanishini avtomatik tiklaydi
type ReconnectManager struct {
	url     string
	token   string
	backoff *Backoff
	config  BackoffConfig

	mu      sync.RWMutex
	conn    *websocket.Conn
	state   State

	// Pending queue — ulanish yo'q paytida xabarlarni saqlash
	// (Очередь ожидания / Pending Queue)
	pendingMu sync.Mutex
	pending   []Message
	maxPending int

	// Hodisalar (События / Events)
	onConnect    func()
	onDisconnect func(reason string)
	onMessage    func(msg []byte)
	onStateChange func(old, new State)

	// Ichki kanallar
	sendCh chan Message
	stopCh chan struct{}
	once   sync.Once

	// Statistika (Статистика / Statistics)
	totalConnects    int
	totalDisconnects int
	lastConnected    time.Time
	lastDisconnected time.Time
}

// Config — ReconnectManager sozlamalari
type Config struct {
	URL        string
	Token      string
	Backoff    BackoffConfig
	MaxPending int  // Ulanish yo'q paytida qancha xabar saqlash
	// Hodisa handlerlari
	OnConnect     func()
	OnDisconnect  func(reason string)
	OnMessage     func(msg []byte)
	OnStateChange func(old, new State)
}

func NewReconnectManager(cfg Config) *ReconnectManager {
	if cfg.MaxPending == 0 {
		cfg.MaxPending = 100
	}
	return &ReconnectManager{
		url:          cfg.URL,
		token:        cfg.Token,
		backoff:      NewBackoff(cfg.Backoff),
		config:       cfg.Backoff,
		state:        StateDisconnected,
		maxPending:   cfg.MaxPending,
		pending:      make([]Message, 0),
		onConnect:    cfg.OnConnect,
		onDisconnect: cfg.OnDisconnect,
		onMessage:    cfg.OnMessage,
		onStateChange: cfg.OnStateChange,
		sendCh:       make(chan Message, 256),
		stopCh:       make(chan struct{}),
	}
}

// Start — reconnect managerini ishga tushiradi
func (rm *ReconnectManager) Start(ctx context.Context) {
	go rm.loop(ctx)
}

// Stop — to'xtatadi
func (rm *ReconnectManager) Stop() {
	rm.once.Do(func() {
		close(rm.stopCh)
	})
}

// Send — xabar yuboradi (ulanish yo'q bo'lsa queue'ga qo'shadi)
func (rm *ReconnectManager) Send(msg Message) error {
	rm.mu.RLock()
	state := rm.state
	rm.mu.RUnlock()

	if state == StateConnected {
		select {
		case rm.sendCh <- msg:
			return nil
		default:
			return fmt.Errorf("send channel full")
		}
	}

	// Ulanish yo'q — pending queue'ga qo'shish
	rm.pendingMu.Lock()
	defer rm.pendingMu.Unlock()

	if len(rm.pending) >= rm.maxPending {
		// Eng eski xabarni o'chirish (FIFO eviction)
		rm.pending = rm.pending[1:]
		log.Println("Pending queue full, dropping oldest message")
	}
	rm.pending = append(rm.pending, msg)
	return nil
}

// State — hozirgi holat
func (rm *ReconnectManager) State() State {
	rm.mu.RLock()
	defer rm.mu.RUnlock()
	return rm.state
}

// setState — holatni o'zgartiradi va hodisa chaqiradi
func (rm *ReconnectManager) setState(newState State) {
	rm.mu.Lock()
	old := rm.state
	rm.state = newState
	rm.mu.Unlock()

	if old != newState {
		log.Printf("State: %s → %s", old, newState)
		if rm.onStateChange != nil {
			go rm.onStateChange(old, newState)
		}
	}
}

// loop — asosiy reconnect sikli
func (rm *ReconnectManager) loop(ctx context.Context) {
	for {
		// To'xtatish signalini tekshirish
		select {
		case <-rm.stopCh:
			rm.setState(StateDisconnected)
			return
		case <-ctx.Done():
			rm.setState(StateDisconnected)
			return
		default:
		}

		// Ulanishga urinish
		if rm.backoff.Attempt() == 0 {
			rm.setState(StateConnecting)
		} else {
			rm.setState(StateReconnecting)
		}

		conn, err := rm.connect(ctx)
		if err != nil {
			attempt := rm.backoff.Attempt()
			wait, ok := rm.backoff.Next()

			if !ok {
				log.Printf("Max retries (%d) reached. Giving up.", rm.config.MaxRetries)
				rm.setState(StateFailed)
				return
			}

			log.Printf("Connection failed (attempt %d): %v. Retrying in %v...",
				attempt+1, err, wait.Round(time.Millisecond))

			select {
			case <-time.After(wait):
				continue
			case <-rm.stopCh:
				return
			case <-ctx.Done():
				return
			}
		}

		// Ulanish muvaffaqiyatli!
		rm.mu.Lock()
		rm.conn = conn
		rm.totalConnects++
		rm.lastConnected = time.Now()
		rm.mu.Unlock()

		rm.backoff.Reset() // Backoff'ni qayta boshlash
		rm.setState(StateConnected)

		if rm.onConnect != nil {
			go rm.onConnect()
		}

		// Pending xabarlarni yuborish
		rm.flushPending(ctx, conn)

		// O'qish va yozish goroutinelari
		disconnectReason := rm.serve(ctx, conn)

		// Ulanish uzildi
		rm.mu.Lock()
		rm.conn = nil
		rm.totalDisconnects++
		rm.lastDisconnected = time.Now()
		rm.mu.Unlock()

		if rm.onDisconnect != nil {
			go rm.onDisconnect(disconnectReason)
		}

		log.Printf("Disconnected: %s", disconnectReason)

		// Normal uzilish bo'lsa — qayta ulanmaymiz
		if disconnectReason == "normal_closure" {
			rm.setState(StateDisconnected)
			return
		}
	}
}

// connect — WebSocket ulanish o'rnatadi
func (rm *ReconnectManager) connect(ctx context.Context) (*websocket.Conn, error) {
	// Token qo'shish
	url := rm.url
	if rm.token != "" {
		url += "?token=" + rm.token
	}

	// Ulanish timeout (Таймаут подключения / Connection Timeout)
	dialCtx, cancel := context.WithTimeout(ctx, 10*time.Second)
	defer cancel()

	conn, _, err := websocket.Dial(dialCtx, url, &websocket.DialOptions{
		// Subprotocol (Подпротокол / Subprotocol)
		Subprotocols: []string{"chat-v1"},
	})
	return conn, err
}

// serve — ulanish ochiq paytida o'qib va yozadi
// Qaytganda: uzilish sababi
func (rm *ReconnectManager) serve(ctx context.Context, conn *websocket.Conn) string {
	ctx, cancel := context.WithCancel(ctx)
	defer cancel()

	errCh := make(chan string, 1)

	// Write goroutine
	go func() {
		for {
			select {
			case msg := <-rm.sendCh:
				writeCtx, writeCancel := context.WithTimeout(ctx, 10*time.Second)
				err := wsjson.Write(writeCtx, conn, msg)
				writeCancel()
				if err != nil {
					select {
					case errCh <- "write_error: " + err.Error():
					default:
					}
					return
				}
			case <-ctx.Done():
				return
			}
		}
	}()

	// Read loop
	for {
		_, data, err := conn.Read(ctx)
		if err != nil {
			reason := "read_error"
			if websocket.CloseStatus(err) == websocket.StatusNormalClosure {
				reason = "normal_closure"
			} else if websocket.CloseStatus(err) == websocket.StatusGoingAway {
				reason = "server_going_away"
			}
			return reason
		}

		if rm.onMessage != nil {
			rm.onMessage(data)
		}

		// Write goroutine xatosi bormi?
		select {
		case reason := <-errCh:
			return reason
		default:
		}
	}
}

// flushPending — pending queue'dagi xabarlarni yuboradi
func (rm *ReconnectManager) flushPending(ctx context.Context, conn *websocket.Conn) {
	rm.pendingMu.Lock()
	msgs := make([]Message, len(rm.pending))
	copy(msgs, rm.pending)
	rm.pending = rm.pending[:0] // queue'ni tozalash
	rm.pendingMu.Unlock()

	if len(msgs) == 0 {
		return
	}

	log.Printf("Flushing %d pending messages...", len(msgs))

	for _, msg := range msgs {
		writeCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
		err := wsjson.Write(writeCtx, conn, msg)
		cancel()
		if err != nil {
			log.Printf("Failed to flush pending message: %v", err)
			// Muvaffaqiyatsiz xabarni qayta queue'ga qo'shish
			rm.pendingMu.Lock()
			rm.pending = append(rm.pending, msg)
			rm.pendingMu.Unlock()
			return
		}
	}

	log.Printf("Successfully flushed %d pending messages", len(msgs))
}

// Stats — statistikani qaytaradi
func (rm *ReconnectManager) Stats() map[string]interface{} {
	rm.mu.RLock()
	rm.pendingMu.Lock()
	defer rm.mu.RUnlock()
	defer rm.pendingMu.Unlock()

	return map[string]interface{}{
		"state":             rm.state.String(),
		"total_connects":    rm.totalConnects,
		"total_disconnects": rm.totalDisconnects,
		"last_connected":    rm.lastConnected,
		"last_disconnected": rm.lastDisconnected,
		"pending_messages":  len(rm.pending),
		"backoff_attempt":   rm.backoff.Attempt(),
	}
}
```

---

### `client/main.go`

```go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"log"
	"os"
	"os/signal"
	"syscall"
	"time"

	"yourapp/client"
)

func main() {
	serverURL := "ws://localhost:8080/ws"

	// Reconnect managerini yaratish
	mgr := client.NewReconnectManager(client.Config{
		URL:        serverURL,
		Token:      os.Getenv("WS_TOKEN"),
		Backoff:    client.DefaultBackoff(),
		MaxPending: 50,

		OnConnect: func() {
			fmt.Println("✅ Server bilan ulandi!")
		},

		OnDisconnect: func(reason string) {
			fmt.Printf("❌ Ulanish uzildi: %s\n", reason)
		},

		OnMessage: func(data []byte) {
			var msg map[string]interface{}
			if err := json.Unmarshal(data, &msg); err != nil {
				log.Printf("JSON parse xato: %v", err)
				return
			}
			fmt.Printf("📨 Xabar: %v\n", msg)
		},

		OnStateChange: func(old, new client.State) {
			fmt.Printf("🔄 Holat: %s → %s\n", old, new)
		},
	})

	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	// Ishga tushirish
	mgr.Start(ctx)

	// Xabar yuborish (3 sekundda bir marta)
	go func() {
		ticker := time.NewTicker(3 * time.Second)
		defer ticker.Stop()

		i := 0
		for {
			select {
			case <-ticker.C:
				i++
				err := mgr.Send(client.Message{
					Type: "chat",
					Payload: map[string]interface{}{
						"text": fmt.Sprintf("Xabar #%d (vaqt: %s)", i, time.Now().Format("15:04:05")),
					},
				})
				if err != nil {
					log.Printf("Yuborish xatosi: %v", err)
				}

			case <-ctx.Done():
				return
			}
		}
	}()

	// Statistika ko'rsatish (har 10 sekundda)
	go func() {
		ticker := time.NewTicker(10 * time.Second)
		defer ticker.Stop()

		for {
			select {
			case <-ticker.C:
				stats := mgr.Stats()
				fmt.Printf("\n📊 Statistika: %+v\n", stats)
			case <-ctx.Done():
				return
			}
		}
	}()

	// Ctrl+C ni ushlab olish
	quit := make(chan os.Signal, 1)
	signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
	<-quit

	fmt.Println("\nTo'xtatilmoqda...")
	mgr.Stop()
	cancel()
	time.Sleep(time.Second) // Goroutinelarga to'xtash uchun vaqt
	fmt.Println("Dastur tugadi.")
}
```

---

### `server/main.go` — Test serveri (beixtiyor disconnect simulatsiyasi)

```go
package main

import (
	"context"
	"encoding/json"
	"log"
	"math/rand"
	"net/http"
	"sync"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

type Server struct {
	mu      sync.RWMutex
	clients map[*websocket.Conn]string // conn → clientID
}

func NewServer() *Server {
	return &Server{
		clients: make(map[*websocket.Conn]string),
	}
}

func (s *Server) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		OriginPatterns: []string{"*"},
		Subprotocols:   []string{"chat-v1"},
	})
	if err != nil {
		log.Printf("Accept error: %v", err)
		return
	}

	clientID := r.RemoteAddr
	s.mu.Lock()
	s.clients[conn] = clientID
	s.mu.Unlock()

	log.Printf("Client ulandi: %s | Jami: %d", clientID, s.clientCount())
	defer func() {
		s.mu.Lock()
		delete(s.clients, conn)
		s.mu.Unlock()
		log.Printf("Client uzildi: %s | Jami: %d", clientID, s.clientCount())
	}()

	ctx := r.Context()

	// Random disconnect simulatsiyasi (test uchun)
	// Real serverda bu bo'lmaydi!
	go func() {
		// 10–30 sekund orasida tasodifiy uzish
		delay := time.Duration(10+rand.Intn(20)) * time.Second
		time.Sleep(delay)

		log.Printf("Simulating server disconnect for %s (after %v)", clientID, delay)
		conn.Close(websocket.StatusGoingAway, "server restart simulation")
	}()

	// Echo server + pong
	for {
		var msg map[string]interface{}
		if err := wsjson.Read(ctx, conn, &msg); err != nil {
			if websocket.CloseStatus(err) != websocket.StatusNormalClosure {
				log.Printf("Read error from %s: %v", clientID, err)
			}
			return
		}

		// Xabarni echo qilish
		response := map[string]interface{}{
			"type":      "echo",
			"original":  msg,
			"server_id": "server-1",
			"timestamp": time.Now().Unix(),
		}

		writeCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
		err = wsjson.Write(writeCtx, conn, response)
		cancel()

		if err != nil {
			log.Printf("Write error to %s: %v", clientID, err)
			return
		}
	}
}

func (s *Server) clientCount() int {
	s.mu.RLock()
	defer s.mu.RUnlock()
	return len(s.clients)
}

// Disconnect all — test endpoint
func (s *Server) disconnectAll(w http.ResponseWriter, r *http.Request) {
	s.mu.RLock()
	conns := make([]*websocket.Conn, 0, len(s.clients))
	for conn := range s.clients {
		conns = append(conns, conn)
	}
	s.mu.RUnlock()

	for _, conn := range conns {
		conn.Close(websocket.StatusGoingAway, "server restart")
	}

	count := len(conns)
	json.NewEncoder(w).Encode(map[string]int{"disconnected": count})
	log.Printf("Disconnected all %d clients", count)
}

func main() {
	srv := NewServer()
	mux := http.NewServeMux()

	mux.Handle("/ws", srv)
	mux.HandleFunc("/disconnect-all", srv.disconnectAll)
	mux.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
		json.NewEncoder(w).Encode(map[string]interface{}{
			"status":  "ok",
			"clients": srv.clientCount(),
		})
	})

	log.Println("Server :8080 da ishlamoqda")
	log.Println("Test: curl http://localhost:8080/disconnect-all")
	log.Fatal(http.ListenAndServe(":8080", mux))
}
```

---

### Browser uchun Reconnect Client (JavaScript)

```javascript
// reconnect.js — Production-ready browser reconnect client

class ReconnectManager {
    constructor(url, options = {}) {
        this.url = url;
        this.options = {
            initialInterval: options.initialInterval || 1000,   // 1 sekund
            maxInterval: options.maxInterval || 60000,           // 60 sekund
            multiplier: options.multiplier || 2.0,
            jitterFactor: options.jitterFactor || 0.3,
            maxRetries: options.maxRetries || 0,                  // 0 = cheksiz
            ...options
        };

        this.ws = null;
        this.attempt = 0;
        this.state = 'DISCONNECTED';
        this.pendingMessages = [];
        this.maxPending = options.maxPending || 100;

        // Hodisa handlerlari
        this.onopen = options.onopen || null;
        this.onmessage = options.onmessage || null;
        this.onclose = options.onclose || null;
        this.onstatechange = options.onstatechange || null;
    }

    // Backoff hisoblash
    _nextInterval() {
        let interval = this.options.initialInterval *
            Math.pow(this.options.multiplier, this.attempt);

        if (interval > this.options.maxInterval) {
            interval = this.options.maxInterval;
        }

        // Jitter: ±30%
        const jitter = interval * this.options.jitterFactor;
        interval += (Math.random() * 2 - 1) * jitter;

        return Math.max(100, interval); // Minimum 100ms
    }

    _setState(newState) {
        const old = this.state;
        this.state = newState;
        if (old !== newState) {
            console.log(`State: ${old} → ${newState}`);
            if (this.onstatechange) this.onstatechange(old, newState);
        }
    }

    connect() {
        if (this.state === 'CONNECTED' || this.state === 'CONNECTING') return;

        this._setState(this.attempt === 0 ? 'CONNECTING' : 'RECONNECTING');

        try {
            this.ws = new WebSocket(this.url);

            this.ws.onopen = () => {
                console.log('✅ Ulandi!');
                this.attempt = 0;
                this._setState('CONNECTED');

                // Pending xabarlarni yuborish
                this._flushPending();

                if (this.onopen) this.onopen();
            };

            this.ws.onmessage = (event) => {
                if (this.onmessage) this.onmessage(event);
            };

            this.ws.onclose = (event) => {
                this._setState('DISCONNECTED');
                if (this.onclose) this.onclose(event);

                // Normal close — qayta ulanmaymiz
                if (event.code === 1000) {
                    console.log('Normal disconnect, not reconnecting');
                    return;
                }

                this._scheduleReconnect();
            };

            this.ws.onerror = (error) => {
                console.error('WebSocket xato:', error);
            };

        } catch (error) {
            this._setState('DISCONNECTED');
            this._scheduleReconnect();
        }
    }

    _scheduleReconnect() {
        if (this.options.maxRetries > 0 && this.attempt >= this.options.maxRetries) {
            console.error(`Max retries (${this.options.maxRetries}) reached`);
            this._setState('FAILED');
            return;
        }

        const wait = this._nextInterval();
        this.attempt++;

        console.log(`Reconnecting in ${Math.round(wait)}ms (attempt ${this.attempt})...`);

        setTimeout(() => this.connect(), wait);
    }

    send(data) {
        const msg = typeof data === 'string' ? data : JSON.stringify(data);

        if (this.ws && this.ws.readyState === WebSocket.OPEN) {
            this.ws.send(msg);
            return true;
        }

        // Queue'ga qo'shish
        if (this.pendingMessages.length >= this.maxPending) {
            this.pendingMessages.shift(); // Eng eskisini o'chirish
        }
        this.pendingMessages.push(msg);
        console.log(`Queued message (${this.pendingMessages.length} pending)`);
        return false;
    }

    _flushPending() {
        if (this.pendingMessages.length === 0) return;

        console.log(`Flushing ${this.pendingMessages.length} pending messages...`);

        const msgs = [...this.pendingMessages];
        this.pendingMessages = [];

        for (const msg of msgs) {
            if (this.ws.readyState === WebSocket.OPEN) {
                this.ws.send(msg);
            } else {
                this.pendingMessages.push(msg);
                break;
            }
        }
    }

    disconnect() {
        if (this.ws) {
            this.ws.close(1000, 'Normal disconnect');
        }
        this._setState('DISCONNECTED');
    }
}

// Ishlatish:
const ws = new ReconnectManager('ws://localhost:8080/ws', {
    initialInterval: 1000,
    maxInterval: 30000,
    multiplier: 2.0,
    jitterFactor: 0.3,
    onopen: () => {
        console.log('Connected! Sending hello...');
        ws.send({ type: 'chat', payload: { text: 'Salom!' } });
    },
    onmessage: (event) => {
        const data = JSON.parse(event.data);
        console.log('Received:', data);
    },
    onstatechange: (old, newState) => {
        document.getElementById('status').textContent = newState;
    }
});

ws.connect();
```

---

## 🔍 3. Kodni Tahlil qilish

### Backoff hisoblash diagrammasi

```
Attempt  Interval  Jitter(±30%)  Haqiqiy oraliq
──────   ────────  ────────────  ───────────────
  0       1.0s      ±0.30s        0.70s – 1.30s
  1       2.0s      ±0.60s        1.40s – 2.60s
  2       4.0s      ±1.20s        2.80s – 5.20s
  3       8.0s      ±2.40s        5.60s – 10.4s
  4      16.0s      ±4.80s       11.2s – 20.8s
  5      32.0s      ±9.60s       22.4s – 41.6s
  6      60.0s     ±18.0s        42.0s – 60.0s  ← MaxInterval
  7      60.0s     ±18.0s        42.0s – 60.0s  ← qo'shimcha o'smaydi
```

### Pending Queue mexanizmi

```
Holat: RECONNECTING

Client kodlari:
mgr.Send(msg1) → pending: [msg1]
mgr.Send(msg2) → pending: [msg1, msg2]
mgr.Send(msg3) → pending: [msg1, msg2, msg3]

... ulanish tiklanadi ...

flushPending():
  ├─ msg1 → wsjson.Write() ✅
  ├─ msg2 → wsjson.Write() ✅
  └─ msg3 → wsjson.Write() ✅

pending: [] (tozalandi)
```

### State Machine oqimi

```
           Start
             │
             ▼
      ┌─────────────┐
      │ DISCONNECTED│
      └──────┬──────┘
             │ connect() chaqirildi
             ▼
      ┌─────────────┐
      │  CONNECTING │ ← birinchi urinish
      └──────┬──────┘
    ┌────────┴────────┐
    │ muvaffaqiyatli  │ muvaffaqiyatsiz
    ▼                 ▼
┌─────────┐    ┌─────────────────┐
│CONNECTED│    │  RECONNECTING   │ ← keyingi urinishlar
└────┬────┘    └────────┬────────┘
     │                  │
     │ uzildi           │ max retries
     │                  ▼
     │            ┌──────────┐
     │            │  FAILED  │
     │            └──────────┘
     │
     ▼
RECONNECTING (qayta urinish)
```

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: Reconnect loop'da context bekor qilish

```go
// ❌ XATO — har reconnect'da yangi context
for {
    ctx, cancel := context.WithCancel(context.Background())
    conn, err := websocket.Dial(ctx, url, nil)
    // cancel() hech qachon chaqirilmaydi → context leak!
    // ...
}

// ✅ TO'G'RI — tashqi context qabul qilish
func (rm *ReconnectManager) connect(ctx context.Context) (*websocket.Conn, error) {
    dialCtx, cancel := context.WithTimeout(ctx, 10*time.Second)
    defer cancel() // Har doim defer bilan
    return websocket.Dial(dialCtx, url, nil)
}
```

### Xato 2: Thundering Herd — jitter yo'q

```go
// ❌ XATO — barcha clientlar bir vaqtda urinadi
time.Sleep(5 * time.Second) // Aniq 5 sekund

// ✅ TO'G'RI — jitter bilan
wait := baseDelay + time.Duration(rand.Int63n(int64(baseDelay)))
time.Sleep(wait)
```

### Xato 3: Pending queue cheksiz o'sishi

```go
// ❌ XATO — memory overflow!
type Manager struct {
    pending []Message // Cheksiz o'sadi
}

func (m *Manager) Send(msg Message) {
    m.pending = append(m.pending, msg) // Hech qachon tozalanmaydi
}

// ✅ TO'G'RI — maksimal hajm + eviction
const maxPending = 100

func (m *Manager) Send(msg Message) {
    if len(m.pending) >= maxPending {
        m.pending = m.pending[1:] // Eng eskisini o'chirish
    }
    m.pending = append(m.pending, msg)
}
```

### Xato 4: Token yangilanmasdan reconnect

```go
// ❌ XATO — eskirgan token bilan urinish
// Token 1 soatda expire bo'ladi
// 2 soatdan keyin reconnect → 401 → cheksiz urinish loop!

// ✅ TO'G'RI — reconnect oldida token yangilash
func (rm *ReconnectManager) connect(ctx context.Context) (*websocket.Conn, error) {
    // Token muddatini tekshirish
    if rm.tokenExpiry.Before(time.Now().Add(5 * time.Minute)) {
        newToken, err := rm.tokenRefreshFn(ctx)
        if err != nil {
            return nil, fmt.Errorf("token refresh failed: %w", err)
        }
        rm.token = newToken
    }

    url := rm.url + "?token=" + rm.token
    return websocket.Dial(ctx, url, nil)
}
```

### Xato 5: Concurrent send race condition

```go
// ❌ XATO — goroutinelardan to'g'ridan-to'g'ri yozish
func (c *Client) Send(msg Message) {
    wsjson.Write(ctx, c.conn, msg) // Race condition!
    // Bir vaqtda 2 goroutine yozsa → xato
}

// ✅ TO'G'RI — faqat bitta WritePump goroutine yozadi
func (c *Client) Send(msg Message) {
    c.sendCh <- msg // Channel orqali
    // WritePump channeldan o'qib yozadi
}
```

### Xato 6: onConnect'da bloklovchi amallar

```go
// ❌ XATO — onConnect'da uzoq amal → reconnect bloklanadi
mgr := NewReconnectManager(Config{
    OnConnect: func() {
        loadUserHistory() // 5 sekund kutadi → BLOK!
    },
})

// ✅ TO'G'RI — goroutine'da bajarish
mgr := NewReconnectManager(Config{
    OnConnect: func() {
        go loadUserHistory() // Background'da
    },
})
```

---

## 🧪 5. Mashqlar (Tasks)

### Mashq 1 — Reconnect statistikasi
`ReconnectManager`'ga quyidagi statistikani qo'shing:
- Jami reconnect urinishlari
- O'rtacha ulanish vaqti
- Eng uzoq uzilish davomiyligi
- Oxirgi 10 ta disconnect sababi

### Mashq 2 — Smart reconnect
Tarmoq turi bo'yicha backoff'ni moslang:
- WiFi → Aggressive backoff (tez urinish)
- Mobile data → Conservative backoff (sekin, batareya tejash)
- Online event'ni (`window.addEventListener('online', ...)`) ushlab reconnect

### Mashq 3 — Message deduplication (Deduplikatsiya / Deduplication)
Pending queue'dagi xabarlarga `message_id` qo'shing. Qayta ulanishda server tomonida `message_id`'ni tekshirib, takroriy xabarlarni o'tkazmang.

### Mashq 4 — Health check endpoint
Server tomonida `/health` endpoint yarating:
- Jami active ulanishlar
- Har bir ulanishning uptime'i
- Reconnect soni (per connection)

### Mashq 5 — Reconnect hooks
`BeforeReconnect` va `AfterReconnect` hook'larini qo'shing. `BeforeReconnect`'da UI'da "Qayta ulanmoqda..." spinnerini ko'rsatish, `AfterReconnect`'da "Ulandi!" toastini ko'rsatish.

---

## 🚀 6. Mini Project: Real-Time Monitoring Dashboard Reconnect

### Vazifa:
Server metrics'ini (CPU, RAM, disk) real-time ko'rsatadigan monitoring dashboard'i yarating. Ulanish uzilganda:
1. Dashboard'da oxirgi ma'lumotlarni saqlash
2. "Ulanish uzildi" banner'ini ko'rsatish
3. Avtomatik reconnect (backoff bilan)
4. Qayta ulanganda missed ma'lumotlarni so'rash

### Server qismi:

```go
package main

import (
	"context"
	"encoding/json"
	"log"
	"net/http"
	"runtime"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

type Metrics struct {
	Timestamp   time.Time `json:"timestamp"`
	Goroutines  int       `json:"goroutines"`
	HeapAlloc   uint64    `json:"heap_alloc_mb"`
	NumGC       uint32    `json:"num_gc"`
	ServerTime  string    `json:"server_time"`
	// Haqiqiy loyihada: CPU%, RAM%, Disk I/O
}

func collectMetrics() Metrics {
	var mem runtime.MemStats
	runtime.ReadMemStats(&mem)

	return Metrics{
		Timestamp:  time.Now(),
		Goroutines: runtime.NumGoroutine(),
		HeapAlloc:  mem.HeapAlloc / 1024 / 1024, // MB
		NumGC:      mem.NumGC,
		ServerTime: time.Now().Format("15:04:05"),
	}
}

func metricsHandler(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		OriginPatterns: []string{"*"},
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	ctx := r.Context()

	// Birinchi ulanishda tarixiy ma'lumotlar so'rovi uchun
	// lastSeen parametrini tekshirish
	lastSeen := r.URL.Query().Get("last_seen")
	if lastSeen != "" {
		// Haqiqiy loyihada: DB dan lastSeen dan beri ma'lumot yuborish
		log.Printf("Client requests data since: %s", lastSeen)
	}

	// Har sekund metrics yuborish
	ticker := time.NewTicker(time.Second)
	defer ticker.Stop()

	for {
		select {
		case <-ticker.C:
			metrics := collectMetrics()
			writeCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
			err := wsjson.Write(writeCtx, conn, metrics)
			cancel()
			if err != nil {
				return
			}

		case <-ctx.Done():
			return
		}
	}
}

func main() {
	http.HandleFunc("/ws/metrics", metricsHandler)
	log.Println("Monitoring server :8080 da ishlamoqda")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### Client (Browser) — Dashboard UI:

```html
<!DOCTYPE html>
<html>
<head>
<title>Real-Time Monitoring</title>
<style>
body { font-family: monospace; background: #0a0a1a; color: #00ff88; padding: 20px; }
.metric { display: inline-block; background: #1a1a2e; border: 1px solid #00ff88;
          padding: 15px 25px; margin: 10px; border-radius: 8px; text-align: center; }
.metric-value { font-size: 2em; font-weight: bold; }
.metric-label { color: #888; font-size: 0.8em; margin-top: 5px; }
#status-banner { padding: 10px; text-align: center; border-radius: 4px; margin-bottom: 20px; }
.connected { background: #1a3a1a; color: #00ff88; }
.disconnected { background: #3a1a1a; color: #ff4444; }
.reconnecting { background: #3a3a1a; color: #ffaa00; }
#chart { height: 200px; background: #1a1a2e; border: 1px solid #333;
         display: flex; align-items: flex-end; padding: 10px; gap: 3px; }
.bar { background: #00ff88; min-width: 8px; transition: height 0.3s; }
</style>
</head>
<body>
<h1>📊 Real-Time Server Monitor</h1>

<div id="status-banner" class="disconnected">❌ Ulanmagan</div>

<div>
  <div class="metric">
    <div class="metric-value" id="goroutines">-</div>
    <div class="metric-label">Goroutines</div>
  </div>
  <div class="metric">
    <div class="metric-value" id="heap">- MB</div>
    <div class="metric-label">Heap Memory</div>
  </div>
  <div class="metric">
    <div class="metric-value" id="gc">-</div>
    <div class="metric-label">GC Runs</div>
  </div>
  <div class="metric">
    <div class="metric-value" id="retry">0</div>
    <div class="metric-label">Reconnect Attempts</div>
  </div>
</div>

<h3>Goroutines tarixi:</h3>
<div id="chart"></div>

<script>
class MonitorClient {
    constructor() {
        this.ws = null;
        this.attempt = 0;
        this.lastSeen = null;
        this.history = [];
        this.maxHistory = 50;
        this.intervals = [1000, 2000, 4000, 8000, 16000, 30000]; // Backoff jadval
    }

    connect() {
        const url = `ws://localhost:8080/ws/metrics${this.lastSeen ? '?last_seen=' + this.lastSeen : ''}`;

        this.updateStatus('reconnecting', `🔄 Ulanmoqda... (urinish ${this.attempt + 1})`);

        this.ws = new WebSocket(url);

        this.ws.onopen = () => {
            this.attempt = 0;
            this.updateStatus('connected', '✅ Ulandi — Real-time ma\'lumotlar olinmoqda');
            document.getElementById('retry').textContent = '0';
        };

        this.ws.onmessage = (event) => {
            const metrics = JSON.parse(event.data);
            this.lastSeen = metrics.timestamp;
            this.updateUI(metrics);
        };

        this.ws.onclose = (event) => {
            if (event.code === 1000) {
                this.updateStatus('disconnected', '❌ Ulanish yopildi');
                return;
            }
            this.attempt++;
            document.getElementById('retry').textContent = this.attempt;
            const wait = this.intervals[Math.min(this.attempt - 1, this.intervals.length - 1)];
            const jitter = (Math.random() * 0.6 - 0.3) * wait;
            const delay = Math.round(wait + jitter);
            this.updateStatus('disconnected',
                `❌ Uzildi. ${(delay/1000).toFixed(1)}s dan keyin qayta uriniladi...`);
            setTimeout(() => this.connect(), delay);
        };
    }

    updateUI(metrics) {
        document.getElementById('goroutines').textContent = metrics.goroutines;
        document.getElementById('heap').textContent = metrics.heap_alloc_mb + ' MB';
        document.getElementById('gc').textContent = metrics.num_gc;

        // Grafik
        this.history.push(metrics.goroutines);
        if (this.history.length > this.maxHistory) this.history.shift();

        const chart = document.getElementById('chart');
        const max = Math.max(...this.history, 1);
        chart.innerHTML = this.history.map(v => {
            const h = Math.round((v / max) * 180);
            return `<div class="bar" style="height:${h}px" title="${v}"></div>`;
        }).join('');
    }

    updateStatus(type, msg) {
        const el = document.getElementById('status-banner');
        el.className = type;
        el.textContent = msg;
    }
}

const monitor = new MonitorClient();
monitor.connect();
</script>
</body>
</html>
```

---

## 🔁 Prompt 2: Production Tahlil

### Production-ready qilish uchun o'zgarishlar

**1. Exponential Backoff with decorrelated jitter (AWS tavsiya etgan)**

```go
// AWS'ning tadqiqotlariga ko'ra eng yaxshi jitter algoritmi:
// interval = min(MaxInterval, random_between(InitialInterval, prev * Multiplier))
//
// Bu klassik exponential backoff + full jitter'dan yaxshiroq:
// - Thundering herd'ni yaxshiroq tarqatadi
// - O'rtacha kutish vaqti qisqaroq

type DecorrelatedJitter struct {
    min     time.Duration
    max     time.Duration
    prev    time.Duration
}

func (d *DecorrelatedJitter) Next() time.Duration {
    if d.prev == 0 {
        d.prev = d.min
    }

    // random_between(min, prev * 3)
    top := d.prev * 3
    if top > d.max {
        top = d.max
    }

    interval := d.min + time.Duration(rand.Int63n(int64(top-d.min+1)))
    d.prev = interval
    return interval
}

// Misol: min=1s, max=60s
// 1s → 1.7s → 3.1s → 5.8s → 7.2s → 12s → ...
// (har safar turlicha, lekin monoton o'sish yo'q)
```

**2. Circuit Breaker (Автоматический выключатель / Circuit Breaker)**

```go
// Agar server ketma-ket 5 marta 503 qaytarsa → 2 daqiqa kutish
// Reconnect loop'da energiya tejash

type CircuitBreaker struct {
    failures    int
    threshold   int
    openUntil   time.Time
    halfOpenMax int
}

func (cb *CircuitBreaker) CanAttempt() bool {
    if cb.failures < cb.threshold {
        return true // CLOSED — normal ishlash
    }
    if time.Now().After(cb.openUntil) {
        // HALF-OPEN — bitta urinish ruxsat
        return cb.halfOpenMax > 0
    }
    return false // OPEN — kutish
}

func (cb *CircuitBreaker) RecordSuccess() {
    cb.failures = 0
    cb.openUntil = time.Time{}
}

func (cb *CircuitBreaker) RecordFailure() {
    cb.failures++
    if cb.failures >= cb.threshold {
        cb.openUntil = time.Now().Add(2 * time.Minute)
        log.Println("Circuit OPEN: too many failures, waiting 2 minutes")
    }
}
```

**3. Reconnect event sourcing — missed events qaytarish**

```go
// Server — har xabarni sequence number bilan belgilash
type ServerMessage struct {
    SeqNo   int64       `json:"seq_no"`
    Type    string      `json:"type"`
    Payload interface{} `json:"payload"`
    SentAt  time.Time   `json:"sent_at"`
}

// Server — oxirgi N ta xabarni bufferda saqlash
type MessageBuffer struct {
    mu   sync.RWMutex
    msgs []ServerMessage
    max  int
}

func (mb *MessageBuffer) Add(msg ServerMessage) {
    mb.mu.Lock()
    defer mb.mu.Unlock()
    mb.msgs = append(mb.msgs, msg)
    if len(mb.msgs) > mb.max {
        mb.msgs = mb.msgs[1:]
    }
}

// Client qayta ulanganda: ?last_seq=12345
// Server: 12345 dan beri barcha xabarlarni yuborish
func (mb *MessageBuffer) Since(seqNo int64) []ServerMessage {
    mb.mu.RLock()
    defer mb.mu.RUnlock()
    var result []ServerMessage
    for _, msg := range mb.msgs {
        if msg.SeqNo > seqNo {
            result = append(result, msg)
        }
    }
    return result
}
```

---

### Ichki oqim (Internal Flow) — Step-by-Step

```
1. ReconnectManager.Start(ctx) chaqiriladi
   └─ go rm.loop(ctx) — background goroutine

2. loop() birinchi iteratsiya:
   ├─ stopCh tekshirish → davom etish
   ├─ setState(CONNECTING)
   └─ rm.connect(ctx):
       ├─ dialCtx, cancel := context.WithTimeout(ctx, 10s)
       ├─ websocket.Dial(dialCtx, url, opts)
       │   ├─ TCP connection
       │   ├─ TLS handshake (WSS uchun)
       │   ├─ HTTP Upgrade request
       │   └─ 101 Switching Protocols → conn qaytaradi
       └─ cancel() (defer orqali)

3. Ulanish muvaffaqiyatli:
   ├─ rm.conn = conn
   ├─ rm.totalConnects++
   ├─ rm.backoff.Reset()
   ├─ setState(CONNECTED)
   ├─ go rm.onConnect()
   ├─ rm.flushPending(ctx, conn)
   │   ├─ pending = [msg1, msg2, msg3]
   │   ├─ wsjson.Write(msg1) ✅
   │   ├─ wsjson.Write(msg2) ✅
   │   └─ wsjson.Write(msg3) ✅
   └─ rm.serve(ctx, conn):
       ├─ go WritePump (sendCh'dan o'qib yozadi)
       └─ ReadPump (blocking):
           ├─ conn.Read() → data → onMessage()
           ├─ conn.Read() → data → onMessage()
           └─ conn.Read() → error → return "read_error"

4. Ulanish uzildi (serve() return):
   ├─ rm.conn = nil
   ├─ rm.totalDisconnects++
   ├─ go rm.onDisconnect("read_error")
   └─ Loop'ga qaytish

5. Loop — ikkinchi iteratsiya:
   ├─ setState(RECONNECTING)
   └─ rm.connect(ctx):
       ├─ websocket.Dial() → xato (server hali tiklanmagan)
       └─ xato!

6. Xato:
   ├─ backoff.Next() → wait=2.3s (1s * 2^1 ± jitter), ok=true
   ├─ attempt = 1
   └─ time.After(2.3s) kutish...

7. Kutish tugadi → 5-qadam takrorlanadi (attempt++)
   Muvaffaqiyatli bo'lguncha yoki maxRetries tugaguncha
```

---

### 100k Concurrent Connection Muammolari

```
100,000 ta client + reconnect storm:

MUAMMO 1: THUNDERING HERD (Эффект стада / Thundering Herd)
────────────────────────────────────────────────────────────
Server restart → 100k client bir vaqtda reconnect

Fixed interval (5s):
  t=5.000s: 100,000 connection attempt → server crash 💥

Jitter bilan (±30%):
  t=3.5s – 6.5s orasida: ~3,333 conn/s → server yashaydi ✅

Decorrelated jitter (AWS):
  Yanada yaxshi tarqalish: ~1,000 conn/s ✅✅

MUAMMO 2: RECONNECT LOOP CPU ISROF
────────────────────────────────────
Agar server down: 100k client har 1s urinadi
= 100,000 failed TCP connection/s
= 100,000 × (TCP SYN + RST) = tarmoq isrof

MaxInterval=60s bilan:
  100k / 60 = ~1,667 attempt/s → qabul qilinishi mumkin

MUAMMO 3: PENDING QUEUE MEMORY
────────────────────────────────
100k client × 100 pending msg × 1KB/msg = 10GB RAM 💥

Yechim: MaxPending = 10–20 (muhim xabarlar uchun)
         Yoki: pending'ni disk/IndexedDB'ga yozish (browser)
         Yoki: pending'ni umuman olib tashlash (lossy acceptable)

MUAMMO 4: TOKEN REFRESH STORM
───────────────────────────────
Agar tokenlar bir vaqtda expire bo'lsa:
100k client → bir vaqtda token refresh → Auth server haddan tashqari yuklanadi

Yechim:
  1. Tokenlarni turli vaqtlarda exp (issue time + random offset)
  2. Token refresh'da circuit breaker
  3. Token expiry = 24h, lekin refresh at = 23h + random(0, 60min)

MUAMMO 5: LOAD BALANCER STICKY SESSION
────────────────────────────────────────
Client reconnect qilganda boshqa server instance'ga tushishi mumkin
(agar sticky session yo'q bo'lsa)

Yechim:
  1. Nginx: ip_hash (IP bo'yicha) — mobil uchun ishlamaydi
  2. Cookie-based sticky session (SERVERID cookie)
  3. Shared state (Redis Hub) — Lesson 14'da batafsil
```

---

### Murakkab Real-World Project

**"Resilient IoT Data Collection Gateway"**

Zamonaviy fabrikada 10,000 ta sensor mavjud. Har sensor 100ms da bir marta ma'lumot yuboradi. Tarmoq muammolari tez-tez.

```
TALABLAR:
├── Har sensor reconnect logic bilan
├── Reconnect paytida sensor ma'lumotlarini lokal saqlab qolish (SQLite)
├── Qayta ulanganda barcha bufferlangan ma'lumotlarni yuborish
├── Tarmoq uzilish davomiyligini o'lchash
├── Server overload bo'lsa — backpressure orqali yuborish kamaytirish
└── Missid ma'lumotlarni interpolatsiya qilish (server tomonida)

MURAKKAB TOMONLARI:
├── 10,000 concurrent WebSocket connection
├── Har birida pending queue (SQLite, cheksiz)
├── Batch yuborish (reconnect'da: 1000 ta o'lchov bir request'da)
├── Adaptive send rate: server slow → kamroq yuborish
└── Data integrity: har o'lchov ONCE AND ONLY ONCE yetkazilsin

ARXITEKTURA:
Sensor → [Local SQLite Buffer] → [Reconnect Manager] → Gateway Server
                                         │
                                   Circuit Breaker
                                         │
                                   Batch Sender
                                   (100 msg/batch)
                                         │
                                   Rate Limiter
                                   (server feedback)
```

Bu loyihada:
- Persistent pending queue (SQLite WAL mode)
- Batch flush (reconnect'da efficient)
- Adaptive rate limiting (server `X-Backpressure: slow-down` header)
- Exactly-once delivery (sequence numbers + deduplication)

---

## 🧠 Senior Insight

### Productionda qayerda ishlatiladi?

**Slack Desktop App** — Electron'da custom WebSocket client. `ping_interval=30s`, `reconnect_max_backoff=300s`. Offline paytida xabarlarni IndexedDB'da saqlaydi.

**Telegram Web** — MTProto over WebSocket. Token-based auth. Reconnect'da missed updates'ni getUpdates API orqali oladi.

**Grafana Live** — Dashboard real-time updates. WebSocket disconnect → polling'ga fallback → WebSocket qayta tiklanadi.

**Tesla API** — Avtomobil telemetriyasi. LTE o'chsa → reconnect. Tunnel orqali o'tganda ham ishonchli.

### Katta tizimlarda uchraydigan xatolar

**1. Memory leak — goroutine qolishi**
```
Muammo: Reconnect loop ichida goroutine yaratiladi, lekin context cancel
        bo'lganida to'xtamaydi → goroutine leak
Belgi: runtime.NumGoroutine() doim o'sib boradi
Yechim: Har goroutine'ga ctx.Done() kanali bo'lsin
        Goroutine profiler (pprof /debug/pprof/goroutine) bilan tekshirish
```

**2. Split-brain — eski ulanish ham ishlamoqda**
```
Muammo: Client reconnect qildi, lekin eski ulanish hali "alive" ko'rinadi
        Server ikki ulanishga ham message yuboradi → duplikatsiya
Yechim: Per-user version number (reconnect'da +1)
        Server yangi version ko'rsa eski ulanishni yopsin
```

**3. Cascading failure — reconnect storm sababli**
```
Muammo: DB slow → Server 503 qaytaradi → Client reconnect
        → Ko'p urinish → DB yanada og'irroq → 503 → ...
Yechim: Circuit breaker + exponential backoff + max_interval=5min
        Server: "Retry-After: 300" header'i yuborsin
```

**4. State drift — offline ma'lumotlar bilan sinxronlash**
```
Muammo: Client 10 daqiqa offline edi
        Server'da 500 ta yangi event bor
        Client reconnect → state noto'g'ri
Yechim: Event sourcing + sequence numbers
        Client: "men seq_no=12345'da qolganman"
        Server: "12346 dan 12845 gacha yuboraman"
```

---

*Keyingi dars: **Lesson 12 — Ping/Pong va Heartbeat (Chuqur tahlil)***

*Davom etish uchun: **NEXT** yozing*
