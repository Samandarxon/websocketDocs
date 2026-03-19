# 📘 Lesson 4: Oddiy WebSocket Server Yozish (Production Structure)

> **Bosqich 1 — Asoslar** | Daraja: Mid → Senior
> Paket: `github.com/coder/websocket`

---

## 🧠 1. Tushuncha (Concept)

### Nima uchun struktura muhim?

Darslik 1-3 da biz kichik, sodda kodlar yozdik. Lekin real loyihada kod uch oy o'tgach ham tushunarli, test qilinadigan va kengaytirilishi mumkin bo'lishi kerak.

Yomon struktura belgilari:
```
main.go — 800 qator
handleWS() — 200 qator
global var'lar hamma joyda
test yo'q
```

Yaxshi struktura belgilari:
```
har modul — bitta mas'uliyat (Single Responsibility)
dependency injection (зависимость через интерфейс / dependency injection)
test qilish mumkin
konfiguratsiya alohida
```

---

### Production Server Arxitekturasi

```
myapp/
├── main.go              ← Entry point, server start
├── config/
│   └── config.go        ← Konfiguratsiya (env, flags)
├── server/
│   ├── server.go        ← HTTP server setup
│   └── routes.go        ← Route'lar
├── ws/
│   ├── handler.go       ← WebSocket handler
│   ├── conn.go          ← Connection wrapper
│   └── hub.go           ← Hub (connections boshqarish)
├── middleware/
│   └── logging.go       ← Request logging
└── domain/
    └── message.go       ← Message tiplari
```

---

### Connection Lifecycle (Ulanish Hayot Tsikli)

```
                  ┌─────────────────────────────────┐
                  │         Server                  │
                  │                                 │
Client ──connect──►  Accept()  →  register()        │
                  │               │                 │
                  │         ┌─────▼──────┐          │
                  │         │  goroutine │          │
                  │         │  readPump  │          │
                  │         │  writePump │          │
                  │         └─────┬──────┘          │
                  │               │                 │
Client ◄─messages─┤          broadcast()            │
                  │               │                 │
Client ──close────►  unregister() │                 │
                  │         goroutine ends          │
                  └─────────────────────────────────┘
```

Har connection uchun **ikki goroutine** pattern:
- `readPump` — faqat o'qiydi (blocking loop)
- `writePump` — faqat yozadi (channel orqali)

Bu pattern **race condition** (состояние гонки / race condition) dan saqlaydui — bir goroutine faqat o'qiydi, biri faqat yozadi.

---

### Channel-based Write Pattern

```
readPump goroutine          writePump goroutine
        │                           │
        │   msg := <-send channel   │
        │   ──────────────────────► │
        │                    Write(msg)
        │                           │
        │   msg := <-send channel   │
        │   ──────────────────────► │
        │                    Write(msg)
```

`conn.Write()` thread-safe emas — bir vaqtda ikki goroutine yozsa, panic! Channel orqali yozish bu muammoni hal qiladi.

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### 2.1 — domain/message.go

```go
// domain/message.go
package domain

import "time"

// MessageType — xabar turlari
type MessageType string

const (
	MessageTypeText   MessageType = "text"
	MessageTypeSystem MessageType = "system"
	MessageTypeError  MessageType = "error"
	MessageTypeJoin   MessageType = "join"
	MessageTypeLeave  MessageType = "leave"
)

// Message — asosiy xabar tuzilmasi
type Message struct {
	Type      MessageType `json:"type"`
	Content   string      `json:"content"`
	SenderID  string      `json:"sender_id"`
	Timestamp time.Time   `json:"timestamp"`
}

// NewTextMessage — oddiy matn xabar yaratish
func NewTextMessage(senderID, content string) Message {
	return Message{
		Type:      MessageTypeText,
		Content:   content,
		SenderID:  senderID,
		Timestamp: time.Now(),
	}
}

// NewSystemMessage — tizim xabari (join, leave, xato)
func NewSystemMessage(content string) Message {
	return Message{
		Type:      MessageTypeSystem,
		Content:   content,
		SenderID:  "system",
		Timestamp: time.Now(),
	}
}
```

### 2.2 — config/config.go

```go
// config/config.go
package config

import (
	"os"
	"strconv"
	"time"
)

// Config — server konfiguratsiyasi
type Config struct {
	// Server
	Addr         string
	ReadTimeout  time.Duration
	WriteTimeout time.Duration
	IdleTimeout  time.Duration

	// WebSocket
	MaxMessageSize int64
	PingInterval   time.Duration
	PongTimeout    time.Duration
	WriteTimeout2  time.Duration

	// Security
	AllowedOrigins []string
	Subprotocols   []string
}

// Load — environment variable'lardan konfiguratsiya yuklaydi
func Load() Config {
	return Config{
		Addr:           getEnv("ADDR", ":8080"),
		ReadTimeout:    getDuration("READ_TIMEOUT", 10*time.Second),
		WriteTimeout:   getDuration("WRITE_TIMEOUT", 10*time.Second),
		IdleTimeout:    getDuration("IDLE_TIMEOUT", 120*time.Second),
		MaxMessageSize: getInt64("MAX_MSG_SIZE", 64*1024), // 64 KB
		PingInterval:   getDuration("PING_INTERVAL", 30*time.Second),
		PongTimeout:    getDuration("PONG_TIMEOUT", 10*time.Second),
		WriteTimeout2:  getDuration("WS_WRITE_TIMEOUT", 10*time.Second),
		AllowedOrigins: []string{
			getEnv("ALLOWED_ORIGIN", "localhost:*"),
		},
		Subprotocols: []string{"v1"},
	}
}

func getEnv(key, fallback string) string {
	if v := os.Getenv(key); v != "" {
		return v
	}
	return fallback
}

func getDuration(key string, fallback time.Duration) time.Duration {
	v := os.Getenv(key)
	if v == "" {
		return fallback
	}
	d, err := time.ParseDuration(v)
	if err != nil {
		return fallback
	}
	return d
}

func getInt64(key string, fallback int64) int64 {
	v := os.Getenv(key)
	if v == "" {
		return fallback
	}
	n, err := strconv.ParseInt(v, 10, 64)
	if err != nil {
		return fallback
	}
	return n
}
```

### 2.3 — ws/conn.go

```go
// ws/conn.go
package ws

import (
	"context"
	"fmt"
	"log/slog"
	"sync"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"

	"myapp/domain"
)

const sendBufferSize = 256

// Conn — bitta WebSocket ulanishini o'rab oluvchi tuzilma
// (обёртка над соединением / connection wrapper)
type Conn struct {
	id   string
	conn *websocket.Conn
	send chan domain.Message // xabarlar navbati (очередь сообщений / message queue)
	hub  *Hub

	// Metadata
	joinedAt time.Time
	msgCount int64

	mu     sync.Mutex
	closed bool

	logger *slog.Logger
}

// NewConn — yangi Conn yaratish
func NewConn(id string, c *websocket.Conn, hub *Hub, logger *slog.Logger) *Conn {
	return &Conn{
		id:       id,
		conn:     c,
		send:     make(chan domain.Message, sendBufferSize),
		hub:      hub,
		joinedAt: time.Now(),
		logger:   logger.With("conn_id", id),
	}
}

// ID — ulanish identifikatori
func (c *Conn) ID() string { return c.id }

// Send — xabarni send channel'ga qo'shadi (non-blocking)
func (c *Conn) Send(msg domain.Message) bool {
	c.mu.Lock()
	defer c.mu.Unlock()

	if c.closed {
		return false
	}

	select {
	case c.send <- msg:
		return true
	default:
		// Buffer to'la — bu client qabul qila olmayapti
		c.logger.Warn("send buffer full, dropping message")
		return false
	}
}

// Close — ulanishni yopadi
func (c *Conn) Close() {
	c.mu.Lock()
	defer c.mu.Unlock()

	if c.closed {
		return
	}
	c.closed = true
	close(c.send)
	c.conn.CloseNow()
}

// ReadPump — clientdan xabarlarni o'qiydi
// Bu goroutine faqat READ qiladi
func (c *Conn) ReadPump(ctx context.Context) {
	defer func() {
		c.hub.unregister(c)
		c.Close()
	}()

	c.conn.SetReadLimit(64 * 1024)

	for {
		var msg domain.Message
		if err := wsjson.Read(ctx, c.conn, &msg); err != nil {
			if websocket.CloseStatus(err) != -1 {
				c.logger.Info("client closed connection",
					"code", websocket.CloseStatus(err))
			} else {
				c.logger.Error("read error", "err", err)
			}
			return
		}

		c.msgCount++
		c.logger.Debug("message received",
			"type", msg.Type,
			"len", len(msg.Content))

		// Sender ID ni serverda belgilaymiz (clientga ishonmaymiz)
		msg.SenderID = c.id
		msg.Timestamp = time.Now()

		// Hub orqali broadcast
		c.hub.broadcast(msg)
	}
}

// WritePump — clientga xabarlarni yuboradi
// Bu goroutine faqat WRITE qiladi
func (c *Conn) WritePump(ctx context.Context, writeTimeout time.Duration) {
	defer c.Close()

	for {
		select {
		case msg, ok := <-c.send:
			if !ok {
				// Channel yopildi — exit
				c.conn.Close(websocket.StatusNormalClosure, "server closing")
				return
			}

			writeCtx, cancel := context.WithTimeout(ctx, writeTimeout)
			err := wsjson.Write(writeCtx, c.conn, msg)
			cancel()

			if err != nil {
				c.logger.Error("write error", "err", err)
				return
			}

		case <-ctx.Done():
			c.conn.Close(websocket.StatusGoingAway, "server shutdown")
			return
		}
	}
}

// Stats — ulanish statistikasi
func (c *Conn) Stats() map[string]interface{} {
	return map[string]interface{}{
		"id":         c.id,
		"joined_at":  c.joinedAt,
		"uptime_sec": int(time.Since(c.joinedAt).Seconds()),
		"msg_count":  c.msgCount,
	}
}

// String — log uchun qulay ko'rinish
func (c *Conn) String() string {
	return fmt.Sprintf("Conn(%s)", c.id)
}
```

### 2.4 — ws/hub.go

```go
// ws/hub.go
package ws

import (
	"log/slog"
	"sync"

	"myapp/domain"
)

// Hub — barcha ulanishlarni boshqaradi
// (центральный узел / central hub)
type Hub struct {
	mu      sync.RWMutex
	clients map[string]*Conn // id → Conn

	logger *slog.Logger
}

// NewHub — yangi Hub yaratish
func NewHub(logger *slog.Logger) *Hub {
	return &Hub{
		clients: make(map[string]*Conn),
		logger:  logger.With("component", "hub"),
	}
}

// register — yangi client qo'shish
func (h *Hub) register(c *Conn) {
	h.mu.Lock()
	defer h.mu.Unlock()

	h.clients[c.id] = c
	h.logger.Info("client registered",
		"conn_id", c.id,
		"total", len(h.clients))
}

// unregister — clientni o'chirish
func (h *Hub) unregister(c *Conn) {
	h.mu.Lock()
	defer h.mu.Unlock()

	if _, ok := h.clients[c.id]; !ok {
		return // allaqachon o'chirilgan
	}

	delete(h.clients, c.id)
	h.logger.Info("client unregistered",
		"conn_id", c.id,
		"total", len(h.clients))

	// Qolgan clientlarga "leave" xabari
	leaveMsg := domain.NewSystemMessage(c.id + " left the chat")
	h.broadcastLocked(leaveMsg, c.id) // o'ziga yuborma
}

// broadcast — barcha clientlarga xabar yuborish
func (h *Hub) broadcast(msg domain.Message) {
	h.mu.RLock()
	defer h.mu.RUnlock()
	h.broadcastLocked(msg, "")
}

// broadcastLocked — mu allaqachon locked bo'lganda ishlatiladi
// exclude — bu ID'li clientga yuborma
func (h *Hub) broadcastLocked(msg domain.Message, exclude string) {
	dropped := 0
	for id, c := range h.clients {
		if id == exclude {
			continue
		}
		if !c.Send(msg) {
			dropped++
		}
	}

	if dropped > 0 {
		h.logger.Warn("messages dropped during broadcast",
			"dropped", dropped,
			"total_clients", len(h.clients))
	}
}

// sendTo — bitta clientga xabar yuborish
func (h *Hub) sendTo(connID string, msg domain.Message) bool {
	h.mu.RLock()
	c, ok := h.clients[connID]
	h.mu.RUnlock()

	if !ok {
		return false
	}
	return c.Send(msg)
}

// Count — ulangan clientlar soni
func (h *Hub) Count() int {
	h.mu.RLock()
	defer h.mu.RUnlock()
	return len(h.clients)
}

// AllStats — barcha ulanishlar statistikasi
func (h *Hub) AllStats() []map[string]interface{} {
	h.mu.RLock()
	defer h.mu.RUnlock()

	stats := make([]map[string]interface{}, 0, len(h.clients))
	for _, c := range h.clients {
		stats = append(stats, c.Stats())
	}
	return stats
}
```

### 2.5 — ws/handler.go

```go
// ws/handler.go
package ws

import (
	"context"
	"fmt"
	"log/slog"
	"net/http"
	"time"

	"nhooyr.io/websocket"

	"myapp/config"
	"myapp/domain"
)

// Handler — WebSocket HTTP handler
type Handler struct {
	hub    *Hub
	cfg    config.Config
	logger *slog.Logger
}

// NewHandler — yangi handler yaratish
func NewHandler(hub *Hub, cfg config.Config, logger *slog.Logger) *Handler {
	return &Handler{
		hub:    hub,
		cfg:    cfg,
		logger: logger.With("component", "ws_handler"),
	}
}

var connCounter int64

// ServeHTTP — WebSocket ulanishlarni qabul qiladi
func (h *Handler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	// 1. Ulanishni qabul qilish
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		OriginPatterns:  h.cfg.AllowedOrigins,
		Subprotocols:    h.cfg.Subprotocols,
		CompressionMode: websocket.CompressionContextTakeover,
	})
	if err != nil {
		h.logger.Warn("accept failed",
			"ip", r.RemoteAddr,
			"err", err)
		return
	}

	// 2. Unique ID yaratish
	connCounter++
	connID := fmt.Sprintf("conn-%d", connCounter)

	connLogger := h.logger.With(
		"conn_id", connID,
		"ip", r.RemoteAddr,
	)
	connLogger.Info("client connected")

	// 3. Conn wrapper yaratish
	c := NewConn(connID, conn, h.hub, connLogger)

	// 4. Hub'ga ro'yxatdan o'tkazish
	h.hub.register(c)

	// 5. Welcome xabar yuborish
	c.Send(domain.Message{
		Type:      domain.MessageTypeSystem,
		Content:   fmt.Sprintf("Welcome! Your ID: %s", connID),
		SenderID:  "system",
		Timestamp: time.Now(),
	})

	// 6. Boshqa clientlarga "join" xabari
	h.hub.broadcast(domain.Message{
		Type:      domain.MessageTypeJoin,
		Content:   fmt.Sprintf("%s joined", connID),
		SenderID:  "system",
		Timestamp: time.Now(),
	})

	// 7. Context — ulanish muddati
	ctx, cancel := context.WithTimeout(r.Context(), h.cfg.IdleTimeout)
	defer cancel()

	// 8. ReadPump va WritePump'ni parallel ishga tushirish
	// WritePump — alohida goroutine'da
	go c.WritePump(ctx, h.cfg.WriteTimeout2)

	// ReadPump — shu goroutine'da (blocking)
	c.ReadPump(ctx)

	connLogger.Info("client disconnected")
}
```

### 2.6 — server/server.go

```go
// server/server.go
package server

import (
	"context"
	"log/slog"
	"net/http"
	"time"

	"myapp/config"
	"myapp/ws"
)

// Server — HTTP serverni o'rab oluvchi tuzilma
type Server struct {
	httpSrv *http.Server
	hub     *ws.Hub
	logger  *slog.Logger
}

// New — yangi server yaratish
func New(cfg config.Config, logger *slog.Logger) *Server {
	hub := ws.NewHub(logger)
	handler := ws.NewHandler(hub, cfg, logger)

	mux := http.NewServeMux()

	// Routes
	mux.Handle("/ws", handler)
	mux.HandleFunc("/health", handleHealth)
	mux.HandleFunc("/stats", makeStatsHandler(hub))

	httpSrv := &http.Server{
		Addr:         cfg.Addr,
		Handler:      mux,
		ReadTimeout:  cfg.ReadTimeout,
		WriteTimeout: cfg.WriteTimeout,
		IdleTimeout:  cfg.IdleTimeout,
	}

	return &Server{
		httpSrv: httpSrv,
		hub:     hub,
		logger:  logger,
	}
}

// Start — serverni ishga tushirish
func (s *Server) Start() error {
	s.logger.Info("server starting", "addr", s.httpSrv.Addr)
	return s.httpSrv.ListenAndServe()
}

// Shutdown — serverni to'g'ri to'xtatish
func (s *Server) Shutdown(ctx context.Context) error {
	s.logger.Info("server shutting down")
	return s.httpSrv.Shutdown(ctx)
}

func handleHealth(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	w.Write([]byte(`{"status":"ok"}`))
}

func makeStatsHandler(hub *ws.Hub) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "application/json")
		// hub.AllStats() dan foydalanib JSON qaytarish
		// (encoding/json bilan)
		_ = hub
		w.Write([]byte(`{"connections":` +
			string(rune('0'+hub.Count())) + `}`))
	}
}
```

### 2.7 — main.go

```go
// main.go
package main

import (
	"context"
	"log/slog"
	"os"
	"os/signal"
	"syscall"
	"time"

	"myapp/config"
	"myapp/server"
)

func main() {
	// 1. Logger sozlash
	logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
		Level: slog.LevelDebug,
	}))
	slog.SetDefault(logger)

	// 2. Konfiguratsiya yuklash
	cfg := config.Load()
	logger.Info("config loaded",
		"addr", cfg.Addr,
		"max_msg_size", cfg.MaxMessageSize,
		"ping_interval", cfg.PingInterval)

	// 3. Server yaratish
	srv := server.New(cfg, logger)

	// 4. Graceful shutdown (изящное завершение / graceful shutdown)
	quit := make(chan os.Signal, 1)
	signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)

	// 5. Serverni background'da ishga tushirish
	go func() {
		if err := srv.Start(); err != nil {
			logger.Error("server error", "err", err)
			os.Exit(1)
		}
	}()

	logger.Info("server started", "addr", cfg.Addr)

	// 6. Signal kutish
	sig := <-quit
	logger.Info("shutdown signal received", "signal", sig)

	// 7. Graceful shutdown — 30 sekund timeout
	ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()

	if err := srv.Shutdown(ctx); err != nil {
		logger.Error("shutdown error", "err", err)
		os.Exit(1)
	}

	logger.Info("server stopped gracefully")
}
```

---

## 🔍 3. Kodni Tahlil qilish

### ReadPump + WritePump pattern:

```go
// Handler ichida:
go c.WritePump(ctx, h.cfg.WriteTimeout2)  // goroutine 1: faqat yozadi
c.ReadPump(ctx)                            // goroutine 2 (main): faqat o'qiydi
```
> Ikkita goroutine — bitta ulanish. ReadPump tugaganida (client uzildi) defer orqali hub.unregister() va conn.Close() chaqiriladi. WritePump esa `send` channel yopilganda o'z-o'zidan tugaydi.

### Non-blocking Send:

```go
select {
case c.send <- msg:
    return true
default:
    c.logger.Warn("send buffer full, dropping message")
    return false
}
```
> `default` branch — agar `send` channel to'la bo'lsa, kutmaydi. Bu **backpressure** (обратное давление / backpressure) ning birinchi qadami. Sekin client butun sistemani bloklayolmaydi.

### RWMutex ishlatish sababi:

```go
h.mu.RLock()   // Ko'p goroutine bir vaqtda o'qiy oladi
defer h.mu.RUnlock()
// broadcast — faqat o'qish, yozish yo'q
```
```go
h.mu.Lock()    // Faqat bitta goroutine yoza oladi
defer h.mu.Unlock()
// register/unregister — yozish
```
> `sync.RWMutex` — `sync.Mutex` dan aqlliroq. Broadcast (o'qish) ko'p bo'lganda, `RLock` bir-birini bloklimaydi. Faqat yozishda (`Lock`) boshqa hamma kutadi.

### Dependency Injection:

```go
// Hub → Handler ga beriladi
handler := ws.NewHandler(hub, cfg, logger)
// Hub → Server ga beriladi
srv := server.New(cfg, logger)
```
> Hech qanday global variable yo'q. Har komponent o'z bog'liqliklarini (зависимости / dependencies) konstruktor orqali oladi. Bu test yozishni osonlashtiradi.

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: `conn.Write()` ni bir necha goroutine'dan chaqirish
```go
// XATO — race condition! Panic bo'lishi mumkin
func badBroadcast(clients []*websocket.Conn, msg Message) {
    for _, c := range clients {
        go func(conn *websocket.Conn) {
            wsjson.Write(ctx, conn, msg) // bir vaqtda bir conn'ga yozish!
        }(c)
    }
}

// TO'G'RI — channel orqali yozish
func (c *Conn) Send(msg domain.Message) bool {
    select {
    case c.send <- msg:
        return true
    default:
        return false
    }
}
// WritePump yolg'iz yozadi
```

### Xato 2: Global `connCounter` — race condition
```go
// XATO — bir vaqtda ko'p goroutine o'qib-yozsa
var connCounter int64
connCounter++ // XAVFLI!

// TO'G'RI — atomic operation
import "sync/atomic"
id := atomic.AddInt64(&connCounter, 1)
connID := fmt.Sprintf("conn-%d", id)
```

### Xato 3: Hub'ni lock qilmasdan o'qish
```go
// XATO — boshqa goroutine clients'ga yozsa, panic
for _, c := range h.clients {
    c.Send(msg)
}

// TO'G'RI — doim lock bilan
h.mu.RLock()
for _, c := range h.clients {
    c.Send(msg)
}
h.mu.RUnlock()
```

### Xato 4: Context ni to'g'ri uzatmaslik
```go
// XATO — ReadPump va WritePump har xil context
ctx1, _ := context.WithTimeout(context.Background(), 1*time.Hour)
ctx2, _ := context.WithTimeout(context.Background(), 1*time.Hour)
go c.WritePump(ctx1, timeout)
c.ReadPump(ctx2)

// TO'G'RI — bir xil context (bitta cancel qilsa — ikkalasi to'xtaydi)
ctx, cancel := context.WithTimeout(r.Context(), cfg.IdleTimeout)
defer cancel()
go c.WritePump(ctx, cfg.WriteTimeout2)
c.ReadPump(ctx)
```

### Xato 5: Graceful shutdown yo'q
```go
// XATO — Ctrl+C bosish → barcha ulanishlar birdan uziladi
// Clientlarda "connection reset" xatosi

// TO'G'RI — signal tutib, server.Shutdown() chaqirish
signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
<-quit
srv.Shutdown(ctx) // HTTP server yangi ulanish qabul qilmaydi
                  // Mavjud ulanishlar tugashini kutadi
```

---

## 🧪 5. Mashqlar (Tasks)

**Mashq 1 — Oson:**
Kodni tushunib, loyihani ishga tushiring. `/health` va `/stats` endpointlarini brauzerda sinab ko'ring.

**Mashq 2 — O'rta:**
`Hub` ga `sendTo(connID, msg)` metodini qo'shing va handler'da private xabar (`type: "private"`) qo'llab-quvvatlang:
```json
{"type": "private", "to": "conn-3", "content": "Salom!"}
```

**Mashq 3 — O'rta:**
`Config` ga `MaxConnections int` qo'shing. Agar hub'dagi clientlar soni `MaxConnections` dan oshsa — yangi ulanishni rad eting:
```go
conn.Close(websocket.StatusTryAgainLater, "server full")
```

**Mashq 4 — Qiyin:**
`Conn` ga username qo'shing. Client ulanganida birinchi xabar `{"type":"auth","name":"Ali"}` ko'rinishida kelsin. Server bu nomni saqlaydi va keyingi broadcast'larda `sender_id` o'rniga `sender_name` ishlatilsin.

**Mashq 5 — Qiyin:**
`/stats` endpointini to'liq qiling — barcha ulanishlarning `hub.AllStats()` ma'lumotlarini JSON formatida qaytarsin.

---

## 🚀 6. Mini Project: Real-Time Group Chat

**Vazifa:** Production strukturasida to'liq ishlaydigann guruh chat — xonalar (rooms) bilan.

```
/ws?room=general  → "general" xonasiga ulanadi
/ws?room=dev      → "dev" xonasiga ulanadi
Har xona alohida Hub
```

```go
// ws/room_hub.go
package ws

import (
	"log/slog"
	"sync"

	"myapp/domain"
)

// RoomHub — xonalar bilan ishlovchi Hub
type RoomHub struct {
	mu     sync.RWMutex
	rooms  map[string]*Hub // room_id → Hub
	logger *slog.Logger
}

func NewRoomHub(logger *slog.Logger) *RoomHub {
	return &RoomHub{
		rooms:  make(map[string]*Hub),
		logger: logger.With("component", "room_hub"),
	}
}

// GetOrCreate — mavjud xonani oladi yoki yangi yaratadi
func (rh *RoomHub) GetOrCreate(roomID string) *Hub {
	rh.mu.RLock()
	hub, ok := rh.rooms[roomID]
	rh.mu.RUnlock()

	if ok {
		return hub
	}

	// Yangi xona yaratish
	rh.mu.Lock()
	defer rh.mu.Unlock()

	// Double-check (ikki marta tekshirish — boshqa goroutine yaratib qo'ygan bo'lishi mumkin)
	if hub, ok = rh.rooms[roomID]; ok {
		return hub
	}

	hub = NewHub(rh.logger.With("room", roomID))
	rh.rooms[roomID] = hub
	rh.logger.Info("room created", "room_id", roomID)
	return hub
}

// Stats — barcha xonalar statistikasi
func (rh *RoomHub) Stats() map[string]int {
	rh.mu.RLock()
	defer rh.mu.RUnlock()

	stats := make(map[string]int, len(rh.rooms))
	for roomID, hub := range rh.rooms {
		stats[roomID] = hub.Count()
	}
	return stats
}

// ws/room_handler.go
package ws

import (
	"context"
	"fmt"
	"log/slog"
	"net/http"
	"sync/atomic"
	"time"

	"nhooyr.io/websocket"

	"myapp/config"
	"myapp/domain"
)

// RoomHandler — xonalar bilan WebSocket handler
type RoomHandler struct {
	roomHub *RoomHub
	cfg     config.Config
	logger  *slog.Logger
	counter int64
}

func NewRoomHandler(rh *RoomHub, cfg config.Config, logger *slog.Logger) *RoomHandler {
	return &RoomHandler{
		roomHub: rh,
		cfg:     cfg,
		logger:  logger.With("component", "room_handler"),
	}
}

func (h *RoomHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	// Xona nomini URL'dan olish
	roomID := r.URL.Query().Get("room")
	if roomID == "" {
		roomID = "general" // default xona
	}

	// Xona nomini sanitize qilish (xavfsizlik uchun)
	if len(roomID) > 32 {
		http.Error(w, "room name too long", http.StatusBadRequest)
		return
	}

	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		h.logger.Warn("accept failed", "err", err)
		return
	}

	id := fmt.Sprintf("conn-%d", atomic.AddInt64(&h.counter, 1))
	connLogger := h.logger.With("conn_id", id, "room", roomID)

	// Xonani olish yoki yaratish
	hub := h.roomHub.GetOrCreate(roomID)

	c := NewConn(id, conn, hub, connLogger)
	hub.register(c)

	// Welcome
	c.Send(domain.Message{
		Type:     domain.MessageTypeSystem,
		Content:  fmt.Sprintf("Welcome to #%s! Your ID: %s", roomID, id),
		SenderID: "system",
		Timestamp: time.Now(),
	})

	// Join xabari
	hub.broadcast(domain.Message{
		Type:     domain.MessageTypeJoin,
		Content:  fmt.Sprintf("%s joined #%s", id, roomID),
		SenderID: "system",
		Timestamp: time.Now(),
	})

	ctx, cancel := context.WithTimeout(r.Context(), h.cfg.IdleTimeout)
	defer cancel()

	go c.WritePump(ctx, h.cfg.WriteTimeout2)
	c.ReadPump(ctx)
}
```

---

---

# 🔁 Prompt 2 — Senior Engineer Tahlili

## 🏭 Production-Ready Yaxshilanishlar

```go
// 1. Atomic counter — race condition yo'q
var connCounter int64

func nextConnID() string {
    n := atomic.AddInt64(&connCounter, 1)
    return fmt.Sprintf("conn-%06d", n)
}

// 2. Hub'da kuzatuv (observability)
type HubMetrics struct {
    RegisterTotal   atomic.Int64
    UnregisterTotal atomic.Int64
    BroadcastTotal  atomic.Int64
    DroppedTotal    atomic.Int64
}

var metrics HubMetrics

func (h *Hub) register(c *Conn) {
    // ...
    metrics.RegisterTotal.Add(1)
}

// 3. Context propagation — request context'ni to'g'ri uzatish
func (h *Handler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    // r.Context() — bu HTTP request context
    // Server shutdown bo'lganda avtomatik cancel bo'ladi
    ctx := r.Context()

    // Ulanish timeout qo'shamiz
    ctx, cancel := context.WithTimeout(ctx, h.cfg.IdleTimeout)
    defer cancel()

    // Ikkala pump shu ctx'ni ishlatadi
    go c.WritePump(ctx, h.cfg.WriteTimeout2)
    c.ReadPump(ctx)
}

// 4. Panic recovery — bitta goroutine crash qilsa server tushmaydi
func safeGo(fn func()) {
    go func() {
        defer func() {
            if r := recover(); r != nil {
                slog.Error("goroutine panic", "err", r)
            }
        }()
        fn()
    }()
}

// Ishlatish:
safeGo(func() { c.WritePump(ctx, writeTimeout) })
```

---

## 🔬 Internal Flow — Xabar Yo'li (Message Journey)

```
Client → Server xabar yo'nalishi:

1. Client TCP frame yuboradi
   └─ OS network stack qabul qiladi

2. Go runtime epoll/kqueue orqali signalni oladi
   └─ ReadPump goroutine uyg'onadi

3. conn.Read() → raw bytes → json.Unmarshal → domain.Message

4. ReadPump: c.hub.broadcast(msg) chaqiradi

5. Hub.broadcast():
   └─ RLock() — o'qish uchun lock
   └─ har Conn.Send(msg) — non-blocking channel push
   └─ RUnlock()

6. Har Conn.WritePump():
   └─ <-send channel'dan msg oladi
   └─ WriteTimeout context yaratadi
   └─ wsjson.Write() → json.Marshal → frame encode → TCP send

7. Client TCP frame qabul qiladi
   └─ onmessage event

Jami latency: ~0.1–1ms (bir server ichida)
```

---

## 💣 100,000 Concurrent Connection'da Nima Sinadi?

### `send` channel buffer to'lishi:

```
Har Conn: make(chan Message, 256)
256 × domain.Message size (~100 bytes) = 25 KB per conn
100,000 conn × 25 KB = 2.5 GB faqat channel buffer!

Yechim: buffer size'ni kamaytirish
make(chan Message, 64) → 100k × 6.4 KB = 640 MB

Yoki: sync.Pool bilan Message'larni recycling qilish
```

### `sync.RWMutex` contention (танение блокировок / lock contention):

```
Broadcast — RLock (ko'p goroutine bir vaqtda)
Register  — Lock  (boshqa hammani bloklaydi)

100k conn, sekundiga 100 register/unregister:
→ Broadcast'lar register paytida kutadi
→ Latency spike!

Yechim: sharded hub (сегментированный хаб / sharded hub)
Hub → [Hub0, Hub1, ..., Hub63] (64 ta kichik hub)
conn_id % 64 → qaysi hub'ga borishi
```

### Goroutine leak xavfi:

```go
// Bu holatda WritePump hech qachon tugamaydi:
func (c *Conn) WritePump(ctx context.Context, ...) {
    for {
        select {
        case msg := <-c.send:
            // msg yoziladi
        // ctx.Done() UNUTILGAN!
        }
    }
}

// To'g'ri versiya — doim ctx.Done() bo'lsin:
select {
case msg, ok := <-c.send:
    if !ok { return }
    // yoz
case <-ctx.Done():
    return // context cancel bo'ldi — chiq
}
```

---

## 🏗️ Harder Real-World Project: Collaborative Code Editor (Backend)

**Vazifa:** Google Docs kabi — bir vaqtda bir necha dasturchi bir faylni tahrirlaydi. Har o'zgarish real-time boshqalarga ko'rinadi.

```
[User A types "hello"] → [Server] → [User B sees "hello"]
[User B types " world"] → [Server] → [User A sees " world"]

Conflict resolution:
  Operational Transformation (OT) yoki CRDT algoritmini qo'llash
```

```
Architecture:
┌────────────────────────────────────────────┐
│              Backend                        │
│                                            │
│  [WS Handler] → [Document Hub]            │
│       │               │                   │
│  [OT Engine]    [Document Store]           │
│  (операционные  (Redis: current state)    │
│   преобразования /                        │
│   operational                             │
│   transformations)                        │
└────────────────────────────────────────────┘
```

**Operation tuzilmasi:**
```go
type Operation struct {
    Type     string `json:"type"`     // "insert" | "delete"
    Position int    `json:"position"` // kursor joyi
    Content  string `json:"content"`  // qo'shilgan/o'chirilgan matn
    Version  int    `json:"version"`  // hujjat versiyasi
    UserID   string `json:"user_id"`
}
```

Bu loyihani Lesson 8-10 dan keyin to'liq qurasiz (Redis + OT Engine bilan).

---

## 🧠 Senior Insight

### Productionda qayerda ishlatiladi?

**Discord:** Har guild (server) — bitta Hub. Foydalanuvchi bir vaqtda ko'p guild'da bo'lishi mumkin → ko'p Hub. Hub'lar orasida cross-guild xabar yo'q. Bu izolyatsiya (изоляция / isolation) arxitekturasi.

**Figma:** Collaborative design uchun WebSocket + Operational Transformation. Har "shape" obyekt — alohida CRDT node. Conflict — avtomatik hal qilinadi.

### Katta systemlarda eng ko'p uchraydigan xatolar:

```
1. Hub lock — broadcast paytida
   → sync.Mutex o'rniga sync.RWMutex
   → Yechim: clients'ni snapshot qilib lock'dan chiqish

   // Lock ni qisqa ushlash
   h.mu.RLock()
   snapshot := make([]*Conn, 0, len(h.clients))
   for _, c := range h.clients {
       snapshot = append(snapshot, c)
   }
   h.mu.RUnlock()
   // Endi lock'siz yuboramiz
   for _, c := range snapshot {
       c.Send(msg)
   }

2. Send buffer overflow'ni monitoring qilmaslik
   → Dropped message'lar ko'paysa — Prometheus alert
   → Yechim: metrics.DroppedTotal ni track qilish

3. ReadPump panic'ni ushlmaslik
   → Bitta noto'g'ri JSON → ReadPump crash → goroutine leak
   → Yechim: defer recover() + log

4. Room'larni hech qachon o'chirmaslik
   → 1M ta room yaratilsa → memory to'ladi
   → Yechim: bo'sh room'larni GC (garbage collect) qilish
   → Room.Count() == 0 bo'lsa → delete
```

### Oltin qoida:
> **"Struktura — bu kelajakka yozilgan xat. Bugun yaxshi struktura qo'ysangiz, uch oydan keyin o'zingiz rahmat aytasiz. Yomon struktura qo'ysangiz — uch oydan keyin hamma narsani qayta yozasiz."**

---

*Keyingi dars: **Lesson 5 — Message Yuborish va Olish (Binary, JSON, Streaming)**

*Davom etish uchun: **NEXT** yozing*
