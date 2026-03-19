# 📘 Lesson 7: Context va Cancellation (Chuqur)

> **Bosqich 2 — Core Engineering** | Daraja: Mid → Senior
> Paket: `github.com/coder/websocket`

---

## 🧠 1. Tushuncha (Concept)

### Context nima va nima uchun WebSocket'da juda muhim?

`context.Context` — Go'ning asosiy mexanizmi:
1. **Bekor qilish** (отмена / cancellation) — "to'xtat" signali
2. **Timeout/Deadline** — "N sekunddan keyin to'xtat"
3. **Qiymat uzatish** (передача значений / value propagation) — request-scoped ma'lumot

WebSocket'da context ayniqsa muhim — chunki ulanish uzoq yashaydi va ko'p goroutine ishlatadi. Bitta `cancel()` — hammasi to'xtashi kerak.

---

### Context Daraxti (Context Tree)

```
context.Background()
        │
        ├── context.WithCancel(...)     ← Server shutdown
        │           │
        │           ├── context.WithTimeout(5min)   ← Ulanish muddati
        │           │           │
        │           │           ├── context.WithTimeout(10s)  ← Write
        │           │           └── context.WithTimeout(10s)  ← Read
        │           │
        │           └── context.WithValue("user_id", "42")    ← Auth
        │
        └── context.WithTimeout(30s)   ← Health check
```

Muhim qoida:
> **Ota context bekor bo'lsa — barcha bolalar ham bekor bo'ladi.**
> Bola context bekor bo'lsa — ota o'zgarmaydi.

---

### WebSocket va Context — Bog'liqlik

```go
// websocket.Accept() — r.Context() bilan bog'liq
// HTTP request context cancel bo'lsa → conn ham yopiladi

conn, err := websocket.Accept(w, r, opts)
// Bu paytda conn.CloseRead() r.Context() ni kuzatadi

// Shuning uchun:
ctx := r.Context() // Server shutdown bo'lganda bu cancel bo'ladi

// Agar o'z timeout qo'shasangiz:
ctx, cancel := context.WithTimeout(r.Context(), 30*time.Minute)
defer cancel()
// Endi IKKITA sabab bilan bekor bo'lishi mumkin:
// 1. r.Context() cancel (server shutdown)
// 2. 30 daqiqa timeout
```

---

### Context Propagation Muammosi

```
Noto'g'ri pattern:
  goroutine 1: context.Background() → wsjson.Read()
  goroutine 2: context.Background() → wsjson.Write()
  Server shutdown → hech qaysi goroutine bilmaydi!

To'g'ri pattern:
  ctx, cancel := context.WithCancel(r.Context())
  goroutine 1: ctx → wsjson.Read()
  goroutine 2: ctx → wsjson.Write()
  Server shutdown → r.Context() cancel → ctx cancel → ikkala goroutine ham to'xtaydi
```

---

### Timeout Strategiyasi

```
Har operatsiya uchun ALOHIDA timeout kerak:

┌─────────────────┬──────────────────────────────────────┐
│ Operatsiya      │ Tavsiya etilgan timeout               │
├─────────────────┼──────────────────────────────────────┤
│ Handshake       │ 10 sekund                            │
│ Write (xabar)   │ 5-10 sekund                         │
│ Ping            │ 5-10 sekund                         │
│ Read (o'qish)   │ Yo'q (blocking, ping bilan tekshir) │
│ Ulanish muddati │ 30 daqiqa – 24 soat                 │
│ Idle timeout    │ 5-30 daqiqa                         │
└─────────────────┴──────────────────────────────────────┘

Read timeout XAVFLI:
  ctx, cancel := context.WithTimeout(ctx, 30*time.Second)
  wsjson.Read(ctx, conn, &msg) // 30 sekund xabar kelmasa → ulanish yopiladi!
  // Yaxshi foydalanuvchi 30 sekund gapirmasa ham uziladi

  Yechim: Read'da timeout yo'q + Ping/Pong bilan tiriklik tekshirish
```

---

### context.WithValue — Request-Scoped Ma'lumot

```go
// Yaxshi foydalanish: request-scoped ma'lumot
type ctxKey string

const (
    ctxUserID   ctxKey = "user_id"
    ctxClientIP ctxKey = "client_ip"
    ctxConnID   ctxKey = "conn_id"
)

// Qo'yish:
ctx = context.WithValue(ctx, ctxUserID, "user-42")

// Olish:
userID, ok := ctx.Value(ctxUserID).(string)

// NOTO'G'RI foydalanish:
// - Katta struct'lar saqlash
// - Funksiya parametrlarini almashtirish
// - Mutable (o'zgaruvchan) ma'lumot saqlash
```

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### 2.1 — Context Hierarchy Demo

```go
// ctx_demo/main.go
package main

import (
	"context"
	"fmt"
	"log/slog"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

// ctxKey — type-safe context key
type ctxKey string

const (
	keyConnID   ctxKey = "conn_id"
	keyUserID   ctxKey = "user_id"
	keyClientIP ctxKey = "client_ip"
	keyConnTime ctxKey = "conn_time"
)

// ConnMetadata — context'dan olinadigan ma'lumot
type ConnMetadata struct {
	ConnID    string
	UserID    string
	ClientIP  string
	ConnTime  time.Time
}

// enrichContext — context'ga ulanish ma'lumotlarini qo'shadi
func enrichContext(parent context.Context, meta ConnMetadata) context.Context {
	ctx := context.WithValue(parent, keyConnID, meta.ConnID)
	ctx = context.WithValue(ctx, keyUserID, meta.UserID)
	ctx = context.WithValue(ctx, keyClientIP, meta.ClientIP)
	ctx = context.WithValue(ctx, keyConnTime, meta.ConnTime)
	return ctx
}

// getConnMeta — context'dan ma'lumot olish
func getConnMeta(ctx context.Context) ConnMetadata {
	return ConnMetadata{
		ConnID:   ctx.Value(keyConnID).(string),
		UserID:   ctx.Value(keyUserID).(string),
		ClientIP: ctx.Value(keyClientIP).(string),
		ConnTime: ctx.Value(keyConnTime).(time.Time),
	}
}

var logger = slog.New(slog.NewTextHandler(os.Stdout, &slog.HandlerOptions{
	Level: slog.LevelDebug,
}))

var connCounter int

// handleWS — context hierarchy namoyishi
func handleWS(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		logger.Warn("accept failed", "err", err)
		return
	}
	defer conn.CloseNow()

	connCounter++
	connID := fmt.Sprintf("conn-%04d", connCounter)

	// Foydalanuvchi ID'sini query'dan olish (haqiqiy holatda JWT'dan)
	userID := r.URL.Query().Get("user_id")
	if userID == "" {
		userID = "anonymous"
	}

	// --- CONTEXT HIERARCHY ---
	// 1. Darajasi: Server shutdown context (r.Context())
	// 2. Darajasi: Ulanish muddati (30 daqiqa)
	// 3. Darajasi: Request ma'lumotlari (WithValue)

	connCtx, connCancel := context.WithTimeout(r.Context(), 30*time.Minute)
	defer connCancel()

	// Context'ga ma'lumot qo'shish
	connCtx = enrichContext(connCtx, ConnMetadata{
		ConnID:   connID,
		UserID:   userID,
		ClientIP: r.RemoteAddr,
		ConnTime: time.Now(),
	})

	logger.Info("client connected",
		"conn_id", connID,
		"user_id", userID,
		"ip", r.RemoteAddr)

	// Goroutine'lar bu ctx'ni meros oladi
	errc := make(chan error, 2)

	// Read goroutine — connCtx ishlatadi
	go func() {
		errc <- readLoop(connCtx, conn)
	}()

	// Heartbeat goroutine — connCtx ishlatadi
	go func() {
		errc <- heartbeatLoop(connCtx, conn)
	}()

	select {
	case err := <-errc:
		meta := getConnMeta(connCtx)
		uptime := time.Since(meta.ConnTime).Round(time.Second)
		logger.Info("connection ended",
			"conn_id", meta.ConnID,
			"user_id", meta.UserID,
			"uptime", uptime,
			"err", err)
	case <-connCtx.Done():
		logger.Info("context done", "cause", connCtx.Err())
	}
}

func readLoop(ctx context.Context, conn *websocket.Conn) error {
	meta := getConnMeta(ctx)

	conn.SetReadLimit(256 * 1024)

	for {
		var msg map[string]interface{}

		// Read uchun timeout YO'Q — ping/pong bilan tekshiramiz
		if err := wsjson.Read(ctx, conn, &msg); err != nil {
			if websocket.CloseStatus(err) != -1 {
				return nil // Normal yopilish
			}
			return fmt.Errorf("read: %w", err)
		}

		logger.Debug("message",
			"conn_id", meta.ConnID,
			"user_id", meta.UserID,
			"content", msg)

		// Javob — write uchun ALOHIDA timeout
		writeCtx, cancel := context.WithTimeout(ctx, 10*time.Second)
		err := wsjson.Write(writeCtx, conn, map[string]interface{}{
			"echo":    msg,
			"conn_id": meta.ConnID,
			"user_id": meta.UserID,
		})
		cancel()

		if err != nil {
			return fmt.Errorf("write: %w", err)
		}
	}
}

func heartbeatLoop(ctx context.Context, conn *websocket.Conn) error {
	ticker := time.NewTicker(30 * time.Second)
	defer ticker.Stop()

	for {
		select {
		case <-ticker.C:
			// Ping uchun ALOHIDA qisqa timeout
			pingCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
			err := conn.Ping(pingCtx)
			cancel()

			if err != nil {
				return fmt.Errorf("ping: %w", err)
			}

		case <-ctx.Done():
			return ctx.Err()
		}
	}
}

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("/ws", handleWS)

	srv := &http.Server{
		Addr:              ":8080",
		Handler:           mux,
		ReadHeaderTimeout: 10 * time.Second,
	}

	quit := make(chan os.Signal, 1)
	signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)

	go func() {
		logger.Info("server starting", "addr", ":8080")
		if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			logger.Error("server error", "err", err)
			os.Exit(1)
		}
	}()

	<-quit
	logger.Info("shutdown signal received")

	// r.Context() cancel bo'ladi → barcha connCtx'lar ham cancel bo'ladi
	shutdownCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()

	if err := srv.Shutdown(shutdownCtx); err != nil {
		logger.Error("shutdown error", "err", err)
	}
	logger.Info("server stopped")
}
```

### 2.2 — Cancellation Propagation Namoyishi

```go
// cancel_demo/main.go
package main

import (
	"context"
	"fmt"
	"log"
	"net/http"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

// CancellableTask — bekor qilinadigan vazifa
type CancellableTask struct {
	ID     string
	cancel context.CancelFunc
	done   chan struct{}
}

func NewCancellableTask(id string) *CancellableTask {
	return &CancellableTask{
		ID:   id,
		done: make(chan struct{}),
	}
}

type TaskRequest struct {
	Action   string `json:"action"`   // "start", "cancel", "status"
	TaskID   string `json:"task_id"`
	Duration int    `json:"duration"` // soniya
}

type TaskResponse struct {
	TaskID  string `json:"task_id"`
	Status  string `json:"status"`
	Message string `json:"message"`
	Elapsed string `json:"elapsed,omitempty"`
}

func handleCancelDemo(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	connCtx, connCancel := context.WithTimeout(r.Context(), 1*time.Hour)
	defer connCancel()

	// Aktiv vazifalar ro'yxati
	tasks := make(map[string]*CancellableTask)

	log.Printf("Client connected: %s", r.RemoteAddr)

	for {
		var req TaskRequest
		if err := wsjson.Read(connCtx, conn, &req); err != nil {
			if websocket.CloseStatus(err) != -1 {
				return
			}
			log.Printf("Read error: %v", err)
			return
		}

		switch req.Action {

		case "start":
			// Yangi vazifa boshlash
			taskID := fmt.Sprintf("task-%d", time.Now().UnixMilli())

			// Vazifa uchun alohida context — connCtx'dan meros
			taskCtx, taskCancel := context.WithTimeout(connCtx,
				time.Duration(req.Duration)*time.Second)

			task := &CancellableTask{
				ID:     taskID,
				cancel: taskCancel,
				done:   make(chan struct{}),
			}
			tasks[taskID] = task

			// Vazifani background'da ishga tushirish
			go runTask(taskCtx, taskID, req.Duration, conn, task.done)

			sendResponse(connCtx, conn, TaskResponse{
				TaskID:  taskID,
				Status:  "started",
				Message: fmt.Sprintf("Task started, duration: %ds", req.Duration),
			})

		case "cancel":
			// Vazifani bekor qilish
			task, ok := tasks[req.TaskID]
			if !ok {
				sendResponse(connCtx, conn, TaskResponse{
					TaskID:  req.TaskID,
					Status:  "error",
					Message: "task not found",
				})
				continue
			}

			task.cancel() // Context bekor qilish
			delete(tasks, req.TaskID)

			sendResponse(connCtx, conn, TaskResponse{
				TaskID:  req.TaskID,
				Status:  "cancelled",
				Message: "Task cancelled",
			})

		case "cancel_all":
			// Barcha vazifalarni bekor qilish
			for id, task := range tasks {
				task.cancel()
				delete(tasks, id)
			}
			sendResponse(connCtx, conn, TaskResponse{
				Status:  "cancelled_all",
				Message: fmt.Sprintf("All tasks cancelled"),
			})
		}
	}
}

// runTask — uzoq davom etuvchi vazifa simulatsiyasi
func runTask(ctx context.Context, taskID string, duration int, conn *websocket.Conn, done chan struct{}) {
	defer close(done)

	start := time.Now()
	ticker := time.NewTicker(1 * time.Second)
	defer ticker.Stop()

	step := 0

	for {
		select {
		case <-ticker.C:
			step++
			elapsed := time.Since(start).Round(time.Second)

			// Progress yuborish
			writeCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
			wsjson.Write(writeCtx, conn, TaskResponse{
				TaskID:  taskID,
				Status:  "progress",
				Message: fmt.Sprintf("Step %d/%d", step, duration),
				Elapsed: elapsed.String(),
			})
			cancel()

		case <-ctx.Done():
			elapsed := time.Since(start).Round(time.Second)

			// Context bekor qilindi — sababini aniqlash
			var status, message string
			switch ctx.Err() {
			case context.Canceled:
				status = "cancelled"
				message = "Task was cancelled"
			case context.DeadlineExceeded:
				status = "completed"
				message = "Task completed (deadline reached)"
			}

			// Natijani yuborish — YANGI context (eski cancel bo'lgan)
			notifyCtx, cancel := context.WithTimeout(
				context.Background(), 5*time.Second)
			wsjson.Write(notifyCtx, conn, TaskResponse{
				TaskID:  taskID,
				Status:  status,
				Message: message,
				Elapsed: elapsed.String(),
			})
			cancel()
			return
		}
	}
}

func sendResponse(ctx context.Context, conn *websocket.Conn, resp TaskResponse) {
	writeCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
	defer cancel()
	if err := wsjson.Write(writeCtx, conn, resp); err != nil {
		log.Printf("Write error: %v", err)
	}
}

func main() {
	http.HandleFunc("/ws/tasks", handleCancelDemo)
	http.HandleFunc("/", serveHTML)
	log.Println("Cancel demo: http://localhost:8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### 2.3 — Context Timeout Qatlamlari

```go
// timeout_layers/main.go
package main

import (
	"context"
	"fmt"
	"log"
	"net/http"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

// TimeoutConfig — har qatlam uchun timeout
type TimeoutConfig struct {
	// Ulanish darajasi
	ConnLifetime time.Duration // Maksimal ulanish muddati

	// Operatsiya darajasi
	WriteTimeout time.Duration // Yozish timeout
	PingTimeout  time.Duration // Ping timeout

	// DB/Cache so'rovi darajasi (agar handler DB ga murojaat qilsa)
	DBQueryTimeout    time.Duration
	CacheGetTimeout   time.Duration
}

var cfg = TimeoutConfig{
	ConnLifetime:    2 * time.Hour,
	WriteTimeout:    10 * time.Second,
	PingTimeout:     5 * time.Second,
	DBQueryTimeout:  3 * time.Second,
	CacheGetTimeout: 500 * time.Millisecond,
}

// Request — timeout qatlamlarini ko'rsatuvchi xabar
type Request struct {
	Type    string `json:"type"`
	Payload string `json:"payload"`
}

type Response struct {
	Type    string      `json:"type"`
	Data    interface{} `json:"data"`
	Latency string      `json:"latency"`
	Error   string      `json:"error,omitempty"`
}

func handleTimeoutLayers(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	// QATLAM 1: Ulanish muddati
	// r.Context() + 2 soat → ulanish uchun asosiy context
	connCtx, connCancel := context.WithTimeout(r.Context(), cfg.ConnLifetime)
	defer connCancel()

	log.Printf("Connected: %s (deadline: %v)", r.RemoteAddr,
		time.Until(mustDeadline(connCtx)).Round(time.Second))

	for {
		var req Request
		// Read — timeout yo'q (ping bilan nazorat)
		if err := wsjson.Read(connCtx, conn, &req); err != nil {
			if websocket.CloseStatus(err) != -1 {
				return
			}
			log.Printf("Read error: %v", err)
			return
		}

		// Xabarni qayta ishlash
		resp := processWithTimeouts(connCtx, req)

		// QATLAM 2: Write timeout
		writeCtx, writeCancel := context.WithTimeout(connCtx, cfg.WriteTimeout)
		err := wsjson.Write(writeCtx, conn, resp)
		writeCancel()

		if err != nil {
			log.Printf("Write error: %v", err)
			return
		}
	}
}

// processWithTimeouts — har operatsiya o'z timeout'iga ega
func processWithTimeouts(connCtx context.Context, req Request) Response {
	start := time.Now()

	switch req.Type {

	case "db_query":
		// QATLAM 3: DB query timeout
		dbCtx, cancel := context.WithTimeout(connCtx, cfg.DBQueryTimeout)
		defer cancel()

		result, err := simulateDBQuery(dbCtx, req.Payload)
		if err != nil {
			return Response{
				Type:    "error",
				Error:   fmt.Sprintf("DB query: %v", err),
				Latency: time.Since(start).String(),
			}
		}
		return Response{
			Type:    "db_result",
			Data:    result,
			Latency: time.Since(start).String(),
		}

	case "cache_get":
		// QATLAM 3: Cache timeout (DB'dan qisqa!)
		cacheCtx, cancel := context.WithTimeout(connCtx, cfg.CacheGetTimeout)
		defer cancel()

		result, err := simulateCacheGet(cacheCtx, req.Payload)
		if err != nil {
			// Cache miss — DB'dan olish
			dbCtx, dbCancel := context.WithTimeout(connCtx, cfg.DBQueryTimeout)
			defer dbCancel()

			result, err = simulateDBQuery(dbCtx, req.Payload)
			if err != nil {
				return Response{
					Type:    "error",
					Error:   fmt.Sprintf("cache+db: %v", err),
					Latency: time.Since(start).String(),
				}
			}
			return Response{
				Type:    "cache_miss_db_hit",
				Data:    result,
				Latency: time.Since(start).String(),
			}
		}
		return Response{
			Type:    "cache_hit",
			Data:    result,
			Latency: time.Since(start).String(),
		}

	case "slow": // Sekin operatsiya — timeout'ni ko'rsatish uchun
		slowCtx, cancel := context.WithTimeout(connCtx, 2*time.Second)
		defer cancel()

		select {
		case <-time.After(5 * time.Second): // 5 sekund kutadi
			return Response{Type: "slow_result", Data: "done"}
		case <-slowCtx.Done():
			return Response{
				Type:    "error",
				Error:   "operation timed out: " + slowCtx.Err().Error(),
				Latency: time.Since(start).String(),
			}
		}

	default:
		return Response{
			Type:    "echo",
			Data:    req.Payload,
			Latency: time.Since(start).String(),
		}
	}
}

// simulateDBQuery — DB so'rovini simulatsiya qiladi
func simulateDBQuery(ctx context.Context, key string) (interface{}, error) {
	// Simulatsiya: 1.5 sekund kutadi
	select {
	case <-time.After(1500 * time.Millisecond):
		return map[string]string{
			"source": "database",
			"key":    key,
			"value":  "data_" + key,
		}, nil
	case <-ctx.Done():
		return nil, fmt.Errorf("db timeout: %w", ctx.Err())
	}
}

// simulateCacheGet — Cache so'rovini simulatsiya qiladi
func simulateCacheGet(ctx context.Context, key string) (interface{}, error) {
	// Simulatsiya: 200ms kutadi (cache hit 50%)
	delay := 200 * time.Millisecond
	if time.Now().UnixMilli()%2 == 0 {
		delay = 800 * time.Millisecond // Cache miss simulatsiyasi
	}

	select {
	case <-time.After(delay):
		if delay == 200*time.Millisecond {
			return map[string]string{
				"source": "cache",
				"key":    key,
				"value":  "cached_" + key,
			}, nil
		}
		return nil, fmt.Errorf("cache miss")
	case <-ctx.Done():
		return nil, fmt.Errorf("cache timeout: %w", ctx.Err())
	}
}

func mustDeadline(ctx context.Context) time.Time {
	d, ok := ctx.Deadline()
	if !ok {
		return time.Time{}
	}
	return d
}

func main() {
	http.HandleFunc("/ws", handleTimeoutLayers)
	http.HandleFunc("/", serveHTML)
	log.Println("Timeout layers demo: http://localhost:8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### 2.4 — Context Chaining: JWT Auth + Rate Limit

```go
// auth_ctx/main.go
package main

import (
	"context"
	"errors"
	"fmt"
	"log"
	"net/http"
	"sync"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

// --- Context keys ---
type ctxKey string

const (
	ctxUserID    ctxKey = "user_id"
	ctxUserRole  ctxKey = "user_role"
	ctxRateLimit ctxKey = "rate_limit"
)

// --- User ---
type User struct {
	ID   string
	Role string // "admin", "user", "readonly"
}

// --- Rate Limiter ---
type RateLimiter struct {
	mu       sync.Mutex
	counters map[string]int
	resets   map[string]time.Time
	limit    int
	window   time.Duration
}

func NewRateLimiter(limit int, window time.Duration) *RateLimiter {
	return &RateLimiter{
		counters: make(map[string]int),
		resets:   make(map[string]time.Time),
		limit:    limit,
		window:   window,
	}
}

func (rl *RateLimiter) Allow(userID string) bool {
	rl.mu.Lock()
	defer rl.mu.Unlock()

	now := time.Now()
	resetAt, ok := rl.resets[userID]

	if !ok || now.After(resetAt) {
		rl.counters[userID] = 1
		rl.resets[userID] = now.Add(rl.window)
		return true
	}

	rl.counters[userID]++
	return rl.counters[userID] <= rl.limit
}

func (rl *RateLimiter) Remaining(userID string) int {
	rl.mu.Lock()
	defer rl.mu.Unlock()
	remaining := rl.limit - rl.counters[userID]
	if remaining < 0 {
		return 0
	}
	return remaining
}

var (
	rateLimiter = NewRateLimiter(100, time.Minute) // 100 xabar/daqiqa

	// Fake user DB (real hayotda JWT decode yoki DB)
	userDB = map[string]User{
		"token-admin":    {ID: "user-1", Role: "admin"},
		"token-user":     {ID: "user-2", Role: "user"},
		"token-readonly": {ID: "user-3", Role: "readonly"},
	}
)

// validateToken — token'ni tekshiradi va User qaytaradi
func validateToken(token string) (User, error) {
	if token == "" {
		return User{}, errors.New("token required")
	}
	user, ok := userDB[token]
	if !ok {
		return User{}, fmt.Errorf("invalid token: %s", token)
	}
	return user, nil
}

// buildAuthContext — autentifikatsiya ma'lumotlarini context'ga qo'shadi
func buildAuthContext(parent context.Context, user User) context.Context {
	ctx := context.WithValue(parent, ctxUserID, user.ID)
	ctx = context.WithValue(ctx, ctxUserRole, user.Role)
	return ctx
}

// getUserFromCtx — context'dan foydalanuvchi ma'lumotini oladi
func getUserFromCtx(ctx context.Context) (string, string) {
	userID, _ := ctx.Value(ctxUserID).(string)
	userRole, _ := ctx.Value(ctxUserRole).(string)
	return userID, userRole
}

type AuthMessage struct {
	Type    string      `json:"type"`
	Payload interface{} `json:"payload"`
}

func handleAuth(w http.ResponseWriter, r *http.Request) {
	// Token URL'dan yoki header'dan
	token := r.URL.Query().Get("token")
	if token == "" {
		token = r.Header.Get("Authorization")
	}

	// Autentifikatsiya — connection ochilishidan OLDIN
	user, err := validateToken(token)
	if err != nil {
		http.Error(w, "Unauthorized: "+err.Error(), http.StatusUnauthorized)
		return
	}

	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	// Auth ma'lumotlarini context'ga qo'shish
	connCtx, connCancel := context.WithTimeout(r.Context(), 2*time.Hour)
	defer connCancel()

	authCtx := buildAuthContext(connCtx, user)

	log.Printf("Authenticated: user_id=%s role=%s ip=%s",
		user.ID, user.Role, r.RemoteAddr)

	// Welcome
	sendAuthMsg(authCtx, conn, "welcome", map[string]string{
		"user_id": user.ID,
		"role":    user.Role,
		"message": "Connected successfully",
	})

	// Message loop
	for {
		var msg AuthMessage
		if err := wsjson.Read(authCtx, conn, &msg); err != nil {
			if websocket.CloseStatus(err) != -1 {
				return
			}
			log.Printf("Read error: %v", err)
			return
		}

		// Context'dan user ma'lumotini olish
		userID, userRole := getUserFromCtx(authCtx)

		// Rate limit tekshirish
		if !rateLimiter.Allow(userID) {
			conn.Close(websocket.StatusPolicyViolation,
				"rate limit exceeded")
			return
		}

		remaining := rateLimiter.Remaining(userID)
		log.Printf("Message from user=%s role=%s remaining=%d",
			userID, userRole, remaining)

		// Role bo'yicha ruxsat tekshirish
		if err := checkPermission(userRole, msg.Type); err != nil {
			sendAuthMsg(authCtx, conn, "error", map[string]string{
				"message": err.Error(),
				"type":    msg.Type,
			})
			continue
		}

		// Xabarni qayta ishlash
		sendAuthMsg(authCtx, conn, "response", map[string]interface{}{
			"original":  msg,
			"user_id":   userID,
			"role":      userRole,
			"remaining": remaining,
		})
	}
}

func checkPermission(role, msgType string) error {
	permissions := map[string][]string{
		"admin":    {"read", "write", "delete", "admin"},
		"user":     {"read", "write"},
		"readonly": {"read"},
	}

	allowed, ok := permissions[role]
	if !ok {
		return fmt.Errorf("unknown role: %s", role)
	}

	for _, p := range allowed {
		if p == msgType {
			return nil
		}
	}
	return fmt.Errorf("role %q cannot perform %q", role, msgType)
}

func sendAuthMsg(ctx context.Context, conn *websocket.Conn, msgType string, payload interface{}) {
	writeCtx, cancel := context.WithTimeout(ctx, 10*time.Second)
	defer cancel()

	wsjson.Write(writeCtx, conn, AuthMessage{
		Type:    msgType,
		Payload: payload,
	})
}

func main() {
	http.HandleFunc("/ws", handleAuth)
	http.HandleFunc("/", serveHTML)
	log.Println("Auth server: http://localhost:8080")
	log.Println("Try: /ws?token=token-admin")
	log.Println("Try: /ws?token=token-user")
	log.Println("Try: /ws?token=token-readonly")
	log.Fatal(http.ListenAndServe(":8080", nil))
}

func serveHTML(w http.ResponseWriter, r *http.Request) {
	fmt.Fprint(w, authHTML)
}

const authHTML = `<!DOCTYPE html>
<html>
<head>
<title>Context & Auth Demo</title>
<style>
  body { font-family: monospace; background: #111; color: #eee; padding: 20px; }
  select, input { background: #222; color: #eee; border: 1px solid #444; padding: 8px; margin: 4px; }
  button { padding: 8px 16px; background: #4d96ff; color: #eee; border: none; cursor: pointer; margin: 4px; }
  pre { background: #1a1a2e; padding: 12px; max-height: 400px; overflow-y: auto; color: #00ff88; font-size: 12px; }
  .error { color: #ff6b6b; }
</style>
</head>
<body>
<h2>Context, Cancellation & Auth Demo</h2>

<div>
  <label>Token:</label>
  <select id="token">
    <option value="token-admin">Admin (all permissions)</option>
    <option value="token-user">User (read + write)</option>
    <option value="token-readonly">Readonly (read only)</option>
    <option value="invalid-token">Invalid token</option>
  </select>
  <button onclick="connect()">Connect</button>
  <button onclick="disconnect()">Disconnect</button>
</div>

<div style="margin-top:12px">
  <label>Message type:</label>
  <select id="msgtype">
    <option value="read">read</option>
    <option value="write">write</option>
    <option value="delete">delete</option>
    <option value="admin">admin</option>
  </select>
  <input id="payload" value="Hello!" placeholder="Payload" />
  <button onclick="sendMsg()">Send</button>
</div>

<pre id="log">Select a token and connect...</pre>

<script>
  let ws = null;

  function log(msg, isError) {
    const el = document.getElementById('log');
    const time = new Date().toISOString().slice(11, 23);
    const line = '[' + time + '] ' + msg;
    if (isError) el.textContent += '\n[ERROR] ' + line;
    else el.textContent += '\n' + line;
    el.scrollTop = el.scrollHeight;
  }

  function connect() {
    const token = document.getElementById('token').value;
    const url = 'ws://localhost:8080/ws?token=' + token;
    log('Connecting with token: ' + token);

    ws = new WebSocket(url);
    ws.onopen = () => log('Connected!');
    ws.onmessage = (e) => {
      const d = JSON.parse(e.data);
      if (d.type === 'error') log('Response: ' + JSON.stringify(d), true);
      else log('Response: ' + JSON.stringify(d.payload).slice(0, 100));
    };
    ws.onclose = (e) => log('Closed: code=' + e.code + ' reason=' + e.reason);
    ws.onerror = () => log('Connection error (check token?)', true);
  }

  function disconnect() {
    if (ws) ws.close(1000, 'user disconnect');
  }

  function sendMsg() {
    if (!ws || ws.readyState !== WebSocket.OPEN) {
      log('Not connected!', true);
      return;
    }
    const type = document.getElementById('msgtype').value;
    const payload = document.getElementById('payload').value;
    ws.send(JSON.stringify({ type, payload }));
    log('Sent: type=' + type + ' payload=' + payload);
  }
</script>
</body>
</html>`
```

---

## 🔍 3. Kodni Tahlil qilish

### Context hierarchy:

```go
// 1. r.Context() — HTTP server boshqaradi
//    Server shutdown → bu cancel bo'ladi

// 2. connCtx — ulanish muddati
connCtx, connCancel := context.WithTimeout(r.Context(), 30*time.Minute)
defer connCancel()
// r.Context() cancel → connCtx ham cancel
// 30 min o'tsa → connCtx cancel (r.Context() ta'sirlanmaydi)

// 3. authCtx — ma'lumot qo'shilgan
authCtx := context.WithValue(connCtx, ctxUserID, user.ID)
// authCtx cancel → faqat bu context cancel (bolalar ham)
// connCtx o'zgarmaydi

// 4. writeCtx — operatsiya darajasi
writeCtx, cancel := context.WithTimeout(authCtx, 10*time.Second)
defer cancel()
// authCtx cancel → writeCtx ham cancel
// 10 sec o'tsa → faqat writeCtx cancel
```

### Noto'g'ri context ishlatishni aniqlash:

```go
// XATO 1: context.Background() bilan write
// (shutdown bo'lganda bu goroutine to'xtamaydi)
writeCtx := context.Background() // OTA YO'Q!

// XATO 2: context.WithTimeout olish, lekin cancel'ni chaqirmaslik
writeCtx, _ := context.WithTimeout(ctx, 10*time.Second) // LEAK!
// Yechim:
writeCtx, cancel := context.WithTimeout(ctx, 10*time.Second)
defer cancel() // DOIM!
```

### `ctx.Err()` dan sabab aniqlash:

```go
case <-ctx.Done():
    switch ctx.Err() {
    case context.Canceled:
        // cancel() chaqirildi — intentional
        log.Println("Intentionally cancelled")
    case context.DeadlineExceeded:
        // Timeout bo'ldi
        log.Println("Timed out")
    }
```

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: Context leak — cancel() chaqirmaslik
```go
// XATO — cancel hech qachon chaqirilmaydi → goroutine leak
func handleWS(w http.ResponseWriter, r *http.Request) {
    ctx, _ := context.WithTimeout(r.Context(), 30*time.Minute)
    // cancel unutildi!
    serveConn(ctx, conn)
}

// TO'G'RI
func handleWS(w http.ResponseWriter, r *http.Request) {
    ctx, cancel := context.WithTimeout(r.Context(), 30*time.Minute)
    defer cancel() // DOIM defer!
    serveConn(ctx, conn)
}
```

### Xato 2: Cancel bo'lgan context'dan yangi timeout yaratish
```go
// XATO — connCtx allaqachon cancel bo'lgan
case <-ctx.Done():
    // Bu context cancel, lekin biz javob yuborishimiz kerak
    notifyCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
    // ctx cancel bo'lgan → notifyCtx ham darhol cancel!
    wsjson.Write(notifyCtx, conn, finalMsg) // Ishlamaydi!

// TO'G'RI — yangi mustaqil context
case <-ctx.Done():
    notifyCtx, cancel := context.WithTimeout(
        context.Background(), // OTA — yangi, cancel bo'lmagan
        5*time.Second,
    )
    defer cancel()
    wsjson.Write(notifyCtx, conn, finalMsg) // Ishlaydi!
```

### Xato 3: context.WithValue ga noto'g'ri key
```go
// XATO — string key → boshqa paket bilan to'qnashuv!
ctx = context.WithValue(ctx, "user_id", "42") // string key

// TO'G'RI — o'z paketi uchun alohida tip
type myKey string
const keyUserID myKey = "user_id"
ctx = context.WithValue(ctx, keyUserID, "42")
```

### Xato 4: Context'ga katta obyekt saqlash
```go
// XATO — katta struct context'da
type BigConfig struct {
    // 50 ta field...
}
ctx = context.WithValue(ctx, keyConfig, BigConfig{...})
// Har yerda copy qilinadi → GC bosimi

// TO'G'RI — faqat kichik, kerakli ma'lumot
ctx = context.WithValue(ctx, keyUserID, user.ID)   // string
ctx = context.WithValue(ctx, keyUserRole, user.Role) // string
// Katta config → funksiya parametri orqali uzating
```

### Xato 5: Read uchun timeout qo'yish
```go
// XATO — Read uchun timeout → idle foydalanuvchilar uziladi
readCtx, cancel := context.WithTimeout(ctx, 30*time.Second)
wsjson.Read(readCtx, conn, &msg)
// 30 sekund xabar yubormagan user uziladi!

// TO'G'RI — Read timeout yo'q + Ping/Pong bilan tekshirish
wsjson.Read(ctx, conn, &msg) // timeout yo'q
// Heartbeat goroutine: conn.Ping() — tirikligini tekshiradi
```

---

## 🧪 5. Mashqlar (Tasks)

**Mashq 1 — Oson:**
`enrichContext` funksiyasini kengaytiring: `ConnTime` ga qo'shimcha `UserAgent` va `AcceptLanguage` headerlarini qo'shing. `getConnMeta` da ularni olish.

**Mashq 2 — O'rta:**
`RateLimiter` ga `GetStats(userID)` metod qo'shing:
```go
type RateStats struct {
    UserID    string
    Used      int
    Remaining int
    ResetsAt  time.Time
}
```
Har xabar javobida bu statistikani ham yuboring.

**Mashq 3 — O'rta:**
`handleCancelDemo` ga vazifalar soni limitini qo'shing: bir foydalanuvchi bir vaqtda max 5 ta vazifa ishga tushira olsin. Ortiqcha vazifa so'ralganda:
```json
{"status": "error", "message": "max 5 concurrent tasks"}
```

**Mashq 4 — Qiyin:**
`context.WithDeadline` ishlatib, kunlik limit yozing:
```go
// Har kun 00:00 da limit yangilanadi
func nextMidnight() time.Time { ... }
dailyCtx, _ := context.WithDeadline(ctx, nextMidnight())
```
Bu context expire bo'lganda foydalanuvchiga "daily limit reached" xabari yuborilsin.

**Mashq 5 — Qiyin:**
`simulateDBQuery` ni haqiqiy PostgreSQL bilan almashtiring. Context cancel bo'lganda DB query ham to'xtashiga ishonch hosil qiling:
```go
row := db.QueryRowContext(ctx, "SELECT ...", args...)
```

---

## 🚀 6. Mini Project: Multi-User Task Runner

**Vazifa:** Foydalanuvchilar uzoq davom etadigan vazifalar (report generation, data export, ML model training) ishga tushiradi, kuzatadi va bekor qiladi.

```
User A: start task_1 (5 min) ─────────────────────────────► done
User A: start task_2 (2 min) ──────────► done
User A: cancel task_1        ───────────────────────────────X

User B: start task_3 (3 min) ────────────────────► done

Server restart signal:
  → Barcha aktiv tasklar "interrupted" status oladi
  → Client reconnect qilib status so'raydi
```

```go
// task_runner/main.go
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

type TaskStatus string

const (
	StatusPending     TaskStatus = "pending"
	StatusRunning     TaskStatus = "running"
	StatusCompleted   TaskStatus = "completed"
	StatusCancelled   TaskStatus = "cancelled"
	StatusInterrupted TaskStatus = "interrupted"
	StatusFailed      TaskStatus = "failed"
)

type Task struct {
	ID        string
	UserID    string
	Type      string
	Status    TaskStatus
	Progress  int
	CreatedAt time.Time
	UpdatedAt time.Time
	cancel    context.CancelFunc
}

type TaskStore struct {
	mu    sync.RWMutex
	tasks map[string]*Task
}

func NewTaskStore() *TaskStore {
	return &TaskStore{tasks: make(map[string]*Task)}
}

func (ts *TaskStore) Create(task *Task) {
	ts.mu.Lock()
	defer ts.mu.Unlock()
	ts.tasks[task.ID] = task
}

func (ts *TaskStore) Get(id string) (*Task, bool) {
	ts.mu.RLock()
	defer ts.mu.RUnlock()
	t, ok := ts.tasks[id]
	return t, ok
}

func (ts *TaskStore) UserTasks(userID string) []*Task {
	ts.mu.RLock()
	defer ts.mu.RUnlock()
	var result []*Task
	for _, t := range ts.tasks {
		if t.UserID == userID {
			result = append(result, t)
		}
	}
	return result
}

func (ts *TaskStore) InterruptAll() {
	ts.mu.Lock()
	defer ts.mu.Unlock()
	for _, t := range ts.tasks {
		if t.Status == StatusRunning {
			t.Status = StatusInterrupted
			if t.cancel != nil {
				t.cancel()
			}
		}
	}
}

var taskStore = NewTaskStore()

type WsMessage struct {
	Action string                 `json:"action"`
	Data   map[string]interface{} `json:"data"`
}

func handleTaskRunner(w http.ResponseWriter, r *http.Request) {
	userID := r.URL.Query().Get("user_id")
	if userID == "" {
		http.Error(w, "user_id required", http.StatusBadRequest)
		return
	}

	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	connCtx, connCancel := context.WithTimeout(r.Context(), 2*time.Hour)
	defer connCancel()

	// Uzilishda barcha running task'larni interrupted qil
	defer func() {
		for _, t := range taskStore.UserTasks(userID) {
			if t.Status == StatusRunning && t.cancel != nil {
				t.Status = StatusInterrupted
				t.cancel()
			}
		}
	}()

	// Dastlabki holat — mavjud task'lar
	userTasks := taskStore.UserTasks(userID)
	sendMsg(connCtx, conn, "initial_tasks", map[string]interface{}{
		"tasks": userTasks,
	})

	for {
		var msg WsMessage
		if err := wsjson.Read(connCtx, conn, &msg); err != nil {
			if websocket.CloseStatus(err) != -1 {
				return
			}
			return
		}

		switch msg.Action {
		case "start_task":
			taskType, _ := msg.Data["type"].(string)
			durationF, _ := msg.Data["duration"].(float64)
			duration := int(durationF)
			if duration <= 0 {
				duration = 10
			}

			taskID := fmt.Sprintf("task-%d", time.Now().UnixMilli())

			taskCtx, taskCancel := context.WithTimeout(connCtx,
				time.Duration(duration)*time.Second)

			task := &Task{
				ID:        taskID,
				UserID:    userID,
				Type:      taskType,
				Status:    StatusRunning,
				CreatedAt: time.Now(),
				UpdatedAt: time.Now(),
				cancel:    taskCancel,
			}
			taskStore.Create(task)

			go func() {
				runTaskWithProgress(taskCtx, task, conn, connCtx, duration)
				taskCancel()
			}()

			sendMsg(connCtx, conn, "task_started", map[string]interface{}{
				"task_id": taskID,
				"type":    taskType,
				"duration": duration,
			})

		case "cancel_task":
			taskID, _ := msg.Data["task_id"].(string)
			task, ok := taskStore.Get(taskID)
			if !ok || task.UserID != userID {
				sendMsg(connCtx, conn, "error", map[string]interface{}{
					"message": "task not found",
				})
				continue
			}

			task.Status = StatusCancelled
			if task.cancel != nil {
				task.cancel()
			}

			sendMsg(connCtx, conn, "task_cancelled", map[string]interface{}{
				"task_id": taskID,
			})

		case "list_tasks":
			sendMsg(connCtx, conn, "task_list", map[string]interface{}{
				"tasks": taskStore.UserTasks(userID),
			})
		}
	}
}

func runTaskWithProgress(
	taskCtx context.Context,
	task *Task,
	conn *websocket.Conn,
	connCtx context.Context,
	duration int,
) {
	ticker := time.NewTicker(time.Second)
	defer ticker.Stop()

	step := 0
	for {
		select {
		case <-ticker.C:
			step++
			task.Progress = step * 100 / duration
			task.UpdatedAt = time.Now()

			writeCtx, cancel := context.WithTimeout(connCtx, 5*time.Second)
			wsjson.Write(writeCtx, conn, WsMessage{
				Action: "task_progress",
				Data: map[string]interface{}{
					"task_id":  task.ID,
					"progress": task.Progress,
					"step":     step,
					"total":    duration,
				},
			})
			cancel()

		case <-taskCtx.Done():
			if task.Status == StatusRunning {
				task.Status = StatusCompleted
				task.Progress = 100
			}
			task.UpdatedAt = time.Now()

			finalCtx, cancel := context.WithTimeout(connCtx, 5*time.Second)
			wsjson.Write(finalCtx, conn, WsMessage{
				Action: "task_finished",
				Data: map[string]interface{}{
					"task_id": task.ID,
					"status":  task.Status,
					"reason":  taskCtx.Err().Error(),
				},
			})
			cancel()
			return
		}
	}
}

func sendMsg(ctx context.Context, conn *websocket.Conn, action string, data map[string]interface{}) {
	writeCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
	defer cancel()
	wsjson.Write(writeCtx, conn, WsMessage{Action: action, Data: data})
}

func main() {
	http.HandleFunc("/ws/tasks", handleTaskRunner)
	log.Println("Task runner: ws://localhost:8080/ws/tasks?user_id=user1")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

---

---

# 🔁 Prompt 2 — Senior Engineer Tahlili

## 🏭 Production-Ready Yaxshilanishlar

```go
// 1. Context cause (Go 1.21+) — cancel sababini saqlash
ctx, cancel := context.WithCancelCause(parent)

// Sababli bekor qilish:
cancel(fmt.Errorf("rate limit exceeded for user %s", userID))

// Sababni o'qish:
if err := context.Cause(ctx); err != nil {
    log.Printf("Cancelled because: %v", err)
}

// 2. Context propagation test
func TestContextPropagation(t *testing.T) {
    parent, cancel := context.WithCancel(context.Background())

    child, childCancel := context.WithTimeout(parent, time.Minute)
    defer childCancel()

    // Parent cancel → child ham cancel bo'lishi kerak
    cancel()

    select {
    case <-child.Done():
        // To'g'ri!
    case <-time.After(time.Second):
        t.Fatal("child context not cancelled after parent cancel")
    }
}

// 3. Context'da tracing
import "go.opentelemetry.io/otel/trace"

func enrichWithTrace(ctx context.Context, r *http.Request) context.Context {
    // HTTP headerdan trace ID olish
    traceID := r.Header.Get("X-Trace-ID")
    if traceID == "" {
        traceID = generateTraceID()
    }
    return context.WithValue(ctx, ctxTraceID, traceID)
}

// Har log'da trace ID:
traceID, _ := ctx.Value(ctxTraceID).(string)
logger.Info("event", "trace_id", traceID, ...)
```

---

## 🔬 Internal Flow — Context Cancellation Zanjiri

```
Scenario: Server restart signali

1. os.Signal → srv.Shutdown(ctx)

2. http.Server.Shutdown():
   Yangi request qabul qilmaydi
   Mavjud request context'larini cancel qiladi:
   r.Context() → CANCELLED

3. Handler'dagi:
   connCtx parent = r.Context()
   r.Context() cancel → connCtx ham cancel → ctx.Done() signal

4. readLoop():
   wsjson.Read(connCtx, conn, &msg)
   connCtx.Done() → Read return qiladi → error: context canceled

5. heartbeatLoop():
   select { case <-connCtx.Done(): return ctx.Err() }
   → goroutine tugaydi

6. errc <- err → select case <-errc: → CloseNow()

7. Handler return qiladi → http.Server.Shutdown() muvaffaqiyatli tugaydi

Vaqt: ~few milliseconds per connection
```

---

## 💣 100,000 Concurrent Connection'da Nima Sinadi?

### Context memory overhead:
```
Har context.WithValue → yangi struct:
  {
      parent  Context    // pointer: 8 bytes
      key     interface{} // 16 bytes
      val     interface{} // 16 bytes
  }
  = 40 bytes per WithValue call

Har connection:
  WithTimeout:  ~64 bytes + timer: 80 bytes
  WithValue ×4: 4 × 40 = 160 bytes
  Jami: ~300 bytes per connection

100k × 300 bytes = 30 MB — bu yaxshi, muammo emas

Lekin:
  Har write uchun WithTimeout:
  sekundiga 1M xabar × 144 bytes = 144 MB/s allocation
  → GC bosimi katta!

  Yechim: Context pool (rare, faqat extreme holatda)
  yoki write timeout'ni kamroq ishlatish
```

### Timer leak — cancel() chaqirmaslik:
```
context.WithTimeout() ichida:
  time.AfterFunc(deadline, cancel) — goroutine!

Agar cancel() chaqirilmasa:
  Timer goroutine → timeout bo'lguncha yashaydi
  100k conn × 10s write timeout = 100k timer goroutine!

Yechim: DOIM defer cancel()
  Lint tool: github.com/timakin/bodyclose kabi context leak detector
  go vet also detects some cases
```

### Context tree juda chuqur:
```
r.Context() (depth 0)
→ WithTimeout 30min (depth 1)
→ WithValue user_id (depth 2)
→ WithValue role (depth 3)
→ WithValue conn_id (depth 4)
→ WithTimeout 10s write (depth 5)

ctx.Value(key) — LINEAR SEARCH! O(depth)
depth=5 → 5 pointer chase

100k conn, sekundiga 1M xabar, har xabarda 3 WithValue:
= 3M × 5 = 15M pointer dereference per second
→ CPU cache miss

Yechim: ConnMetadata struct — barcha ma'lumotni bitta joyda
type ConnMeta struct {
    UserID, Role, ConnID, TraceID string
}
ctx = context.WithValue(ctx, ctxMeta, &ConnMeta{...})
// Faqat bitta WithValue, bitta lookup
meta := ctx.Value(ctxMeta).(*ConnMeta)
```

---

## 🏗️ Harder Real-World Project: Distributed Job Queue

**Vazifa:** Bir necha server node'larda ishlaydi. Foydalanuvchi WebSocket orqali job yuboradi, istalgan node qayta ishlaydi, natija original clientga qaytadi.

```
[Client] ──WS──► [Node 1] ──► [Redis Queue] ◄── [Node 2]
                     │                               │
                     └── job result ──► [Redis PubSub] ──► [Node 1] ──► [Client]
```

**Muammo:** Client Node 1 ga ulangan, job Node 2 da qayta ishlangan. Natija qanday Node 1 ga yetadi?

**Yechim:** Redis Pub/Sub — Node 2 natijani `conn_id` kanaliga publish qiladi. Node 1 o'sha kanalga subscribe, natijani clientga forward qiladi.

**Context roli:**
```go
// Job uchun context
jobCtx, jobCancel := context.WithTimeout(
    context.Background(), // Ulanishdan mustaqil!
    5*time.Minute,
)
// Client uzilsa ham — job davom etadi
// Natija tayyor bo'lganda → Redis orqali deliver

// Agar client reconnect qilsa → job natijasini Redis'dan oladi
```

Bu loyihani Lesson 12-13 (Redis + Scaling) da qurasiz.

---

## 🧠 Senior Insight

### Productionda qayerda ishlatiladi?

**Google gRPC:** Har stream uchun `context.Context` — timeout va cancellation. Client disconnect bo'lsa → server tomonidagi goroutine ham to'xtaydi. Bu Go context'ning eng yaxshi use case'laridan biri.

**Kubernetes:** Har pod lifecycle context bilan boshqariladi. `SIGTERM` → context cancel → barcha goroutine'lar graceful shutdown. `kubectl delete pod` → context.WithTimeout(30s) → agar 30 sekund ichida to'xtamasa → `SIGKILL`.

### Katta systemlarda eng ko'p uchraydigan xatolar:

```
1. "context canceled" xatosini log qilish:
   → Shutdown vaqtida barcha xatolar "context canceled"
   → Alert sistemasi spam qiladi
   → Yechim: ctx.Err() == context.Canceled → DEBUG level
              ctx.Err() == context.DeadlineExceeded → WARN level
              Boshqa xatolar → ERROR level

2. Long-running job'lar uchun conn context ishlatish:
   → Client uzilsa → job ham to'xtaydi
   → Yechim: job uchun alohida context
     jobCtx, cancel := context.WithTimeout(context.Background(), 10*time.Minute)

3. context.WithValue'dan o'tmaydigan ma'lumot:
   → ctx = context.WithValue(ctx, key, &MyStruct{})
   → Goroutine ichida: v := ctx.Value(key).(*MyStruct)
   → v'ni o'zgartirish → THREAD UNSAFE!
   → Yechim: ctx'da faqat immutable (o'zgarmas) ma'lumot

4. Context leak monitoring yo'q:
   → Sekin leak → haftalar o'tgach muammo
   → Yechim: runtime.NumGoroutine() monitoring
              Prometheus: go_goroutines gauge
              Alert: > baseline + 20%
```

### Oltin qoida:
> **"Context — bu Go'dagi 'please stop' tugmasi. Har goroutine bu tugmani tinglashi kerak. Tinglamas goroutine — bu ishchi bo'lib ketgan va hech kim to'xtatib bo'lmaydigan mashina. Yaxshi kod — har goroutine ctx.Done() ni kuzatadi."**

---

*Keyingi dars: **Lesson 8 — Goroutine per Connection (Afzallik va Kamchiliklar)**

*Davom etish uchun: **NEXT** yozing*
