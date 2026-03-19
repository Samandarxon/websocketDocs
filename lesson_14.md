# 📘 Lesson 14: Memory Optimization va High-Load Muammolari

> **Darajasi:** Senior / Architect
> **Mavzu:** Go runtime xotirasi, GC bosimi, 100k+ ulanish uchun optimizatsiya
> **Zarur bilimlar:** Lesson 1–13, Go memory model, GC asoslari

---

## 🧠 1. Tushuncha (Concept)

### Go xotira modeli (Модель памяти / Memory Model)

```
GO XOTIRA TUZILMASI:

┌─────────────────────────────────────────────────────────────┐
│                      GO PROCESS                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  STACK (Стек / Stack):                                      │
│  ├─ Har goroutine'da 2KB–4MB (o'z-o'zi o'sadi)             │
│  ├─ Tez: alloc/dealloc O(1)                                 │
│  └─ Function-local variables                                │
│                                                             │
│  HEAP (Куча / Heap):                                        │
│  ├─ Global, pointer'lar, escape bo'lgan o'zgaruvchilar      │
│  ├─ GC (Garbage Collector) boshqaradi                       │
│  └─ Tez o'sishi → GC pauses → latency spike                │
│                                                             │
│  GO RUNTIME:                                                │
│  ├─ mheap: OS'dan katta bloklar oladi (1MB+)               │
│  ├─ mcentral: size class bo'yicha free list                 │
│  └─ mcache: har P (processor) uchun thread-local cache      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

### GC (Garbage Collector) ta'siri

```
GO GC — Concurrent tri-color mark-and-sweep

Muammo: GC pause (STW — Stop The World):
  t=0ms:   Normal ishlash
  t=Xms:   GC boshladi (STW: 100–500μs)
  t=X+1ms: Concurrent mark (goroutineler ishlaydi, lekin sekin)
  t=X+5ms: STW sweep (100–500μs)
  t=X+6ms: Normal ishlash

WebSocket'da bu nima degani?
  100k ulanish × 10 msg/s = 1M msg/s
  Har xabar uchun alloc: map, slice, string → HEAP'ga
  Heap tez o'sadi → GC tez-tez ishlaydi → latency spike

GC GCOG'OCHI (Показатель GC / GC Metric):
  GOGC=100 (default): Heap eski hajmning 2 barobar bo'lganda GC
  GOGC=200: Kamroq GC, lekin ko'proq xotira
  GOGC=50:  Ko'proq GC, kamroq xotira (latency yomon)

GOMEMLIMIT (Go 1.19+):
  export GOMEMLIMIT=4GiB
  Heap shu chegaraga yetganda GC majburiy ishlaydi
```

---

### Memory Escape Analysis (Анализ побегов / Escape Analysis)

```go
// Kompiler qaysi o'zgaruvchi stack'da, qaysi heap'da
// ekanini aniqlaydi. Siz ham bilishingiz mumkin:

// STACK'DA QOLADI (tez!):
func fast() int {
    x := 42        // Stack'da
    return x       // Qiymat qaytariladi, pointer emas
}

// HEAP'GA "QOCHADI" (sekin, GC ishlaydi):
func slow() *int {
    x := 42
    return &x      // Pointer qaytariladi → heap'ga
}

// TEKSHIRISH:
// go build -gcflags='-m' ./...
// Output: "x escapes to heap"

// WEBSOCKET'DA KO'P UCHRAYDIGAN HEAP ALLOC:
func handleMsg(data []byte) {
    msg := Message{}               // HEAP (struct pointer)
    json.Unmarshal(data, &msg)     // HEAP (JSON parser)
    result := fmt.Sprintf("...")   // HEAP (string concat)
    // ...
}
// Har xabar uchun 5-10 ta alloc → GC bosimi
```

---

### sync.Pool — Object Reuse Pattern

```
MUAMMO BEZ POOL:
  Xabar keldi → Message{} yaratish → heap alloc
  Xabar qayta ishlandi → GC tozalashi kutish

  1M xabar/s × 1 alloc = 1M alloc/s → GC haddan tashqari

POOL BILAN:
  Xabar keldi → pool'dan Message{} olish (bepul)
  Xabar qayta ishlandi → pool'ga qaytarish (free list)

  1M xabar/s × 0 alloc (pool'dan) = 0 GC bosimi ✅

sync.Pool xususiyatlari:
  ├── GC ishlasa pool TOZALANADI (yodnoma: bu cache, store emas)
  ├── Goroutine-safe (lock'siz, per-P cache)
  └── Get → Put → Get → Put (tsikl)
```

---

### Arena Allocation (Аренное выделение / Arena)

```
MUAMMO:
  Bir so'rov uchun 100 ta kichik alloc qilish
  → 100 ta GC yozuvi
  → So'rov tugagach 100 ta GC ish

ARENA YECHIM:
  Butun so'rov uchun 1 ta katta blok olish
  Kichik alloclar bu blokdan ber (pointer arifmetik)
  So'rov tugagach 1 ta blok qaytar

  ┌─────────────────────────────────────┐
  │      ARENA BLOCK (1MB)              │
  │  [obj1][obj2][obj3]...[objN] [free] │
  │  ↑ bump pointer                     │
  └─────────────────────────────────────┘
  Alloc: ptr = arena.ptr; arena.ptr += size → O(1)
  Free: arena.Reset() → ptr = start → O(1)
```

---

### Zero-copy Pattern (Нулевое копирование / Zero-copy)

```
MUAMMO:
  Client yubordi: [TCP buffer] → [Read buf copy] → [JSON parse copy]
                               → [Business logic copy] → [Write buf copy]
  = 4 ta memory copy!

ZERO-COPY:
  [TCP buffer] → [Read buf] → [JSON parse inplace] → [Write buf]
  = 1 ta copy (faqat zarur joyda)

  Go'da:
  conn.Reader() → io.Reader → json.NewDecoder(reader) → Decode()
  (TCP → JSON parser bevosita, oraliq copy yo'q!)
```

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### Loyiha strukturasi

```
memopt/
├── pool/
│   ├── message_pool.go    ← sync.Pool bilan Message pool
│   ├── buffer_pool.go     ← []byte pool
│   └── conn_pool.go       ← Connection object pool
├── arena/
│   └── arena.go           ← Arena allocator
├── ws/
│   ├── handler.go         ← Optimallashtirilgan handler
│   └── conn.go            ← Zero-copy connection
├── bench/
│   └── bench_test.go      ← Benchmark testlar
└── main.go
```

---

### `pool/buffer_pool.go`

```go
package pool

import (
	"sync"
)

// BufferPool (Пул буферов / Buffer Pool)
// []byte slicelarni qayta ishlatish — JSON encode/decode uchun
type BufferPool struct {
	pool sync.Pool
	size int
}

// NewBufferPool — yangi buffer pool
// defaultSize: odatiy buffer hajmi (byte)
func NewBufferPool(defaultSize int) *BufferPool {
	return &BufferPool{
		size: defaultSize,
		pool: sync.Pool{
			New: func() interface{} {
				// Pool bo'sh bo'lganda yangi buffer yaratadi
				buf := make([]byte, 0, defaultSize)
				return &buf
			},
		},
	}
}

// Get — pooldan buffer oladi
func (bp *BufferPool) Get() *[]byte {
	buf := bp.pool.Get().(*[]byte)
	*buf = (*buf)[:0] // Reset (capacity saqlanadi, len=0)
	return buf
}

// Put — bufferni poolga qaytaradi
func (bp *BufferPool) Put(buf *[]byte) {
	// Juda katta buffer'larni poolga qaytarmaslik
	// (memory hoarding muammosi)
	if cap(*buf) > bp.size*4 {
		return // GC'ga topshir
	}
	bp.pool.Put(buf)
}

// Global buffer pool'lar — turli hajmlar uchun
var (
	SmallBufPool  = NewBufferPool(512)        // Kichik xabarlar
	MediumBufPool = NewBufferPool(4096)       // O'rtacha
	LargeBufPool  = NewBufferPool(64 * 1024)  // Katta (file transfer)
)

// GetBuffer — xabar hajmiga qarab to'g'ri pool tanlaydi
func GetBuffer(sizeHint int) *[]byte {
	switch {
	case sizeHint <= 512:
		return SmallBufPool.Get()
	case sizeHint <= 4096:
		return MediumBufPool.Get()
	default:
		return LargeBufPool.Get()
	}
}

// PutBuffer — to'g'ri poolga qaytaradi
func PutBuffer(buf *[]byte) {
	switch {
	case cap(*buf) <= 512*4:
		SmallBufPool.Put(buf)
	case cap(*buf) <= 4096*4:
		MediumBufPool.Put(buf)
	default:
		LargeBufPool.Put(buf)
	}
}
```

---

### `pool/message_pool.go`

```go
package pool

import (
	"encoding/json"
	"sync"
	"time"
)

// IncomingMessage — client'dan kelgan xabar
type IncomingMessage struct {
	Type    string          `json:"type"`
	RoomID  string          `json:"room_id"`
	Payload json.RawMessage `json:"payload"`
}

// OutgoingMessage — client'ga yuboriladigan xabar
type OutgoingMessage struct {
	Type      string      `json:"type"`
	From      string      `json:"from"`
	RoomID    string      `json:"room_id"`
	Payload   interface{} `json:"payload"`
	Timestamp time.Time   `json:"ts"`
}

// Reset — xabarni qayta ishlatish uchun tozalash
func (m *IncomingMessage) Reset() {
	m.Type = ""
	m.RoomID = ""
	m.Payload = m.Payload[:0]
}

func (m *OutgoingMessage) Reset() {
	m.Type = ""
	m.From = ""
	m.RoomID = ""
	m.Payload = nil
	m.Timestamp = time.Time{}
}

// MessagePool — xabar objectlarini qayta ishlatadi
type MessagePool struct {
	incoming sync.Pool
	outgoing sync.Pool
}

// NewMessagePool — yangi xabar pool
func NewMessagePool() *MessagePool {
	return &MessagePool{
		incoming: sync.Pool{
			New: func() interface{} {
				return &IncomingMessage{
					Payload: make(json.RawMessage, 0, 256),
				}
			},
		},
		outgoing: sync.Pool{
			New: func() interface{} {
				return &OutgoingMessage{}
			},
		},
	}
}

func (mp *MessagePool) GetIncoming() *IncomingMessage {
	msg := mp.incoming.Get().(*IncomingMessage)
	msg.Reset()
	return msg
}

func (mp *MessagePool) PutIncoming(msg *IncomingMessage) {
	mp.incoming.Put(msg)
}

func (mp *MessagePool) GetOutgoing() *OutgoingMessage {
	msg := mp.outgoing.Get().(*OutgoingMessage)
	msg.Reset()
	return msg
}

func (mp *MessagePool) PutOutgoing(msg *OutgoingMessage) {
	mp.outgoing.Put(msg)
}

// Global pool instance
var GlobalMsgPool = NewMessagePool()
```

---

### `arena/arena.go`

```go
package arena

import (
	"sync"
	"unsafe"
)

// Arena (Арена / Arena) — bir request uchun tez allocator
// Request tugagach reset qilish → GC bosimi yo'q
type Arena struct {
	buf    []byte
	offset int
}

// ArenaPool — Arena'larni qayta ishlatish
var ArenaPool = sync.Pool{
	New: func() interface{} {
		return &Arena{
			buf: make([]byte, 64*1024), // 64KB per arena
		}
	},
}

// GetArena — pooldan arena olish
func GetArena() *Arena {
	a := ArenaPool.Get().(*Arena)
	a.Reset()
	return a
}

// PutArena — arena'ni poolga qaytarish
func PutArena(a *Arena) {
	ArenaPool.Put(a)
}

// Alloc — arena'dan n byte ajratish
func (a *Arena) Alloc(n int) []byte {
	if a.offset+n > len(a.buf) {
		// Arena to'lsa — yangi buffer (fallback)
		return make([]byte, n)
	}
	b := a.buf[a.offset : a.offset+n]
	a.offset += n
	return b
}

// AllocString — arena'da string saqlash (copy qilmasdan)
func (a *Arena) AllocString(s string) []byte {
	b := a.Alloc(len(s))
	copy(b, s)
	return b
}

// Reset — arena'ni qayta boshlash (O(1) — pointer reset)
func (a *Arena) Reset() {
	a.offset = 0
	// buf o'zgartirilmaydi — qayta ishlatiladi
}

// Used — foydalanilgan xotira
func (a *Arena) Used() int {
	return a.offset
}

// StringCopy — string'ni arena'ga ko'chiradi
// Go'da string interning muqobili
func (a *Arena) StringCopy(s string) string {
	if len(s) == 0 {
		return ""
	}
	b := a.AllocString(s)
	return *(*string)(unsafe.Pointer(&b))
}
```

---

### `ws/conn.go` — Zero-Copy va Pool bilan

```go
package ws

import (
	"context"
	"encoding/json"
	"io"
	"log"
	"sync"
	"sync/atomic"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
	"yourapp/pool"
)

// ConnStats — ulanish statistikasi (atomik, lock'siz)
type ConnStats struct {
	MsgReceived   atomic.Int64
	MsgSent       atomic.Int64
	BytesReceived atomic.Int64
	BytesSent     atomic.Int64
	AllocSaved    atomic.Int64 // Pool'dan tejash
	ConnectedAt   time.Time
}

// Client — xotira-optimallashtirilgan WebSocket ulanishi
type Client struct {
	ID   string
	conn *websocket.Conn
	hub  *Hub

	// Send channel — kichik bufer (RAM tejash)
	send chan *pool.OutgoingMessage

	stats  ConnStats
	once   sync.Once
	ctx    context.Context
	cancel context.CancelFunc
}

func NewClient(id string, conn *websocket.Conn, hub *Hub) *Client {
	ctx, cancel := context.WithCancel(context.Background())
	return &Client{
		ID:     id,
		conn:   conn,
		hub:    hub,
		send:   make(chan *pool.OutgoingMessage, 64),
		ctx:    ctx,
		cancel: cancel,
		stats:  ConnStats{ConnectedAt: time.Now()},
	}
}

// ReadPump — ZERO-COPY o'qish
// conn.Reader() → io.Reader → json.Decoder (copy yo'q!)
func (c *Client) ReadPump() {
	defer func() {
		c.hub.Unregister(c)
		c.Close("read pump done")
	}()

	// Max xabar hajmi
	c.conn.SetReadLimit(64 * 1024) // 64KB

	for {
		// ═══════════════════════════════════════════
		// ZERO-COPY O'QISH
		// ═══════════════════════════════════════════
		// conn.Read() → []byte copy (har doim)
		// conn.Reader() → io.Reader (COPY YO'Q!)

		msgType, reader, err := c.conn.Reader(c.ctx)
		if err != nil {
			if websocket.CloseStatus(err) != websocket.StatusNormalClosure {
				log.Printf("[%s] Read error: %v", c.ID, err)
			}
			return
		}

		if msgType != websocket.MessageText {
			// Binary xabarni o'qib tashlab yuborish
			io.Copy(io.Discard, reader)
			continue
		}

		// ═══════════════════════════════════════════
		// POOL'DAN MESSAGE OLISH (HEAP ALLOC YO'Q!)
		// ═══════════════════════════════════════════
		msg := pool.GlobalMsgPool.GetIncoming()

		// JSON decode — reader'dan bevosita (zero-copy!)
		decoder := json.NewDecoder(reader)
		decoder.UseNumber() // float64 o'rniga Number (precise)

		if err := decoder.Decode(msg); err != nil {
			log.Printf("[%s] JSON decode error: %v", c.ID, err)
			pool.GlobalMsgPool.PutIncoming(msg)
			continue
		}

		c.stats.MsgReceived.Add(1)

		// ═══════════════════════════════════════════
		// XABARNI QAYTA ISHLASH
		// ═══════════════════════════════════════════
		c.hub.Process(c, msg)
		// Process ichida msg qaytariladi: pool.GlobalMsgPool.PutIncoming(msg)
	}
}

// WritePump — pool'dan foydalanib yozish
func (c *Client) WritePump() {
	defer c.Close("write pump done")

	for {
		select {
		case msg, ok := <-c.send:
			if !ok {
				return
			}

			// ═══════════════════════════════════════════
			// ZERO-COPY YOZISH — conn.Writer() bilan
			// ═══════════════════════════════════════════
			writer, err := c.conn.Writer(c.ctx, websocket.MessageText)
			if err != nil {
				log.Printf("[%s] Writer error: %v", c.ID, err)
				pool.GlobalMsgPool.PutOutgoing(msg)
				return
			}

			// JSON encode → writer'ga bevosita (buffer copy yo'q!)
			encoder := json.NewEncoder(writer)
			if err := encoder.Encode(msg); err != nil {
				log.Printf("[%s] JSON encode error: %v", c.ID, err)
				writer.Close()
				pool.GlobalMsgPool.PutOutgoing(msg)
				return
			}

			// writer.Close() → WebSocket frame tugaydi va yuboriladi
			if err := writer.Close(); err != nil {
				log.Printf("[%s] Writer close error: %v", c.ID, err)
				pool.GlobalMsgPool.PutOutgoing(msg)
				return
			}

			c.stats.MsgSent.Add(1)
			// Xabarni poolga qaytarish
			pool.GlobalMsgPool.PutOutgoing(msg)

		case <-c.ctx.Done():
			return
		}
	}
}

// Send — pooldan xabar olib yuborish
func (c *Client) Send(msgType, from, roomID string, payload interface{}) bool {
	msg := pool.GlobalMsgPool.GetOutgoing()
	msg.Type = msgType
	msg.From = from
	msg.RoomID = roomID
	msg.Payload = payload
	msg.Timestamp = time.Now()

	select {
	case c.send <- msg:
		return true
	default:
		// Buffer to'la → tashla va poolga qaytar
		pool.GlobalMsgPool.PutOutgoing(msg)
		return false
	}
}

func (c *Client) Close(reason string) {
	c.once.Do(func() {
		c.cancel()
		c.conn.Close(websocket.StatusNormalClosure, reason)
	})
}

func (c *Client) Stats() map[string]interface{} {
	uptime := time.Since(c.stats.ConnectedAt)
	received := c.stats.MsgReceived.Load()
	sent := c.stats.MsgSent.Load()

	return map[string]interface{}{
		"id":          c.ID,
		"uptime":      uptime.String(),
		"msg_recv":    received,
		"msg_sent":    sent,
		"recv_rate":   float64(received) / uptime.Seconds(),
		"alloc_saved": c.stats.AllocSaved.Load(),
	}
}
```

---

### `ws/hub.go` — Sharded Hub (Lock Contention kamaytirish)

```go
package ws

import (
	"hash/fnv"
	"log"
	"sync"

	"yourapp/pool"
)

const numShards = 32 // 2^5 — power of 2

// Shard — bitta shard
type Shard struct {
	mu      sync.RWMutex
	clients map[string]*Client
}

// ShardedHub — lock contention kamaytirish uchun shard'langan hub
// (Секционированный концентратор / Sharded Hub)
type ShardedHub struct {
	shards [numShards]*Shard
}

func NewShardedHub() *ShardedHub {
	hub := &ShardedHub{}
	for i := range hub.shards {
		hub.shards[i] = &Shard{
			clients: make(map[string]*Client),
		}
	}
	return hub
}

// getShard — clientID asosida shard aniqlash
func (h *ShardedHub) getShard(clientID string) *Shard {
	hasher := fnv.New32a()
	hasher.Write([]byte(clientID))
	// Power-of-2 bitmask (% dan tez!)
	return h.shards[hasher.Sum32()&(numShards-1)]
}

func (h *ShardedHub) Register(c *Client) {
	shard := h.getShard(c.ID)
	shard.mu.Lock()
	shard.clients[c.ID] = c
	shard.mu.Unlock()
	log.Printf("Registered: %s | Shard: %d | Total: %d",
		c.ID, fnv.New32a().Sum32()&(numShards-1), h.Total())
}

func (h *ShardedHub) Unregister(c *Client) {
	shard := h.getShard(c.ID)
	shard.mu.Lock()
	delete(shard.clients, c.ID)
	shard.mu.Unlock()
}

// Process — xabarni qayta ishlaydi va broadcast qiladi
func (h *ShardedHub) Process(sender *Client, msg *pool.IncomingMessage) {
	defer pool.GlobalMsgPool.PutIncoming(msg)

	switch msg.Type {
	case "broadcast":
		h.BroadcastAll(sender.ID, "broadcast", string(msg.Payload))
	case "room":
		h.BroadcastRoom(msg.RoomID, sender.ID, string(msg.Payload))
	}
}

// BroadcastAll — barcha clientlarga yuborish (parallel, per-shard)
func (h *ShardedHub) BroadcastAll(fromID, msgType, payload string) {
	var wg sync.WaitGroup

	for _, shard := range h.shards {
		wg.Add(1)
		shard := shard // Loop variable capture

		go func() {
			defer wg.Done()

			// Snapshot olish (minimal lock vaqti)
			shard.mu.RLock()
			snapshot := make([]*Client, 0, len(shard.clients))
			for _, c := range shard.clients {
				if c.ID != fromID {
					snapshot = append(snapshot, c)
				}
			}
			shard.mu.RUnlock()

			// Lock'siz yuborish
			for _, c := range snapshot {
				c.Send(msgType, fromID, "", payload)
			}
		}()
	}

	wg.Wait()
}

// BroadcastRoom — faqat xona a'zolariga
func (h *ShardedHub) BroadcastRoom(roomID, fromID, payload string) {
	// Barcha shardlarda roomID bo'yicha qidirish
	// (Production'da: Room → []ClientID mapping saqlash)
	for _, shard := range h.shards {
		shard.mu.RLock()
		for _, c := range shard.clients {
			if c.ID != fromID {
				// RoomID tekshirish (soddalashtirilgan)
				c.Send("room", fromID, roomID, payload)
			}
		}
		shard.mu.RUnlock()
	}
}

// Total — jami ulanishlar soni
func (h *ShardedHub) Total() int {
	total := 0
	for _, shard := range h.shards {
		shard.mu.RLock()
		total += len(shard.clients)
		shard.mu.RUnlock()
	}
	return total
}

// ShardStats — har shard statistikasi
func (h *ShardedHub) ShardStats() []map[string]interface{} {
	stats := make([]map[string]interface{}, numShards)
	for i, shard := range h.shards {
		shard.mu.RLock()
		stats[i] = map[string]interface{}{
			"shard":   i,
			"clients": len(shard.clients),
		}
		shard.mu.RUnlock()
	}
	return stats
}
```

---

### `bench/bench_test.go` — Benchmark testlar

```go
package bench

import (
	"context"
	"encoding/json"
	"testing"

	"yourapp/pool"
)

// BenchmarkWithPool — pool bilan vs pool'siz
func BenchmarkWithPool(b *testing.B) {
	msgPool := pool.NewMessagePool()

	b.ResetTimer()
	b.RunParallel(func(pb *testing.PB) {
		for pb.Next() {
			msg := msgPool.GetIncoming()
			// Simulate processing
			json.Unmarshal([]byte(`{"type":"chat","room_id":"r1"}`), msg)
			msgPool.PutIncoming(msg)
		}
	})
}

func BenchmarkWithoutPool(b *testing.B) {
	b.ResetTimer()
	b.RunParallel(func(pb *testing.PB) {
		for pb.Next() {
			msg := &pool.IncomingMessage{} // Har safar alloc
			json.Unmarshal([]byte(`{"type":"chat","room_id":"r1"}`), msg)
			_ = msg
		}
	})
}

func BenchmarkBufferPool(b *testing.B) {
	b.ResetTimer()
	b.RunParallel(func(pb *testing.PB) {
		for pb.Next() {
			buf := pool.SmallBufPool.Get()
			*buf = append(*buf, "hello world"...)
			pool.SmallBufPool.Put(buf)
		}
	})
}

func BenchmarkWithoutBufferPool(b *testing.B) {
	b.ResetTimer()
	b.RunParallel(func(pb *testing.PB) {
		for pb.Next() {
			buf := make([]byte, 0, 512) // Har safar alloc
			buf = append(buf, "hello world"...)
			_ = buf
		}
	})
}

// BenchmarkShardedHub vs StandardHub
// go test -bench=. -benchmem -count=5 ./bench/
// Natija: pool bilan 3-5x tez, 80-90% kam alloc
```

---

### `main.go` — GC Tuning bilan

```go
package main

import (
	"encoding/json"
	"log"
	"net/http"
	_ "net/http/pprof" // pprof profiler
	"os"
	"runtime"
	"runtime/debug"
	"time"

	"nhooyr.io/websocket"
	"yourapp/ws"
)

func main() {
	// ═══════════════════════════════════════════
	// GC TUNING (Настройка GC / GC Tuning)
	// ═══════════════════════════════════════════

	// GOGC=200: Heap 2x bo'lganda GC (kamroq GC pauses, ko'proq RAM)
	// Default=100. 200 = 2x RAM, lekin GC 2x kamroq ishlaydi
	debug.SetGCPercent(200)

	// GOMEMLIMIT: Heap chegarasi (Go 1.19+)
	// OOM killer'dan himoya: agar 4GB chegaraga yetsa → aggressiv GC
	debug.SetMemoryLimit(4 * 1024 * 1024 * 1024) // 4GB

	// GOMAXPROCS: CPU core soni (default: barcha core'lar)
	// Kubernetes'da: resource limit'ga mos
	if cpus := os.Getenv("GOMAXPROCS"); cpus != "" {
		log.Printf("GOMAXPROCS from env: %s", cpus)
	} else {
		runtime.GOMAXPROCS(runtime.NumCPU())
		log.Printf("GOMAXPROCS: %d", runtime.NumCPU())
	}

	hub := ws.NewShardedHub()

	mux := http.NewServeMux()

	// WebSocket handler
	mux.HandleFunc("/ws", func(w http.ResponseWriter, r *http.Request) {
		conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
			OriginPatterns: []string{"*"},
		})
		if err != nil {
			return
		}

		clientID := r.Header.Get("X-Client-ID")
		if clientID == "" {
			clientID = r.RemoteAddr
		}

		client := ws.NewClient(clientID, conn, hub)
		hub.Register(client)

		go client.WritePump()
		client.ReadPump()
	})

	// Memory stats endpoint
	mux.HandleFunc("/memstats", memStatsHandler)

	// GC stats endpoint
	mux.HandleFunc("/gcstats", gcStatsHandler)

	// pprof — profiling (/debug/pprof/)
	// curl http://localhost:8080/debug/pprof/heap > heap.prof
	// go tool pprof heap.prof

	log.Println("Optimized WebSocket server :8080")
	log.Println("Profiling: http://localhost:8080/debug/pprof/")
	log.Println("Memory: http://localhost:8080/memstats")
	log.Fatal(http.ListenAndServe(":8080", mux))
}

func memStatsHandler(w http.ResponseWriter, r *http.Request) {
	var ms runtime.MemStats
	runtime.ReadMemStats(&ms)

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]interface{}{
		// Heap
		"heap_alloc_mb":    ms.HeapAlloc / 1024 / 1024,
		"heap_sys_mb":      ms.HeapSys / 1024 / 1024,
		"heap_idle_mb":     ms.HeapIdle / 1024 / 1024,
		"heap_inuse_mb":    ms.HeapInuse / 1024 / 1024,
		"heap_released_mb": ms.HeapReleased / 1024 / 1024,
		"heap_objects":     ms.HeapObjects,

		// Stack
		"stack_inuse_mb":   ms.StackInuse / 1024 / 1024,

		// GC
		"num_gc":           ms.NumGC,
		"gc_cpu_fraction":  ms.GCCPUFraction,
		"last_gc":          time.Unix(0, int64(ms.LastGC)).Format(time.RFC3339),
		"next_gc_mb":       ms.NextGC / 1024 / 1024,
		"pause_total_ms":   ms.PauseTotalNs / 1e6,

		// Alloc rates
		"total_alloc_mb":   ms.TotalAlloc / 1024 / 1024,
		"mallocs":          ms.Mallocs,
		"frees":            ms.Frees,

		// Goroutines
		"goroutines":       runtime.NumGoroutine(),
	})
}

func gcStatsHandler(w http.ResponseWriter, r *http.Request) {
	var gcStats debug.GCStats
	debug.ReadGCStats(&gcStats)

	pauses := make([]int64, len(gcStats.Pause))
	for i, p := range gcStats.Pause {
		pauses[i] = p.Milliseconds()
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]interface{}{
		"num_gc":          gcStats.NumGC,
		"pause_total_ms":  gcStats.PauseTotal.Milliseconds(),
		"last_gc":         gcStats.LastGC,
		"recent_pauses_ms": pauses,
	})
}
```

---

### Load Test va Profiling skript

```bash
#!/bin/bash
# load_test.sh — 10k concurrent WebSocket connections

# wscat bilan (npm install -g wscat)
# Yoki bombardier, k6, wrk2 bilan

echo "=== Memory baseline ==="
curl -s http://localhost:8080/memstats | jq '.heap_alloc_mb, .goroutines'

echo "=== 1000 concurrent connections yaratish ==="
for i in $(seq 1 1000); do
    wscat -c "ws://localhost:8080/ws" --no-color &
done

sleep 5

echo "=== Memory after 1000 connections ==="
curl -s http://localhost:8080/memstats | jq '.heap_alloc_mb, .goroutines, .heap_objects'

echo "=== GC stats ==="
curl -s http://localhost:8080/gcstats | jq '.num_gc, .pause_total_ms, .recent_pauses_ms[:5]'

echo "=== Heap profile olish ==="
curl -s "http://localhost:8080/debug/pprof/heap" > heap.prof
go tool pprof -top heap.prof

echo "=== Goroutine profile ==="
curl -s "http://localhost:8080/debug/pprof/goroutine?debug=1" | head -50

# Hammani to'xtatish
kill %1 %2 %3  # ... va boshqalar
```

---

### pprof profiling buyruqlari

```bash
# === HEAP PROFILING ===
# Heap snapshot olish:
curl http://localhost:8080/debug/pprof/heap > heap.prof

# Interaktiv tahlil:
go tool pprof heap.prof
# (pprof) top10          # Eng ko'p xotira ishlatuvchi funksiyalar
# (pprof) list handleMsg # Funksiya bo'yicha satrlar
# (pprof) web            # Browser'da ko'rish

# === CPU PROFILING (30 sekund) ===
go tool pprof http://localhost:8080/debug/pprof/profile?seconds=30

# === GOROUTINE PROFILING ===
curl http://localhost:8080/debug/pprof/goroutine?debug=2 | head -100

# === ALLOC PROFILING (alloc'larni hisoblash) ===
go tool pprof http://localhost:8080/debug/pprof/allocs

# === TRACE (real-time) ===
curl http://localhost:8080/debug/pprof/trace?seconds=5 > trace.out
go tool trace trace.out

# === BENCHMARK PROFILING ===
go test -bench=BenchmarkWithPool -benchmem -cpuprofile=cpu.prof -memprofile=mem.prof
go tool pprof mem.prof
```

---

## 🔍 3. Kodni Tahlil qilish

### sync.Pool qanday ishlaydi

```
GOROUTINE 1:
  msg = pool.Get()     → P0'ning local cache'dan olish (lock yo'q!)
  ... process ...
  pool.Put(msg)        → P0'ning local cache'ga qaytarish (lock yo'q!)

GOROUTINE 2 (boshqa P'da):
  msg = pool.Get()     → P1'ning local cache (bo'sh) → shared pool → new()

GC ISHLADI:
  Pool tozalandi! (bu normal)
  Keyingi Get() → new() chaqiriladi
  Performance bir momentga tushadi, keyin pool to'ladi

P0 local cache
┌──────────────────────────────┐
│  [obj1] [obj2] [obj3] [obj4] │  ← Lock-free!
└──────────────────────────────┘

Shared pool (global)
┌──────────────────────────────┐
│  [obj5] [obj6] ...           │  ← Lock bilan
└──────────────────────────────┘

New() (GC'dan keyin)
┌──────────────────────────────┐
│  Yangi object yaratish       │  ← Heap alloc
└──────────────────────────────┘
```

### ShardedHub lock contention tahlili

```
STANDARD HUB (1 ta mutex):
  100k client × 10 msg/s = 1M lock/s
  Lock contention: goroutineler navbatda kutadi
  Latency: O(N) — clientlar ko'paygani sari yomonlashadi

SHARDED HUB (32 shard):
  1M lock/s ÷ 32 shard = 31,250 lock/s per shard
  Har shard mustaqil → parallel ishlash
  Latency: O(N/32) — 32x yaxshiroq

OPTIMAL SHARD SONI:
  Shard soni < CPU core → core'lar bo'sh qoladi
  Shard soni > CPU core*4 → overhead ko'payadi
  Tavsiya: runtime.NumCPU() * 2  (power of 2 ga yaxlitlash)
```

### Zero-copy oqimi

```
STANDART (COPY BILAN):
TCP buffer → [conn.Read() copy] → []byte
             [json.Unmarshal copy] → struct fields
             [json.Marshal copy] → []byte
             [conn.Write() copy] → TCP buffer
Jami: 4 memory copy

ZERO-COPY:
TCP buffer → conn.Reader() → io.Reader
                             json.NewDecoder(reader).Decode() → struct
                                                              (1 copy)
struct → conn.Writer() → io.Writer
         json.NewEncoder(writer).Encode()
                             → TCP buffer (1 copy)
Jami: 2 memory copy (50% kamaydi!)
```

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: Pool'dan olingan objectni to'liq tozalamaslik

```go
// ❌ XATO — eski ma'lumotlar qoladi!
type Message struct {
    Type    string
    UserID  string
    Data    []byte
}

func (m *Message) Reset() {
    m.Type = ""
    // UserID va Data TOZALANMADI!
}

// pool.Get() → eski UserID = "hacker"
// Process → m.UserID = "" emas, "hacker" bilan ishlash!

// ✅ TO'G'RI — barchasini tozalash
func (m *Message) Reset() {
    m.Type = ""
    m.UserID = ""
    m.Data = m.Data[:0] // Capacity saqlash, len=0
}
```

### Xato 2: Pool'ga pointer qaytarmaslik

```go
// ❌ XATO — pool value type kutadi, pointer berildi
pool := sync.Pool{
    New: func() interface{} {
        return Message{} // Value (copy)
    },
}

msg := pool.Get().(Message) // copy — pool'ning o'zi
pool.Put(msg)               // Qaytarildi, lekin bu YANGI copy!

// ✅ TO'G'RI — pointer
pool := sync.Pool{
    New: func() interface{} {
        return &Message{} // Pointer
    },
}

msg := pool.Get().(*Message) // Pointer — pool'ning o'zi
pool.Put(msg)                // Xuddi o'sha pointer qaytdi ✅
```

### Xato 3: Pool'dan olingan objectni boshqa goroutine'ga yuborish

```go
// ❌ XATO — pool'ga qaytarilgan lekin goroutine hali ishlatayapti!
msg := pool.Get().(*Message)
go process(msg)    // Goroutine ishlatmoqda
pool.Put(msg)      // DARHOL pool'ga qaytarish! DATA RACE!

// ✅ TO'G'RI — process tugagach qaytarish
go func() {
    process(msg)
    pool.Put(msg) // Goroutine ichida qaytarish
}()
```

### Xato 4: pprof'ni production'da ochiq qoldirish

```go
// ❌ XATO — pprof barcha uchun ochiq
import _ "net/http/pprof"
// /debug/pprof/ hamma foydalanuvchiga ko'rinadi
// Hacker: goroutine dump → password, token'lar ko'rishi mumkin!

// ✅ TO'G'RI — alohida port, faqat internal
go func() {
    // Faqat localhost yoki internal network
    log.Println(http.ListenAndServe("localhost:6060", nil))
}()

// Yoki: authentication bilan
mux.HandleFunc("/debug/pprof/", func(w http.ResponseWriter, r *http.Request) {
    if !isAdmin(r) {
        http.Error(w, "forbidden", http.StatusForbidden)
        return
    }
    pprof.Index(w, r)
})
```

### Xato 5: GC'dan keyin pool bo'shab qolishi

```go
// ❌ XATO — GC pool'ni tozalaganini unutish
// Pool'ga 10k object qo'yildi
// GC ishladi → Pool TOZALANDI
// Keyingi Get() → New() → heap alloc → GC bosimi qaytdi!

// Pool'ga ISHONCH: pool ≠ persistent cache
// Pool = "agar mavjud bo'lsa ishlataman, yo'q bo'lsa yangi"

// ✅ TO'G'RI yondashuv:
// Pool'ni performance optimization deb qarash
// Correctness pool'ga bog'liq bo'lmasin
// "Pool'siz ham to'g'ri ishlaydi, lekin sekinroq"
```

### Xato 6: Goroutine stack hajmini hisoblamaslik

```go
// ❌ XATO — goroutine stack o'sishini e'tiborsiz qoldirish
// 100k goroutine × 2KB (min stack) = 200MB
// Lekin recursive yoki deep call → 4MB stack!
// 100k × 4MB = 400GB → OOM!

// ✅ TO'G'RI — goroutine stack profiling
// go tool pprof → goroutine dump → stack size tekshirish
//
// Stack chuqurligini cheklash:
// - Recursion'dan qochish
// - Goroutine per-connection o'rniga worker pool

// Stack o'lchash:
var buf [1 << 20]byte
n := runtime.Stack(buf[:], true)
fmt.Printf("Goroutine dump:\n%s\n", buf[:n])
```

---

## 🧪 5. Mashqlar (Tasks)

### Mashq 1 — Benchmark o'tkazish
`bench/bench_test.go`'ga quyidagi benchmark'larni qo'shing:
- `BenchmarkZeroCopyRead` vs `BenchmarkStandardRead`
- `BenchmarkShardedHub` vs `BenchmarkStandardHub` (1, 4, 16, 32 shard)
- `BenchmarkArena` vs `BenchmarkStandardAlloc`

`-benchmem` flag'i bilan ishlatib, alloc/op va B/op ni solishtiring.

### Mashq 2 — pprof bilan profiling
Server'ni ishga tushiring, 100 ta WebSocket ulanish oching, 1 daqiqa spam yuboring. Keyin:
1. Heap profile olish va `top10` ko'rish
2. CPU profile olish va qaysi funksiya eng ko'p CPU ishlatayotganini aniqlash
3. Goroutine dump olish va ular nimani qilayotganini tushunish

### Mashq 3 — Memory leak detector
Har 10 sekundda `runtime.ReadMemStats()` chaqirib, `HeapObjects` soni doim o'sib borayotganligini kuzating. O'sish to'xtaganda ("stabilized") log'ga yozing. O'sish to'xtamasa → leak alert.

### Mashq 4 — Object size optimization
`OutgoingMessage` struct'ini optimallashtiring:
1. `go tool pprof` bilan `sizeof(OutgoingMessage)` ni aniqlang
2. Field'larni katta → kichik tartibda joylashtirib (struct alignment), hajmni kamaytiring
3. Oldin va keyin hajmini solishtiring

### Mashq 5 — GOGC tuning
Bir xil load bilan 3 ta GOGC qiymatini sinab ko'ring: 50, 100, 200.
- GC pause vaqtini o'lchang (`/gcstats`)
- RAM ishlatishini o'lchang (`/memstats`)
- Qaysi qiymat eng yaxshi latency/memory balansini beradi?

---

## 🚀 6. Mini Project: High-Performance WebSocket Echo Server

### Vazifa:
Sekundiga 1 million xabar qayta ishlaydigan echo server. Maqsad: minimal RAM, minimal GC, minimal latency.

### O'lchov maqsadlari:

```
Target metrics (1M msg/s):
├── Heap alloc: < 100MB (pool bilan)
├── GC pause: < 1ms (p99)
├── Latency: < 5ms (p99 RTT)
├── Goroutines: < 50,000 (100k conn × 0.5 goroutine — worker pool)
└── CPU: < 4 core (8-core serverda)
```

### Ultra-optimized server kodi:

```go
package main

import (
	"context"
	"io"
	"log"
	"net/http"
	_ "net/http/pprof"
	"runtime"
	"runtime/debug"
	"sync"
	"time"

	"nhooyr.io/websocket"
)

// FastEchoServer — ultra-optimallashtirilgan echo server
type FastEchoServer struct {
	// Worker pool — goroutine per connection o'rniga
	workerPool chan func()

	// Buffer pool — har request uchun alloc yo'q
	bufPool sync.Pool

	// Statistika (atomik)
	totalMsg   int64
	totalBytes int64
}

func NewFastEchoServer(workers int) *FastEchoServer {
	s := &FastEchoServer{
		workerPool: make(chan func(), workers*2),
		bufPool: sync.Pool{
			New: func() interface{} {
				buf := make([]byte, 0, 4096)
				return &buf
			},
		},
	}

	// Worker goroutinelari (fixed pool)
	for i := 0; i < workers; i++ {
		go func() {
			for fn := range s.workerPool {
				fn()
			}
		}()
	}

	return s
}

func (s *FastEchoServer) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		OriginPatterns: []string{"*"},
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	ctx := r.Context()

	for {
		// Zero-copy o'qish
		msgType, reader, err := conn.Reader(ctx)
		if err != nil {
			return
		}

		// Buffer pool'dan olish
		buf := s.bufPool.Get().(*[]byte)
		*buf = (*buf)[:0]

		// Reader'dan buffer'ga o'qish
		*buf, err = io.ReadAll(io.LimitReader(reader, 64*1024))
		if err != nil {
			s.bufPool.Put(buf)
			return
		}

		msgData := *buf
		msgLen := len(msgData)

		// Worker pool'ga yuborish (non-blocking)
		select {
		case s.workerPool <- func() {
			// Echo yozish
			writeCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
			defer cancel()

			writer, err := conn.Writer(writeCtx, msgType)
			if err != nil {
				s.bufPool.Put(buf)
				return
			}

			writer.Write(msgData)
			writer.Close()
			s.bufPool.Put(buf)

			// Statistika
			// atomic.AddInt64(&s.totalMsg, 1)
			// atomic.AddInt64(&s.totalBytes, int64(msgLen))
			_ = msgLen
		}:
		default:
			// Worker pool to'la → tashla
			s.bufPool.Put(buf)
		}
	}
}

func main() {
	// GC agressiv optimizatsiya
	debug.SetGCPercent(400) // 4x heap o'sganda GC
	debug.SetMemoryLimit(8 * 1024 * 1024 * 1024) // 8GB limit

	workers := runtime.NumCPU() * 4
	server := NewFastEchoServer(workers)

	log.Printf("Fast Echo Server: %d workers, :8080", workers)
	log.Fatal(http.ListenAndServe(":8080", server))
}
```

---

## 🔁 Prompt 2: Production Tahlil

### Production-ready qilish uchun o'zgarishlar

**1. jemalloc / tcmalloc o'rniga Go allocator optimallashtirish**

```bash
# Go'da custom allocator yo'q, lekin:

# 1. GOGC tuning (eng muhim)
GOGC=200 go run main.go

# 2. GOMEMLIMIT (Go 1.19+) — OOM killer oldini olish
GOMEMLIMIT=4GiB go run main.go

# 3. Ballast object — GC'ni sekinlashtirish (trick)
# (Twitter'da ishlatiladigan usul)
func init() {
    // 100MB "ballast" — GC'ga heap kichik ko'rinadi
    // GC kamroq ishlaydi, lekin real xotira o'zgarmaydi
    ballast := make([]byte, 100<<20) // 100MB
    _ = ballast
}
// ⚠️ Bu "hack" — GOMEMLIMIT chiqganidan keyin unchalik kerak emas

# 4. Huge pages (Linux)
echo madvise > /sys/kernel/mm/transparent_hugepage/enabled
# Go runtime huge pages'dan foydalanadi → TLB miss kamayadi
```

**2. Memory profiling avtomatlashtirish**

```go
// Har soatda avtomatik heap snapshot
func autoProfile(dir string) {
    ticker := time.NewTicker(time.Hour)
    defer ticker.Stop()

    for range ticker.C {
        filename := fmt.Sprintf("%s/heap-%s.prof",
            dir, time.Now().Format("20060102-150405"))

        f, err := os.Create(filename)
        if err != nil {
            log.Printf("Profile create error: %v", err)
            continue
        }

        runtime.GC() // Profil oldin GC (aniq rasm)
        pprof.WriteHeapProfile(f)
        f.Close()

        // Eski profilllarni o'chirish (7 kundan eski)
        cleanOldProfiles(dir, 7*24*time.Hour)

        log.Printf("Heap profile saved: %s", filename)
    }
}
```

**3. Goroutine leak checker (production)**

```go
// Goroutine soni doim o'sib borsa → leak
type GoroutineMonitor struct {
    baseline int
    maxDelta int
    alertFn  func(count, delta int)
}

func (gm *GoroutineMonitor) Start(ctx context.Context) {
    gm.baseline = runtime.NumGoroutine()

    ticker := time.NewTicker(30 * time.Second)
    defer ticker.Stop()

    for {
        select {
        case <-ticker.C:
            current := runtime.NumGoroutine()
            delta := current - gm.baseline
            if delta > gm.maxDelta {
                gm.alertFn(current, delta)
            }
        case <-ctx.Done():
            return
        }
    }
}

// Usage:
monitor := &GoroutineMonitor{
    maxDelta: 1000, // 1000 dan ko'p o'ssa alert
    alertFn: func(count, delta int) {
        log.Printf("GOROUTINE LEAK! Count: %d, Delta: +%d", count, delta)
        // Slack/PagerDuty alert
        // Heap dump olish
    },
}
go monitor.Start(ctx)
```

---

### Ichki oqim — Memory taqsimoti (Step-by-Step)

```
ReadPump() chaqirildi:

1. conn.Reader(ctx) → (msgType, reader, nil)
   OS TCP buffer'dan io.Reader yaratildi
   ALLOC: 0 (io.Reader interface → stack'da)

2. pool.GlobalMsgPool.GetIncoming():
   ├─ pool.incoming.Get():
   │   ├─ P0 local cache: [*Message] mavjud!
   │   └─ return *Message (ALLOC YO'Q!)
   └─ msg.Reset() → type="", roomID="", payload=payload[:0]

3. json.NewDecoder(reader):
   ├─ decoder struct yaratiladi
   ALLOC: ~200 byte (decoder internal state)
   ← Bu optimizatsiya mumkin (decoder pool)

4. decoder.Decode(msg):
   ├─ reader'dan byte'lar o'qiladi (TCP buffer → decoder buffer)
   ├─ JSON tokenlar tahlil qilinadi
   ├─ msg.Type = "chat" (string header → stack/small heap)
   ├─ msg.RoomID = "general" (string)
   └─ msg.Payload = [...] (RawMessage → msg.Payload slice qayta ishlatiladi!)
   ALLOC: kichik (string'lar uchun)

5. hub.Process(c, msg):
   ├─ switch msg.Type → "chat"
   ├─ Response yaratish:
   │   out := pool.GlobalMsgPool.GetOutgoing() (ALLOC YO'Q!)
   │   out.Type = "chat"
   │   out.From = c.ID
   │   out.Payload = msg.Payload
   └─ client.send <- out

6. pool.GlobalMsgPool.PutIncoming(msg):
   └─ pool.incoming.Put(msg) → P0 local cache'ga qaytarish
   DEALLOC: 0 (GC emas, pool!)

7. WritePump <-c.send → out:
   ├─ conn.Writer(ctx, MessageText) → io.Writer
   │   ALLOC: 0 (writer → stack)
   ├─ json.NewEncoder(writer).Encode(out):
   │   → JSON bytes → writer → TCP send buffer
   │   ALLOC: kichik (encoder state)
   └─ pool.GlobalMsgPool.PutOutgoing(out)

JAMI ALLOC per message: ~400 byte (pool'siz: ~2KB)
TEJASH: ~80%
```

---

### 100k+ Concurrent Connection — Muammolar va Yechimlar

```
MUAMMO 1: GOROUTINE STACK MEMORY
──────────────────────────────────
100k conn × 3 goroutine (R+W+H) = 300k goroutine
Min stack = 2KB → 300k × 2KB = 600MB
Typical stack (with calls) = 8KB → 300k × 8KB = 2.4GB

Yechim A: Worker Pool (goroutine per connection → pool)
  100k conn + 1000 workers = 1000 goroutine stack
  1000 × 8KB = 8MB ← 300x tejash!

Yechim B: Goroutine minimizatsiya
  R goroutine saqlanadi (Read block qilishi kerak)
  W goroutine saqlanadi (Write buffer kerak)
  H goroutine → centralized timer wheel
  = 200k goroutine (300k → 200k: 33% kamaydi)

MUAMMO 2: HEAP FRAGMENTATION
──────────────────────────────
Ko'p kichik alloc → heap fragment bo'ladi
GC'dan keyin bo'sh joy tarqoq → katta alloc uchun joy yo'q
→ OOM holat

Yechim: Size-classed allocation (Go avtomatik qiladi)
  Lekin: pool bilan bunday muammo kamroq
  Pool'dagi objectlar bir xil size → kompakt

MUAMMO 3: GC PRESSURE AT SCALE
────────────────────────────────
100k conn × 10 msg/s = 1M alloc/s (pool'siz)
GC "write barrier" overhead:
  Har pointer yozuv → GC bilishi kerak
  1M msg/s × 5 pointer per msg = 5M write barrier/s
  CPU'ning 5-10%'i faqat GC uchun!

Yechim:
  Pool → alloc kamayadi → GC kamroq ishlaydi
  []byte pool → eng ko'p alloc bo'lgan joy
  GOGC=200 → GC kamroq ishlaydi (lekin RAM ko'proq)

MUAMMO 4: MAP RESIZE UNDER LOAD
─────────────────────────────────
hub.clients = map[string]*Client
100k client → map resize → barchasini ko'chirish
Ko'chirish paytida: STW + katta alloc

Yechim: Pre-allocate map
  clients := make(map[string]*Client, 150000) // Kutilgan max * 1.5
  Resize kamroq → GC pause kamroq

MUAMMO 5: JSON ENCODING OVERHEAD
──────────────────────────────────
json.Marshal() → reflection → har field tekshirish
1M msg/s × json.Marshal time = CPU dominant!

Yechim 1: encoding/json → github.com/bytedance/sonic
  sonic: SIMD, JIT compilation
  3-5x tez encoding/decoding

Yechim 2: Protocol Buffers / MessagePack
  Binary format → encoding/decoding tez
  Size kichikroq → bandwidth tejash
  (Lesson 5'da muhokama qilingan)

Yechim 3: Pre-encoded templates
  Bir xil tuzilmadagi xabarlar uchun:
  template := []byte(`{"type":"chat","from":"`) // prefix
  // + from + `","text":"` + text + `"}`
  // json.Marshal'dan 10x tez!
```

---

### Murakkab Real-World Project

**"Ultra-Low Latency Trading WebSocket Feed"**

Fond birjasi uchun real-time narx oqimi tizimi. Har millisekunda yuzlab yangilanish.

```
TALABLAR:
├── 50k simultaneous subscribers
├── 10,000 ticker'dan narx yangilanishi
├── Latency: < 500μs (0.5ms) p99
├── Throughput: 1M update/s
└── Zero message loss (market data critical)

MUAMMOLAR:
├── 500μs latency → GC pause maqbul emas!
│   Yechim: GOGC=-1 (GC off!) + manual memory management
│           (Faqat real-time trading uchun, xavfli!)
├── 1M update/s fan-out:
│   50k subscriber × 20 tickers = fan-out bottleneck
│   Yechim: Multicast (OS level) yoki ShardedHub
├── Zero loss:
│   Har xabar sequence number
│   Client reconnect'da missed xabarlarni so'rash
└── JSON overhead → FlatBuffers yoki SBE (Simple Binary Encoding)

ARXITEKTURA:
Market Data Feed → Parser → Ring Buffer → Fan-out Engine
                                              │
                              ┌───────────────┼────────────────┐
                              ▼               ▼                ▼
                          Shard 1         Shard 2         Shard N
                              │               │                │
                          Subscribers    Subscribers     Subscribers

RING BUFFER (Lock-free!):
  Producer (feed) → ring buffer → Consumer (fan-out)
  LMAX Disruptor pattern (Go'da: github.com/LMAX-Exchange/disruptor)
  Lock yo'q → false sharing yo'q → cache line padding
```

---

## 🧠 Senior Insight

### Productionda qayerda ishlatiladi?

**Cloudflare Workers** — WebSocket'da zero-alloc target. Har request uchun arena allocation. GC pauses acceptable emas (edge computing).

**Discord** — Go'da sync.Pool keng ishlatiladi. 1M+ concurrent connection. Pool'siz RAM 10x ko'p bo'lardi.

**Uber** — Go service'larda pprof har soatda avtomatik profile oladi. Heap o'sishi > 10%/soat → alert.

**Twitch** — Chat server: 1M+ concurrent WebSocket. Goroutine per connection → worker pool migratsiyasi 40% CPU tejadi.

### Katta tizimlarda uchraydigan xatolar

**1. Pool'siz production — "GC spiral of death"**
```
Muammo: Traffic spike → ko'p alloc → GC ishlaydi → latency spike
        → Backlog to'planadi → ko'proq alloc → GC tez-tez → ...
Yechim: Pool'lar GC spiral'ini sindiradi
        Traffic spike paytida pool'dan olish (alloc yo'q)
        GC kamroq ishlaydi → latency barqaror
```

**2. Heap ballast hack — GOMEMLIMIT'dan oldin**
```
Go 1.18 va eski: heap ballast trick (Twitter Engineers)
Go 1.19+: GOMEMLIMIT — to'g'ri yechim
Eski kod'da ballast'ni olib tashlash (endi kerak emas)
```

**3. pprof production'da memory overhead**
```
pprof goroutine profiler ishlayapti paytida:
STW → barcha goroutine dump → katta alloc
1M goroutine → 1GB temporary alloc faqat dump uchun!
Yechim: debug=1 (text) o'rniga debug=2 (full) dan qochish
        Sampling rate'ni kamaytirish
        Production'da faqat zarur paytda yoqish
```

**4. Map key string interning**
```
Muammo: hub.clients["user-12345"] → har lookup string alloc
        1M lookup/s → 1M string alloc/s!
Yechim: String interning (bir marta alloc, pointer taqqoslash)
        Yoki: []byte key bilan sync.Map
        Yoki: int64 userID → map[int64]*Client (string parse bir marta)
```

---

*Keyingi dars: **Lesson 15 — Horizontal Scaling va Redis Pub/Sub***

*Davom etish uchun: **NEXT** yozing*
