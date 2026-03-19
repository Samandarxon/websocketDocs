# 📘 Lesson 1: WebSocket Nima? (Chuqur Tushuncha)

> **Bosqich 1 — Asoslar** | Daraja: Beginner → Mid
> Paket: `github.com/coder/websocket`

---

## 🧠 1. Tushuncha (Concept)

### WebSocket nima?

WebSocket — bu **ikki tomonlama, doimiy aloqa kanali** (двусторонний постоянный канал связи / bidirectional persistent connection channel).

Oddiy qilib aytganda:

> Tasavvur qil: Sen do'stingga xat yozasan (HTTP). Har safar xat yozish uchun konvertni yopib, pochta orqali yuborasan, u javob yozib, sanga qaytaradi. Har bir xat uchun yangi konvert, yangi pochta — bu **HTTP**.

> Endi tasavvur qil: Sen do'sting bilan telefonda gapiryapsan. Telefon ko'tarilgandan so'ng ikkalangiz xohlagan vaqtda gapirishingiz mumkin — bu **WebSocket**.

---

### Ichki ishlash mexanizmi (Under the Hood)

WebSocket **HTTP ustida** ishga tushadi, lekin undan keyin butunlay boshqa protokolga o'tadi.

```
CLIENT                                SERVER
  |                                      |
  |  1. HTTP GET /ws (Upgrade so'rovi)   |
  |------------------------------------->|
  |                                      |
  |  2. HTTP 101 Switching Protocols     |
  |<-------------------------------------|
  |                                      |
  |  ====== WebSocket Tunnel ========    |
  |  3. Frame yuborish (ikki tomonlama)  |
  |<------------------------------------>|
  |<------------------------------------>|
  |<------------------------------------>|
  |                                      |
  |  4. Close Frame                      |
  |------------------------------------->|
```

Bosqichlar:
1. **Handshake** (рукопожатие / handshake) — Client HTTP orqali "WebSocket ishlatmoqchiman" deydi
2. **Upgrade** (обновление протокола / protocol upgrade) — Server 101 javob qaytaradi
3. **Persistent Connection** (постоянное соединение / persistent connection) — Endi TCP kanal ochiq qoladi
4. **Frame Exchange** (обмен фреймами / frame exchange) — Ikki tomon xohlagancha ma'lumot yuboradi
5. **Close** (закрытие / close) — Biri yopganda kanal yopiladi

---

### WebSocket Frame strukturasi

WebSocket ma'lumotlarni **frame** (кадр / frame) ko'rinishida yuboradi:

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-------+-+-------------+-------------------------------+
|F|R|R|R| opcode|M| Payload len |    Extended payload length    |
|I|S|S|S|  (4)  |A|     (7)     |             (16/64)           |
|N|V|V|V|       |S|             |   (if payload len==126/127)   |
| |1|2|3|       |K|             |                               |
+-+-+-+-+-------+-+-------------+-------------------------------+
```

Muhim qismlar:
- **FIN** — Bu oxirgi frame ekanligi belgisi
- **Opcode** — Ma'lumot turi: `0x1` = text, `0x2` = binary, `0x8` = close, `0x9` = ping, `0xA` = pong
- **MASK** — Client → Server yo'nalishida har doim mask qo'yiladi (xavfsizlik)
- **Payload** — Asosiy ma'lumot

---

### Real hayotiy misollar

| Ilova | WebSocket ishlatilishi |
|-------|----------------------|
| Telegram / WhatsApp | Xabarlar real-time keladi |
| Binance / Bybit | Narx o'zgarishi millisekundda ko'rinadi |
| Google Docs | Bir vaqtda ko'p kishi tahrirlaydi |
| Online o'yinlar | O'yinchi harakatlari sinxronlanadi |
| Monitoring (Grafana) | Grafiklar real-time yangilanadi |

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### 2.1 — Eng oddiy WebSocket Server

```go
// main.go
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

// Message — client bilan almashinadigan ma'lumot tuzilmasi
type Message struct {
	Type    string `json:"type"`
	Content string `json:"content"`
	SentAt  string `json:"sent_at"`
}

func main() {
	// HTTP server handler'larini ro'yxatdan o'tkazamiz
	http.HandleFunc("/ws", handleWebSocket)
	http.HandleFunc("/health", handleHealth)

	addr := ":8080"
	log.Printf("Server started on %s", addr)
	log.Fatal(http.ListenAndServe(addr, nil))
}

// handleWebSocket — WebSocket ulanishlarni qabul qiladi
func handleWebSocket(w http.ResponseWriter, r *http.Request) {
	// 1. HTTP ulanishni WebSocket'ga o'tkazamiz (upgrade)
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		// Development uchun barcha originlarga ruxsat
		// Production'da bu o'zgartirilishi SHART!
		InsecureSkipVerify: true,
	})
	if err != nil {
		log.Printf("WebSocket accept error: %v", err)
		return
	}
	// Funksiya tugaganda ulanishni yopamiz
	defer conn.CloseNow()

	log.Printf("New client connected: %s", r.RemoteAddr)

	// 2. Ulanish uchun context yaratamiz (30 daqiqa timeout)
	ctx, cancel := context.WithTimeout(r.Context(), 30*time.Minute)
	defer cancel()

	// 3. Xabarlarni tinglash tsiklini boshlaymiz
	if err := listenAndRespond(ctx, conn, r.RemoteAddr); err != nil {
		log.Printf("Client %s disconnected: %v", r.RemoteAddr, err)
	}
}

// listenAndRespond — clientdan xabar kutadi va javob qaytaradi
func listenAndRespond(ctx context.Context, conn *websocket.Conn, clientAddr string) error {
	for {
		// 4. Clientdan xabar o'qiymiz (JSON format)
		var msg Message
		if err := wsjson.Read(ctx, conn, &msg); err != nil {
			return fmt.Errorf("read error: %w", err)
		}

		log.Printf("Received from %s: %+v", clientAddr, msg)

		// 5. Javob xabar tayyorlaymiz
		response := Message{
			Type:    "response",
			Content: fmt.Sprintf("Server received: %s", msg.Content),
			SentAt:  time.Now().Format(time.RFC3339),
		}

		// 6. Clientga javob yuboramiz
		if err := wsjson.Write(ctx, conn, response); err != nil {
			return fmt.Errorf("write error: %w", err)
		}
	}
}

// handleHealth — server sog'ligini tekshirish uchun
func handleHealth(w http.ResponseWriter, r *http.Request) {
	w.WriteHeader(http.StatusOK)
	fmt.Fprint(w, "OK")
}
```

### 2.2 — WebSocket Client (test uchun)

```go
// client/main.go
package main

import (
	"context"
	"fmt"
	"log"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

type Message struct {
	Type    string `json:"type"`
	Content string `json:"content"`
	SentAt  string `json:"sent_at"`
}

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	// 1. Serverga ulanamiz
	conn, _, err := websocket.Dial(ctx, "ws://localhost:8080/ws", nil)
	if err != nil {
		log.Fatalf("Failed to connect: %v", err)
	}
	defer conn.CloseNow()

	// 2. Xabar yuboramiz
	msg := Message{
		Type:    "hello",
		Content: "Salom, Server!",
		SentAt:  time.Now().Format(time.RFC3339),
	}

	if err := wsjson.Write(ctx, conn, msg); err != nil {
		log.Fatalf("Failed to send: %v", err)
	}
	fmt.Println("Message sent!")

	// 3. Javob kutamiz
	var response Message
	if err := wsjson.Read(ctx, conn, &response); err != nil {
		log.Fatalf("Failed to read: %v", err)
	}

	fmt.Printf("Server response: %+v\n", response)

	// 4. Ulanishni to'g'ri yopamiz
	conn.Close(websocket.StatusNormalClosure, "Goodbye!")
}
```

### 2.3 — Browser Client (HTML/JS test uchun)

```html
<!-- client.html -->
<!DOCTYPE html>
<html>
<head><title>WebSocket Test</title></head>
<body>
  <input id="msg" placeholder="Xabar yozing..." />
  <button onclick="send()">Yuborish</button>
  <div id="log"></div>

  <script>
    const ws = new WebSocket("ws://localhost:8080/ws");

    ws.onopen    = () => log("Connected!");
    ws.onclose   = () => log("Disconnected!");
    ws.onerror   = (e) => log("Error: " + e);
    ws.onmessage = (e) => {
      const data = JSON.parse(e.data);
      log("Server: " + data.content);
    };

    function send() {
      const content = document.getElementById("msg").value;
      ws.send(JSON.stringify({
        type: "message",
        content: content,
        sent_at: new Date().toISOString()
      }));
    }

    function log(text) {
      document.getElementById("log").innerHTML += "<p>" + text + "</p>";
    }
  </script>
</body>
</html>
```

---

## 🔍 3. Kodni Tahlil qilish

```go
conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{...})
```
> `websocket.Accept` — bu yerda HTTP Upgrade (обновление / upgrade) amalga oshadi. `w` va `r` — oddiy HTTP handler parametrlari. Natijada `*websocket.Conn` obyekti — bu bizning doimiy kanal (постоянный канал / persistent channel).

```go
ctx, cancel := context.WithTimeout(r.Context(), 30*time.Minute)
defer cancel()
```
> `context.WithTimeout` — har bir ulanish uchun muddatli context. 30 daqiqa o'tsa, ulanish avtomatik yopiladi. Bu **resource leak** (утечка ресурсов / resource leak) ni oldini oladi.

```go
var msg Message
if err := wsjson.Read(ctx, conn, &msg); err != nil {
    return fmt.Errorf("read error: %w", err)
}
```
> `wsjson.Read` — bu bloklovchi (блокирующий / blocking) chaqiruv. Client xabar yubormagunicha bu qator kutib turadi. `%w` bilan wrap qilish — error chain (цепочка ошибок / error chain) saqlaydi.

```go
defer conn.CloseNow()
```
> `CloseNow()` — Close Frame (кадр закрытия / close frame) kutmay darhol TCP ni yopadi. Panic yoki xato bo'lsa ham kanal yopilishini kafolatlaydi.

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: `InsecureSkipVerify: true` ni productionda qoldirish
```go
// XATO — productionda barcha origin'larga ruxsat beradi!
conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
    InsecureSkipVerify: true,
})

// TO'G'RI — faqat o'z domeningizga ruxsat bering
conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
    OriginPatterns: []string{"myapp.com", "*.myapp.com"},
})
```

### Xato 2: Context'siz ishlash
```go
// XATO — ulanish hech qachon timeout bo'lmaydi
wsjson.Read(context.Background(), conn, &msg)

// TO'G'RI — har doim muddatli context
ctx, cancel := context.WithTimeout(r.Context(), 30*time.Minute)
defer cancel()
wsjson.Read(ctx, conn, &msg)
```

### Xato 3: `defer conn.CloseNow()` ni unutish
```go
// XATO — resource leak!
func handleWebSocket(w http.ResponseWriter, r *http.Request) {
    conn, _ := websocket.Accept(w, r, nil)
    listenAndRespond(ctx, conn)
}

// TO'G'RI
func handleWebSocket(w http.ResponseWriter, r *http.Request) {
    conn, _ := websocket.Accept(w, r, nil)
    defer conn.CloseNow() // DOIM!
    listenAndRespond(ctx, conn)
}
```

### Xato 4: Xato turini tekshirmaslik
```go
// XATO — client o'zi yopsa ham panic
if err := wsjson.Read(ctx, conn, &msg); err != nil {
    panic(err)
}

// TO'G'RI — CloseError normaldir
if err := wsjson.Read(ctx, conn, &msg); err != nil {
    var closeErr websocket.CloseError
    if errors.As(err, &closeErr) {
        log.Printf("Client closed: code=%d reason=%s",
            closeErr.Code, closeErr.Reason)
        return nil // Bu xato emas, normal holat
    }
    return fmt.Errorf("unexpected read error: %w", err)
}
```

---

## 🧪 5. Mashqlar (Tasks)

**Mashq 1 — Oson:**
Serverni ishga tushirib, `client.html` orqali ulab ko'ring. Brauzer konsolida xabarlarni kuzating.

**Mashq 2 — O'rta:**
Client yuborgan xabardagi so'zlar sonini hisoblang va `{"word_count": N}` ko'rinishida javob qaytaring.

**Mashq 3 — O'rta:**
Server har 5 sekundda clientga avtomatik `{"type": "ping", "content": "alive"}` xabar yuborsin. `goroutine` ishlatishingiz kerak bo'ladi.

**Mashq 4 — Qiyin:**
`/ws?name=Ali` so'rovidan foydalanuvchi nomini oling. Server logida "Ali connected" chiqarsin, har javobda `"from": "server to Ali"` qo'shsin.

**Mashq 5 — Qiyin:**
`type` ga qarab turli javob bering:
- `"echo"` → xuddi shu xabarni qaytarsin
- `"upper"` → katta harfga o'tkazib qaytarsin
- `"reverse"` → teskari o'girib qaytarsin

---

## 🚀 6. Mini Project: Real-Time Server Status Monitor

**Vazifa:** Server o'z resurs holati (goroutine soni, RAM, uptime) ni har 2 sekundda barcha ulangan clientlarga yuborib turadigan monitoring tizimi.

```
[Browser 1] ─┐
[Browser 2] ─┤──→ [WebSocket Hub] ──→ runtime.MemStats
[Browser 3] ─┘         ↑
                   ticker (2s)
```

```go
// monitor/main.go
package main

import (
	"context"
	"fmt"
	"log"
	"net/http"
	"runtime"
	"sync"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

type ServerStats struct {
	Timestamp      string `json:"timestamp"`
	Goroutines     int    `json:"goroutines"`
	MemAllocMB     uint64 `json:"mem_alloc_mb"`
	MemSysMB       uint64 `json:"mem_sys_mb"`
	ConnectedUsers int    `json:"connected_users"`
	UptimeSeconds  int64  `json:"uptime_seconds"`
}

type Hub struct {
	mu        sync.RWMutex
	clients   map[*websocket.Conn]bool
	startTime time.Time
}

func NewHub() *Hub {
	return &Hub{
		clients:   make(map[*websocket.Conn]bool),
		startTime: time.Now(),
	}
}

func (h *Hub) register(conn *websocket.Conn) {
	h.mu.Lock()
	defer h.mu.Unlock()
	h.clients[conn] = true
	log.Printf("Client registered. Total: %d", len(h.clients))
}

func (h *Hub) unregister(conn *websocket.Conn) {
	h.mu.Lock()
	defer h.mu.Unlock()
	delete(h.clients, conn)
	log.Printf("Client unregistered. Total: %d", len(h.clients))
}

func (h *Hub) broadcast(ctx context.Context, stats ServerStats) {
	h.mu.RLock()
	defer h.mu.RUnlock()

	for conn := range h.clients {
		go func(c *websocket.Conn) {
			writeCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
			defer cancel()
			if err := wsjson.Write(writeCtx, c, stats); err != nil {
				log.Printf("Broadcast write error: %v", err)
			}
		}(conn)
	}
}

func (h *Hub) collectStats() ServerStats {
	var m runtime.MemStats
	runtime.ReadMemStats(&m)

	h.mu.RLock()
	connCount := len(h.clients)
	h.mu.RUnlock()

	return ServerStats{
		Timestamp:      time.Now().Format(time.RFC3339),
		Goroutines:     runtime.NumGoroutine(),
		MemAllocMB:     m.Alloc / 1024 / 1024,
		MemSysMB:       m.Sys / 1024 / 1024,
		ConnectedUsers: connCount,
		UptimeSeconds:  int64(time.Since(h.startTime).Seconds()),
	}
}

func (h *Hub) startBroadcasting(ctx context.Context) {
	ticker := time.NewTicker(2 * time.Second)
	defer ticker.Stop()

	for {
		select {
		case <-ticker.C:
			stats := h.collectStats()
			h.broadcast(ctx, stats)
		case <-ctx.Done():
			return
		}
	}
}

var hub = NewHub()

func handleMonitor(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		log.Printf("Accept error: %v", err)
		return
	}
	defer conn.CloseNow()

	hub.register(conn)
	defer hub.unregister(conn)

	ctx, cancel := context.WithTimeout(r.Context(), 1*time.Hour)
	defer cancel()

	// Client uzilguncha kutamiz
	for {
		_, _, err := conn.Read(ctx)
		if err != nil {
			break
		}
	}
}

func main() {
	ctx := context.Background()
	go hub.startBroadcasting(ctx)

	http.HandleFunc("/monitor", handleMonitor)
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprint(w, monitorHTML)
	})

	log.Println("Monitor server: http://localhost:8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}

const monitorHTML = `<!DOCTYPE html>
<html>
<head>
  <title>Server Monitor</title>
  <style>
    body { font-family: monospace; background: #1a1a2e; color: #00ff88; padding: 20px; }
    .stat { margin: 10px 0; font-size: 18px; }
    .label { color: #aaa; }
  </style>
</head>
<body>
  <h2>Real-Time Server Monitor</h2>
  <div id="stats">Connecting...</div>
  <script>
    const ws = new WebSocket("ws://localhost:8080/monitor");
    ws.onmessage = (e) => {
      const s = JSON.parse(e.data);
      document.getElementById("stats").innerHTML =
        '<div class="stat"><span class="label">Time:</span> ' + s.timestamp + '</div>' +
        '<div class="stat"><span class="label">Goroutines:</span> ' + s.goroutines + '</div>' +
        '<div class="stat"><span class="label">Memory:</span> ' + s.mem_alloc_mb + ' MB / ' + s.mem_sys_mb + ' MB</div>' +
        '<div class="stat"><span class="label">Connected:</span> ' + s.connected_users + ' users</div>' +
        '<div class="stat"><span class="label">Uptime:</span> ' + s.uptime_seconds + ' seconds</div>';
    };
    ws.onclose = () => document.getElementById("stats").innerHTML += "<p>Disconnected</p>";
  </script>
</body>
</html>`
```

---

---

# 🔁 Prompt 2 — Senior Engineer Tahlili

## 🏭 Production-Ready Yaxshilanishlar

```go
// InsecureSkipVerify o'rniga OriginPatterns
conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
    OriginPatterns: []string{
        "myapp.com",
        "*.myapp.com",
        "localhost:*", // faqat development
    },
    CompressionMode: websocket.CompressionContextTakeover,
})

// Har qatlamda alohida timeout
const (
    writeTimeout = 10 * time.Second
    readTimeout  = 60 * time.Second
)

readCtx, readCancel := context.WithTimeout(ctx, readTimeout)
defer readCancel()

writeCtx, writeCancel := context.WithTimeout(ctx, writeTimeout)
defer writeCancel()

// Structured logging (структурированное логирование / structured logging)
logger := slog.With(
    "client_ip", r.RemoteAddr,
    "user_agent", r.UserAgent(),
)
logger.Info("client connected")
logger.Error("read failed", "error", err)
```

---

## 🔬 Internal Flow — Step by Step

```
1. Client: GET /ws HTTP/1.1
           Connection: Upgrade
           Upgrade: websocket
           Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
           Sec-WebSocket-Version: 13

2. websocket.Accept() ichida:
   ├── HTTP headerlarni tekshiradi
   ├── Sec-WebSocket-Accept hisoblaydi:
   │     SHA1(key + "258EAFA5-E914-47DA-95CA-C5AB0DC85B11")
   │     → Base64 encode
   └── HTTP 101 Switching Protocols qaytaradi

3. TCP socket WebSocket mode'ga o'tadi:
   ├── net.Conn — past daraja (низкий уровень / low level)
   ├── Read()  → frame decode → payload
   └── Write() → payload → frame encode → TCP

4. wsjson.Read() ichida:
   ├── conn.Read()      → raw bytes ([]byte)
   ├── json.Unmarshal() → Go struct
   └── return nil yoki error

5. Goroutine hayot tsikli:
   handleWebSocket() → goroutine (har connection uchun 1 ta)
   └── for loop: Read → Process → Write
       └── Error → return → defer CloseNow() → goroutine tugaydi
```

---

## 💣 100,000 Concurrent Connection'da Nima Sinadi?

### 1. File Descriptor Limiti
```bash
# Linux default: 1024 FD
ulimit -n        # → 1024

# 100k uchun oshirish:
ulimit -n 200000

# /etc/security/limits.conf:
# * soft nofile 200000
# * hard nofile 200000
```

### 2. Memory — Goroutine per Connection

```
Har goroutine = ~8 KB stack
100,000 goroutine × 8 KB = 800 MB (faqat stack!)

+ Har connection buffer: ~32 KB
100,000 × 32 KB = 3.2 GB

Jami: 4+ GB RAM — faqat connectionlar uchun
```

### 3. Broadcast Muammosi

```go
// BU 100k clientda SINADI:
for conn := range clients {
    wsjson.Write(ctx, conn, msg) // ketma-ket, juda sekin!
}
// 100k × 10ms = 1000 sekund!

// Yechim: parallel write
for conn := range clients {
    go func(c *websocket.Conn) {
        wsjson.Write(ctx, c, msg)
    }(conn)
}
```

### Xulosa jadvali:

| Muammo | 1k users | 10k users | 100k users |
|--------|----------|-----------|------------|
| FD limit | OK | Yaqin | Sinadi |
| Memory | OK | OK | 4+ GB |
| Goroutines | OK | Sekin | Bottleneck |
| Broadcast | OK | Kechikish | Imkonsiz |

---

## 🏗️ Harder Real-World Project: Distributed Health Dashboard

**Vazifa:** Microservice arxitekturasida har bir service WebSocket orqali central dashboard'ga o'z holatini yuborib turadi.

```
[Auth Service]    ─┐
[Order Service]   ─┤──→ [WebSocket Hub] ──→ [Admin Dashboard]
[Payment Service] ─┘           │
                          [PostgreSQL]
                          (history log)
```

**Kerak bo'ladigan tushunchalar:**
- Hub pattern (Lesson 4-5 da o'rganiladi)
- JWT authentication (Lesson 7 da)
- Alert system: agar service 10 soniyada signal bermasa → DEAD
- PostgreSQL'ga holat tarixi saqlash
- Real-time grafik UI

---

## 🧠 Senior Insight

### Productionda qayerda ishlatiladi?

**Telegram:** Har foydalanuvchi uchun persistent TCP. Goroutine per connection emas — **event-driven** (событийно-ориентированный / event-driven) model ishlatiladi.

**Binance:** Sekundiga 1M+ narx yangilanishi 100k+ clientga. **Fan-out** (веерная рассылка / fan-out) pattern: bitta goroutine yozadi, ko'p goroutine o'qiydi.

### Katta systemlarda eng ko'p uchraydigan xatolar:

```
"too many open files"
→ ulimit sozlanmagan

"context deadline exceeded" flood
→ timeout juda qisqa

Memory leak — goroutine oqishi
→ defer conn.CloseNow() unutilgan

CPU spike — broadcast loop
→ sync.Mutex ishlatilgan, RWMutex o'rniga

"write: broken pipe"
→ Client uzildi, server yozmoqchi edi
→ Bu NORMAL xato, panic qilmang!
```

### Oltin qoida:
> **"Har WebSocket connection — bu alohida goroutine. Goroutine esa — bu alohida hayot. Har hayotni to'g'ri yakunlash — bu senior engineer'ning vazifasi."**

---

*Keyingi dars: **Lesson 2 — HTTP vs WebSocket (Protokol darajasida chuqur tahlil)***

*Davom etish uchun: **NEXT** yozing*
