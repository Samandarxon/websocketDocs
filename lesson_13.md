# 📘 Lesson 13: Backpressure va Rate Limiting

> **Darajasi:** Senior / Architect
> **Mavzu:** Tizimni haddan tashqari yuklanishdan himoya qilish
> **Zarur bilimlar:** Lesson 1–12, goroutine, channel, context

---

## 🧠 1. Tushuncha (Concept)

### Backpressure nima? (Противодавление / Backpressure)

Tasavvur qiling: suv quvuri. Agar kirish tezligi chiqish tezligidan oshsa — quvur portlaydi.

```
BACKPRESSURE MUAMMOSI:

Tez producer (Быстрый производитель / Fast Producer):
Client 1 ──────────────────────────────────────► [Server]
           1000 msg/s yubormoqda

Sekin consumer (Медленный потребитель / Slow Consumer):
[Server] ──────────────────────────────────────► Client 2
                    100 msg/s qabul qila oladi

Natija:
t=0s:   Buffer: [  0 xabar] ← ok
t=1s:   Buffer: [900 xabar] ← to'lmoqda
t=5s:   Buffer: [4500 xabar] ← HADdan OSHDI 💥
t=?:    OOM (Out of Memory) → server crash
```

**Real hayotdan misol:**

```
Telegram kabi messenjer:
├── Bir foydalanuvchi bot'ga 1000 msg/s yubormoqda (SPAM)
├── Server har xabarni DB'ga yozmoqda (10ms/xabar)
├── 1000 xabar × 10ms = 10 sekund lag
└── Buffer to'lsa → RAM tugaydi → OOM killer → server crash
```

---

### Backpressure strategiyalari

```
┌─────────────────────────────────────────────────────────────┐
│              BACKPRESSURE STRATEGIYALARI                    │
├──────────────────┬──────────────────────────────────────────┤
│  Strategiya      │  Tavsif                                  │
├──────────────────┼──────────────────────────────────────────┤
│  DROP            │  Yangi xabarni tashlab yuborish          │
│  (Сброс/Drop)   │  ✅ Oddiy  ⚠️ Ma'lumot yo'qoladi          │
├──────────────────┼──────────────────────────────────────────┤
│  BLOCK           │  Yuboruvchini to'xtatib turish            │
│  (Блок/Block)   │  ✅ Ma'lumot saqlanadi  ⚠️ Latency oshadi │
├──────────────────┼──────────────────────────────────────────┤
│  BUFFER          │  Qo'shimcha bufer ishlatish              │
│  (Буфер/Buffer) │  ✅ Spike'larni yumshatadi  ⚠️ RAM       │
├──────────────────┼──────────────────────────────────────────┤
│  SAMPLE          │  N ta xabardan bittasini olish            │
│  (Выборка/Sample)│  ✅ Monitoring uchun yaxshi               │
├──────────────────┼──────────────────────────────────────────┤
│  SLIDE WINDOW    │  Oxirgi N xabarni saqlash                │
│  (Скользящее окно)│ ✅ Real-time dashboard uchun ideal      │
└──────────────────┴──────────────────────────────────────────┘
```

---

### Rate Limiting nima? (Ограничение скорости / Rate Limiting)

Rate Limiting — bir vaqt birligida qancha so'rov qabul qilish chegarasini o'rnatish.

```
RATE LIMITING ALGORITMLAR:

1. TOKEN BUCKET (Ведро с токенами / Token Bucket)
   ─────────────────────────────────────────────
   Qovoq har N sekundda M token oladi.
   Har so'rov uchun 1 token sarflanadi.
   Token bo'lmasa → rad etish.

   Qovoq: [●●●●●] → 5 token
   So'rov keldi → [●●●●] → 4 token  ← OK
   So'rov keldi → [●●●]  → 3 token  ← OK
   ...
   So'rov keldi → []     → 0 token  ← BLOKLANGAN
   1s o'tdi    → [●●●●●] → 5 token  (refill)

   ✅ Burst ruxsat beradi (qisqa vaqtda ko'p so'rov)
   ✅ O'rtacha tezlik chegaralanadi

2. LEAKY BUCKET (Тёкущее ведро / Leaky Bucket)
   ──────────────────────────────────────────────
   So'rovlar qovoqqa tushadi.
   Qovoqdan bir tekis oqib chiqadi (constant rate).

   Kirish: 100 so'rov/s  →  [Queue]  →  Chiqish: 10 so'rov/s
   Buffer to'lsa → yangi so'rovlar tashlanadi

   ✅ Bir tekis chiqish tezligi
   ❌ Burst qabul qilinmaydi

3. FIXED WINDOW (Фиксированное окно / Fixed Window)
   ──────────────────────────────────────────────────
   Har N sekundlik oynada M so'rovga ruxsat.

   [0s–1s]: 100/100 ← ok
   [1s–2s]: 100/100 ← ok
   [0.9s–1.1s] boundary: 200 so'rov ruxsat!  ← Zaiflik

   ⚠️ Window boundary muammosi

4. SLIDING WINDOW LOG (Скользящий журнал / Sliding Window Log)
   ─────────────────────────────────────────────────────────────
   Oxirgi N sekundlardagi barcha so'rov vaqtlarini saqlash.
   Eski vaqtlarni o'chirish.

   ✅ Aniq  ❌ Xotira sarfi yuqori

5. SLIDING WINDOW COUNTER (Скользящий счётчик / Sliding Window Counter)
   ─────────────────────────────────────────────────────────────────────
   Fixed window + interpolation.
   prev_count × (1 - elapsed/window) + curr_count

   ✅ Yaxshi balans (aniqlik + xotira)
   ✅ Production'da eng keng tarqalgan
```

---

### WebSocket'da Rate Limiting qayerda kerak?

```
┌─────────────────────────────────────────────────────────────┐
│             RATE LIMITING QATLAMLARI                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. CONNECTION rate (Ограничение подключений)               │
│     IP'dan max N ta ulanish/sekund                          │
│     ← DDoS himoyasi                                         │
│                                                             │
│  2. MESSAGE rate (Ограничение сообщений)                    │
│     Foydalanuvchi max N ta xabar/sekund yubora oladi        │
│     ← Spam himoyasi                                         │
│                                                             │
│  3. BANDWIDTH rate (Ограничение пропускной способности)     │
│     Max N byte/sekund                                       │
│     ← Katta fayllar yuborishdan himoya                      │
│                                                             │
│  4. ROOM/CHANNEL rate (Ограничение канала)                  │
│     Bitta xonada max N ta xabar/sekund                      │
│     ← Hot channel muammosi                                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### Loyiha strukturasi

```
ratelimit/
├── ratelimit/
│   ├── token_bucket.go    ← Token Bucket algoritmi
│   ├── sliding_window.go  ← Sliding Window Counter
│   └── ip_limiter.go      ← IP-based connection limiter
├── backpressure/
│   ├── channel.go         ← Channel-based backpressure
│   └── policies.go        ← Drop, Block, Sample siyosatlari
├── ws/
│   ├── handler.go         ← WebSocket handler (rate limit bilan)
│   └── conn.go            ← Connection (backpressure bilan)
└── main.go
```

---

### `ratelimit/token_bucket.go`

```go
package ratelimit

import (
	"sync"
	"time"
)

// TokenBucket (Ведро с токенами / Token Bucket)
// Thread-safe token bucket rate limiter
type TokenBucket struct {
	mu       sync.Mutex
	tokens   float64   // Hozirgi tokenlar soni
	capacity float64   // Maksimal tokenlar (burst size)
	rate     float64   // Token/sekund refill tezligi
	lastTime time.Time // Oxirgi refill vaqti
}

// NewTokenBucket — yangi token bucket yaratadi
// capacity: maksimal burst (masalan, 10 ta bir vaqtda)
// ratePerSecond: bir sekundda qancha token qo'shiladi
func NewTokenBucket(capacity float64, ratePerSecond float64) *TokenBucket {
	return &TokenBucket{
		tokens:   capacity, // To'la boshlaydi
		capacity: capacity,
		rate:     ratePerSecond,
		lastTime: time.Now(),
	}
}

// Allow — 1 token sarflashga urinadi
// Qaytaradi: (ruxsat berildi, keyingi ruxsat gacha kutish vaqti)
func (tb *TokenBucket) Allow() (bool, time.Duration) {
	return tb.AllowN(1)
}

// AllowN — n ta token sarflashga urinadi
func (tb *TokenBucket) AllowN(n float64) (bool, time.Duration) {
	tb.mu.Lock()
	defer tb.mu.Unlock()

	now := time.Now()
	elapsed := now.Sub(tb.lastTime).Seconds()
	tb.lastTime = now

	// Token qo'shish (refill)
	tb.tokens += elapsed * tb.rate
	if tb.tokens > tb.capacity {
		tb.tokens = tb.capacity
	}

	if tb.tokens >= n {
		tb.tokens -= n
		return true, 0
	}

	// Qachon n token to'planadi?
	waitTime := time.Duration((n-tb.tokens)/tb.rate*1e9) * time.Nanosecond
	return false, waitTime
}

// Tokens — hozirgi token soni
func (tb *TokenBucket) Tokens() float64 {
	tb.mu.Lock()
	defer tb.mu.Unlock()
	return tb.tokens
}

// Reset — bucketni to'ldiradi
func (tb *TokenBucket) Reset() {
	tb.mu.Lock()
	defer tb.mu.Unlock()
	tb.tokens = tb.capacity
	tb.lastTime = time.Now()
}
```

---

### `ratelimit/sliding_window.go`

```go
package ratelimit

import (
	"sync"
	"time"
)

// SlidingWindowCounter — aniq va xotira-samarali rate limiter
// (Скользящий счётчик / Sliding Window Counter)
type SlidingWindowCounter struct {
	mu          sync.Mutex
	windowSize  time.Duration // Oyna hajmi (masalan, 1 sekund)
	limit       int           // Oyna ichida maksimal so'rovlar
	currentCount int          // Hozirgi oynada so'rovlar soni
	prevCount    int          // Oldingi oynada so'rovlar soni
	windowStart  time.Time    // Hozirgi oyna boshlanishi
}

// NewSlidingWindowCounter — yangi sliding window yaratadi
func NewSlidingWindowCounter(limit int, window time.Duration) *SlidingWindowCounter {
	return &SlidingWindowCounter{
		windowSize:  window,
		limit:       limit,
		windowStart: time.Now(),
	}
}

// Allow — so'rovga ruxsat beradi yoki yo'q
func (swc *SlidingWindowCounter) Allow() bool {
	swc.mu.Lock()
	defer swc.mu.Unlock()

	now := time.Now()
	elapsed := now.Sub(swc.windowStart)

	// Yangi oynam boshlandimi?
	if elapsed >= swc.windowSize {
		// Oynani almashtirish
		swc.prevCount = swc.currentCount
		swc.currentCount = 0
		swc.windowStart = now
		elapsed = 0
	}

	// Sliding window hisoblash:
	// Oldingi oyna hissasi (qancha o'tdi)
	prevWeight := 1.0 - elapsed.Seconds()/swc.windowSize.Seconds()
	estimatedCount := float64(swc.prevCount)*prevWeight + float64(swc.currentCount)

	if int(estimatedCount) >= swc.limit {
		return false
	}

	swc.currentCount++
	return true
}

// Stats — hozirgi holat
func (swc *SlidingWindowCounter) Stats() (current int, estimated float64) {
	swc.mu.Lock()
	defer swc.mu.Unlock()

	elapsed := time.Since(swc.windowStart)
	prevWeight := 1.0 - elapsed.Seconds()/swc.windowSize.Seconds()
	estimated = float64(swc.prevCount)*prevWeight + float64(swc.currentCount)
	return swc.currentCount, estimated
}
```

---

### `ratelimit/ip_limiter.go`

```go
package ratelimit

import (
	"net"
	"net/http"
	"sync"
	"time"
)

// IPEntry — bitta IP uchun ma'lumotlar
type IPEntry struct {
	bucket    *TokenBucket
	connCount int       // Hozirgi aktiv ulanishlar
	lastSeen  time.Time
}

// IPLimiter — IP asosida rate va connection limiting
// (Ограничитель по IP / IP-based Limiter)
type IPLimiter struct {
	mu            sync.RWMutex
	entries       map[string]*IPEntry

	// Sozlamalar
	maxConnsPerIP   int           // IP'dan max aktiv ulanishlar
	msgRatePerSec   float64       // IP'dan max msg/s
	msgBurst        float64       // Burst hajmi
	cleanupInterval time.Duration // Eski yozuvlarni o'chirish
}

// NewIPLimiter — yangi IP limiter
func NewIPLimiter(maxConns int, msgRate float64, msgBurst float64) *IPLimiter {
	il := &IPLimiter{
		entries:         make(map[string]*IPEntry),
		maxConnsPerIP:   maxConns,
		msgRatePerSec:   msgRate,
		msgBurst:        msgBurst,
		cleanupInterval: 5 * time.Minute,
	}
	go il.cleanupLoop()
	return il
}

// ExtractIP — HTTP so'rovdan IP ajratib oladi
func ExtractIP(r *http.Request) string {
	// X-Forwarded-For (proxy orqasi)
	if xff := r.Header.Get("X-Forwarded-For"); xff != "" {
		// Birinchi IP (haqiqiy client)
		if ip, _, err := net.SplitHostPort(xff); err == nil {
			return ip
		}
		return xff
	}
	// X-Real-IP (Nginx)
	if xri := r.Header.Get("X-Real-IP"); xri != "" {
		return xri
	}
	// To'g'ridan-to'g'ri ulanish
	ip, _, _ := net.SplitHostPort(r.RemoteAddr)
	return ip
}

// AllowConnection — yangi ulanishga ruxsat beradi yoki yo'q
func (il *IPLimiter) AllowConnection(ip string) bool {
	il.mu.Lock()
	defer il.mu.Unlock()

	entry := il.getOrCreate(ip)
	if entry.connCount >= il.maxConnsPerIP {
		return false
	}
	entry.connCount++
	entry.lastSeen = time.Now()
	return true
}

// ReleaseConnection — ulanish tugaganda chaqiriladi
func (il *IPLimiter) ReleaseConnection(ip string) {
	il.mu.Lock()
	defer il.mu.Unlock()

	if entry, ok := il.entries[ip]; ok {
		entry.connCount--
		if entry.connCount < 0 {
			entry.connCount = 0
		}
	}
}

// AllowMessage — xabar yuborishga ruxsat
func (il *IPLimiter) AllowMessage(ip string) (bool, time.Duration) {
	il.mu.Lock()
	defer il.mu.Unlock()

	entry := il.getOrCreate(ip)
	entry.lastSeen = time.Now()
	return entry.bucket.Allow()
}

func (il *IPLimiter) getOrCreate(ip string) *IPEntry {
	entry, ok := il.entries[ip]
	if !ok {
		entry = &IPEntry{
			bucket:   NewTokenBucket(il.msgBurst, il.msgRatePerSec),
			lastSeen: time.Now(),
		}
		il.entries[ip] = entry
	}
	return entry
}

// cleanupLoop — eski yozuvlarni o'chiradi (memory leak oldini olish)
func (il *IPLimiter) cleanupLoop() {
	ticker := time.NewTicker(il.cleanupInterval)
	defer ticker.Stop()

	for range ticker.C {
		il.mu.Lock()
		cutoff := time.Now().Add(-il.cleanupInterval)
		for ip, entry := range il.entries {
			if entry.lastSeen.Before(cutoff) && entry.connCount == 0 {
				delete(il.entries, ip)
			}
		}
		il.mu.Unlock()
	}
}

// Stats — barcha IP'lar statistikasi
func (il *IPLimiter) Stats() map[string]interface{} {
	il.mu.RLock()
	defer il.mu.RUnlock()

	return map[string]interface{}{
		"tracked_ips": len(il.entries),
	}
}
```

---

### `backpressure/channel.go`

```go
package backpressure

import (
	"context"
	"log"
	"sync/atomic"
	"time"
)

// DropPolicy — buffer to'lganda nima qilish
// (Политика сброса / Drop Policy)
type DropPolicy int

const (
	DropNewest DropPolicy = iota // Yangi xabarni tashla (default)
	DropOldest                   // Eng eski xabarni tashla
	Block                        // To'xtatib tur (blocking)
	Sample                       // Har N ta xabardan 1 tasini ol
)

// BoundedChannel (Ограниченный канал / Bounded Channel)
// Hajmi cheklangan, backpressure qo'llab-quvvatlaydigan kanal
type BoundedChannel[T any] struct {
	ch         chan T
	policy     DropPolicy
	sampleRate int // Sample uchun: har N'chi xabarni ol

	// Statistika (atomik — lock'siz)
	sent    atomic.Int64
	dropped atomic.Int64
	blocked atomic.Int64
}

// NewBoundedChannel — yangi cheklangan kanal
func NewBoundedChannel[T any](capacity int, policy DropPolicy) *BoundedChannel[T] {
	return &BoundedChannel[T]{
		ch:         make(chan T, capacity),
		policy:     policy,
		sampleRate: 10, // Sample: har 10 ta xabardan 1 tasini ol
	}
}

// Send — xabar yuboradi, backpressure siyosatiga ko'ra harakat qiladi
func (bc *BoundedChannel[T]) Send(ctx context.Context, item T) bool {
	switch bc.policy {

	case DropNewest:
		select {
		case bc.ch <- item:
			bc.sent.Add(1)
			return true
		default:
			// Kanal to'la — yangi xabarni tashla
			bc.dropped.Add(1)
			return false
		}

	case DropOldest:
		select {
		case bc.ch <- item:
			bc.sent.Add(1)
			return true
		default:
			// Kanal to'la — eng eski xabarni chiqarib, yangisini qo'y
			select {
			case <-bc.ch: // Eng eski xabarni o'chirish
				bc.dropped.Add(1)
			default:
			}
			select {
			case bc.ch <- item:
				bc.sent.Add(1)
				return true
			default:
				bc.dropped.Add(1)
				return false
			}
		}

	case Block:
		// Blocking — kanal bo'shguncha kutish
		bc.blocked.Add(1)
		select {
		case bc.ch <- item:
			bc.blocked.Add(-1)
			bc.sent.Add(1)
			return true
		case <-ctx.Done():
			bc.blocked.Add(-1)
			bc.dropped.Add(1)
			return false
		}

	case Sample:
		// Sampling — har N'chi xabarni o'tkazish
		total := bc.sent.Load() + bc.dropped.Load()
		if total%int64(bc.sampleRate) == 0 {
			select {
			case bc.ch <- item:
				bc.sent.Add(1)
				return true
			default:
				bc.dropped.Add(1)
				return false
			}
		}
		bc.dropped.Add(1)
		return false
	}

	return false
}

// Receive — xabar qabul qiladi
func (bc *BoundedChannel[T]) Receive() <-chan T {
	return bc.ch
}

// Stats — statistika
func (bc *BoundedChannel[T]) Stats() map[string]int64 {
	return map[string]int64{
		"sent":        bc.sent.Load(),
		"dropped":     bc.dropped.Load(),
		"blocked":     bc.blocked.Load(),
		"buffer_used": int64(len(bc.ch)),
		"buffer_cap":  int64(cap(bc.ch)),
	}
}

// DropRate — tashlab yuborish foizi
func (bc *BoundedChannel[T]) DropRate() float64 {
	sent := bc.sent.Load()
	dropped := bc.dropped.Load()
	total := sent + dropped
	if total == 0 {
		return 0
	}
	return float64(dropped) / float64(total) * 100
}

// AdaptiveBuffer — yuklanishga qarab bufer hajmini moslaydi
// (Адаптивный буфер / Adaptive Buffer)
type AdaptiveBuffer[T any] struct {
	normal   *BoundedChannel[T] // Oddiy holat
	overflow *BoundedChannel[T] // Yuklanish paytida
	monitor  chan struct{}       // Yuklanish signali
}

func NewAdaptiveBuffer[T any](normalCap, overflowCap int) *AdaptiveBuffer[T] {
	ab := &AdaptiveBuffer[T]{
		normal:   NewBoundedChannel[T](normalCap, DropNewest),
		overflow: NewBoundedChannel[T](overflowCap, DropOldest),
		monitor:  make(chan struct{}, 1),
	}
	go ab.monitorLoop()
	return ab
}

func (ab *AdaptiveBuffer[T]) monitorLoop() {
	ticker := time.NewTicker(time.Second)
	defer ticker.Stop()

	for range ticker.C {
		normalUsage := float64(len(ab.normal.ch)) / float64(cap(ab.normal.ch))
		if normalUsage > 0.8 {
			log.Printf("HIGH LOAD: normal buffer %.0f%% full", normalUsage*100)
			select {
			case ab.monitor <- struct{}{}:
			default:
			}
		}
	}
}
```

---

### `ws/conn.go` — Rate Limiting bilan WebSocket Connection

```go
package ws

import (
	"context"
	"encoding/json"
	"fmt"
	"log"
	"sync"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
	"yourapp/backpressure"
	"yourapp/ratelimit"
)

// ConnConfig — ulanish sozlamalari
type ConnConfig struct {
	// Message rate limiting
	MsgPerSecond float64 // Max msg/s per connection
	MsgBurst     float64 // Max burst

	// Bandwidth limiting (bytes)
	BytesPerSecond float64
	BytesBurst     float64

	// Send buffer
	SendBufferSize int
	SendPolicy     backpressure.DropPolicy
}

// DefaultConnConfig — production sozlamalari
func DefaultConnConfig() ConnConfig {
	return ConnConfig{
		MsgPerSecond:   10,   // 10 msg/s
		MsgBurst:       20,   // 20 ta burst
		BytesPerSecond: 64 * 1024, // 64KB/s
		BytesBurst:     256 * 1024, // 256KB burst
		SendBufferSize: 128,
		SendPolicy:     backpressure.DropNewest,
	}
}

// Client — rate limited WebSocket connection
type Client struct {
	ID   string
	conn *websocket.Conn
	hub  *Hub

	// Rate limiters
	msgLimiter  *ratelimit.TokenBucket
	byteLimiter *ratelimit.TokenBucket

	// Backpressure bilan send channel
	sendBuf *backpressure.BoundedChannel[OutgoingMessage]

	// Statistika
	msgReceived   int64
	msgDropped    int64
	bytesReceived int64
	rateLimited   int64

	config ConnConfig
	once   sync.Once
	ctx    context.Context
	cancel context.CancelFunc
}

// OutgoingMessage — yuborish uchun xabar
type OutgoingMessage struct {
	Type    string      `json:"type"`
	Payload interface{} `json:"payload"`
	SentAt  time.Time   `json:"sent_at"`
}

func NewClient(id string, conn *websocket.Conn, hub *Hub, cfg ConnConfig) *Client {
	ctx, cancel := context.WithCancel(context.Background())
	return &Client{
		ID:          id,
		conn:        conn,
		hub:         hub,
		msgLimiter:  ratelimit.NewTokenBucket(cfg.MsgBurst, cfg.MsgPerSecond),
		byteLimiter: ratelimit.NewTokenBucket(cfg.BytesBurst, cfg.BytesPerSecond),
		sendBuf:     backpressure.NewBoundedChannel[OutgoingMessage](cfg.SendBufferSize, cfg.SendPolicy),
		config:      cfg,
		ctx:         ctx,
		cancel:      cancel,
	}
}

// Send — xabar yuborish (backpressure bilan)
func (c *Client) Send(msg OutgoingMessage) bool {
	sent := c.sendBuf.Send(c.ctx, msg)
	if !sent {
		c.msgDropped++
		log.Printf("[%s] Send buffer full, dropped message (drop rate: %.1f%%)",
			c.ID, c.sendBuf.DropRate())
	}
	return sent
}

// ReadPump — xabarlarni o'qiydi (rate limit tekshiradi)
func (c *Client) ReadPump() {
	defer func() {
		c.hub.Unregister(c)
		c.Close("read pump stopped")
	}()

	// Max xabar hajmi (4KB)
	c.conn.SetReadLimit(4096)

	for {
		msgType, data, err := c.conn.Read(c.ctx)
		if err != nil {
			if websocket.CloseStatus(err) != websocket.StatusNormalClosure {
				log.Printf("[%s] Read error: %v", c.ID, err)
			}
			return
		}

		// ═══════════════════════════════════════════
		// RATE LIMITING — message
		// ═══════════════════════════════════════════
		allowed, waitTime := c.msgLimiter.Allow()
		if !allowed {
			c.rateLimited++
			log.Printf("[%s] Rate limited! Wait: %v (total limited: %d)",
				c.ID, waitTime, c.rateLimited)

			// Rate limit xabarini yuborish
			c.sendRateLimitError(waitTime)

			// Xabarni tashlab yuborish (yoki blok qilish)
			continue
		}

		// ═══════════════════════════════════════════
		// RATE LIMITING — bandwidth
		// ═══════════════════════════════════════════
		msgSize := float64(len(data))
		allowed, _ = c.byteLimiter.AllowN(msgSize)
		if !allowed {
			c.rateLimited++
			log.Printf("[%s] Bandwidth limited! Message size: %.0f bytes", c.ID, msgSize)
			c.sendRateLimitError(0)
			continue
		}

		c.msgReceived++
		c.bytesReceived += int64(len(data))

		// Xabarni qayta ishlash
		_ = msgType
		c.hub.Process(c, data)
	}
}

// WritePump — xabarlarni yuboradi (backpressure bilan)
func (c *Client) WritePump() {
	defer c.Close("write pump stopped")

	for {
		select {
		case msg, ok := <-c.sendBuf.Receive():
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

func (c *Client) sendRateLimitError(retryAfter time.Duration) {
	msg := OutgoingMessage{
		Type: "error",
		Payload: map[string]interface{}{
			"code":        "rate_limited",
			"message":     "Too many requests",
			"retry_after": retryAfter.Milliseconds(),
		},
		SentAt: time.Now(),
	}
	// Non-blocking send
	select {
	case c.sendBuf.Receive(): // dummy read to check
	default:
		c.sendBuf.Send(c.ctx, msg)
	}
}

func (c *Client) Close(reason string) {
	c.once.Do(func() {
		c.cancel()
		c.conn.Close(websocket.StatusNormalClosure, reason)
	})
}

// Stats — ulanish statistikasi
func (c *Client) Stats() map[string]interface{} {
	bufStats := c.sendBuf.Stats()
	return map[string]interface{}{
		"id":              c.ID,
		"msg_received":    c.msgReceived,
		"msg_dropped":     c.msgDropped,
		"bytes_received":  c.bytesReceived,
		"rate_limited":    c.rateLimited,
		"tokens_left":     fmt.Sprintf("%.1f", c.msgLimiter.Tokens()),
		"send_buffer":     bufStats,
		"drop_rate_pct":   fmt.Sprintf("%.1f", c.sendBuf.DropRate()),
	}
}
```

---

### `ws/handler.go` — Global Rate Limiter bilan

```go
package ws

import (
	"encoding/json"
	"log"
	"net/http"
	"sync"
	"time"

	"nhooyr.io/websocket"
	"yourapp/ratelimit"
)

// Hub — barcha ulanishlarni boshqaradi
type Hub struct {
	mu      sync.RWMutex
	clients map[string]*Client
}

func NewHub() *Hub {
	return &Hub{clients: make(map[string]*Client)}
}

func (h *Hub) Register(c *Client)   { h.mu.Lock(); h.clients[c.ID] = c; h.mu.Unlock() }
func (h *Hub) Unregister(c *Client) { h.mu.Lock(); delete(h.clients, c.ID); h.mu.Unlock() }

func (h *Hub) Process(sender *Client, data []byte) {
	var msg map[string]interface{}
	if err := json.Unmarshal(data, &msg); err != nil {
		return
	}
	// Echo back for demo
	sender.Send(OutgoingMessage{
		Type:    "echo",
		Payload: msg,
		SentAt:  time.Now(),
	})
}

// Handler — WebSocket handler (barcha rate limit qatlamlari bilan)
type Handler struct {
	hub       *Hub
	ipLimiter *ratelimit.IPLimiter

	// Global server-level rate limiter
	// (Глобальный ограничитель / Global Limiter)
	globalLimiter *ratelimit.TokenBucket
}

func NewHandler() *Handler {
	return &Handler{
		hub: NewHub(),
		// IP'dan: max 5 ulanish, 10 msg/s, 20 burst
		ipLimiter: ratelimit.NewIPLimiter(5, 10, 20),
		// Global: max 1000 ulanish/s server bo'yicha
		globalLimiter: ratelimit.NewTokenBucket(100, 1000),
	}
}

func (h *Handler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	clientIP := ratelimit.ExtractIP(r)

	// ═══════════════════════════════════════════
	// QADAM 1: Global server rate limit
	// ═══════════════════════════════════════════
	if allowed, wait := h.globalLimiter.Allow(); !allowed {
		w.Header().Set("Retry-After", wait.String())
		http.Error(w, "server is busy, try again later", http.StatusTooManyRequests)
		return
	}

	// ═══════════════════════════════════════════
	// QADAM 2: IP'ga asoslangan connection limit
	// ═══════════════════════════════════════════
	if !h.ipLimiter.AllowConnection(clientIP) {
		http.Error(w, "too many connections from your IP", http.StatusTooManyRequests)
		log.Printf("IP %s connection limit exceeded", clientIP)
		return
	}
	defer h.ipLimiter.ReleaseConnection(clientIP)

	// ═══════════════════════════════════════════
	// QADAM 3: WebSocket qabul qilish
	// ═══════════════════════════════════════════
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		OriginPatterns: []string{"localhost:*"},
	})
	if err != nil {
		log.Printf("Accept error: %v", err)
		return
	}

	// ═══════════════════════════════════════════
	// QADAM 4: Client yaratish (per-connection rate limit bilan)
	// ═══════════════════════════════════════════
	cfg := DefaultConnConfig()

	// VIP foydalanuvchilar uchun yuqoriroq limit
	// (haqiqiy loyihada JWT'dan role olish)
	if r.URL.Query().Get("vip") == "true" {
		cfg.MsgPerSecond = 100
		cfg.MsgBurst = 200
	}

	clientID := clientIP + "-" + r.URL.Query().Get("user_id")
	client := NewClient(clientID, conn, h.hub, cfg)
	h.hub.Register(client)

	log.Printf("Client connected: %s | IP: %s", clientID, clientIP)

	go client.WritePump()
	client.ReadPump() // Blocking
}

// StatsHandler — statistika endpoint
func (h *Handler) StatsHandler(w http.ResponseWriter, r *http.Request) {
	h.hub.mu.RLock()
	clients := make([]*Client, 0, len(h.hub.clients))
	for _, c := range h.hub.clients {
		clients = append(clients, c)
	}
	h.hub.mu.RUnlock()

	stats := make([]map[string]interface{}, 0, len(clients))
	for _, c := range clients {
		stats = append(stats, c.Stats())
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]interface{}{
		"total_clients":   len(clients),
		"global_tokens":   h.globalLimiter.Tokens(),
		"ip_limiter":      h.ipLimiter.Stats(),
		"clients":         stats,
	})
}
```

---

### `main.go`

```go
package main

import (
	"log"
	"net/http"

	"yourapp/ws"
)

func main() {
	handler := ws.NewHandler()

	mux := http.NewServeMux()
	mux.Handle("/ws", handler)
	mux.HandleFunc("/stats", handler.StatsHandler)
	mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		http.ServeFile(w, r, "index.html")
	})

	log.Println("Rate-limited WebSocket server :8080")
	log.Println("Test: wscat -c 'ws://localhost:8080/ws?user_id=alice'")
	log.Fatal(http.ListenAndServe(":8080", mux))
}
```

---

### Test HTML — Rate Limit simulyatsiyasi

```html
<!DOCTYPE html>
<html>
<head>
<title>Rate Limit Tester</title>
<style>
body{font-family:monospace;background:#0a0a1a;color:#e0e0e0;padding:20px;}
.card{background:#1a1a2e;border:1px solid #333;padding:15px;margin:10px 0;border-radius:8px;}
button{background:#1a3a1a;color:#00ff88;border:1px solid #00ff88;padding:8px 16px;border-radius:4px;cursor:pointer;margin:5px;}
button.red{background:#3a1a1a;color:#ff4444;border-color:#ff4444;}
#log{height:250px;overflow-y:auto;background:#050510;padding:10px;font-size:11px;}
.ok{color:#00ff88;} .err{color:#ff4444;} .warn{color:#ffaa00;} .info{color:#4488ff;}
.meter{height:20px;background:#333;border-radius:4px;margin:5px 0;overflow:hidden;}
.meter-fill{height:100%;background:#00ff88;transition:width 0.3s;}
</style>
</head>
<body>
<h1>⚡ Rate Limit Tester</h1>

<div class="card">
  <button onclick="connect()">Ulaning</button>
  <button class="red" onclick="disconnect()">Uzish</button>
  <span id="status">❌ Ulanmagan</span>
</div>

<div class="card">
  <h3>Spam Test</h3>
  <button onclick="sendBurst(10)">10 ta xabar</button>
  <button onclick="sendBurst(50)">50 ta xabar</button>
  <button onclick="sendBurst(100)">100 ta xabar</button>
  <button onclick="startContinuous()">Uzluksiz spam</button>
  <button class="red" onclick="stopContinuous()">To'xtatish</button>
  <div>
    <label>Tezlik: <input type="range" id="rate" min="1" max="100" value="10" oninput="updateRate()"> <span id="rate-val">10</span> msg/s</label>
  </div>
</div>

<div class="card">
  <h3>Statistika</h3>
  <div>Yuborildi: <span id="sent">0</span> | OK: <span id="ok-count" style="color:#00ff88">0</span> | Rate limited: <span id="limited" style="color:#ff4444">0</span></div>
  <div class="meter"><div class="meter-fill" id="success-meter" style="width:100%"></div></div>
  <small id="meter-label">Muvaffaqiyat: 100%</small>
</div>

<div class="card">
  <h3>Log</h3>
  <div id="log"></div>
</div>

<script>
let ws = null;
let sent = 0, okCount = 0, limitedCount = 0;
let spamTimer = null;
let rate = 10;

function connect() {
  ws = new WebSocket('ws://localhost:8080/ws?user_id=tester');
  ws.onopen = () => {
    document.getElementById('status').textContent = '✅ Ulandi';
    addLog('ok', 'WebSocket ulandi');
  };
  ws.onmessage = (e) => {
    const msg = JSON.parse(e.data);
    if (msg.type === 'error' && msg.payload.code === 'rate_limited') {
      limitedCount++;
      document.getElementById('limited').textContent = limitedCount;
      addLog('err', `Rate limited! Retry after: ${msg.payload.retry_after}ms`);
    } else if (msg.type === 'echo') {
      okCount++;
      document.getElementById('ok-count').textContent = okCount;
    }
    updateMeter();
  };
  ws.onclose = (e) => {
    document.getElementById('status').textContent = '❌ Uzildi: ' + (e.reason || e.code);
    stopContinuous();
  };
}

function disconnect() { if (ws) ws.close(1000); stopContinuous(); }

function sendOne() {
  if (!ws || ws.readyState !== WebSocket.OPEN) return;
  sent++;
  document.getElementById('sent').textContent = sent;
  ws.send(JSON.stringify({ type: 'message', text: 'Xabar #' + sent, ts: Date.now() }));
}

function sendBurst(n) {
  addLog('warn', `${n} ta xabar yuborilmoqda...`);
  for (let i = 0; i < n; i++) sendOne();
}

let spamInterval = null;
function startContinuous() {
  stopContinuous();
  addLog('info', `Uzluksiz spam boshlandi: ${rate} msg/s`);
  spamInterval = setInterval(sendOne, 1000/rate);
}

function stopContinuous() {
  if (spamInterval) { clearInterval(spamInterval); spamInterval = null; addLog('info', 'Spam to\'xtatildi'); }
}

function updateRate() {
  rate = parseInt(document.getElementById('rate').value);
  document.getElementById('rate-val').textContent = rate;
  if (spamInterval) { stopContinuous(); startContinuous(); }
}

function updateMeter() {
  const total = okCount + limitedCount;
  const pct = total > 0 ? (okCount/total*100) : 100;
  document.getElementById('success-meter').style.width = pct + '%';
  document.getElementById('success-meter').style.background = pct > 80 ? '#00ff88' : pct > 50 ? '#ffaa00' : '#ff4444';
  document.getElementById('meter-label').textContent = `Muvaffaqiyat: ${pct.toFixed(1)}%`;
}

function addLog(type, msg) {
  const log = document.getElementById('log');
  const t = new Date().toLocaleTimeString('uz', {fractionalSecondDigits:3});
  log.innerHTML += `<div class="${type}">[${t}] ${msg}</div>`;
  log.scrollTop = log.scrollHeight;
  if (log.children.length > 200) log.removeChild(log.firstChild);
}
</script>
</body>
</html>
```

---

## 🔍 3. Kodni Tahlil qilish

### Token Bucket ishlash mexanizmi

```
NewTokenBucket(capacity=5, rate=2) → har sekund 2 token qo'shiladi

t=0:    tokens=5.0  → Allow() → tokens=4.0 ✅
t=0:    tokens=4.0  → Allow() → tokens=3.0 ✅
t=0:    tokens=3.0  → Allow() → tokens=2.0 ✅
t=0:    tokens=2.0  → Allow() → tokens=1.0 ✅
t=0:    tokens=1.0  → Allow() → tokens=0.0 ✅ (burst tugadi)
t=0:    tokens=0.0  → Allow() → false, wait=500ms ❌

t=0.5s: tokens=1.0  (0.5s × 2 token/s = 1 token refill)
t=0.5s: tokens=1.0  → Allow() → tokens=0.0 ✅

t=1.0s: tokens=1.0  → Allow() → tokens=0.0 ✅ (steady state)
```

### Sliding Window Counter hisoblash

```
limit=10, window=1s

t=0.0s: window boshlandi, prev=0, curr=0
t=0.1s: 5 so'rov → curr=5
t=0.8s: 7 ta so'rov urinishi
  elapsed = 0.8s
  prevWeight = 1 - 0.8/1.0 = 0.2
  estimated = 0×0.2 + 5 = 5.0
  5.0 + 7 request = 12 > 10 → limit tegishicha qo'llanadi

t=1.0s: Yangi oyna
  prev = 5 (eski curr)
  curr = 0
  windowStart = now

t=1.3s: 3 so'rov urinishi
  elapsed = 0.3s
  prevWeight = 1 - 0.3/1.0 = 0.7
  estimated = 5×0.7 + 0 = 3.5
  3.5 + 3 = 6.5 < 10 → ✅
```

### Backpressure qatlamlari

```
Client → [conn.Read()] → [Rate Limiter] → [Hub.Process()] → [sendBuf] → [conn.Write()]

1. conn.Read() — OS buffer'dan o'qish (TCP level backpressure)
   Agar o'qilmasa → TCP receive window fills → sender sekinlaydi

2. Rate Limiter — application level
   Token tugasa → xabar tashlanadi yoki kutiladi

3. sendBuf (BoundedChannel) — WritePump uchun backpressure
   To'lsa → DROP yoki BLOCK (siyosatga ko'ra)
   WritePump sekin bo'lsa → sendBuf to'ladi → Drop siyosati ishlaydi
```

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: Rate limiter thread-safe emas

```go
// ❌ XATO — mutex yo'q, race condition!
type UnsafeLimiter struct {
    tokens float64
    // sync.Mutex YO'Q
}

func (l *UnsafeLimiter) Allow() bool {
    if l.tokens > 0 {
        l.tokens-- // DATA RACE — bir vaqtda 2 goroutine!
        return true
    }
    return false
}

// ✅ TO'G'RI — sync.Mutex bilan
func (l *SafeLimiter) Allow() bool {
    l.mu.Lock()
    defer l.mu.Unlock()
    // ...
}
```

### Xato 2: Rate limit xabarini yubormaslik

```go
// ❌ XATO — foydalanuvchiga nima bo'lganini aytmaslik
if !allowed {
    return // Foydalanuvchi xabar nima uchun yetmadi bilmaydi
}

// ✅ TO'G'RI — xato xabari yuborish
if !allowed {
    c.Send(OutgoingMessage{
        Type: "error",
        Payload: map[string]interface{}{
            "code":        "rate_limited",
            "retry_after": waitTime.Milliseconds(),
        },
    })
    return
}
```

### Xato 3: Buffer hajmi noto'g'ri tanlash

```go
// ❌ XATO — juda katta buffer (memory isrof)
sendCh := make(chan Message, 1_000_000) // 1M xabar × ?KB = GB RAM

// ❌ XATO — juda kichik buffer (tez to'ladi)
sendCh := make(chan Message, 1) // bitta xabar → darhol block

// ✅ TO'G'RI — maqbul hajm
// Hisob: max latency × throughput
// 1s lag × 100 msg/s = 100 buffer
// Xavfsizlik koeffitsienti × 2 = 200
sendCh := make(chan Message, 200)
```

### Xato 4: IP rate limit'da proxy IP ishlatish

```go
// ❌ XATO — barcha foydalanuvchilar bitta IP ko'rinadi (proxy/CDN)
ip := r.RemoteAddr // "10.0.0.1:1234" — load balancer IP!

// ✅ TO'G'RI — X-Forwarded-For tekshirish
// LEKIN: X-Forwarded-For'ni qo'shib yuborish mumkin
// Faqat ishonchli proxy'lardan qabul qilish:
func trustedIP(r *http.Request, trustedProxies []string) string {
    remoteIP, _, _ := net.SplitHostPort(r.RemoteAddr)
    isTrusted := false
    for _, proxy := range trustedProxies {
        if remoteIP == proxy {
            isTrusted = true
            break
        }
    }
    if isTrusted {
        if xff := r.Header.Get("X-Forwarded-For"); xff != "" {
            return strings.Split(xff, ",")[0]
        }
    }
    return remoteIP
}
```

### Xato 5: Rate limit'dan keyin ham goroutine ishlashi

```go
// ❌ XATO — Rate limited lekin goroutine o'qishni davom ettiradi
func (c *Client) ReadPump() {
    for {
        _, data, _ := c.conn.Read(ctx)
        if !c.limiter.Allow() {
            continue // O'qishni davom ettiradi! TCP buffer to'lmaydi → backpressure yo'q
        }
        process(data)
    }
}

// ✅ TO'G'RI — Rate limited bo'lganda ham xabarni "iiste'mol qilish"
// (TCP level backpressure uchun Read() chaqirilishi kerak)
// Lekin PROCESS qilmaslik:
func (c *Client) ReadPump() {
    for {
        _, data, _ := c.conn.Read(ctx) // Har doim o'qish (TCP window uchun)
        if !c.limiter.Allow() {
            sendError() // Foydalanuvchiga xabar
            continue    // Process qilmaslik
        }
        process(data) // Faqat ruxsat bo'lsa process
    }
}
```

---

## 🧪 5. Mashqlar (Tasks)

### Mashq 1 — Leaky Bucket implement qilish
`ratelimit/leaky_bucket.go` faylida Leaky Bucket algoritmini yozing. Worker goroutine bir tekis tezlikda xabarlarni chiqarsin. Token Bucket bilan taqqoslang: qaysi biri yaxshiroq?

### Mashq 2 — Per-room rate limiting
Xona (room) darajasida rate limit qo'shing: bitta xonada sekundiga maksimal 100 ta xabar. Xona "hot" bo'lsa (100 msg/s dan oshsa), yangi xabarlar 429 kodi bilan rad etilsin.

### Mashq 3 — Dynamic rate limiting
Foydalanuvchi rolini (user/premium/admin) hisobga olib, dinamik rate limit qo'shing:
- user: 5 msg/s
- premium: 30 msg/s
- admin: cheksiz

Role JWT'dan olinsin (Lesson 10 bilan birlashtirish).

### Mashq 4 — Backpressure monitoring
`/metrics` endpoint'i yarating. Har 10 sekundda quyidagilarni log'ga yozing:
- Drop rate % (har client uchun)
- Average send buffer fullness
- Agar drop rate > 10% bo'lsa → alert

### Mashq 5 — Circuit breaker
Agar bitta IP 1 daqiqada 3 marta rate limit'ga uchrasa → 5 daqiqaga bloklash (Circuit Breaker pattern). `blocked_until` vaqtini saqlash va tekshirish.

---

## 🚀 6. Mini Project: Real-Time Chat bilan To'liq Rate Limiting Stack

### Vazifa:
Barcha qatlamlarda rate limiting qo'llab-quvvatlangan chat server:

```
Qatlamlar:
1. Global:     Max 500 ulanish/s server'ga
2. IP:         Max 3 ulanish/IP, 20 msg/s/IP
3. User:       Max 10 msg/s (Token Bucket)
4. Room:       Max 100 msg/s/xona (Sliding Window)
5. Broadcast:  Max 1 ta broadcast/5s (admin uchun ham)
```

### Rate Limit Waterfall (Sharsharasi):

```go
func (h *Handler) handleMessage(client *Client, msg IncomingMessage) {
    // 1. Server global check
    if ok, _ := h.globalMsgLimiter.Allow(); !ok {
        client.sendError("server overloaded")
        return
    }

    // 2. IP check
    if ok, _ := h.ipLimiter.AllowMessage(client.IP); !ok {
        client.sendError("ip rate limited")
        return
    }

    // 3. User check (per connection)
    if ok, wait := client.msgLimiter.Allow(); !ok {
        client.sendRateLimitError(wait)
        return
    }

    // 4. Room check
    if room := h.roomManager.Get(msg.RoomID); room != nil {
        if ok := room.rateLimiter.Allow(); !ok {
            client.sendError("room is busy")
            return
        }
    }

    // 5. Broadcast check (admin only)
    if msg.Type == "broadcast" {
        if ok := h.broadcastLimiter.Allow(); !ok {
            client.sendError("broadcast rate limited: 1 per 5 seconds")
            return
        }
    }

    // Barcha tekshiruvlardan o'tdi → xabarni yuborish
    h.roomManager.Broadcast(msg)
}
```

---

## 🔁 Prompt 2: Production Tahlil

### Production-ready qilish uchun o'zgarishlar

**1. Redis'da distributed rate limiting**

```go
// Bitta serverda TokenBucket ishlaydi.
// Ko'p serverda esa har server o'z limitini kuzatadi →
// Amaliy limit = N × individual_limit → NOTO'G'RI!

// Yechim: Redis'da markaziy hisoblagich
// Redis'da Lua script (atomic):

local key = KEYS[1]
local limit = tonumber(ARGV[1])
local window = tonumber(ARGV[2])

local current = redis.call("INCR", key)
if current == 1 then
    redis.call("EXPIRE", key, window)
end

if current > limit then
    return 0  -- Bloklangan
else
    return 1  -- Ruxsat
end

// Go'da chaqirish:
func (rl *RedisLimiter) Allow(ctx context.Context, key string) (bool, error) {
    result, err := rl.redis.Eval(ctx, luaScript,
        []string{"ratelimit:" + key},
        rl.limit,
        rl.window.Seconds(),
    ).Int()
    return result == 1, err
}
```

**2. Backpressure signal server → client**

```go
// Server to'lib ketayotganida client'ga sekinlashishni aytish
// (HTTP/2'da SETTINGS_MAX_CONCURRENT_STREAMS ga o'xshash)

type BackpressureSignal struct {
    Type          string  `json:"type"`            // "backpressure"
    SuggestedRate float64 `json:"suggested_rate"`  // msg/s
    QueueDepth    int     `json:"queue_depth"`     // Server buffer to'lishi
    Action        string  `json:"action"`          // "slow_down" | "pause" | "resume"
}

// Server send buffer 80% to'lganda:
if bufUsage > 0.8 {
    client.Send(OutgoingMessage{
        Type: "backpressure",
        Payload: BackpressureSignal{
            Type:          "backpressure",
            SuggestedRate: client.config.MsgPerSecond * 0.5, // 50% kamaytir
            QueueDepth:    bufUsage * 100,
            Action:        "slow_down",
        },
    })
}

// Client tomonida (JavaScript):
ws.onmessage = (e) => {
    const msg = JSON.parse(e.data);
    if (msg.type === 'backpressure') {
        adjustSendRate(msg.payload.suggested_rate);
    }
};
```

---

### Ichki oqim — Step-by-Step

```
Client yubordi: {"type":"chat","text":"Salom!"}

1. conn.Read(ctx) → data = '{"type":"chat","text":"Salom!"}'
   OS TCP buffer'dan ma'lumot olindi

2. Rate Limiting Pipeline:
   ├─ c.msgLimiter.Allow():
   │   ├─ mu.Lock()
   │   ├─ elapsed = time.Since(lastTime) = 0.1s
   │   ├─ tokens += 0.1 × 10 = 1.0 → tokens = 6.0 (max 10)
   │   ├─ tokens >= 1 → tokens = 5.0
   │   ├─ mu.Unlock()
   │   └─ return true, 0
   │
   ├─ c.byteLimiter.AllowN(19): // "Salom!" = 19 byte
   │   └─ return true, 0
   │
   └─ c.hub.Process(c, data)

3. Hub.Process():
   └─ echo qilish → c.Send(OutgoingMessage{...})

4. c.Send():
   ├─ c.sendBuf.Send(ctx, msg):
   │   ├─ select { case c.ch <- msg: } ← non-blocking
   │   ├─ OK (buffer bo'sh)
   │   └─ return true
   └─ sent++

5. WritePump (background goroutine):
   ├─ <-c.sendBuf.Receive() → msg keldi
   ├─ writeCtx, cancel = context.WithTimeout(ctx, 10s)
   ├─ wsjson.Write(writeCtx, c.conn, msg)
   │   └─ JSON encode → TCP socket'ga yozish
   └─ cancel()

RATE LIMITED SCENARIO:
2. Rate Limiting Pipeline:
   ├─ c.msgLimiter.Allow():
   │   ├─ tokens = 0.0 (tugagan)
   │   ├─ waitTime = 100ms (0.1s)
   │   └─ return false, 100ms
   │
   ├─ c.rateLimited++
   ├─ c.sendRateLimitError(100ms)
   │   └─ sendBuf.Send(ErrorMsg)
   └─ continue (xabarni process qilmasdan o'tkazish)
```

---

### 100k Concurrent Connection Muammolari

```
100k ulanish, har birida Token Bucket:

MUAMMO 1: MEMORY — TOKEN BUCKET PER CONNECTION
────────────────────────────────────────────────
100k × TokenBucket struct ≈ 100k × 64 bytes = 6.4MB
← Qabul qilinishi mumkin ✅

Lekin: har birida sync.Mutex
100k × sync.Mutex ≈ 100k × 8 bytes = 800KB ← ok

MUAMMO 2: DISTRIBUTED RATE LIMITING
─────────────────────────────────────
10 server instance:
Server 1: user "alice" → 5 msg/s limit → 5 xabar OK
Server 2: user "alice" → 5 msg/s limit → 5 xabar OK
Natija: "alice" aslida 50 msg/s yubordi! (10×5)

Yechim: Redis rate limiting
  Har server Redis'ga "increment" yuboradi
  Redis atomic counter → haqiqiy global limit

Muammo: Redis latency (1–5ms per check)
  1M msg/s → 1M Redis call/s → Redis bottleneck!

Yechim: Local + Remote hybrid
  Local: per-request quick check (in-memory, approximate)
  Remote: per-second sync bilan Redis update
  Yoki: token bucket'ni 10 serverga bo'lish
  (har server limit/10 ta cheklaydi, global ≈ to'g'ri)

MUAMMO 3: BACKPRESSURE STORM
──────────────────────────────
100k ulanish, hammasi bir vaqtda to'lib ketsa:
100k × drop_policy_check = CPU spike

Yechim: Tiered approach
  Tier 1: sendBuf check O(1) — tez
  Tier 2: Rate limit check O(1) — tez
  Tier 3: Global limiter O(1) — tez
  (Barchasi constant time — 100k muammo emas)

MUAMMO 4: HOT CHANNEL
───────────────────────
Bitta xona: 50k foydalanuvchi × 10 msg/s = 500k msg/s
Broadcast: 50k × write → 50k goroutine'da parallel write

Yechim: Room-level rate limiting
  Room: max 1000 msg/s (hard limit)
  Fan-out'da: batch write + goroutine pool

MUAMMO 5: RATE LIMIT BYPASS
─────────────────────────────
Attacker 100 ta IP'dan har birida 3 ulanish:
100 × 3 × 10 msg/s = 3000 msg/s (limit'dan o'tib ketdi!)

Yechim: User-level global limit (JWT'dan userID)
  Foydalanuvchi nechta IP'dan ulangan bo'lmasin →
  Redis'da userID bilan global limit
```

---

### Murakkab Real-World Project

**"Multi-tier Rate Limited API Gateway for WebSocket"**

Ko'p tenant (B2B SaaS) uchun WebSocket gateway:

```
QATLAMLAR:
├── L1: Global server (100k req/s, nginx'dan oldin)
├── L2: Tenant (kompaniya) (1000 req/s per tenant)
├── L3: API key (100 req/s per key)
├── L4: User (10 req/s per user)
└── L5: Endpoint (specific action limit)

DINAMIK LIMIT:
├── Tenant'ning plan'iga qarab: Free/Pro/Enterprise
├── Real-time limit o'zgartirish (admin panel'dan)
├── Temporary boost (marketing aksiyasi uchun)
└── Throttling (asta-sekin kamaytirish, to'satdan emas)

THROTTLING STRATEGIYASI:
100% → 80% → 60% → 40% → 20% → Block
(Har qadam 10 sekundda, to'satdan block qilmaslik)

MONITORING:
├── Prometheus: rate_limited_requests_total{tenant,endpoint}
├── Grafana: Real-time dashboard
├── Alert: Agar tenant limit'ning 90%'ini ishlatsa → email
└── Slack: Agar DDoS detected → immediate alert

ARXITEKTURA:
Client → Nginx (connection limit) → Go Gateway → Backend Services
                                         │
                                    Redis Cluster
                                    (distributed counters)
                                         │
                                    Prometheus
                                         │
                                    Grafana Dashboard
```

---

## 🧠 Senior Insight

### Productionda qayerda ishlatiladi?

**Discord** — Message rate: 5 msg/s per user, 50 msg/s per channel. Exceeded → 429 + retry_after.

**Twitch Chat** — 20 msg/30s (regular), 100 msg/30s (subscriber). Mod'lar uchun cheksiz. Bot API: 7500 msg/30s.

**Binance WebSocket** — Incoming message rate: 5 req/s. Order'lar: alohida limit. Limit oshganda → disconnect.

**Cloudflare** — WebSocket'da global rate limiting. IP, ASN, country darajasida. DDoS protection.

### Katta tizimlarda uchraydigan xatolar

**1. Rate limit'dan keyingi goroutine isrof**
```
Muammo: Rate limited message'ni tashlab, goroutine davom etadi
        Lekin conn.Read() CHAQIRILMAYDI → TCP receive window fills
        → Sender (client) avtomatik sekinlaydi (TCP backpressure)
        → Bu yaxshi! TCP o'z-o'zi boshqaradi
        LEKIN: agar conn.Read() loop to'xtasa → ulanish öladi
Qoida: DOIM conn.Read() chaqirish, faqat process qilmaslik
```

**2. Memory leak — rate limit entry'lar to'planishi**
```
Muammo: 1M unique IP keldi → 1M IPEntry → RAM to'ldi
        (har IP faqat bir marta ulangan, lekin entry qolmoqda)
Yechim: TTL + cleanup goroutine
        lastSeen'dan 5+ daqiqa o'tgan va connCount=0 → delete
```

**3. Clock drift distributed sistemalarda**
```
Muammo: 5 server, soatlar bir-biridan 500ms farq qiladi
        Token bucket "oxirgi vaqt" asosida hisoblaydi
        → Har server turli token'lar qo'shadi
Yechim: NTP (Network Time Protocol) sinxronizatsiyasi
        Yoki: Redis'da absolute timestamp'lar (local clock emas)
```

**4. Retry storm backfire**
```
Muammo: Client rate limited → 429 → darhol retry
        10k client × 429 × darhol retry → yanada ko'p load
        Server yanada ko'proq rate limit → cheksiz loop
Yechim: Retry-After header + client-side backoff
        429 qabul qilganda: exponential backoff (Lesson 11)
        Server: Retry-After: 5 (5 sekund kutish)
```

---

*Keyingi dars: **Lesson 14 — Memory Optimization va High-Load Muammolari***

*Davom etish uchun: **NEXT** yozing*
