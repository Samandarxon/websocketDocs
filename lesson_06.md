# 📘 Lesson 6: Connection Lifecycle (Ulanish Hayot Tsikli)

> **Bosqich 2 — Core Engineering** | Daraja: Mid → Senior
> Paket: `github.com/coder/websocket`

---

## 🧠 1. Tushuncha (Concept)

### Connection Lifecycle nima?

**Connection Lifecycle** (жизненный цикл соединения / connection lifecycle) — WebSocket ulanishining tug'ilishidan o'limigacha bo'lgan barcha holatlari va o'tishlari.

Ko'pchilik dasturchillar faqat "ulanish ochildi → xabar yuborildi → yopildi" deb o'ylaydi. Lekin real tizimda:

```
Ulanish holatlari:
CONNECTING → OPEN → (CLOSING) → CLOSED

Har holatda:
- Nima qilish mumkin?
- Nima qilish mumkin emas?
- Xato bo'lsa nima?
- Timeout bo'lsa nima?
```

---

### To'liq Lifecycle Diagrammasi

```
                    Client                    Server
                       │                        │
  ┌─ CONNECTING ───────┤                        │
  │  TCP + HTTP        │──── SYN ──────────────►│
  │  Upgrade           │◄─── SYN-ACK ───────────│
  │                    │──── ACK ──────────────►│
  │                    │──── HTTP Upgrade ──────►│
  │                    │◄─── 101 Switching ──────│
  └─ OPEN ─────────────┤                        │
  │                    │◄══► Xabarlar ◄══►      │
  │  Normal ishlash    │                        │
  │                    │                        │
  │  (Xato yuz berdi)  │                        │
  │  yoki timeout      │                        │
  └─ CLOSING ──────────┤                        │
  │  Close handshake   │──── Close Frame ───────►│
  │                    │◄─── Close Frame ────────│
  └─ CLOSED ───────────┤                        │
                       │  TCP FIN ─────────────►│
                       │◄─ TCP FIN ──────────────│
```

---

### Close Handshake — To'g'ri Yopish

WebSocket'ni to'g'ri yopish ham握手 (handshake) talab qiladi:

```
Normal yopish:
  Client → Server: Close Frame (code=1000, reason="bye")
  Server → Client: Close Frame (code=1000, reason="ok")
  Ikki tomon ham TCP'ni yopadi

Abnormal yopish (CloseNow):
  TCP disconnect — hech qanday frame yuborilmaydi
  Boshqa tomon "connection reset" ko'radi
```

### Close Status Kodlari

```
┌──────┬────────────────────────────┬──────────────────────────┐
│ Kod  │ Nom                        │ Qachon ishlatiladi       │
├──────┼────────────────────────────┼──────────────────────────┤
│ 1000 │ NormalClosure              │ Oddiy yopish             │
│ 1001 │ GoingAway                  │ Server restart, tab yopish│
│ 1002 │ ProtocolError              │ Protokol buzilgan        │
│ 1003 │ UnsupportedData            │ Noto'g'ri ma'lumot turi  │
│ 1008 │ PolicyViolation            │ Qoidabuzarlik            │
│ 1009 │ MessageTooBig              │ Xabar juda katta         │
│ 1011 │ InternalError              │ Server ichki xato        │
│ 1012 │ ServiceRestart             │ Server qayta ishga tush  │
│ 1013 │ TryAgainLater              │ Server band, keyinroq ur │
└──────┴────────────────────────────┴──────────────────────────┘
```

---

### Xato Turlari va Ularga Munosabat

```
WebSocket xatolari 3 turga bo'linadi:

1. CloseError (нормальное закрытие / normal close)
   → Client yoki server Close Frame yubordi
   → Bu XATO EMAS — normal holat
   → CloseStatus(err) != -1 bo'lsa shu holat

2. Context Error (ошибка контекста / context error)
   → context.DeadlineExceeded — timeout
   → context.Canceled — ctx.cancel() chaqirildi
   → Bu ham kutilgan holat

3. Network Error (сетевая ошибка / network error)
   → io.EOF — TCP uzildi
   → "connection reset by peer"
   → Bu kutilmagan uzilish
```

---

### Ping/Pong — Ulanish Tirikligini Tekshirish

```
Muammo: Client tarmoq uzildi, lekin TCP timeout sodir bo'lguncha
server bilmaydi (ba'zan 30 daqiqa!). Bu "ghost connection" deyiladi.

Yechim: Ping/Pong heartbeat (сердцебиение / heartbeat)

Server                    Client
  │                         │
  │──── Ping ──────────────►│
  │◄─── Pong ───────────────│  (OK, tirik)
  │                         │
  │──── Ping ──────────────►│
  │     (javob yo'q)        │
  │     [timeout]           │
  │──── CloseNow() ─────────│  (ghost connection tozalash)
```

`github.com/coder/websocket` da:
- `websocket.Ping()` — explicit ping yuborish
- Kutubxona avtomatik Pong javob beradi
- Siz faqat Ping yuborib tirikligini tekshirasiz

---

### Idle Timeout — Harakatsiz Ulanishlar

```
Ko'p real-time sistemlarda:
→ User browser'ni minimizatsiya qiladi
→ Mobile: ilova background'ga o'tadi
→ Network: NAT table entry o'chadi

Lekin WebSocket "ochiq" ko'rinadi!
Server resurs sarflaydi → ghost connection

Yechim: Idle Timeout
  Agar N daqiqa xabar kelmasa → ulanishni yop
  Ping/Pong bilan birga ishlatiladi
```

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### 2.1 — To'liq Lifecycle Manager

```go
// lifecycle/conn.go
package lifecycle

import (
	"context"
	"errors"
	"fmt"
	"log/slog"
	"sync"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

// ConnState — ulanish holati
type ConnState int

const (
	StateConnecting ConnState = iota
	StateOpen
	StateClosing
	StateClosed
)

func (s ConnState) String() string {
	switch s {
	case StateConnecting:
		return "CONNECTING"
	case StateOpen:
		return "OPEN"
	case StateClosing:
		return "CLOSING"
	case StateClosed:
		return "CLOSED"
	default:
		return "UNKNOWN"
	}
}

// ConnConfig — ulanish konfiguratsiyasi
type ConnConfig struct {
	PingInterval  time.Duration // Qanchalik tez-tez ping yuborish
	PongTimeout   time.Duration // Pong kutish vaqti
	IdleTimeout   time.Duration // Harakatsizlik limiti
	WriteTimeout  time.Duration // Yozish timeout
	MaxRetries    int           // Qayta urinish (server side: reconnect signal)
}

var DefaultConfig = ConnConfig{
	PingInterval: 30 * time.Second,
	PongTimeout:  10 * time.Second,
	IdleTimeout:  5 * time.Minute,
	WriteTimeout: 10 * time.Second,
	MaxRetries:   3,
}

// ManagedConn — lifecycle boshqariladigan ulanish
type ManagedConn struct {
	id     string
	conn   *websocket.Conn
	cfg    ConnConfig
	logger *slog.Logger

	mu        sync.Mutex
	state     ConnState
	lastMsg   time.Time // oxirgi xabar vaqti
	pingCount int64
	msgCount  int64

	send   chan interface{}
	done   chan struct{}   // yopilganlik signali
	closeOnce sync.Once
}

// NewManagedConn — yangi managed connection
func NewManagedConn(id string, conn *websocket.Conn, cfg ConnConfig, logger *slog.Logger) *ManagedConn {
	return &ManagedConn{
		id:      id,
		conn:    conn,
		cfg:     cfg,
		logger:  logger.With("conn_id", id),
		state:   StateOpen,
		lastMsg: time.Now(),
		send:    make(chan interface{}, 128),
		done:    make(chan struct{}),
	}
}

// State — joriy holat
func (mc *ManagedConn) State() ConnState {
	mc.mu.Lock()
	defer mc.mu.Unlock()
	return mc.state
}

// setState — holat o'zgartirish + log
func (mc *ManagedConn) setState(s ConnState) {
	mc.mu.Lock()
	old := mc.state
	mc.state = s
	mc.mu.Unlock()

	mc.logger.Info("state changed",
		"from", old.String(),
		"to", s.String())
}

// Send — xabarni navbatga qo'shish
func (mc *ManagedConn) Send(msg interface{}) error {
	mc.mu.Lock()
	state := mc.state
	mc.mu.Unlock()

	if state != StateOpen {
		return fmt.Errorf("connection is %s, cannot send", state)
	}

	select {
	case mc.send <- msg:
		return nil
	case <-mc.done:
		return fmt.Errorf("connection closed")
	default:
		return fmt.Errorf("send buffer full")
	}
}

// Close — graceful yopish
func (mc *ManagedConn) Close(code websocket.StatusCode, reason string) {
	mc.closeOnce.Do(func() {
		mc.setState(StateClosing)
		mc.conn.Close(code, reason)
		close(mc.done)
		mc.setState(StateClosed)
	})
}

// CloseNow — darhol yopish (error holatda)
func (mc *ManagedConn) CloseNow() {
	mc.closeOnce.Do(func() {
		mc.setState(StateClosed)
		mc.conn.CloseNow()
		close(mc.done)
	})
}

// Run — barcha goroutine'larni boshqaradi
func (mc *ManagedConn) Run(ctx context.Context, handler func(msg interface{}) error) error {
	// Xatolarni to'plash uchun channel
	errc := make(chan error, 3)

	// 1. ReadPump goroutine
	go func() {
		errc <- mc.readPump(ctx, handler)
	}()

	// 2. WritePump goroutine
	go func() {
		errc <- mc.writePump(ctx)
	}()

	// 3. Heartbeat goroutine
	go func() {
		errc <- mc.heartbeat(ctx)
	}()

	// Birinchi xato yoki context cancel
	select {
	case err := <-errc:
		mc.logger.Info("connection ending", "reason", err)
		mc.CloseNow()
		return err
	case <-ctx.Done():
		mc.Close(websocket.StatusGoingAway, "server shutdown")
		return ctx.Err()
	}
}

// readPump — xabarlarni o'qiydi
func (mc *ManagedConn) readPump(ctx context.Context, handler func(interface{}) error) error {
	mc.conn.SetReadLimit(256 * 1024)

	for {
		var msg interface{}
		if err := wsjson.Read(ctx, mc.conn, &msg); err != nil {
			return mc.classifyError(err)
		}

		mc.mu.Lock()
		mc.lastMsg = time.Now()
		mc.msgCount++
		mc.mu.Unlock()

		mc.logger.Debug("message received", "count", mc.msgCount)

		if err := handler(msg); err != nil {
			mc.logger.Error("handler error", "err", err)
			return fmt.Errorf("handler: %w", err)
		}
	}
}

// writePump — xabarlarni yuboradi
func (mc *ManagedConn) writePump(ctx context.Context) error {
	for {
		select {
		case msg, ok := <-mc.send:
			if !ok {
				return fmt.Errorf("send channel closed")
			}

			writeCtx, cancel := context.WithTimeout(ctx, mc.cfg.WriteTimeout)
			err := wsjson.Write(writeCtx, mc.conn, msg)
			cancel()

			if err != nil {
				return fmt.Errorf("write: %w", err)
			}

		case <-mc.done:
			return fmt.Errorf("connection done")

		case <-ctx.Done():
			return ctx.Err()
		}
	}
}

// heartbeat — ping/pong va idle timeout
func (mc *ManagedConn) heartbeat(ctx context.Context) error {
	pingTicker := time.NewTicker(mc.cfg.PingInterval)
	idleTicker := time.NewTicker(mc.cfg.IdleTimeout / 2)
	defer pingTicker.Stop()
	defer idleTicker.Stop()

	for {
		select {
		case <-pingTicker.C:
			// Ping yuborish
			pingCtx, cancel := context.WithTimeout(ctx, mc.cfg.PongTimeout)
			err := mc.conn.Ping(pingCtx)
			cancel()

			if err != nil {
				return fmt.Errorf("ping failed: %w", err)
			}

			mc.mu.Lock()
			mc.pingCount++
			mc.mu.Unlock()

			mc.logger.Debug("ping sent", "count", mc.pingCount)

		case <-idleTicker.C:
			// Idle tekshirish
			mc.mu.Lock()
			idleFor := time.Since(mc.lastMsg)
			mc.mu.Unlock()

			if idleFor > mc.cfg.IdleTimeout {
				return fmt.Errorf("idle timeout: no message for %v", idleFor)
			}

		case <-mc.done:
			return nil

		case <-ctx.Done():
			return ctx.Err()
		}
	}
}

// classifyError — xato turini aniqlaydi
func (mc *ManagedConn) classifyError(err error) error {
	if err == nil {
		return nil
	}

	// Normal close
	if code := websocket.CloseStatus(err); code != -1 {
		mc.logger.Info("client closed",
			"code", code,
			"description", closeCodeDescription(code))
		return nil // Normal holat — nil qaytarish
	}

	// Context xatolari
	if errors.Is(err, context.DeadlineExceeded) {
		return fmt.Errorf("read timeout: %w", err)
	}
	if errors.Is(err, context.Canceled) {
		return fmt.Errorf("context canceled: %w", err)
	}

	// Network xatolari
	return fmt.Errorf("network error: %w", err)
}

func closeCodeDescription(code websocket.StatusCode) string {
	descriptions := map[websocket.StatusCode]string{
		websocket.StatusNormalClosure:     "Normal closure",
		websocket.StatusGoingAway:         "Going away",
		websocket.StatusProtocolError:     "Protocol error",
		websocket.StatusUnsupportedData:   "Unsupported data",
		websocket.StatusPolicyViolation:   "Policy violation",
		websocket.StatusMessageTooBig:     "Message too big",
		websocket.StatusInternalError:     "Internal error",
		websocket.StatusServiceRestart:    "Service restart",
		websocket.StatusTryAgainLater:     "Try again later",
	}
	if desc, ok := descriptions[code]; ok {
		return desc
	}
	return "Unknown"
}

// Stats — ulanish statistikasi
func (mc *ManagedConn) Stats() map[string]interface{} {
	mc.mu.Lock()
	defer mc.mu.Unlock()
	return map[string]interface{}{
		"id":        mc.id,
		"state":     mc.state.String(),
		"msg_count": mc.msgCount,
		"ping_count": mc.pingCount,
		"last_msg":  mc.lastMsg,
		"idle_for":  time.Since(mc.lastMsg).String(),
	}
}
```

### 2.2 — Server: Lifecycle bilan

```go
// lifecycle/server.go
package lifecycle

import (
	"context"
	"fmt"
	"log/slog"
	"net/http"
	"sync/atomic"
	"time"

	"nhooyr.io/websocket"
)

var connCounter int64

func Handler(logger *slog.Logger) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
			InsecureSkipVerify: true,
		})
		if err != nil {
			logger.Warn("accept failed", "err", err)
			return
		}

		id := fmt.Sprintf("conn-%05d", atomic.AddInt64(&connCounter, 1))
		connLogger := logger.With("conn_id", id, "ip", r.RemoteAddr)

		connLogger.Info("client connected")

		mc := NewManagedConn(id, conn, DefaultConfig, connLogger)

		ctx, cancel := context.WithTimeout(r.Context(), 2*time.Hour)
		defer cancel()

		// Xabarlarni qayta ishlash
		handler := func(msg interface{}) error {
			connLogger.Info("processing message", "type", fmt.Sprintf("%T", msg))

			// Echo
			return mc.Send(map[string]interface{}{
				"echo":       msg,
				"server_time": time.Now().Format(time.RFC3339),
				"conn_state": mc.State().String(),
			})
		}

		if err := mc.Run(ctx, handler); err != nil {
			connLogger.Info("connection ended", "reason", err)
		}

		// Final stats
		connLogger.Info("connection stats", "stats", mc.Stats())
	}
}
```

### 2.3 — Graceful Shutdown bilan To'liq Server

```go
// main.go
package main

import (
	"context"
	"log/slog"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"myapp/lifecycle"
)

func main() {
	logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
		Level: slog.LevelDebug,
	}))

	mux := http.NewServeMux()
	mux.HandleFunc("/ws", lifecycle.Handler(logger))
	mux.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
		w.Write([]byte(`{"status":"ok"}`))
	})

	srv := &http.Server{
		Addr:    ":8080",
		Handler: mux,
		// HTTP server timeout'lari
		ReadHeaderTimeout: 10 * time.Second,
		IdleTimeout:       120 * time.Second,
	}

	// Graceful shutdown setup
	quit := make(chan os.Signal, 1)
	signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)

	// Server background'da
	serverErr := make(chan error, 1)
	go func() {
		logger.Info("server starting", "addr", srv.Addr)
		serverErr <- srv.ListenAndServe()
	}()

	// Signal yoki xato kutish
	select {
	case sig := <-quit:
		logger.Info("shutdown signal", "signal", sig.String())

	case err := <-serverErr:
		logger.Error("server error", "err", err)
		os.Exit(1)
	}

	// Graceful shutdown — 30 sekund timeout
	// Yangi ulanish qabul qilmaydi
	// Mavjud ulanishlar timeout yoki natural end kutadi
	shutdownCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()

	logger.Info("shutting down server...")
	if err := srv.Shutdown(shutdownCtx); err != nil {
		logger.Error("shutdown error", "err", err)
	}

	logger.Info("server stopped")
}
```

### 2.4 — Close Status Demo: Har Holat

```go
// close_demo/main.go
package main

import (
	"context"
	"errors"
	"fmt"
	"log"
	"net/http"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

type CloseRequest struct {
	Code   int    `json:"code"`
	Reason string `json:"reason"`
}

func handleCloseDemo(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	ctx, cancel := context.WithTimeout(r.Context(), 5*time.Minute)
	defer cancel()

	log.Printf("[%s] Connected", r.RemoteAddr)

	for {
		var req CloseRequest
		if err := wsjson.Read(ctx, conn, &req); err != nil {
			handleCloseError(err)
			return
		}

		// Client yopish kodini so'radi
		if req.Code != 0 {
			log.Printf("Client requested close: code=%d reason=%s", req.Code, req.Reason)

			switch req.Code {
			case 1000: // Normal
				conn.Close(websocket.StatusNormalClosure, "Goodbye!")
			case 1001: // Going away
				conn.Close(websocket.StatusGoingAway, "Server restarting")
			case 1008: // Policy violation
				conn.Close(websocket.StatusPolicyViolation, "Rate limit exceeded")
			case 1009: // Too big
				conn.Close(websocket.StatusMessageTooBig, "Message too large")
			case 1011: // Server error
				conn.Close(websocket.StatusInternalError, "Internal server error")
			case 1012: // Service restart
				conn.Close(websocket.StatusServiceRestart, "Deploying new version")
			case 1013: // Try again later
				conn.Close(websocket.StatusTryAgainLater, "Server overloaded")
			default:
				conn.Close(websocket.StatusNormalClosure, "Unknown close code")
			}
			return
		}

		// Echo
		wsjson.Write(ctx, conn, map[string]string{
			"echo": fmt.Sprintf("code=%d", req.Code),
		})
	}
}

// handleCloseError — xatoni to'g'ri tahlil qilish
func handleCloseError(err error) {
	if err == nil {
		return
	}

	// 1. WebSocket Close Frame
	var closeErr websocket.CloseError
	if errors.As(err, &closeErr) {
		log.Printf("WebSocket closed: code=%d (%s) reason=%q",
			closeErr.Code,
			closeCodeName(closeErr.Code),
			closeErr.Reason)
		return
	}

	// 2. Context xatolari
	if errors.Is(err, context.DeadlineExceeded) {
		log.Printf("Read timeout — connection too slow or idle")
		return
	}
	if errors.Is(err, context.Canceled) {
		log.Printf("Context canceled — server shutting down")
		return
	}

	// 3. Network xatolari
	log.Printf("Network error: %v", err)
}

func closeCodeName(code websocket.StatusCode) string {
	names := map[websocket.StatusCode]string{
		1000: "NormalClosure",
		1001: "GoingAway",
		1002: "ProtocolError",
		1003: "UnsupportedData",
		1008: "PolicyViolation",
		1009: "MessageTooBig",
		1011: "InternalError",
		1012: "ServiceRestart",
		1013: "TryAgainLater",
	}
	if n, ok := names[code]; ok {
		return n
	}
	return "Unknown"
}

func main() {
	http.HandleFunc("/ws/close-demo", handleCloseDemo)
	log.Println("Close demo server: :8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### 2.5 — Ping/Pong Heartbeat bilan Ghost Connection Tozalash

```go
// heartbeat/main.go
package main

import (
	"context"
	"fmt"
	"log"
	"net/http"
	"sync"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

const (
	pingInterval = 15 * time.Second
	pongTimeout  = 5 * time.Second
	idleTimeout  = 60 * time.Second
)

type ConnTracker struct {
	mu      sync.RWMutex
	conns   map[string]time.Time // conn_id → last activity
	counter int
}

func NewConnTracker() *ConnTracker {
	return &ConnTracker{
		conns: make(map[string]time.Time),
	}
}

func (ct *ConnTracker) Register(id string) {
	ct.mu.Lock()
	defer ct.mu.Unlock()
	ct.conns[id] = time.Now()
	log.Printf("[tracker] registered %s, total=%d", id, len(ct.conns))
}

func (ct *ConnTracker) Touch(id string) {
	ct.mu.Lock()
	defer ct.mu.Unlock()
	ct.conns[id] = time.Now()
}

func (ct *ConnTracker) Unregister(id string) {
	ct.mu.Lock()
	defer ct.mu.Unlock()
	delete(ct.conns, id)
	log.Printf("[tracker] unregistered %s, total=%d", id, len(ct.conns))
}

func (ct *ConnTracker) Stats() map[string]string {
	ct.mu.RLock()
	defer ct.mu.RUnlock()
	stats := make(map[string]string)
	for id, last := range ct.conns {
		stats[id] = fmt.Sprintf("idle: %v", time.Since(last).Round(time.Second))
	}
	return stats
}

var tracker = NewConnTracker()

func handleHeartbeat(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	tracker.counter++
	id := fmt.Sprintf("conn-%03d", tracker.counter)

	tracker.Register(id)
	defer tracker.Unregister(id)

	// Parent context — server shutdown signali
	ctx, cancel := context.WithTimeout(r.Context(), 24*time.Hour)
	defer cancel()

	// 3 goroutine: read, write, heartbeat
	errc := make(chan error, 3)

	// Read goroutine
	go func() {
		for {
			var msg map[string]interface{}
			if err := wsjson.Read(ctx, conn, &msg); err != nil {
				errc <- fmt.Errorf("read: %w", err)
				return
			}
			tracker.Touch(id)
			log.Printf("[%s] message received", id)

			// Echo
			wsjson.Write(ctx, conn, map[string]interface{}{
				"echo":     msg,
				"conn_id":  id,
			})
		}
	}()

	// Heartbeat goroutine
	go func() {
		pingTicker := time.NewTicker(pingInterval)
		idleTicker := time.NewTicker(idleTimeout / 3)
		defer pingTicker.Stop()
		defer idleTicker.Stop()

		for {
			select {
			case <-pingTicker.C:
				log.Printf("[%s] sending ping...", id)

				pingCtx, cancel := context.WithTimeout(ctx, pongTimeout)
				err := conn.Ping(pingCtx)
				cancel()

				if err != nil {
					errc <- fmt.Errorf("ping failed (ghost connection?): %w", err)
					return
				}
				log.Printf("[%s] pong received", id)

			case <-idleTicker.C:
				// Idle tekshirish
				ct := tracker
				ct.mu.RLock()
				lastActivity, ok := ct.conns[id]
				ct.mu.RUnlock()

				if ok && time.Since(lastActivity) > idleTimeout {
					log.Printf("[%s] idle timeout: closing", id)
					conn.Close(websocket.StatusNormalClosure, "idle timeout")
					errc <- fmt.Errorf("idle timeout")
					return
				}

			case <-ctx.Done():
				errc <- ctx.Err()
				return
			}
		}
	}()

	// Birinchi xato
	err = <-errc
	log.Printf("[%s] connection ended: %v", id, err)

	// Stats endpoint uchun
	log.Printf("[tracker] current connections: %v", tracker.Stats())
}

func handleStats(w http.ResponseWriter, r *http.Request) {
	stats := tracker.Stats()
	w.Header().Set("Content-Type", "application/json")
	fmt.Fprintf(w, `{"connections":%d,"details":%q}`,
		len(stats), fmt.Sprintf("%v", stats))
}

func main() {
	http.HandleFunc("/ws", handleHeartbeat)
	http.HandleFunc("/stats", handleStats)
	http.HandleFunc("/", serveHTML)
	log.Println("Heartbeat server: http://localhost:8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}

func serveHTML(w http.ResponseWriter, r *http.Request) {
	fmt.Fprint(w, heartbeatHTML)
}

const heartbeatHTML = `<!DOCTYPE html>
<html>
<head>
<title>Heartbeat Demo</title>
<style>
  body { font-family: monospace; background: #111; color: #eee; padding: 20px; }
  .state { font-size: 24px; margin: 10px 0; }
  .open   { color: #6bcb77; }
  .closed { color: #ff6b6b; }
  button { padding: 8px 16px; margin: 4px; background: #333; color: #eee; border: 1px solid #555; cursor: pointer; }
  pre { background: #222; padding: 10px; max-height: 300px; overflow-y: auto; color: #00ff88; font-size: 12px; }
</style>
</head>
<body>
<h2>WebSocket Lifecycle Demo</h2>
<div class="state closed" id="state">DISCONNECTED</div>
<div>
  <button onclick="connect()">Connect</button>
  <button onclick="sendMsg()">Send Message</button>
  <button onclick="closeNormal()">Close (1000)</button>
  <button onclick="closePolicy()">Close (1008 - Policy)</button>
  <button onclick="closeRestart()">Close (1012 - Restart)</button>
  <button onclick="simulateGhost()">Simulate Ghost</button>
</div>
<pre id="log"></pre>

<script>
let ws = null;
let ghostInterval = null;

function log(msg, color) {
  const el = document.getElementById('log');
  const time = new Date().toISOString().slice(11, 23);
  el.textContent += '[' + time + '] ' + msg + '\n';
  el.scrollTop = el.scrollHeight;
}

function setState(s, isOpen) {
  const el = document.getElementById('state');
  el.textContent = s;
  el.className = 'state ' + (isOpen ? 'open' : 'closed');
}

function connect() {
  if (ws && ws.readyState === WebSocket.OPEN) {
    log('Already connected');
    return;
  }

  ws = new WebSocket('ws://localhost:8080/ws');
  setState('CONNECTING', false);
  log('Connecting...');

  ws.onopen = () => {
    setState('OPEN', true);
    log('Connected! (readyState=' + ws.readyState + ')');
  };

  ws.onmessage = (e) => {
    const d = JSON.parse(e.data);
    log('Received: ' + JSON.stringify(d).slice(0, 80));
  };

  ws.onclose = (e) => {
    setState('CLOSED', false);
    log('Closed: code=' + e.code + ' reason="' + e.reason + '" wasClean=' + e.wasClean);
    // Client close event'da:
    // wasClean=true  → normal close handshake
    // wasClean=false → network error, server crash
  };

  ws.onerror = (e) => {
    log('Error! (see console)');
  };
}

function sendMsg() {
  if (!ws || ws.readyState !== WebSocket.OPEN) {
    log('Not connected!');
    return;
  }
  ws.send(JSON.stringify({
    type: 'hello',
    time: new Date().toISOString()
  }));
  log('Sent message');
}

function closeNormal() {
  if (ws) {
    log('Sending close code 1000...');
    ws.send(JSON.stringify({ code: 1000, reason: 'User closed' }));
  }
}

function closePolicy() {
  if (ws) {
    log('Sending close code 1008 (Policy Violation)...');
    ws.send(JSON.stringify({ code: 1008, reason: 'Rate limit' }));
  }
}

function closeRestart() {
  if (ws) {
    log('Sending close code 1012 (Service Restart)...');
    ws.send(JSON.stringify({ code: 1012, reason: 'Deploy' }));
  }
}

function simulateGhost() {
  // Ghost connection: ulanamiz lekin xabar yubormay qo'yamiz
  // Server ping yuboradi, pong qaytarmaymiz → ghost aniqlash demo
  log('Simulating ghost connection (no messages for ' +
    '60s → server will close)...');
  // ws.onmessage = null; // Pong ham yubormaymiz (kutubxona avtomatik pong qiladi)
  // Shuning uchun idle timeout demo ko'rinadi
}
</script>
</body>
</html>`
```

---

## 🔍 3. Kodni Tahlil qilish

### `sync.Once` bilan xavfsiz yopish:

```go
func (mc *ManagedConn) CloseNow() {
    mc.closeOnce.Do(func() {
        mc.setState(StateClosed)
        mc.conn.CloseNow()
        close(mc.done)
    })
}
```
> `sync.Once` — bu funksiya bir marta chaqirilishini kafolatlaydi. Bir vaqtda ikki goroutine `CloseNow()` chaqirsa — faqat biri ishlaydi. `close(done)` ni ikki marta chaqirsa panic bo'ladi — `Once` bu muammoni hal qiladi.

### `errc` channel pattern:

```go
errc := make(chan error, 3) // 3 goroutine uchun buffered

go func() { errc <- mc.readPump(ctx, handler) }()
go func() { errc <- mc.writePump(ctx) }()
go func() { errc <- mc.heartbeat(ctx) }()

select {
case err := <-errc:  // Birinchi xato
    mc.CloseNow()    // Hammasini to'xtatamiz
    return err
case <-ctx.Done():
    mc.Close(...)
    return ctx.Err()
}
```
> Agar 3 goroutinening biri xato bersa — darhol hammasi to'xtatiladi. `buffered channel (3)` — goroutine'lar bloklanmaydi (hatto `select` ularga qaramasa ham).

### Idle timeout tekshirish:

```go
case <-idleTicker.C:
    if time.Since(mc.lastMsg) > mc.cfg.IdleTimeout {
        return fmt.Errorf("idle timeout")
    }
```
> `lastMsg` har xabar kelganda yangilanadi. Agar `IdleTimeout` dan ko'p vaqt o'tsa — ulanish yopiladi. Bu "ghost connection" larni tozalaydi.

### Error classification:

```go
if code := websocket.CloseStatus(err); code != -1 {
    return nil // Normal yopilish — nil qaytarish!
}
```
> `websocket.CloseStatus(err)` — agar xato CloseError bo'lsa, kodni qaytaradi. `-1` bo'lsa — boshqa turdagi xato. Normal yopilishda `nil` qaytarish muhim — bu xato emas.

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: Close Frame'dan keyin ham yozishga urinish
```go
// XATO — close yuborilgandan keyin yozish
conn.Close(websocket.StatusNormalClosure, "bye")
wsjson.Write(ctx, conn, msg) // XATO! Kanal yopilgan

// TO'G'RI — yopilgandan keyin hech narsa yozma
conn.Close(websocket.StatusNormalClosure, "bye")
return // darhol chiq
```

### Xato 2: `websocket.CloseStatus` tekshirmaslik
```go
// XATO — normal yopilish ham xato deb qabul qilinadi
if err := wsjson.Read(ctx, conn, &msg); err != nil {
    log.Printf("ERROR: %v", err) // Client oddiy yopdi, lekin log "ERROR"!
    return
}

// TO'G'RI — kodni tekshirish
if err := wsjson.Read(ctx, conn, &msg); err != nil {
    if websocket.CloseStatus(err) != -1 {
        log.Printf("Client closed normally")
        return nil
    }
    log.Printf("Unexpected error: %v", err)
    return err
}
```

### Xato 3: `done` channel'siz goroutine leak
```go
// XATO — heartbeat goroutine hech qachon to'xtamaydi
go func() {
    ticker := time.NewTicker(30 * time.Second)
    for range ticker.C {
        conn.Ping(ctx) // conn yopilgan bo'lsa ham davom etadi!
    }
}()

// TO'G'RI — done channel bilan
done := make(chan struct{})
go func() {
    ticker := time.NewTicker(30 * time.Second)
    defer ticker.Stop()
    for {
        select {
        case <-ticker.C:
            conn.Ping(ctx)
        case <-done: // yopilganlik signali
            return
        }
    }
}()
// Keyin: close(done)
```

### Xato 4: Graceful shutdown'da WebSocket ulanishlarni hisobga olmaslik
```go
// XATO — http.Server.Shutdown() WebSocket'ni bilmaydi!
// Shutdown() HTTP handler return qilishini kutadi
// Lekin ReadPump for loop'da — hech qachon return qilmaydi!
// Shutdown 30 sekund kutadi, keyin force quit

// TO'G'RI — context orqali signal berish
// http.Server.Shutdown() → request context cancel bo'ladi
// → ReadPump ctx.Done() oladi → return qiladi
// → handler return qiladi → Shutdown tugaydi
```

### Xato 5: Ping'ni asosiy context bilan yuborish
```go
// XATO — ping timeout yo'q, agar server band bo'lsa abadiy kutadi
conn.Ping(ctx) // ctx.Deadline 2 soat!

// TO'G'RI — ping uchun qisqa timeout
pingCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
err := conn.Ping(pingCtx)
cancel()
```

---

## 🧪 5. Mashqlar (Tasks)

**Mashq 1 — Oson:**
`handleCloseDemo` serverini ishga tushiring. Brauzerda har xil close kodlarini (1000, 1008, 1012) yuborib, `onclose` event'da `code` va `wasClean` qiymatlarini kuzating.

**Mashq 2 — O'rta:**
`ManagedConn` ga `MaxMessages int` config qo'shing. Agar `msgCount > MaxMessages` bo'lsa — `1008 PolicyViolation` bilan yoping.

**Mashq 3 — O'rta:**
`ConnState` ga `StatePaused` holat qo'shing. Client `{"action":"pause"}` yuborganda — yangi xabarlar qayta ishlanmaydi (lekin ulanish ochiq qoladi). `{"action":"resume"}` bilan davom etadi.

**Mashq 4 — Qiyin:**
Ghost connection simulator yozing: server'ga ulanadi, lekin ping'ga Pong qaytarmaydi. (WebSocket kutubxonasini bypass qilish uchun raw TCP ishlatilishi mumkin). Server ghost'ni qancha vaqtda aniqlaganini o'lchang.

**Mashq 5 — Qiyin:**
`ManagedConn` uchun unit test yozing:
```go
func TestIdleTimeout(t *testing.T) {
    // Mock conn yarating
    // 30 sekund o'tkazib yuboring (time mocking)
    // Idle timeout ishlashini tekshiring
}
```

---

## 🚀 6. Mini Project: Connection Health Monitor

**Vazifa:** Barcha WebSocket ulanishlarning hayot siklini real-time kuzatuvchi tizim — holat o'zgarishlari, ping/pong statistikasi, ghost connectionlar.

```
┌─────────────────────────────────────────────────────────┐
│              Connection Health Monitor                   │
├──────────┬────────┬──────────┬──────────┬──────────────┤
│ ID       │ State  │ Idle     │ Pings    │ Last Event   │
├──────────┼────────┼──────────┼──────────┼──────────────┤
│ conn-001 │ OPEN   │ 5s       │ 12       │ message      │
│ conn-002 │ OPEN   │ 45s      │ 11       │ pong         │
│ conn-003 │ CLOSED │ -        │ 3        │ idle timeout │
└──────────┴────────┴──────────┴──────────┴──────────────┘
```

```go
// health_monitor/main.go
package main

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
)

type ConnHealth struct {
	ID          string    `json:"id"`
	State       string    `json:"state"`
	ConnectedAt time.Time `json:"connected_at"`
	LastMsg     time.Time `json:"last_msg"`
	IdleFor     string    `json:"idle_for"`
	PingSent    int       `json:"ping_sent"`
	PongRecv    int       `json:"pong_recv"`
	MsgCount    int       `json:"msg_count"`
	CloseReason string    `json:"close_reason,omitempty"`
}

type HealthEvent struct {
	Event string      `json:"event"`
	ConnHealth *ConnHealth `json:"conn"`
}

type HealthMonitor struct {
	mu        sync.RWMutex
	conns     map[string]*ConnHealth
	observers map[*websocket.Conn]bool
	counter   int
}

func NewHealthMonitor() *HealthMonitor {
	return &HealthMonitor{
		conns:     make(map[string]*ConnHealth),
		observers: make(map[*websocket.Conn]bool),
	}
}

func (hm *HealthMonitor) newConn() *ConnHealth {
	hm.mu.Lock()
	defer hm.mu.Unlock()
	hm.counter++
	h := &ConnHealth{
		ID:          fmt.Sprintf("conn-%04d", hm.counter),
		State:       "OPEN",
		ConnectedAt: time.Now(),
		LastMsg:     time.Now(),
	}
	hm.conns[h.ID] = h
	return h
}

func (hm *HealthMonitor) update(h *ConnHealth) {
	hm.mu.Lock()
	h.IdleFor = time.Since(h.LastMsg).Round(time.Second).String()
	hm.mu.Unlock()
	hm.notify(HealthEvent{Event: "update", ConnHealth: h})
}

func (hm *HealthMonitor) close(h *ConnHealth, reason string) {
	hm.mu.Lock()
	h.State = "CLOSED"
	h.CloseReason = reason
	hm.mu.Unlock()
	hm.notify(HealthEvent{Event: "closed", ConnHealth: h})
}

func (hm *HealthMonitor) notify(event HealthEvent) {
	hm.mu.RLock()
	observers := make([]*websocket.Conn, 0, len(hm.observers))
	for conn := range hm.observers {
		observers = append(observers, conn)
	}
	hm.mu.RUnlock()

	for _, obs := range observers {
		go func(c *websocket.Conn) {
			ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
			defer cancel()
			wsjson.Write(ctx, c, event)
		}(obs)
	}
}

func (hm *HealthMonitor) snapshot() []ConnHealth {
	hm.mu.RLock()
	defer hm.mu.RUnlock()
	result := make([]ConnHealth, 0, len(hm.conns))
	for _, h := range hm.conns {
		result = append(result, *h)
	}
	return result
}

var monitor = NewHealthMonitor()

func handleWS(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	h := monitor.newConn()
	log.Printf("[%s] connected", h.ID)

	ctx, cancel := context.WithTimeout(r.Context(), 1*time.Hour)
	defer cancel()

	errc := make(chan error, 2)

	// Read goroutine
	go func() {
		for {
			var msg map[string]interface{}
			if err := wsjson.Read(ctx, conn, &msg); err != nil {
				errc <- err
				return
			}
			h.LastMsg = time.Now()
			h.MsgCount++
			monitor.update(h)
		}
	}()

	// Heartbeat goroutine
	go func() {
		ticker := time.NewTicker(10 * time.Second)
		defer ticker.Stop()
		for {
			select {
			case <-ticker.C:
				pingCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
				err := conn.Ping(pingCtx)
				cancel()
				h.PingSent++
				if err != nil {
					errc <- fmt.Errorf("ping failed: %w", err)
					return
				}
				h.PongRecv++
				monitor.update(h)
			case <-ctx.Done():
				errc <- ctx.Err()
				return
			}
		}
	}()

	err = <-errc
	reason := "normal"
	if err != nil {
		reason = err.Error()
	}
	monitor.close(h, reason)
	log.Printf("[%s] closed: %s", h.ID, reason)
}

func handleObserver(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	monitor.mu.Lock()
	monitor.observers[conn] = true
	monitor.mu.Unlock()

	defer func() {
		monitor.mu.Lock()
		delete(monitor.observers, conn)
		monitor.mu.Unlock()
	}()

	ctx, cancel := context.WithTimeout(r.Context(), 24*time.Hour)
	defer cancel()

	// Dastlabki holat
	snapshot := monitor.snapshot()
	data, _ := json.Marshal(map[string]interface{}{
		"event": "snapshot",
		"conns": snapshot,
	})
	conn.Write(ctx, websocket.MessageText, data)

	// Faqat o'qiydi (observer)
	for {
		_, _, err := conn.Read(ctx)
		if err != nil {
			break
		}
	}
}

func main() {
	http.HandleFunc("/ws", handleWS)
	http.HandleFunc("/observe", handleObserver)
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprint(w, monitorHTML)
	})
	log.Println("Health Monitor: http://localhost:8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}

const monitorHTML = `<!DOCTYPE html>
<html>
<head>
<title>Connection Health Monitor</title>
<style>
  body { font-family: monospace; background: #0d1117; color: #c9d1d9; padding: 20px; }
  table { width: 100%; border-collapse: collapse; }
  th, td { padding: 10px; border-bottom: 1px solid #30363d; text-align: left; }
  th { color: #58a6ff; }
  .OPEN   { color: #3fb950; }
  .CLOSED { color: #f85149; }
  #count  { font-size: 20px; margin: 10px 0; color: #e3b341; }
</style>
</head>
<body>
<h2>Connection Health Monitor</h2>
<div id="count">Active: 0</div>
<table>
  <thead>
    <tr><th>ID</th><th>State</th><th>Idle</th><th>Pings</th><th>Messages</th><th>Close Reason</th></tr>
  </thead>
  <tbody id="tbody"></tbody>
</table>
<script>
  const conns = {};
  const ws = new WebSocket('ws://localhost:8080/observe');

  ws.onmessage = (e) => {
    const data = JSON.parse(e.data);
    if (data.event === 'snapshot') {
      data.conns.forEach(c => conns[c.id] = c);
    } else if (data.event === 'update' || data.event === 'closed') {
      conns[data.conn.id] = data.conn;
    }
    render();
  };

  function render() {
    const list = Object.values(conns);
    const active = list.filter(c => c.state === 'OPEN').length;
    document.getElementById('count').textContent = 'Active: ' + active + ' / Total: ' + list.length;

    document.getElementById('tbody').innerHTML = list.map(c =>
      '<tr>' +
      '<td>' + c.id + '</td>' +
      '<td class="' + c.state + '">' + c.state + '</td>' +
      '<td>' + (c.idle_for || '-') + '</td>' +
      '<td>' + c.ping_sent + '/' + c.pong_recv + '</td>' +
      '<td>' + c.msg_count + '</td>' +
      '<td>' + (c.close_reason || '-') + '</td>' +
      '</tr>'
    ).join('');
  }
</script>
</body>
</html>`
```

---

---

# 🔁 Prompt 2 — Senior Engineer Tahlili

## 🏭 Production-Ready Yaxshilanishlar

```go
// 1. Reconnect signal — client'ga qayta ulanishni aytish
func notifyReconnect(conn *websocket.Conn, delaySeconds int) {
    // Client 1012 olsa — N sekunddan keyin qayta ulanadi
    conn.Close(websocket.StatusServiceRestart,
        fmt.Sprintf("reconnect-after:%d", delaySeconds))
}

// 2. Close reason'ni structured qilish
type ClosePayload struct {
    Code      int    `json:"code"`
    Reason    string `json:"reason"`
    RetryAfter int   `json:"retry_after,omitempty"`
}

// 3. Metrics — lifecycle holatlari
var (
    connOpened  = prometheus.NewCounter(...)
    connClosed  = prometheus.NewCounter(...)
    connByClose = prometheus.NewCounterVec(..., []string{"code"})
    ghostConns  = prometheus.NewCounter(...)
)

// Heartbeat timeout bo'lganda
ghostConns.Inc()
conn.CloseNow()

// 4. Distributed tracing — har connection trace ID oladi
traceID := r.Header.Get("X-Trace-ID")
if traceID == "" {
    traceID = uuid.New().String()
}
connLogger = connLogger.With("trace_id", traceID)
```

---

## 🔬 Internal Flow — Close Handshake Step by Step

```
Scenario: Server restart, 1000 ta connection bor

1. os.Signal SIGTERM → srv.Shutdown(ctx) chaqiriladi

2. http.Server.Shutdown():
   - Yangi HTTP connection qabul qilmaydi
   - Mavjud HTTP handler'lari tugashini kutadi
   - request.Context() cancel bo'ladi

3. Har ManagedConn.heartbeat():
   ctx.Done() signal oladi
   → conn.Close(StatusGoingAway, "server shutdown")
   → Close Frame yuboriladi (1001 kodi bilan)

4. Har client:
   onclose event: code=1001 reason="server shutdown" wasClean=true
   Client side: reconnect logic ishga tushadi

5. Server:
   wsjson.Read() → CloseError(1001) → return nil
   → goroutine tugaydi
   → http.Handler return qiladi

6. http.Server.Shutdown():
   Barcha handler'lar return qilganda — tugaydi

Jami vaqt: max(handshake latency × conn count / parallel)
1000 conn, 10ms each, 100 parallel → ~100ms shutdown
```

---

## 💣 100,000 Concurrent Connection'da Nima Sinadi?

### Graceful Shutdown muammosi:
```
100k connection, shutdown signali
→ 100k Close Frame bir vaqtda yuboriladi
→ OS network buffer overflow
→ Ba'zi Close Frame'lar yo'qoladi
→ Client "connection reset" ko'radi (wasClean=false)

Yechim: Batched shutdown
func batchedShutdown(conns []*ManagedConn, batchSize int, delay time.Duration) {
    for i := 0; i < len(conns); i += batchSize {
        batch := conns[i:min(i+batchSize, len(conns))]
        for _, c := range batch {
            c.Close(websocket.StatusGoingAway, "shutdown")
        }
        time.Sleep(delay) // 10ms oraliq
    }
}
// 100k / 1000 batch × 10ms = 1 sekund graceful shutdown
```

### Ping/Pong overhead:
```
100k connection, har 30 sekund ping
= 100k / 30 = ~3,333 ping/sekund

Har ping:
- Goroutine uyg'onadi: ~1μs
- Frame yuboriladi: ~10μs
- Pong kutiladi: ~1ms

3,333 × 1ms = 3.3 sekund/sekund → CPU 100%!

Yechim: Staggered ping (тасованный пинг / staggered ping)
// Connectionlar turli vaqtda ping qiladi
jitter := time.Duration(rand.Int63n(int64(pingInterval)))
time.Sleep(jitter) // Random boshlang'ich kechikish
```

### Idle timeout "thundering herd":
```
Muammo: Agar 100k connection bir vaqtda ulangan bo'lsa
→ Hammasi bir vaqtda idle timeout bo'ladi
→ 100k close + 100k reconnect → server crash

Yechim: Jitter (случайное смещение / random jitter)
idleTimeout := cfg.IdleTimeout + time.Duration(rand.Int63n(
    int64(cfg.IdleTimeout / 4),
))
// Har connection uchun ±25% random timeout
```

---

## 🏗️ Harder Real-World Project: WebSocket Load Balancer

**Vazifa:** WebSocket ulanishlarni bir necha backend server'ga tarqatuvchi proxy — sticky session, health check, va graceful failover bilan.

```
                ┌─────────────────────┐
[Client 1] ────►│                     │──► [Backend A] (30 conns)
[Client 2] ────►│  WS Load Balancer   │──► [Backend B] (31 conns)
[Client 3] ────►│  (round-robin +     │──► [Backend C] (29 conns)
[Client N] ────►│   sticky session)   │
                └─────────────────────┘
                         │
                    Health Check
                    (ping backends)
```

**Muammolar:**
- Sticky session: client qayta ulanganda xuddi shu backend'ga borishi kerak
- Backend tushsa: clientlarni boshqa backend'ga ko'chirish
- Graceful rollout: yangi backend qo'shganda traffic sekin ko'chirish

Bu loyihani Lesson 11-12 (Scaling) da to'liq qurasiz.

---

## 🧠 Senior Insight

### Productionda qayerda ishlatiladi?

**Slack:** "Connection quality" indicator ko'rsatadi. Ular WebSocket lifecycle'ni kuzatadi:
- Ping RTT (round-trip time) > 500ms → "Poor connection"
- `wasClean=false` reconnect → "Reconnecting..."
- 3 marta reconnect fail → "Check your network"

**AWS API Gateway WebSocket:**
- `$connect` Lambda: ulanish boshida
- `$disconnect` Lambda: ulanish oxirida (har qanday sababda)
- `$default` Lambda: xabarlar uchun
- AWS idle timeout: 10 daqiqa (o'zgartirib bo'lmaydi!)
- Yechim: har 9 daqiqada client ping yuborishi kerak

### Katta systemlarda eng ko'p uchraydigan xatolar:

```
1. Graceful shutdown'da connection'larni kutmaslik:
   → Server restart → 100k "connection reset"
   → Mobile clientlar background'da — reconnect qila olmaydi
   → Yechim: 1012 kodi + retry-after header

2. wasClean=false'ni monitoring qilmaslik:
   → Network muammosi bormi? Server crashmi?
   → Yechim: Prometheus: ws_close_unclean_total counter

3. Ping interval juda qisqa:
   → 1 sekund ping × 100k conn = 100k packet/sekund
   → Bandwidth isrof
   → Yechim: 30-60 sekund interval

4. Context timeout juda qisqa write uchun:
   → context.WithTimeout(ctx, 1ms) → ko'p "write timeout"
   → Yechim: write timeout = RTT × 10 (kamida 5 sekund)

5. CloseNow() vs Close() aralashtirilishi:
   → Close() → graceful, client onclose wasClean=true
   → CloseNow() → force, client onclose wasClean=false
   → Productionda har doim Close() ni birinchi sinang
```

### Oltin qoida:
> **"Har ulanish bir kun yopiladi. Savol — qanday yopiladi? Graceful yopilish — bu foydalanuvchiga 'xayr' deyish. Force yopilish — eshikni yuziga yopish. Yaxshi sistemalar har doim xayr deyishga vaqt topadi."**

---

*Keyingi dars: **Lesson 7 — Context va Cancellation (Chuqur)**

*Davom etish uchun: **NEXT** yozing*
