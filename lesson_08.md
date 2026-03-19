# 📘 Lesson 8: Goroutine per Connection (Afzallik va Kamchiliklar)

> **Bosqich 2 — Core Engineering** | Daraja: Senior
> Paket: `github.com/coder/websocket`

---

## 🧠 1. Tushuncha (Concept)

### Goroutine per Connection nima?

Har WebSocket ulanishi uchun bitta (yoki ikkita) goroutine ajratish — bu Go'dagi eng keng tarqalgan pattern. Oddiy, tushunarli, lekin katta yuklamada muammolar chiqaradi.

```
Pattern 1: Bitta goroutine
  conn → goroutine (read + write mixed)
  Muammo: Write race condition!

Pattern 2: Ikki goroutine (ReadPump + WritePump)
  conn → goroutine 1 (faqat read)
       → goroutine 2 (faqat write, channel orqali)
  Bu — standart yaxshi pattern

Pattern 3: Worker Pool
  conn → channel → worker pool (N goroutine)
  Goroutine soni cheklangan
  Katta yuklamada yaxshi
```

---

### Go Goroutine — Ichkaridan

```
OS Thread vs Goroutine:

OS Thread:
  Stack: 1-8 MB (fixed)
  Yaratish: ~10μs (kernel syscall)
  Context switch: ~1-10μs
  Max soni: ~10,000 (OS limit)

Go Goroutine:
  Stack: 2-8 KB (boshlang'ich, o'sadi)
  Yaratish: ~0.3μs (runtime, kernel yo'q)
  Context switch: ~0.1μs (userspace)
  Max soni: Millionlar (RAM borcha)

Go Runtime Scheduler (M:N model):
  M goroutine → N OS thread
  GOMAXPROCS = CPU core soni = N (default)

  ┌─────────────────────────────────┐
  │  Goroutine Pool (M goroutines)  │
  │  G1 G2 G3 G4 G5 G6 ... G1000  │
  └──────────┬──────────────────────┘
             │ Scheduler
  ┌──────────▼──────────────────────┐
  │  OS Thread Pool (N threads)     │
  │  T1    T2    T3    T4           │
  └──────────┬──────────────────────┘
             │
  ┌──────────▼──────────────────────┐
  │  CPU Cores                      │
  │  C1    C2    C3    C4           │
  └─────────────────────────────────┘
```

---

### Goroutine per Connection — Muammolar

```
10,000 connection × 2 goroutine = 20,000 goroutine
  → Stack: 20,000 × 8 KB = 160 MB (yaxshi)

100,000 connection × 2 goroutine = 200,000 goroutine
  → Stack: 200,000 × 8 KB = 1.6 GB (og'ir)
  → Scheduler: 200,000 goroutine → N thread → thrashing
  → GC pause: ko'p ob'ekt → uzoqroq pause

1,000,000 connection × 2 goroutine = 2,000,000 goroutine
  → Stack: 2M × 8 KB = 16 GB — IMKONSIZ!
  → Yechim: Worker Pool yoki Event-Driven model
```

---

### Goroutine Scheduler — Blocking Problem

```
Muammo: ReadPump goroutine'i ko'pincha BLOCKED

conn.Read() chaqirildi → xabar yo'q → goroutine sleep
Go runtime: bu goroutine'ni OS thread'dan ajratadi
Boshqa goroutine ish qiladi

Lekin:
100k goroutine, hammasi blocked → scheduler work stealing
→ Context switch overhead oshadi
→ Latency yomonlashadi

Yechim: epoll-based multiplexing
100k connection → bitta goroutine'da kuzatish (event-driven)
Xabar kelganda → event → process
```

---

### Worker Pool Pattern

```
Goroutine per Connection:
  10k conn → 20k goroutine (blocked, resurs isrof)

Worker Pool:
  10k conn → 10k channel → 100 worker goroutine
  Worker: kanal → xabar → qayta ishlash → javob

  Afzalligi:
  - Goroutine soni cheklangan
  - CPU utilization yaxshi
  - Memory predictable

  Kamchiligi:
  - Murakkab kod
  - Connection-specific state saqlash qiyin
```

---

### Goroutine Leak — Katta Xavf

```
Goroutine leak — goroutine hech qachon tugamaydigan holat:

Sabablari:
1. Channel'dan o'qish — yuboruvchi yo'q
2. Channel'ga yozish — o'quvchi yo'q
3. ctx.Done() tinglomaslik
4. Infinite loop + break yo'q

Natija:
  Har yangi ulanish → yangi goroutine
  Eski goroutine'lar esa hech qachon o'lmaydi
  Vaqt o'tishi bilan: memory to'ladi → OOM
```

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### 2.1 — Goroutine Monitoring Server

```go
// goroutine_monitor/main.go
package main

import (
	"context"
	"fmt"
	"log"
	"net/http"
	"runtime"
	"sync/atomic"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

// GoroutineStats — goroutine statistikasi
type GoroutineStats struct {
	Total       int    `json:"total_goroutines"`
	Connections int64  `json:"active_connections"`
	MemAllocMB  uint64 `json:"mem_alloc_mb"`
	HeapObjects uint64 `json:"heap_objects"`
	GCPauseMs   float64 `json:"last_gc_pause_ms"`
	Timestamp   string `json:"timestamp"`
}

var activeConns int64

func collectStats() GoroutineStats {
	var m runtime.MemStats
	runtime.ReadMemStats(&m)

	lastGCPause := float64(m.PauseNs[(m.NumGC+255)%256]) / 1e6

	return GoroutineStats{
		Total:       runtime.NumGoroutine(),
		Connections: atomic.LoadInt64(&activeConns),
		MemAllocMB:  m.Alloc / 1024 / 1024,
		HeapObjects: m.HeapObjects,
		GCPauseMs:   lastGCPause,
		Timestamp:   time.Now().Format(time.RFC3339Nano),
	}
}

// Pattern 1: Bitta goroutine (noto'g'ri — race condition xavfi)
func handleSingleGoroutine(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()
	atomic.AddInt64(&activeConns, 1)
	defer atomic.AddInt64(&activeConns, -1)

	ctx, cancel := context.WithTimeout(r.Context(), 30*time.Minute)
	defer cancel()

	// BIR goroutine: read ham, write ham — race condition xavfi!
	// Agar ikki xil joydan conn.Write chaqirilsa — panic!
	for {
		var msg map[string]interface{}
		if err := wsjson.Read(ctx, conn, &msg); err != nil {
			return
		}
		// Bu yerdagi Write — xavfsiz (faqat bir read loop'da)
		// Lekin heartbeat ham yozsa → RACE!
		wsjson.Write(ctx, conn, map[string]interface{}{
			"pattern": "single-goroutine",
			"echo":    msg,
		})
	}
}

// Pattern 2: ReadPump + WritePump (to'g'ri pattern)
func handleTwoGoroutines(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()
	atomic.AddInt64(&activeConns, 1)
	defer atomic.AddInt64(&activeConns, -1)

	ctx, cancel := context.WithTimeout(r.Context(), 30*time.Minute)
	defer cancel()

	send := make(chan interface{}, 64)
	errc := make(chan error, 2)

	// Goroutine 1: faqat write
	go func() {
		for {
			select {
			case msg, ok := <-send:
				if !ok {
					errc <- fmt.Errorf("send closed")
					return
				}
				writeCtx, wcancel := context.WithTimeout(ctx, 10*time.Second)
				err := wsjson.Write(writeCtx, conn, msg)
				wcancel()
				if err != nil {
					errc <- err
					return
				}
			case <-ctx.Done():
				errc <- ctx.Err()
				return
			}
		}
	}()

	// Goroutine 2 (main): faqat read
	go func() {
		for {
			var msg map[string]interface{}
			if err := wsjson.Read(ctx, conn, &msg); err != nil {
				errc <- err
				return
			}
			select {
			case send <- map[string]interface{}{
				"pattern": "two-goroutines",
				"echo":    msg,
			}:
			default:
				log.Printf("send buffer full")
			}
		}
	}()

	<-errc
	close(send)
}

// Pattern 3: Worker Pool
type WorkerPool struct {
	jobs    chan Job
	workers int
}

type Job struct {
	Conn    *websocket.Conn
	Ctx     context.Context
	Message map[string]interface{}
	Send    chan interface{}
}

func NewWorkerPool(workers int) *WorkerPool {
	pool := &WorkerPool{
		jobs:    make(chan Job, 1000),
		workers: workers,
	}
	for i := 0; i < workers; i++ {
		go pool.worker(i)
	}
	return pool
}

func (wp *WorkerPool) worker(id int) {
	for job := range wp.jobs {
		// Xabarni qayta ishlash
		result := map[string]interface{}{
			"pattern":   "worker-pool",
			"worker_id": id,
			"echo":      job.Message,
			"processed": time.Now().Format(time.RFC3339Nano),
		}

		select {
		case job.Send <- result:
		default:
			log.Printf("worker %d: send buffer full", id)
		}
	}
}

func (wp *WorkerPool) Submit(job Job) bool {
	select {
	case wp.jobs <- job:
		return true
	default:
		return false // Pool band
	}
}

var pool = NewWorkerPool(50) // 50 worker goroutine

func handleWorkerPool(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()
	atomic.AddInt64(&activeConns, 1)
	defer atomic.AddInt64(&activeConns, -1)

	ctx, cancel := context.WithTimeout(r.Context(), 30*time.Minute)
	defer cancel()

	send := make(chan interface{}, 64)
	errc := make(chan error, 2)

	// Faqat write goroutine
	go func() {
		for {
			select {
			case msg, ok := <-send:
				if !ok {
					errc <- nil
					return
				}
				writeCtx, wcancel := context.WithTimeout(ctx, 10*time.Second)
				err := wsjson.Write(writeCtx, conn, msg)
				wcancel()
				if err != nil {
					errc <- err
					return
				}
			case <-ctx.Done():
				errc <- ctx.Err()
				return
			}
		}
	}()

	// Read loop — worker pool'ga job yuboradi
	go func() {
		for {
			var msg map[string]interface{}
			if err := wsjson.Read(ctx, conn, &msg); err != nil {
				errc <- err
				return
			}

			submitted := pool.Submit(Job{
				Conn:    conn,
				Ctx:     ctx,
				Message: msg,
				Send:    send,
			})
			if !submitted {
				send <- map[string]interface{}{
					"error": "server overloaded, try again later",
				}
			}
		}
	}()

	<-errc
	close(send)
}

// Stats endpoint — goroutine count real-time
func handleStatsWS(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	ctx, cancel := context.WithTimeout(r.Context(), 1*time.Hour)
	defer cancel()

	ticker := time.NewTicker(500 * time.Millisecond)
	defer ticker.Stop()

	for {
		select {
		case <-ticker.C:
			stats := collectStats()
			writeCtx, wcancel := context.WithTimeout(ctx, 3*time.Second)
			err := wsjson.Write(writeCtx, conn, stats)
			wcancel()
			if err != nil {
				return
			}
		case <-ctx.Done():
			return
		}
	}
}

func main() {
	http.HandleFunc("/ws/single", handleSingleGoroutine)
	http.HandleFunc("/ws/two", handleTwoGoroutines)
	http.HandleFunc("/ws/pool", handleWorkerPool)
	http.HandleFunc("/ws/stats", handleStatsWS)
	http.HandleFunc("/", serveHTML)

	log.Println("Goroutine patterns server: http://localhost:8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### 2.2 — Goroutine Leak Detector

```go
// leak_detector/main.go
package main

import (
	"context"
	"fmt"
	"log"
	"net/http"
	"runtime"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

// leakyHandler — goroutine leak misoli (INTENTIONALLY WRONG)
func leakyHandler(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	// defer conn.CloseNow() — UNUTILDI!

	ctx := context.Background() // r.Context() emas! Hech qachon cancel bo'lmaydi

	// Bu goroutine hech qachon to'xtamaydi:
	// 1. conn.CloseNow() yo'q
	// 2. ctx hech qachon cancel bo'lmaydi
	// 3. Loop tugamaydi
	go func() {
		for {
			var msg interface{}
			if err := wsjson.Read(ctx, conn, &msg); err != nil {
				// Xato bo'lsa ham davom etadi... (XATO)
				log.Printf("leaky goroutine error: %v", err)
				time.Sleep(time.Second)
				continue // LEAK: goroutine hech qachon o'lmaydi!
			}
		}
	}()
}

// fixedHandler — to'g'ri versiya
func fixedHandler(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow() // Goroutine tugaganda ALBATTA yopiladi

	ctx, cancel := context.WithTimeout(r.Context(), 30*time.Minute)
	defer cancel()

	for {
		var msg interface{}
		if err := wsjson.Read(ctx, conn, &msg); err != nil {
			// Xato → loop'dan chiqish → goroutine tugaydi
			if websocket.CloseStatus(err) != -1 {
				log.Printf("client closed normally")
			} else {
				log.Printf("read error: %v", err)
			}
			return // GOROUTINE TUGAYDI
		}
		wsjson.Write(ctx, conn, msg)
	}
}

// GoroutineSnapshot — goroutine stack'larini oladi
func goroutineSnapshot() string {
	buf := make([]byte, 1<<20) // 1 MB buffer
	n := runtime.Stack(buf, true)
	return string(buf[:n])
}

// handleSnapshot — goroutine stack dump
func handleSnapshot(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "text/plain")
	fmt.Fprint(w, goroutineSnapshot())
}

// handleLeakDemo — leak va fix ni solishtirish
func handleLeakDemo(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	ctx, cancel := context.WithTimeout(r.Context(), 1*time.Minute)
	defer cancel()

	ticker := time.NewTicker(2 * time.Second)
	defer ticker.Stop()

	baseline := runtime.NumGoroutine()

	for {
		select {
		case <-ticker.C:
			current := runtime.NumGoroutine()
			diff := current - baseline

			var m runtime.MemStats
			runtime.ReadMemStats(&m)

			writeCtx, wcancel := context.WithTimeout(ctx, 5*time.Second)
			wsjson.Write(writeCtx, conn, map[string]interface{}{
				"baseline_goroutines": baseline,
				"current_goroutines":  current,
				"leaked_goroutines":   diff,
				"heap_mb":             m.HeapAlloc / 1024 / 1024,
				"heap_objects":        m.HeapObjects,
				"time":                time.Now().Format(time.RFC3339),
			})
			wcancel()

		case <-ctx.Done():
			return
		}
	}
}

func main() {
	http.HandleFunc("/ws/leaky", leakyHandler)   // LEAK
	http.HandleFunc("/ws/fixed", fixedHandler)   // FIX
	http.HandleFunc("/ws/demo", handleLeakDemo)  // Monitor
	http.HandleFunc("/snapshot", handleSnapshot) // Stack dump
	http.HandleFunc("/", serveHTML)

	log.Println("Leak detector: http://localhost:8080")
	log.Println("Stack dump: http://localhost:8080/snapshot")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### 2.3 — Semaphore: Goroutine Sonini Cheklash

```go
// semaphore/main.go
package main

import (
	"context"
	"fmt"
	"log"
	"net/http"
	"sync/atomic"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

// Semaphore — goroutine/connection sonini cheklaydi
// (семафор / semaphore)
type Semaphore struct {
	ch      chan struct{}
	current int64
	max     int64
}

func NewSemaphore(max int) *Semaphore {
	return &Semaphore{
		ch:  make(chan struct{}, max),
		max: int64(max),
	}
}

// Acquire — ruxsat olish (blocking)
func (s *Semaphore) Acquire(ctx context.Context) error {
	select {
	case s.ch <- struct{}{}:
		atomic.AddInt64(&s.current, 1)
		return nil
	case <-ctx.Done():
		return ctx.Err()
	}
}

// TryAcquire — ruxsat olish (non-blocking)
func (s *Semaphore) TryAcquire() bool {
	select {
	case s.ch <- struct{}{}:
		atomic.AddInt64(&s.current, 1)
		return true
	default:
		return false
	}
}

// Release — ruxsatni qaytarish
func (s *Semaphore) Release() {
	<-s.ch
	atomic.AddInt64(&s.current, -1)
}

// Current — joriy foydalanish
func (s *Semaphore) Current() int64 {
	return atomic.LoadInt64(&s.current)
}

// Available — bo'sh slot soni
func (s *Semaphore) Available() int64 {
	return s.max - s.Current()
}

// Limitli server — max 1000 ta parallel connection
var connSemaphore = NewSemaphore(1000)

func handleLimited(w http.ResponseWriter, r *http.Request) {
	// Avval ruxsat olishga harakat qilamiz
	if !connSemaphore.TryAcquire() {
		// Semaphore to'la — server band
		http.Error(w, "Server at capacity", http.StatusServiceUnavailable)
		return
	}
	defer connSemaphore.Release()

	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	ctx, cancel := context.WithTimeout(r.Context(), 30*time.Minute)
	defer cancel()

	log.Printf("Connection accepted. Active: %d/%d",
		connSemaphore.Current(), connSemaphore.max)

	for {
		var msg map[string]interface{}
		if err := wsjson.Read(ctx, conn, &msg); err != nil {
			return
		}

		writeCtx, wcancel := context.WithTimeout(ctx, 10*time.Second)
		wsjson.Write(writeCtx, conn, map[string]interface{}{
			"echo":      msg,
			"active":    connSemaphore.Current(),
			"available": connSemaphore.Available(),
		})
		wcancel()
	}
}

// Queued server — to'la bo'lsa ham kutish
var queuedSemaphore = NewSemaphore(100)

func handleQueued(w http.ResponseWriter, r *http.Request) {
	// 30 sekund kutish — bo'sh joy bo'lsa kiramiz
	acquireCtx, acquireCancel := context.WithTimeout(r.Context(), 30*time.Second)
	defer acquireCancel()

	if err := queuedSemaphore.Acquire(acquireCtx); err != nil {
		// 30 sekund ham kutib bo'lmadi
		conn, cerr := websocket.Accept(w, r, &websocket.AcceptOptions{
			InsecureSkipVerify: true,
		})
		if cerr == nil {
			ctx := context.Background()
			conn.Close(websocket.StatusTryAgainLater, "Queue timeout, try again")
			_ = ctx
		}
		return
	}
	defer queuedSemaphore.Release()

	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	ctx, cancel := context.WithTimeout(r.Context(), 30*time.Minute)
	defer cancel()

	// Welcome — qancha kutganini bildirish
	wsjson.Write(ctx, conn, map[string]interface{}{
		"type":    "connected",
		"message": "You're in! Server has capacity.",
		"active":  queuedSemaphore.Current(),
	})

	for {
		var msg map[string]interface{}
		if err := wsjson.Read(ctx, conn, &msg); err != nil {
			return
		}
		writeCtx, wcancel := context.WithTimeout(ctx, 10*time.Second)
		wsjson.Write(writeCtx, conn, msg)
		wcancel()
	}
}

// Stats monitor
func handleSemaStats(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	ctx, cancel := context.WithTimeout(r.Context(), 1*time.Hour)
	defer cancel()

	ticker := time.NewTicker(time.Second)
	defer ticker.Stop()

	for {
		select {
		case <-ticker.C:
			writeCtx, wcancel := context.WithTimeout(ctx, 3*time.Second)
			wsjson.Write(writeCtx, conn, map[string]interface{}{
				"limited_active":    connSemaphore.Current(),
				"limited_available": connSemaphore.Available(),
				"queued_active":     queuedSemaphore.Current(),
				"queued_available":  queuedSemaphore.Available(),
				"total_goroutines":  runtime.NumGoroutine(),
			})
			wcancel()
		case <-ctx.Done():
			return
		}
	}
}

func main() {
	http.HandleFunc("/ws/limited", handleLimited)
	http.HandleFunc("/ws/queued", handleQueued)
	http.HandleFunc("/ws/stats", handleSemaStats)
	http.HandleFunc("/", serveHTML)
	log.Println("Semaphore server: http://localhost:8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### 2.4 — Advanced Worker Pool (Backpressure bilan)

```go
// worker_pool/pool.go
package workerpool

import (
	"context"
	"fmt"
	"log/slog"
	"sync"
	"sync/atomic"
	"time"

	"nhooyr.io/websocket"
)

// Job — worker pool uchun vazifa
type Job struct {
	ConnID  string
	Conn    *websocket.Conn
	Ctx     context.Context
	Payload []byte
	Send    chan<- []byte
	Arrived time.Time
}

// WorkerStats — worker statistikasi
type WorkerStats struct {
	WorkerID     int
	JobsProcessed int64
	JobsFailed    int64
	AvgLatencyMs  float64
}

// Pool — worker goroutine pool
type Pool struct {
	jobs    chan Job
	workers int
	wg      sync.WaitGroup
	logger  *slog.Logger

	// Metrics
	totalJobs     atomic.Int64
	droppedJobs   atomic.Int64
	processedJobs atomic.Int64
	totalLatency  atomic.Int64 // nanosecond
}

// NewPool — yangi pool yaratish
func NewPool(workers, queueSize int, logger *slog.Logger) *Pool {
	p := &Pool{
		jobs:    make(chan Job, queueSize),
		workers: workers,
		logger:  logger.With("component", "worker_pool"),
	}

	// Worker'larni ishga tushirish
	for i := 0; i < workers; i++ {
		p.wg.Add(1)
		go p.worker(i)
	}

	return p
}

// worker — bitta worker goroutine
func (p *Pool) worker(id int) {
	defer p.wg.Done()

	p.logger.Info("worker started", "worker_id", id)

	for job := range p.jobs {
		start := time.Now()

		// Queue da qancha kutdi?
		queueLatency := time.Since(job.Arrived)
		if queueLatency > 100*time.Millisecond {
			p.logger.Warn("high queue latency",
				"worker_id", id,
				"conn_id", job.ConnID,
				"queue_latency_ms", queueLatency.Milliseconds())
		}

		// Xabarni qayta ishlash
		if err := p.process(id, job); err != nil {
			p.logger.Error("job failed",
				"worker_id", id,
				"conn_id", job.ConnID,
				"err", err)
			p.processedJobs.Add(1)
		} else {
			p.processedJobs.Add(1)
		}

		elapsed := time.Since(start).Nanoseconds()
		p.totalLatency.Add(elapsed)
	}

	p.logger.Info("worker stopped", "worker_id", id)
}

// process — xabarni qayta ishlash
func (p *Pool) process(workerID int, job Job) error {
	// Context tekshirish — client hali ulangan?
	select {
	case <-job.Ctx.Done():
		return fmt.Errorf("conn context cancelled: %w", job.Ctx.Err())
	default:
	}

	// Xabarni qayta ishlash (bu yerda real logic bo'ladi)
	response := fmt.Sprintf(`{"worker":%d,"echo":%s,"ts":"%s"}`,
		workerID, job.Payload, time.Now().Format(time.RFC3339Nano))

	// Clientga javob yuborish (non-blocking)
	select {
	case job.Send <- []byte(response):
		return nil
	case <-job.Ctx.Done():
		return fmt.Errorf("send cancelled")
	default:
		return fmt.Errorf("send buffer full for conn %s", job.ConnID)
	}
}

// Submit — job'ni pool'ga yuborish
func (p *Pool) Submit(job Job) bool {
	job.Arrived = time.Now()
	p.totalJobs.Add(1)

	select {
	case p.jobs <- job:
		return true
	default:
		// Queue to'la — backpressure
		p.droppedJobs.Add(1)
		return false
	}
}

// Stats — pool statistikasi
func (p *Pool) Stats() map[string]interface{} {
	processed := p.processedJobs.Load()
	total := p.totalJobs.Load()
	dropped := p.droppedJobs.Load()
	totalLatency := p.totalLatency.Load()

	var avgLatencyMs float64
	if processed > 0 {
		avgLatencyMs = float64(totalLatency/processed) / 1e6
	}

	return map[string]interface{}{
		"workers":          p.workers,
		"queue_size":       cap(p.jobs),
		"queue_used":       len(p.jobs),
		"total_jobs":       total,
		"processed_jobs":   processed,
		"dropped_jobs":     dropped,
		"drop_rate_pct":    float64(dropped) * 100 / float64(max1(total)),
		"avg_latency_ms":   avgLatencyMs,
	}
}

// Shutdown — pool'ni to'xtatish
func (p *Pool) Shutdown() {
	close(p.jobs) // Channel yopilsa → worker'lar tugaydi
	p.wg.Wait()   // Barcha worker'lar tugashini kutish
}

func max1(a int64) int64 {
	if a == 0 {
		return 1
	}
	return a
}
```

```go
// worker_pool/server.go
package main

import (
	"context"
	"log/slog"
	"net/http"
	"os"
	"sync/atomic"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"

	wp "myapp/workerpool"
)

var (
	logger = slog.New(slog.NewJSONHandler(os.Stdout, nil))
	pool   = wp.NewPool(50, 10000, logger) // 50 worker, 10k queue
	connID atomic.Int64
)

func handleWS(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	id := connID.Add(1)
	cid := fmt.Sprintf("conn-%06d", id)

	ctx, cancel := context.WithTimeout(r.Context(), 30*time.Minute)
	defer cancel()

	// Write channel — WritePump ishlatadi
	send := make(chan []byte, 128)

	errc := make(chan error, 2)

	// WritePump goroutine
	go func() {
		for {
			select {
			case msg, ok := <-send:
				if !ok {
					errc <- nil
					return
				}
				writeCtx, wcancel := context.WithTimeout(ctx, 10*time.Second)
				err := conn.Write(writeCtx, websocket.MessageText, msg)
				wcancel()
				if err != nil {
					errc <- err
					return
				}
			case <-ctx.Done():
				errc <- ctx.Err()
				return
			}
		}
	}()

	// ReadPump goroutine
	go func() {
		conn.SetReadLimit(64 * 1024)
		for {
			_, data, err := conn.Read(ctx)
			if err != nil {
				errc <- err
				return
			}

			// Job'ni worker pool'ga yuborish
			submitted := pool.Submit(wp.Job{
				ConnID:  cid,
				Conn:    conn,
				Ctx:     ctx,
				Payload: data,
				Send:    send,
			})

			if !submitted {
				// Backpressure — pool to'la
				select {
				case send <- []byte(`{"error":"server overloaded"}`):
				default:
				}
			}
		}
	}()

	<-errc
	close(send)
}

func handlePoolStats(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	ctx, cancel := context.WithTimeout(r.Context(), 1*time.Hour)
	defer cancel()

	ticker := time.NewTicker(time.Second)
	defer ticker.Stop()

	for {
		select {
		case <-ticker.C:
			stats := pool.Stats()
			writeCtx, wcancel := context.WithTimeout(ctx, 3*time.Second)
			wsjson.Write(writeCtx, conn, stats)
			wcancel()
		case <-ctx.Done():
			return
		}
	}
}

func main() {
	http.HandleFunc("/ws", handleWS)
	http.HandleFunc("/ws/stats", handlePoolStats)

	logger.Info("Worker pool server: :8080")
	http.ListenAndServe(":8080", nil)
}
```

### 2.5 — Load Test: Pattern Taqqosi

```go
// loadtest/main.go
package main

import (
	"context"
	"fmt"
	"log"
	"sync"
	"sync/atomic"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

type LoadTestResult struct {
	Pattern       string
	Connections   int
	TotalMessages int64
	Errors        int64
	Duration      time.Duration
	MsgPerSec     float64
	AvgLatencyMs  float64
	GoroutinesMax int
}

// runLoadTest — N ta parallel connection bilan load test
func runLoadTest(
	ctx context.Context,
	url string,
	connections int,
	messagesPerConn int,
	pattern string,
) LoadTestResult {

	var (
		totalMessages int64
		totalErrors   int64
		totalLatency  int64
		goroutinesMax int64
	)

	start := time.Now()
	var wg sync.WaitGroup

	for i := 0; i < connections; i++ {
		wg.Add(1)
		go func(connNum int) {
			defer wg.Done()

			// Goroutine sonini kuzatish
			current := int64(runtime.NumGoroutine())
			for {
				old := atomic.LoadInt64(&goroutinesMax)
				if current <= old {
					break
				}
				if atomic.CompareAndSwapInt64(&goroutinesMax, old, current) {
					break
				}
			}

			connCtx, cancel := context.WithTimeout(ctx, 30*time.Second)
			defer cancel()

			conn, _, err := websocket.Dial(connCtx, url, nil)
			if err != nil {
				atomic.AddInt64(&totalErrors, 1)
				return
			}
			defer conn.CloseNow()

			for j := 0; j < messagesPerConn; j++ {
				msgStart := time.Now()

				// Xabar yuborish
				if err := wsjson.Write(connCtx, conn, map[string]interface{}{
					"conn": connNum,
					"msg":  j,
					"ts":   time.Now().UnixNano(),
				}); err != nil {
					atomic.AddInt64(&totalErrors, 1)
					continue
				}

				// Javob kutish
				var resp map[string]interface{}
				if err := wsjson.Read(connCtx, conn, &resp); err != nil {
					atomic.AddInt64(&totalErrors, 1)
					continue
				}

				latency := time.Since(msgStart).Nanoseconds()
				atomic.AddInt64(&totalLatency, latency)
				atomic.AddInt64(&totalMessages, 1)
			}

			conn.Close(websocket.StatusNormalClosure, "done")
		}(i)
	}

	wg.Wait()
	duration := time.Since(start)

	msgs := atomic.LoadInt64(&totalMessages)
	lat := atomic.LoadInt64(&totalLatency)

	var avgLatencyMs float64
	if msgs > 0 {
		avgLatencyMs = float64(lat/msgs) / 1e6
	}

	return LoadTestResult{
		Pattern:       pattern,
		Connections:   connections,
		TotalMessages: msgs,
		Errors:        atomic.LoadInt64(&totalErrors),
		Duration:      duration,
		MsgPerSec:     float64(msgs) / duration.Seconds(),
		AvgLatencyMs:  avgLatencyMs,
		GoroutinesMax: int(atomic.LoadInt64(&goroutinesMax)),
	}
}

func main() {
	ctx := context.Background()

	tests := []struct {
		url     string
		pattern string
	}{
		{"ws://localhost:8081/ws/two", "Two-Goroutine"},
		{"ws://localhost:8082/ws", "Worker-Pool"},
	}

	connections := 100
	messagesPerConn := 50

	fmt.Printf("\n=== Load Test: %d connections × %d messages ===\n\n",
		connections, messagesPerConn)

	for _, test := range tests {
		result := runLoadTest(ctx, test.url, connections, messagesPerConn, test.pattern)

		fmt.Printf("Pattern: %s\n", result.Pattern)
		fmt.Printf("  Duration:      %v\n", result.Duration.Round(time.Millisecond))
		fmt.Printf("  Messages:      %d (errors: %d)\n", result.TotalMessages, result.Errors)
		fmt.Printf("  Throughput:    %.0f msg/sec\n", result.MsgPerSec)
		fmt.Printf("  Avg Latency:   %.2f ms\n", result.AvgLatencyMs)
		fmt.Printf("  Max Goroutines: %d\n", result.GoroutinesMax)
		fmt.Println()
	}
}
```

---

## 🔍 3. Kodni Tahlil qilish

### Worker pool job yo'li:

```
Client xabar yubordi
       │
ReadPump (goroutine): conn.Read() → data []byte
       │
pool.Submit(Job{...})
       │
jobs channel ──────────────────────────────►
                                            │
                              Worker goroutine (N ta):
                              job := <-jobs
                              process(job)
                              job.Send <- response
                                            │
send channel ◄──────────────────────────────
       │
WritePump (goroutine): <-send → conn.Write()
       │
Client javob oldi
```

### Semaphore TryAcquire:

```go
func (s *Semaphore) TryAcquire() bool {
    select {
    case s.ch <- struct{}{}:   // Buffered channel'ga yozish
        atomic.AddInt64(&s.current, 1)
        return true
    default:                   // Channel to'la — bloklanmaydi
        return false
    }
}
```
> Buffered channel (`make(chan struct{}, max)`) — semaphore'ning eng oddiy Go implementatsiyasi. `cap(ch)` = max limit. `len(ch)` = joriy foydalanish. `ch <- struct{}{}` bloklanmasa → ruxsat berildi.

### Goroutine stack o'sishi:

```go
// Go goroutine stack:
// Boshlang'ich: 2 KB (Go 1.4 dan)
// Maximum: 1 GB (default, runtime.SetMaxStack bilan o'zgartiriladi)
// O'sish: ikki baravar (2KB → 4KB → 8KB → ...)

// Deep recursion → stack overflow? YO'Q! Go stack grows dynamically
// Lekin: juda katta stack → memory ko'p sarflanadi
```

### Pool Stats — drop rate muhim:

```go
"drop_rate_pct": float64(dropped) * 100 / float64(max1(total))
```
> Agar `drop_rate > 1%` — pool kichik yoki worker'lar sekin. `drop_rate > 5%` — critical, foydalanuvchilar xabar yo'qotmoqda. Alert kerak!

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: Goroutine'da panic — recover yo'q
```go
// XATO — bitta goroutine panic → butun server tushadi
go func() {
    // Agar bu yerda panic bo'lsa → server crash!
    processMessage(msg)
}()

// TO'G'RI — har goroutine'da recover
go func() {
    defer func() {
        if r := recover(); r != nil {
            log.Printf("goroutine panic: %v", r)
            debug.PrintStack()
        }
    }()
    processMessage(msg)
}()
```

### Xato 2: Unbuffered channel → deadlock
```go
// XATO — unbuffered send channel
send := make(chan interface{}) // BUFFER YO'Q!

// Agar WritePump busy bo'lsa:
send <- msg // BLOCKS! ReadPump ham blocks → deadlock!

// TO'G'RI — buffered channel
send := make(chan interface{}, 256) // Buffered
```

### Xato 3: Worker pool'da connection-specific state yo'q
```go
// XATO — worker pool'da conn state saqlanmaydi
// Har job alohida — "kim yubordi" bilmaydi

// TO'G'RI — Job struct'ga kerakli context qo'shish
type Job struct {
    ConnID   string               // Kim yubordi
    UserID   string               // Qaysi foydalanuvchi
    Conn     *websocket.Conn      // Javob yuborish uchun
    Send     chan<- []byte        // Write channel
    Payload  []byte
}
```

### Xato 4: Pool queue to'la — backpressure yo'q
```go
// XATO — to'la queue'ga yuborish → block yoki panic
jobs <- job // Agar channel to'la → BLOCKS!

// TO'G'RI — non-blocking submit + backpressure signal
select {
case jobs <- job:
    // OK
default:
    // Queue to'la — clientga xabar bering
    sendError(conn, "server overloaded")
    // Yoki: connection'ni yoping
    conn.Close(websocket.StatusTryAgainLater, "overloaded")
}
```

### Xato 5: Worker soni noto'g'ri tanlash
```go
// XATO — worker soni = CPU core (compute-bound uchun yaxshi)
workers := runtime.NumCPU()
// Lekin WebSocket handler'lar IO-bound:
// DB query, cache, external API → goroutine blocked
// CPU bo'sh, lekin workerlar kutmoqda

// TO'G'RI — IO-bound uchun ko'proq worker
// workers = CPU * (1 + wait_time / compute_time)
// DB latency 10ms, compute 1ms → ratio = 11
workers := runtime.NumCPU() * 10
// Yoki profiling asosida tanlang
```

---

## 🧪 5. Mashqlar (Tasks)

**Mashq 1 — Oson:**
`collectStats()` funksiyasini har 500ms da chaqirib, goroutine sonining o'zgarishini kuzating. 10 ta parallel connection oching va yoping. Grafikni kuzating.

**Mashq 2 — O'rta:**
`Semaphore` ga `WaitWithTimeout(ctx, timeout)` metod qo'shing:
```go
// N sekund kutadi, bo'sh joy bo'lsa kiradi
// Timeout bo'lsa — false qaytaradi
func (s *Semaphore) WaitWithTimeout(ctx context.Context) (bool, error)
```

**Mashq 3 — O'rta:**
`WorkerPool` ga **priority queue** qo'shing:
- `Submit(job, priority int)` — priority 0 (low) dan 10 (high)
- High priority job'lar birinchi qayta ishlansin
- Hint: ikkita channel — `highJobs` va `lowJobs`

**Mashq 4 — Qiyin:**
`leakyHandler`'ni ishga tushirib, goroutine count'ini kuzating. `/snapshot` endpointidan goroutine stack dump'ni olib, qaysi goroutine leak qilayotganini aniqlang va hisobot yozing.

**Mashq 5 — Qiyin:**
Load test'ni ishga tushiring:
- `two-goroutine` pattern: 500 connection × 100 message
- `worker-pool` pattern: 500 connection × 100 message
- Natijalarni taqqoslang: throughput, latency, goroutine count, memory

---

## 🚀 6. Mini Project: Adaptive Worker Pool

**Vazifa:** Load ga qarab worker soni avtomatik ko'payib-kamayadigan "elastic" worker pool.

```
Load:  LOW  ────────────► HIGH ────────────► LOW
Workers: 10 ──── scale up ──► 100 ─── scale down ──► 10

Metrika:
  queue_utilization > 70%  → worker qo'sh
  queue_utilization < 20%  → worker o'chir
  Har 10 sekund tekshirish
  Min: 5 worker, Max: 200 worker
```

```go
// adaptive/pool.go
package adaptive

import (
	"context"
	"log/slog"
	"sync"
	"sync/atomic"
	"time"
)

type Job struct {
	Payload []byte
	Send    chan<- []byte
	Ctx     context.Context
}

type AdaptivePool struct {
	mu          sync.Mutex
	jobs        chan Job
	workerCount int
	minWorkers  int
	maxWorkers  int
	logger      *slog.Logger

	processed  atomic.Int64
	dropped    atomic.Int64
	workersDone sync.WaitGroup

	ctx    context.Context
	cancel context.CancelFunc
}

func NewAdaptivePool(min, max, queueSize int, logger *slog.Logger) *AdaptivePool {
	ctx, cancel := context.WithCancel(context.Background())
	p := &AdaptivePool{
		jobs:        make(chan Job, queueSize),
		workerCount: min,
		minWorkers:  min,
		maxWorkers:  max,
		logger:      logger,
		ctx:         ctx,
		cancel:      cancel,
	}

	// Minimal workerlarni ishga tushirish
	for i := 0; i < min; i++ {
		p.startWorker()
	}

	// Autoscaler
	go p.autoscale()

	return p
}

func (p *AdaptivePool) startWorker() {
	p.workersDone.Add(1)
	go func() {
		defer p.workersDone.Done()
		for {
			select {
			case job, ok := <-p.jobs:
				if !ok {
					return
				}
				// Process
				select {
				case job.Send <- append([]byte(`{"echo":`), append(job.Payload, '}')...):
				default:
				}
				p.processed.Add(1)
			case <-p.ctx.Done():
				return
			}
		}
	}()
}

func (p *AdaptivePool) autoscale() {
	ticker := time.NewTicker(10 * time.Second)
	defer ticker.Stop()

	for {
		select {
		case <-ticker.C:
			queueUsed := len(p.jobs)
			queueCap := cap(p.jobs)
			utilization := float64(queueUsed) * 100 / float64(queueCap)

			p.mu.Lock()
			current := p.workerCount

			if utilization > 70 && current < p.maxWorkers {
				// Scale up: 20% ko'paytirish
				add := max2(1, current/5)
				if current+add > p.maxWorkers {
					add = p.maxWorkers - current
				}
				for i := 0; i < add; i++ {
					p.startWorker()
				}
				p.workerCount += add
				p.logger.Info("scaled up",
					"from", current,
					"to", p.workerCount,
					"queue_util_pct", utilization)

			} else if utilization < 20 && current > p.minWorkers {
				// Scale down: workers o'z-o'zidan tugaydi (channel timeout bilan)
				// Bu implementatsiyada workerlar jobs channel'dan o'qiydi
				// idle worker'lar context cancel bilan to'xtatiladi
				// Sodda yechim: workerCount'ni kamaytirish (goroutineni to'g'ridan to'g'ri o'ldirish mumkin emas)
				p.logger.Info("scale down candidate",
					"current", current,
					"queue_util_pct", utilization)
			}
			p.mu.Unlock()

		case <-p.ctx.Done():
			return
		}
	}
}

func (p *AdaptivePool) Submit(job Job) bool {
	select {
	case p.jobs <- job:
		return true
	default:
		p.dropped.Add(1)
		return false
	}
}

func (p *AdaptivePool) Stats() map[string]interface{} {
	p.mu.Lock()
	workers := p.workerCount
	p.mu.Unlock()

	return map[string]interface{}{
		"workers":      workers,
		"min_workers":  p.minWorkers,
		"max_workers":  p.maxWorkers,
		"queue_used":   len(p.jobs),
		"queue_cap":    cap(p.jobs),
		"queue_util":   float64(len(p.jobs)) * 100 / float64(cap(p.jobs)),
		"processed":    p.processed.Load(),
		"dropped":      p.dropped.Load(),
	}
}

func (p *AdaptivePool) Shutdown() {
	p.cancel()
	close(p.jobs)
	p.workersDone.Wait()
}

func max2(a, b int) int {
	if a > b {
		return a
	}
	return b
}
```

---

---

# 🔁 Prompt 2 — Senior Engineer Tahlili

## 🏭 Production-Ready Yaxshilanishlar

```go
// 1. Goroutine naming (debugging uchun)
// Go'da goroutine'larga nom berish mumkin emas to'g'ridan-to'g'ri
// Lekin stack trace'da ko'rinadi — funksiya nomi muhim!

// Yaxshi:
go func readPump_conn123() { ... }() // Stack traceda ko'rinadi

// Yoki: goroutine label (golang.org/x/net/trace)
import "golang.org/x/net/trace"
tr := trace.New("ws.ReadPump", connID)
defer tr.Finish()

// 2. Goroutine count alert (Prometheus)
go func() {
    ticker := time.NewTicker(10 * time.Second)
    for range ticker.C {
        count := runtime.NumGoroutine()
        goroutineGauge.Set(float64(count))

        if count > 10000 {
            // Alert: goroutine count too high!
            alertManager.Send("goroutine_spike", count)
        }
    }
}()

// 3. Pool graceful shutdown
func (p *Pool) GracefulShutdown(timeout time.Duration) error {
    // Yangi job qabul qilmaydi
    // Mavjud job'lar tugashini kutadi

    shutdownCh := make(chan struct{})
    go func() {
        close(p.jobs) // Worker'larga signal
        p.wg.Wait()   // Hammasi tugashini kut
        close(shutdownCh)
    }()

    select {
    case <-shutdownCh:
        return nil
    case <-time.After(timeout):
        return fmt.Errorf("shutdown timeout after %v", timeout)
    }
}
```

---

## 🔬 Internal Flow — Go Scheduler va WebSocket

```
100k WebSocket connection, har biri blocked conn.Read()

Go Scheduler:
  P (processor) = GOMAXPROCS = 8 (8 core CPU)
  M (OS thread) = P + blocked goroutines = 8 + alpha
  G (goroutine) = 200,000 (100k × 2)

Holat:
  200,000 goroutine → 199,992 blocked (Read waiting)
                    → 8 tasi run qilmoqda

Scheduler ishi:
  Work stealing: P bo'sh bo'lsa → boshqa P'dan goroutine o'g'irlaydi
  Preemption: har 10ms bir goroutine'ni to'xtatadi (goroutine starvation oldini olish)

Muammo: 200k goroutine context switching
  Har 10ms: scheduler 200k goroutine list scan qiladi
  → O(n) scan → 200k goroutine × scan_time = overhead

Yechim: netpoll + minimal goroutine
  OS epoll → event → goroutine wake
  Yoki: gnet, evio kutubxonalari
```

---

## 💣 100,000 Concurrent Connection'da Nima Sinadi?

### Goroutine stack memory:
```
Go 1.4+: goroutine boshlang'ich stack = 2 KB
Go 1.2:  goroutine boshlang'ich stack = 4 KB
Go 1.0:  goroutine boshlang'ich stack = 8 KB (hozir ham max)

Haqiqiy o'lcham (profiling bilan):
  WebSocket ReadPump: ~3-4 KB (string, slice, interface{})
  WebSocket WritePump: ~2-3 KB
  Heartbeat goroutine: ~1-2 KB

100k connection × 3 goroutine × 3 KB = 900 MB stack
+ Heap (bufferlar, channel, conn struct): ~2-3 GB

Jami: ~4 GB RAM = 1 katta server yoki 2 ta o'rta server
```

### Worker pool queue sizing:
```
Queue too small:
  Burst traffic → queue to'ladi → drop rate yuqori
  Foydalanuvchilar xabar yo'qotadi

Queue too large:
  Memory: 10k queue × 64KB message = 640 MB!
  Latency: queue'da kutish vaqti oshadi

Formula:
  queue_size = workers × avg_processing_time_ms × target_rps / 1000
  workers=50, processing=5ms, target=10k rps:
  queue_size = 50 × 5 × 10000 / 1000 = 2500

Amalda: queue_size = workers × 100 (simple heuristic)
```

### Worker soni optimal tanlash:
```
Amdahl's Law uchun WebSocket:
  compute_time = 1ms (JSON parse, logic)
  io_wait_time = 10ms (DB query)

  Optimal workers = CPU × (1 + io_wait/compute)
                  = 8 × (1 + 10/1)
                  = 88 workers

Little's Law:
  L = λ × W
  L = concurrent requests (queue + processing)
  λ = arrival rate (req/sec)
  W = avg service time (sec)

  10,000 req/sec × 11ms = 110 concurrent → 110 workers minimum
```

---

## 🏗️ Harder Real-World Project: High-Performance Game Server

**Vazifa:** 10,000 ta o'yinchi real-time multiplayer o'yin. Har o'yinchi sekundiga 60 ta pozitsiya update yuboradi.

```
10,000 players × 60 updates/sec = 600,000 messages/sec

Architecture:
  ┌─────────────────────────────────────┐
  │           Game Server               │
  │                                     │
  │  [WS Handler] ──► [Input Queue]    │
  │                         │           │
  │                   [Game Loop]       │
  │                   60 FPS tick       │
  │                         │           │
  │                   [State Snapshot]  │
  │                         │           │
  │                   [Broadcast Pool] ─┼──► All clients
  └─────────────────────────────────────┘
```

**Key decisions:**
- Binary protocol (24 bytes/packet, JSON emas)
- Dedicated game loop goroutine (60 FPS)
- Spatial partitioning: faqat yaqin o'yinchilarga broadcast
- UDP over WebSocket simulation: missed frame'lar interpolatsiya bilan

Bu loyihani Lesson 11-12 (Performance + Binary protocol) da qurasiz.

---

## 🧠 Senior Insight

### Productionda qayerda ishlatiladi?

**Discord:** Goroutine per connection + worker pool gibrid. Har guild (server) uchun dedicated goroutine + shared worker pool for heavy operations (DB write, push notification). Ular Erlang'dan Go'ga o'tganida bu patternni keltirdilar.

**Cloudflare:** Event-driven + minimal goroutine. Har worker process millionlab connection'ni bitta goroutine pool'da boshqaradi. `epoll` → event → goroutine wake → process → sleep. Bu "C10M problem" yechimi.

### Katta systemlarda eng ko'p uchraydigan xatolar:

```
1. Goroutine per connection'dan voz kechmaslik:
   → 100k user → 200k goroutine → memory pressure
   → Yechim: worker pool + connection state map

2. Worker pool size'ni hardcode qilish:
   → Traffic o'zgansa → ya overloaded, ya underutilized
   → Yechim: adaptive pool + metrics-based autoscaling

3. Job queue'da old message'lar:
   → Queue to'ldi → yangi xabarlar drop
   → Queue bo'shaganda eski xabarlar qayta ishlandi
   → Foydalanuvchi stale (eskirgan) data oldi
   → Yechim: message timestamp + max_age tekshirish

4. Worker panic → silent failure:
   → Worker panic → recover → davom etadi
   → Lekin log'lanmadi → muammo sezilmaydi
   → Yechim: panic metric + alert

5. Zero-copy'ni unutish:
   → Job.Payload = make([]byte, ...) → copy
   → Worker process → copy → send
   → 600k msg/sec × 3 copy = memory allocator pressure
   → Yechim: sync.Pool bilan []byte recycling
```

### Oltin qoida:
> **"Goroutine uchindan — to'g'ri ishlatilsa — superpower. Noto'g'ri ishlatilsa — memory bomb. Har goroutine yaratishda o'zingizdan so'rang: 'Bu goroutine qachon tugaydi? Kim to'xtatadi?' Javob aniq bo'lmasa — qayta o'ylab ko'ring."**

---

*Keyingi dars: **Lesson 9 — Multiple Client Boshqarish va Broadcast**

*Davom etish uchun: **NEXT** yozing*
