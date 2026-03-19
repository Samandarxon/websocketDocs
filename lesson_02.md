# 📘 Lesson 2: HTTP vs WebSocket (Protokol Darajasida Chuqur Tahlil)

> **Bosqich 1 — Asoslar** | Daraja: Beginner → Mid
> Paket: `github.com/coder/websocket`

---

## 🧠 1. Tushuncha (Concept)

### Nega bu mavzuni chuqur bilish kerak?

Ko'pchilik dasturchilar "WebSocket tezroq" deb biladi, lekin **nima uchun** tezroq ekanini bilmaydi. Arxitektor sifatida siz har bir texnologiyani **protokol darajasida** (на уровне протокола / protocol level) tushunishingiz kerak — chunki bu bilim qaysi texnologiyani qachon ishlatishni to'g'ri tanlashga yordam beradi.

---

### HTTP qanday ishlaydi? (Ichkaridan)

HTTP — bu **so'rov-javob** (запрос-ответ / request-response) protokoli. Har bir muloqot quyidagi sxema bo'yicha ishlaydi:

```
CLIENT                    SERVER
  |                          |
  |── TCP Connect ──────────>|   (3-way handshake)
  |                          |
  |── HTTP GET /data ───────>|   (so'rov / request)
  |<── HTTP 200 OK ─────────|   (javob / response)
  |                          |
  |── TCP Close ────────────>|   (ulanish yopiladi!)
  |                          |
  |── TCP Connect ──────────>|   (YANA! keyingi so'rov uchun)
  |── HTTP GET /data ───────>|
  |<── HTTP 200 OK ─────────|
  |── TCP Close ────────────>|
```

**HTTP/1.1 Keep-Alive** bilan:
```
CLIENT                    SERVER
  |                          |
  |── TCP Connect ──────────>|   (bir marta)
  |── HTTP GET /data ───────>|
  |<── HTTP 200 OK ─────────|
  |── HTTP GET /other ──────>|   (TCP yopilmaydi)
  |<── HTTP 200 OK ─────────|
  |── TCP Close ────────────>|   (oxirida yopiladi)
```

> **Muammo:** Keep-Alive bilan ham, server client'ga o'zi birinchi xabar yubora OLMAYDI. Faqat client so'raganda javob beriladi. Bu — **Half-Duplex** (полудуплекс / half-duplex).

---

### TCP 3-Way Handshake nima?

WebSocket va HTTP ikkalasi ham TCP ustida ishlaydi. TCP ulanishi ochilishi uchun:

```
CLIENT          SERVER
  |               |
  |── SYN ───────>|    "Ulanishni boshlamoqchiman"
  |<── SYN-ACK ──|    "Tayyor, keling"
  |── ACK ───────>|    "Kelishildi"
  |               |
  |  Ulanish ochiq — ma'lumot yuborish mumkin
```

Bu **3 ta paket** = taxminan **1.5× RTT** (round-trip time) sarflanadi. HTTP har so'rovda (Keep-Alive yo'q bo'lsa) shu jarayonni qaytaradi.

---

### HTTP Polling — "Yolg'on real-time"

Real-time ma'lumot olish uchun ba'zilar **polling** (опрос / polling) ishlatadi:

```
CLIENT                         SERVER
  |                               |
  |── GET /messages?after=100 ──>| (har 1 sekund)
  |<── [] ───────────────────────| (bo'sh javob)
  |── GET /messages?after=100 ──>|
  |<── [] ───────────────────────|
  |── GET /messages?after=100 ──>|
  |<── [new message!] ───────────|  ← 1 sekund kechikish!
```

**Muammo:**
- 1000 client × har 1 sekund = **1000 HTTP so'rov/sekund** — bu faqat polling uchun!
- Ko'p so'rovlar bo'sh javob qaytaradi → resurs isrof

---

### Long Polling — "Yaxshiroq, lekin hali ham yomon"

```
CLIENT                         SERVER
  |                               |
  |── GET /messages ─────────────>|
  |                               |  (server kutadi — yangi xabar kelguncha)
  |                               |  (30 sekund o'tsa, bo'sh javob)
  |<── [new message!] ───────────|
  |── GET /messages ─────────────>|  (darhol yangi so'rov)
  |                               |
```

**Yaxshi tomoni:** polling'dan kamroq so'rov
**Yomon tomoni:** Hali ham HTTP overhead (заголовки / headers) bor, server resurslarni bloklaydi

---

### Server-Sent Events (SSE) — "Bir tomonlama WebSocket"

```
CLIENT                         SERVER
  |                               |
  |── GET /events ───────────────>|
  |<── text/event-stream ─────────|
  |<── data: {"price": 100} ──────|  (server → client, doimiy)
  |<── data: {"price": 101} ──────|
  |<── data: {"price": 99}  ──────|
  |                               |
  | (Client server'ga yubora OLMAYDI — faqat o'qiydi)
```

**Yaxshi:** Oddiy, HTTP/2 bilan yaxshi ishlaydi
**Yomon:** Faqat bir tomonga (сервер → клиент / server → client)

---

### WebSocket — "To'liq ikki tomonlama"

```
CLIENT                         SERVER
  |                               |
  |── HTTP Upgrade ──────────────>|   (bir marta握手 handshake)
  |<── 101 Switching Protocols ──|
  |                               |
  |<══════ WebSocket Tunnel ═════>|   (doimiy, ikki tomonlama)
  |── Frame: "salom" ────────────>|
  |<── Frame: "javob" ───────────|
  |<── Frame: "yangilik!" ───────|   (server o'zi yuboradi!)
  |── Frame: "rahmat" ───────────>|
  |                               |
```

**Bu — Full-Duplex** (полный дуплекс / full-duplex): ikki tomon bir vaqtda yuborishi mumkin.

---

### Protokollar Taqqoslash Jadvali

```
┌─────────────────┬──────────┬─────────────┬──────────┬────────────┐
│ Xususiyat       │  HTTP    │   Polling   │   SSE    │ WebSocket  │
├─────────────────┼──────────┼─────────────┼──────────┼────────────┤
│ Ulanish turi    │ Qisqa    │ Qisqa       │ Uzun     │ Doimiy     │
│ Yo'nalish       │ C → S    │ C → S       │ S → C    │ C ↔ S      │
│ Header overhead │ Katta    │ Katta       │ O'rta    │ Minimal    │
│ Latency         │ Yuqori   │ Yuqori      │ Past     │ Eng past   │
│ Server load     │ Past     │ Juda yuqori │ O'rta    │ Past       │
│ Real-time       │ Yo'q     │ Yolg'on     │ Bir tomon│ To'liq     │
│ HTTP/2 bilan    │ Yaxshi   │ Yaxshi      │ Ajoyib   │ Alohida    │
└─────────────────┴──────────┴─────────────┴──────────┴────────────┘
```

---

### Header Overhead Taqqosi

**HTTP so'rovi (har safar):**
```
GET /messages HTTP/1.1
Host: api.myapp.com
Authorization: Bearer eyJhbGc...
Cookie: session=abc123; theme=dark
User-Agent: Mozilla/5.0 (Windows NT 10.0...)
Accept: application/json
Accept-Encoding: gzip, deflate, br
Cache-Control: no-cache
Content-Type: application/json

≈ 500-1000 bytes — faqat headerlar!
```

**WebSocket Frame (har xabar):**
```
┌────┬──────────────────────┐
│ 2B │ Payload (faqat data) │
└────┴──────────────────────┘

≈ 2-14 bytes overhead — hammasi shu!
```

> **Hisob:** 1000 client, sekundiga 10 xabar:
> - HTTP: 1000 × 10 × 800 bytes = **8 MB/s** faqat headerlar uchun
> - WebSocket: 1000 × 10 × 10 bytes = **100 KB/s** overhead
> - **WebSocket 80x samaraliroq!**

---

### Qachon Nima Ishlatish Kerak?

```
Sizga real-time kerakmi?
├── YO'Q → HTTP REST (eng oddiy, eng mos)
│
└── HA → Faqat server → client kerakmi?
    ├── HA → SSE (Server-Sent Events) — oddiyroq
    │
    └── YO'Q → Ikki tomonlama kerakmi?
        ├── HA, tez-tez xabar → WebSocket
        └── HA, kam xabar → Long Polling (oddiyroq deploy)
```

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### 2.1 — HTTP Polling Server (taqqoslash uchun)

```go
// polling_server.go
package main

import (
	"encoding/json"
	"log"
	"net/http"
	"sync"
	"time"
)

type PollingMessage struct {
	ID      int    `json:"id"`
	Content string `json:"content"`
	SentAt  string `json:"sent_at"`
}

var (
	mu       sync.RWMutex
	messages []PollingMessage
	nextID   = 1
)

// getMessages — polling client so'roviga javob beradi
func getMessages(w http.ResponseWriter, r *http.Request) {
	mu.RLock()
	defer mu.RUnlock()

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(messages)

	// LOG: har so'rovda chiqadi — qanchalik ko'p ekanini ko'rish uchun
	log.Printf("Polling request from %s — returned %d messages", r.RemoteAddr, len(messages))
}

// addMessage — yangi xabar qo'shadi
func addMessage(w http.ResponseWriter, r *http.Request) {
	var msg PollingMessage
	json.NewDecoder(r.Body).Decode(&msg)

	mu.Lock()
	msg.ID = nextID
	nextID++
	msg.SentAt = time.Now().Format(time.RFC3339)
	messages = append(messages, msg)
	mu.Unlock()

	w.WriteHeader(http.StatusCreated)
}

func main() {
	http.HandleFunc("/messages", getMessages)
	http.HandleFunc("/send", addMessage)
	log.Println("Polling server: :8081")
	log.Fatal(http.ListenAndServe(":8081", nil))
}
```

### 2.2 — WebSocket Server (taqqoslash uchun)

```go
// ws_server.go
package main

import (
	"context"
	"log"
	"net/http"
	"sync"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

type WSMessage struct {
	ID      int    `json:"id"`
	Content string `json:"content"`
	SentAt  string `json:"sent_at"`
}

type WSHub struct {
	mu      sync.RWMutex
	clients map[*websocket.Conn]bool
	nextID  int
}

func NewWSHub() *WSHub {
	return &WSHub{
		clients: make(map[*websocket.Conn]bool),
		nextID:  1,
	}
}

func (h *WSHub) add(conn *websocket.Conn) {
	h.mu.Lock()
	defer h.mu.Unlock()
	h.clients[conn] = true
}

func (h *WSHub) remove(conn *websocket.Conn) {
	h.mu.Lock()
	defer h.mu.Unlock()
	delete(h.clients, conn)
}

// broadcast — yangi xabar kelishi bilanoq barcha clientlarga yuboriladi
func (h *WSHub) broadcast(ctx context.Context, msg WSMessage) {
	h.mu.RLock()
	defer h.mu.RUnlock()

	for conn := range h.clients {
		go func(c *websocket.Conn) {
			writeCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
			defer cancel()
			if err := wsjson.Write(writeCtx, c, msg); err != nil {
				log.Printf("Write error: %v", err)
			}
		}(conn)
	}
}

var wsHub = NewWSHub()

func handleWS(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		log.Printf("Accept error: %v", err)
		return
	}
	defer conn.CloseNow()

	wsHub.add(conn)
	defer wsHub.remove(conn)

	ctx, cancel := context.WithTimeout(r.Context(), 1*time.Hour)
	defer cancel()

	log.Printf("WS client connected: %s", r.RemoteAddr)

	// Clientdan xabar kutamiz va broadcast qilamiz
	for {
		var msg WSMessage
		if err := wsjson.Read(ctx, conn, &msg); err != nil {
			log.Printf("Client %s disconnected", r.RemoteAddr)
			break
		}

		wsHub.mu.Lock()
		msg.ID = wsHub.nextID
		wsHub.nextID++
		wsHub.mu.Unlock()

		msg.SentAt = time.Now().Format(time.RFC3339)
		wsHub.broadcast(ctx, msg) // darhol barcha clientlarga!
	}
}

func main() {
	http.HandleFunc("/ws", handleWS)
	log.Println("WebSocket server: :8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### 2.3 — Benchmark: HTTP vs WebSocket farqini ko'rish

```go
// benchmark/main.go
package main

import (
	"context"
	"fmt"
	"log"
	"net/http"
	"sync"
	"sync/atomic"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

type BenchMsg struct {
	Seq  int    `json:"seq"`
	Data string `json:"data"`
}

// benchmarkHTTP — N ta HTTP so'rov vaqtini o'lchaydi
func benchmarkHTTP(n int) time.Duration {
	start := time.Now()
	var wg sync.WaitGroup
	var successCount int64

	for i := 0; i < n; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			resp, err := http.Get("http://localhost:8081/messages")
			if err == nil {
				resp.Body.Close()
				atomic.AddInt64(&successCount, 1)
			}
		}()
	}

	wg.Wait()
	elapsed := time.Since(start)
	fmt.Printf("HTTP: %d requests, %d success, elapsed: %v\n", n, successCount, elapsed)
	return elapsed
}

// benchmarkWS — N ta WebSocket xabar vaqtini o'lchaydi
func benchmarkWS(n int) time.Duration {
	ctx := context.Background()

	conn, _, err := websocket.Dial(ctx, "ws://localhost:8080/ws", nil)
	if err != nil {
		log.Fatalf("WS dial error: %v", err)
	}
	defer conn.CloseNow()

	start := time.Now()

	for i := 0; i < n; i++ {
		msg := BenchMsg{Seq: i, Data: "benchmark"}
		if err := wsjson.Write(ctx, conn, msg); err != nil {
			log.Printf("Write error: %v", err)
			break
		}

		var response BenchMsg
		if err := wsjson.Read(ctx, conn, &response); err != nil {
			log.Printf("Read error: %v", err)
			break
		}
	}

	elapsed := time.Since(start)
	fmt.Printf("WebSocket: %d messages, elapsed: %v\n", n, elapsed)
	return elapsed
}

func main() {
	const N = 1000

	fmt.Println("=== Benchmark: HTTP vs WebSocket ===")
	fmt.Printf("Sending %d requests/messages...\n\n", N)

	httpTime := benchmarkHTTP(N)
	wsTime := benchmarkWS(N)

	ratio := float64(httpTime) / float64(wsTime)
	fmt.Printf("\nWebSocket %.1fx tezroq!\n", ratio)
}
```

---

## 🔍 3. Kodni Tahlil qilish

### Polling server log'i:
```
2024/01/01 Polling request from 127.0.0.1 — returned 0 messages
2024/01/01 Polling request from 127.0.0.1 — returned 0 messages
2024/01/01 Polling request from 127.0.0.1 — returned 0 messages
... (har 1 sekund, bo'sh javob — isrof!)
```

### WebSocket server log'i:
```
2024/01/01 WS client connected: 127.0.0.1
(sukut — yangi xabar kelguncha hech narsa yo'q)
2024/01/01 Received: {Content: "salom"}
2024/01/01 Broadcast to 3 clients
```

> Farq ko'rinadi: Polling server doimiy "shovqin" qiladi. WebSocket esa faqat kerak bo'lganda ishlaydi.

```go
// WebSocket broadcast — darhol, kutmasdan
wsHub.broadcast(ctx, msg)
```
> Bu qator xabar kelishi bilanoq **barcha** ulangan clientlarga yuboradi. Polling'da bu mumkin emas — clientlar o'zlari so'rashi kerak.

```go
// Benchmark'da connection bir marta ochiladi
conn, _, err := websocket.Dial(ctx, "ws://localhost:8080/ws", nil)
// Keyin N ta xabar shu bitta connection orqali o'tadi
for i := 0; i < n; i++ {
    wsjson.Write(ctx, conn, msg)  // TCP overhead yo'q
    wsjson.Read(ctx, conn, &response)
}
```
> HTTP'da har so'rov yangi TCP connection (yoki Keep-Alive bilan navbat). WebSocket'da bitta kanal, hamma narsa shu yerdan.

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: Hamma joyda WebSocket ishlatish
```
// XATO — bu holatda HTTP yetarli:
- Foydalanuvchi profili olish → HTTP GET
- Mahsulot ro'yxati → HTTP GET
- To'lov qilish → HTTP POST

// WebSocket faqat bu hollarda kerak:
- Chat, xabar almashish
- Real-time narxlar / kurslar
- Multiplayer o'yinlar
- Live monitoring
```

### Xato 2: WebSocket orqali katta fayllar yuborish
```go
// XATO — katta faylni WebSocket'dan yuborish
wsjson.Write(ctx, conn, hugeFile) // Bloklaydi, boshqa xabarlar kutadi!

// TO'G'RI — katta fayllar uchun HTTP multipart ishlatilsin
// WebSocket faqat kichik, tez-tez keladigan xabarlar uchun
```

### Xato 3: SSE o'rniga WebSocket ishlatish
```
Agar sizga faqat server → client kerak bo'lsa:
- Yangiliklar lentasi (news feed)
- Bildirishnomalar (notifications)
- Live sport natijalari

Bu hollarda SSE YETARLI va ODDIYROQ!
WebSocket ortiqcha murakkablik qo'shadi.
```

### Xato 4: Polling'ni "real-time" deb sotish
```go
// Bu real-time EMAS — bu 1 sekundlik kechikish:
setInterval(() => {
    fetch('/messages').then(r => r.json()).then(update)
}, 1000)

// Real real-time faqat WebSocket yoki SSE bilan mumkin
```

---

## 🧪 5. Mashqlar (Tasks)

**Mashq 1 — Oson:**
Polling server va WebSocket serverni bir vaqtda ishga tushiring. Brauzerda ikkita tab oching — birida polling, birida WebSocket. Xabar yuboring va qaysi biri tezroq ko'rsatishini kuzating.

**Mashq 2 — O'rta:**
Polling server'ga "Last-Event-ID" (songi xabar ID) parametr qo'shing:
```
GET /messages?after=5
```
Faqat ID > 5 bo'lgan xabarlarni qaytarsin. Bu "smart polling" deyiladi.

**Mashq 3 — O'rta:**
SSE server yozing: har 3 sekundda hozirgi vaqtni clientga yuborsin.
```
GET /time → text/event-stream
data: {"time": "14:32:01"}
data: {"time": "14:32:04"}
```

**Mashq 4 — Qiyin:**
Bir xildagi chat programmasini ikki xil usulda yozing:
1. Long Polling bilan
2. WebSocket bilan

Keyin ikkalasining server CPU foydalanishini `top` buyrug'i bilan solishtiring.

**Mashq 5 — Qiyin:**
Benchmark dasturini to'liq ishga tushiring va natijalarni jadvalga joylashtiring:
- 100 ta so'rov
- 500 ta so'rov
- 1000 ta so'rov

---

## 🚀 6. Mini Project: Protocol Comparison Dashboard

**Vazifa:** Bitta sahifada HTTP Polling, SSE va WebSocket uchta usulni bir vaqtda ishga tushirib, har birining latency (кратность задержки / latency), xabar soni va resurs sarfini real-time ko'rsatadigan dashboard.

```
┌─────────────────────────────────────────────────────┐
│           Protocol Comparison Dashboard              │
├──────────────┬──────────────┬───────────────────────┤
│ HTTP Polling │     SSE      │      WebSocket        │
│              │              │                       │
│ Latency: 1s  │ Latency: 10ms│ Latency: 2ms          │
│ Requests: 60 │ Requests: 1  │ Requests: 1           │
│ Bytes: 48KB  │ Bytes: 2KB   │ Bytes: 0.5KB          │
└──────────────┴──────────────┴───────────────────────┘
```

```go
// comparison_server.go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"log"
	"net/http"
	"sync"
	"sync/atomic"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

// Stats — har protokol uchun statistika
type Stats struct {
	Protocol   string  `json:"protocol"`
	LatencyMs  float64 `json:"latency_ms"`
	MsgCount   int64   `json:"msg_count"`
	BytesSent  int64   `json:"bytes_sent"`
	Timestamp  string  `json:"timestamp"`
}

var (
	pollingRequests int64
	sseConnections  int64
	wsConnections   int64

	wsHub struct {
		mu      sync.RWMutex
		clients map[*websocket.Conn]bool
	}
)

func init() {
	wsHub.clients = make(map[*websocket.Conn]bool)
}

// --- HTTP POLLING ---

func handlePolling(w http.ResponseWriter, r *http.Request) {
	count := atomic.AddInt64(&pollingRequests, 1)
	w.Header().Set("Content-Type", "application/json")
	stats := Stats{
		Protocol:  "polling",
		MsgCount:  count,
		BytesSent: count * 800, // taxminiy header o'lchami
		Timestamp: time.Now().Format(time.RFC3339Nano),
	}
	json.NewEncoder(w).Encode(stats)
}

// --- SSE ---

func handleSSE(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "text/event-stream")
	w.Header().Set("Cache-Control", "no-cache")
	w.Header().Set("Connection", "keep-alive")

	atomic.AddInt64(&sseConnections, 1)
	defer atomic.AddInt64(&sseConnections, -1)

	flusher, ok := w.(http.Flusher)
	if !ok {
		http.Error(w, "SSE not supported", http.StatusInternalServerError)
		return
	}

	var msgCount int64
	ticker := time.NewTicker(1 * time.Second)
	defer ticker.Stop()

	for {
		select {
		case <-r.Context().Done():
			return
		case t := <-ticker.C:
			msgCount++
			stats := Stats{
				Protocol:  "sse",
				MsgCount:  msgCount,
				BytesSent: msgCount * 50,
				Timestamp: t.Format(time.RFC3339Nano),
			}
			data, _ := json.Marshal(stats)
			fmt.Fprintf(w, "data: %s\n\n", data)
			flusher.Flush()
		}
	}
}

// --- WEBSOCKET ---

func handleWS(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	wsHub.mu.Lock()
	wsHub.clients[conn] = true
	wsHub.mu.Unlock()

	atomic.AddInt64(&wsConnections, 1)
	defer func() {
		wsHub.mu.Lock()
		delete(wsHub.clients, conn)
		wsHub.mu.Unlock()
		atomic.AddInt64(&wsConnections, -1)
	}()

	ctx, cancel := context.WithTimeout(r.Context(), 1*time.Hour)
	defer cancel()

	var msgCount int64
	ticker := time.NewTicker(1 * time.Second)
	defer ticker.Stop()

	for {
		select {
		case <-ctx.Done():
			return
		case t := <-ticker.C:
			msgCount++
			stats := Stats{
				Protocol:  "websocket",
				MsgCount:  msgCount,
				BytesSent: msgCount * 12, // WebSocket frame overhead minimal
				Timestamp: t.Format(time.RFC3339Nano),
			}
			writeCtx, writeCancel := context.WithTimeout(ctx, 5*time.Second)
			err := wsjson.Write(writeCtx, conn, stats)
			writeCancel()
			if err != nil {
				return
			}
		}
	}
}

func main() {
	http.HandleFunc("/polling", handlePolling)
	http.HandleFunc("/sse", handleSSE)
	http.HandleFunc("/ws", handleWS)
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprint(w, dashboardHTML)
	})

	log.Println("Comparison dashboard: http://localhost:8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}

const dashboardHTML = `<!DOCTYPE html>
<html>
<head>
  <title>Protocol Comparison</title>
  <style>
    body { font-family: monospace; background: #111; color: #eee; padding: 20px; }
    .grid { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 20px; }
    .card { background: #222; padding: 20px; border-radius: 8px; }
    .card h3 { margin: 0 0 15px; }
    .polling h3 { color: #ff6b6b; }
    .sse h3     { color: #ffd93d; }
    .ws h3      { color: #6bcb77; }
    .stat { margin: 8px 0; }
    .val { font-size: 24px; font-weight: bold; }
  </style>
</head>
<body>
  <h2>Protocol Comparison Dashboard</h2>
  <div class="grid">
    <div class="card polling">
      <h3>HTTP Polling</h3>
      <div class="stat">Messages: <span class="val" id="p-count">0</span></div>
      <div class="stat">Bytes sent: <span class="val" id="p-bytes">0</span></div>
      <div class="stat">Last update: <span id="p-time">-</span></div>
    </div>
    <div class="card sse">
      <h3>Server-Sent Events</h3>
      <div class="stat">Messages: <span class="val" id="s-count">0</span></div>
      <div class="stat">Bytes sent: <span class="val" id="s-bytes">0</span></div>
      <div class="stat">Last update: <span id="s-time">-</span></div>
    </div>
    <div class="card ws">
      <h3>WebSocket</h3>
      <div class="stat">Messages: <span class="val" id="w-count">0</span></div>
      <div class="stat">Bytes sent: <span class="val" id="w-bytes">0</span></div>
      <div class="stat">Last update: <span id="w-time">-</span></div>
    </div>
  </div>

  <script>
    // HTTP Polling — har 1 sekund so'rov
    setInterval(() => {
      fetch('/polling').then(r => r.json()).then(s => {
        document.getElementById('p-count').textContent = s.msg_count;
        document.getElementById('p-bytes').textContent = s.bytes_sent + ' B';
        document.getElementById('p-time').textContent = s.timestamp;
      });
    }, 1000);

    // SSE
    const sse = new EventSource('/sse');
    sse.onmessage = (e) => {
      const s = JSON.parse(e.data);
      document.getElementById('s-count').textContent = s.msg_count;
      document.getElementById('s-bytes').textContent = s.bytes_sent + ' B';
      document.getElementById('s-time').textContent = s.timestamp;
    };

    // WebSocket
    const ws = new WebSocket('ws://localhost:8080/ws');
    ws.onmessage = (e) => {
      const s = JSON.parse(e.data);
      document.getElementById('w-count').textContent = s.msg_count;
      document.getElementById('w-bytes').textContent = s.bytes_sent + ' B';
      document.getElementById('w-time').textContent = s.timestamp;
    };
  </script>
</body>
</html>`
```

---

---

# 🔁 Prompt 2 — Senior Engineer Tahlili

## 🏭 Production-Ready Yaxshilanishlar

```go
// 1. SSE uchun proper cleanup
func handleSSE(w http.ResponseWriter, r *http.Request) {
    // Client uzilishini aniqlash uchun notify channel
    notify := r.Context().Done()

    for {
        select {
        case <-notify:
            log.Printf("SSE client %s disconnected", r.RemoteAddr)
            return // tozalab chiqish
        case <-ticker.C:
            // xabar yubor
        }
    }
}

// 2. WebSocket uchun proper error handling
func handleWS(w http.ResponseWriter, r *http.Request) {
    conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
        OriginPatterns: []string{"yourdomain.com"},
        // Compression yoqish — bandwidth tejaydi
        CompressionMode: websocket.CompressionContextTakeover,
    })
    if err != nil {
        // Accept xatosi — log qil, lekin 500 qaytarma (already sent)
        log.Printf("Accept failed for %s: %v", r.RemoteAddr, err)
        return
    }
    defer conn.CloseNow()

    // Read limit qo'yish — memory exhaustion oldini olish
    conn.SetReadLimit(512 * 1024) // 512 KB max message size
}

// 3. Metrics qo'shish (Prometheus)
var (
    wsActiveConns = prometheus.NewGauge(prometheus.GaugeOpts{
        Name: "ws_active_connections",
        Help: "Currently active WebSocket connections",
    })
    wsMessagesTotal = prometheus.NewCounter(prometheus.CounterOpts{
        Name: "ws_messages_total",
        Help: "Total WebSocket messages processed",
    })
)
```

---

## 🔬 Internal Flow — HTTP Upgrade Jarayoni (Step by Step)

```
1. Client TCP ulanish ochadi:
   SYN → SYN-ACK → ACK (3-way handshake ~1 RTT)

2. Client HTTP so'rov yuboradi:
   GET /ws HTTP/1.1\r\n
   Host: localhost:8080\r\n
   Upgrade: websocket\r\n
   Connection: Upgrade\r\n
   Sec-WebSocket-Key: x3JJHMbDL1EzLkh9GBhXDw==\r\n
   Sec-WebSocket-Version: 13\r\n
   \r\n

3. websocket.Accept() ichida Go kodi:
   a. Header'larni tekshiradi:
      - "Upgrade: websocket" bormi?
      - "Connection: Upgrade" bormi?
      - "Sec-WebSocket-Version: 13" bormi?
      - Origin allowed?

   b. Accept key hisoblaydi:
      magic = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"
      accept = base64(sha1(clientKey + magic))

   c. HTTP hijacking (захват соединения / connection hijacking):
      hj := w.(http.Hijacker)
      conn, _, _ := hj.Hijack()
      // Endi conn — bu oddiy net.Conn, HTTP emas!

   d. 101 javob yozadi:
      HTTP/1.1 101 Switching Protocols\r\n
      Upgrade: websocket\r\n
      Connection: Upgrade\r\n
      Sec-WebSocket-Accept: HSmrc0sMlYUkAGmm5OPpG2HaGWk=\r\n
      \r\n

4. Endi net.Conn ustida WebSocket protocol ishlaydi:
   - Har xabar → Frame (FIN + opcode + len + [mask] + payload)
   - Read: frame decode → payload bytes
   - Write: payload → frame encode → TCP send
```

---

## 💣 100,000 Concurrent Connection'da Nima Sinadi?

### Polling bilan:
```
100,000 client × 1 so'rov/sekund = 100,000 HTTP so'rov/sekund

Har so'rov:
- TCP accept: ~1μs
- HTTP parse: ~10μs
- Handler: ~5μs
- Response write: ~5μs
- TCP teardown: ~1μs

Jami: ~22μs × 100,000 = 2.2 sekund faqat so'rov uchun!
Server bitta CPU'da bu yukni ko'tara olmaydi.
```

### WebSocket bilan:
```
100,000 doimiy ulanish:
- Har frame overhead: ~6 bytes
- Frame parse: ~1μs
- Handler: ~5μs
- Jami: ~6μs — polling'dan 4x tez!

Lekin muammo:
- 100,000 goroutine × 8KB = 800MB RAM stack
- File descriptor: 100,000 FD kerak
- OS TCP buffer: 100,000 × 8KB = 800MB
```

### Yechim — epoll-based Event Loop:
```
Go runtime allaqachon epoll ishlatadi, lekin
goroutine per connection pattern'i RAM'ni yeydi.

Senior yechim:
- Connection pool (пул соединений / connection pool)
- Worker pool pattern
- Netpoll yoki gnet kutubxonalari (event-driven)
```

---

## 🏗️ Harder Real-World Project: Multi-Protocol Gateway

**Vazifa:** Bitta backend — uchta frontendga xizmat qiladi:
1. Eski mobil ilova → HTTP Polling
2. Yangi mobil ilova → WebSocket
3. Admin panel → SSE

Barcha uchala protokol orqali kelgan xabarlar **bir xil** ma'lumot bazasida saqlanadi va barcha clientlarga yetkaziladi.

```
[Old App]    ──── HTTP Polling ────┐
[New App]    ──── WebSocket   ─────┤──→ [Gateway] ──→ [PostgreSQL]
[Admin]      ──── SSE         ─────┘         │
                                         [Message Bus]
                                              │
                                    ┌─────────┴──────────┐
                                    ↓         ↓           ↓
                               Polling    WebSocket     SSE
                               clients    clients     clients
```

Bu loyihani Lesson 6-7 dan keyin to'liq qurasiz.

---

## 🧠 Senior Insight

### Productionda qayerda ishlatiladi?

**GitHub:** Pull Request sahifasidagi "Checks" statuslari SSE orqali yangilanadi. WebSocket emas — chunki faqat server → client kerak.

**Slack:** Xabarlar WebSocket orqali keladi. Lekin fayl yuklash HTTP multipart — WebSocket orqali emas. Har texnologiya o'z o'rnida.

**Twitter/X:** Home feed yangilanishi — Long Polling (SSE emas) ishlatadi. Sababi: HTTP/1.1 bilan SSE uchun har ulanish alohida TCP, Long Polling esa aggressiv timeout bilan yaxshi ishlaydi.

### Katta systemlarda eng ko'p uchraydigan xatolar:

```
1. "WebSocket everywhere" antipattern:
   → Hamma joyda WebSocket → murakkablik oshadi
   → Yechim: har texnologiyani to'g'ri holatda ishlatish

2. Polling interval noto'g'ri tanlash:
   → 100ms polling = DoS o'zingizga
   → 10s polling = "real-time" emas
   → Yechim: domain'ga qarab tanlash

3. SSE reconnect'ni unutish:
   → EventSource avtomatik reconnect qiladi — bu yaxshi
   → Lekin server reconnect'dan keyin state'ni to'g'ri qaytarishi kerak
   → Yechim: "Last-Event-ID" header'ni doim tekshirish

4. WebSocket + HTTP/2 muammosi:
   → HTTP/2 WebSocket'ni to'g'ri ko'tarmaydigan proxy'lar bor
   → Nginx 1.13+ kerak, Cloudflare ba'zi rejimlarda bloklaydi
   → Yechim: SSE HTTP/2 bilan yaxshiroq ishlaydi bu holatlarda
```

### Oltin qoida:
> **"Texnologiya tanlash — bu muammo tanlash. WebSocket tanlasangiz — connection state muammosini tanladingiz. HTTP tanlasangiz — latency muammosini tanladingiz. Yaxshi arxitektor eng kam muammoli variantni tanlaydi."**

---

*Keyingi dars: **Lesson 3 — WebSocket Handshake (Step-by-Step, Protokol Darajasida)***

*Davom etish uchun: **NEXT** yozing*
