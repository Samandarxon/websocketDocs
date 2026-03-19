# 📘 Lesson 3: WebSocket Handshake (Step-by-Step, Protokol Darajasida)

> **Bosqich 1 — Asoslar** | Daraja: Mid
> Paket: `github.com/coder/websocket`

---

## 🧠 1. Tushuncha (Concept)

### Handshake nima va nima uchun kerak?

**Handshake** (рукопожатие / handshake) — bu WebSocket ulanishini boshlash uchun client va server o'rtasidagi kelishuv jarayoni. Xuddi ikki odam qo'l berishi kabi — "men tayyor, sen tayyormi?" degan savol-javob.

Handshake muhim, chunki:
1. **Xavfsizlik** — tasodifiy HTTP so'rovlar WebSocket'ga aylanib ketmasligi uchun
2. **Protokol kelishuvi** — qaysi versiya, qaysi kengaytmalar (extensions) ishlatilishini aniqlaish
3. **Origin tekshiruvi** — begona saytlar sizning serveringizga ulanolmasligi uchun

---

### Handshake Bosqichlari (To'liq Diagramma)

```
CLIENT                                          SERVER
  |                                               |
  |  ① TCP SYN                                   |
  |---------------------------------------------->|
  |                         TCP SYN-ACK ②        |
  |<----------------------------------------------|
  |  ③ TCP ACK                                   |
  |---------------------------------------------->|
  |                                               |
  |  ④ HTTP GET /ws HTTP/1.1                     |
  |  Host: localhost:8080                         |
  |  Upgrade: websocket                           |
  |  Connection: Upgrade                          |
  |  Sec-WebSocket-Key: dGhlIHNhbXBsZQ==         |
  |  Sec-WebSocket-Version: 13                    |
  |  Origin: http://localhost:3000                |
  |---------------------------------------------->|
  |                                               |
  |                  ⑤ Origin tekshirish         |
  |                  ⑥ Key hisoblash             |
  |                  ⑦ Hijack qilish             |
  |                                               |
  |          HTTP/1.1 101 Switching Protocols ⑧  |
  |          Upgrade: websocket                   |
  |          Connection: Upgrade                  |
  |          Sec-WebSocket-Accept: s3pPLM...      |
  |<----------------------------------------------|
  |                                               |
  |  ═══════════ WebSocket OPEN ═══════════════  |
  |                                               |
  |  ⑨ Frame: {"type":"hello"} ────────────────>|
  |          Frame: {"type":"welcome"} ⑩        |
  |<----------------------------------------------|
```

---

### Sec-WebSocket-Key Qanday Hisoblanadi?

Bu WebSocket protokolining xavfsizlik mexanizmi. Jarayon:

```
1. Client: random 16 bytes generatsiya qiladi
   random_bytes = [0xb3, 0x7a, 0x4f, ...]

2. Client: bu baytlarni Base64 encode qiladi
   Sec-WebSocket-Key: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=

3. Server: bu kalitga "magic string" qo'shadi:
   MAGIC = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"
   combined = key + MAGIC
   → "s3pPLMBiTxaQ9kYGzzhZRbK+xOo=258EAFA5-E914-47DA-95CA-C5AB0DC85B11"

4. Server: SHA-1 hash hisoblaydi:
   sha1_hash = SHA1(combined)
   → [0xb3, 0x7a, 0x4f, 0x2c, ...]

5. Server: Base64 encode qiladi:
   Sec-WebSocket-Accept: HSmrc0sMlYUkAGmm5OPpG2HaGWk=

6. Client: xuddi shu hisoblashni o'zi ham qiladi va tekshiradi
   Agar mos kelsa → handshake muvaffaqiyatli!
```

Nima uchun bu kerak?
> Bu **Cross-Site WebSocket Hijacking** (межсайтовый захват / cross-site hijacking) dan himoya. Agar kimdir oddiy HTTP so'rov bilan WebSocket ochmoqchi bo'lsa — bu key noto'g'ri bo'ladi.

---

### HTTP Hijacking nima?

`websocket.Accept()` ichida Go quyidagicha ishlaydi:

```
Normal HTTP handler:
  w http.ResponseWriter → Go boshqaradi
  r *http.Request       → Go boshqaradi
  Handler return → Go ulanishni yopadi

WebSocket Hijack:
  hj, ok := w.(http.Hijacker)  ← ResponseWriter'dan Hijacker olish
  conn, buf, err := hj.Hijack() ← TCP ulanishni "o'g'irlash"

  Endi:
  - Go HTTP server bu ulanishni BILMAYDI
  - Biz to'g'ridan-to'g'ri TCP bilan ishlashimiz mumkin
  - Bu net.Conn — xom TCP socket
```

---

### WebSocket Extensions va Subprotocols

**Extensions** (расширения / extensions) — protokolni kengaytiradi:
- `permessage-deflate` — xabarlarni siqish (compression)

**Subprotocols** (подпротоколы / subprotocols) — yuqori darajadagi protokollar:
- `graphql-ws` — GraphQL subscription uchun
- `mqtt` — IoT uchun
- `chat` — o'zingiz belgilagan format

```
Client:
Sec-WebSocket-Extensions: permessage-deflate
Sec-WebSocket-Protocol: chat, graphql-ws

Server (birini tanlaydi):
Sec-WebSocket-Extensions: permessage-deflate
Sec-WebSocket-Protocol: chat
```

---

### TLS/WSS Handshake (Xavfsiz ulanish)

`ws://` — oddiy, shifrlanmagan
`wss://` — TLS bilan himoyalangan (HTTPS kabi)

```
CLIENT                              SERVER
  |                                   |
  |  ① TCP 3-way handshake           |
  |---------------------------------->|
  |                                   |
  |  ② TLS ClientHello               |
  |  (cipher suites, random bytes)    |
  |---------------------------------->|
  |  ③ TLS ServerHello + Certificate |
  |<----------------------------------|
  |  ④ TLS Key Exchange              |
  |---------------------------------->|
  |  ⑤ TLS Finished                 |
  |<----------------------------------|
  |                                   |
  |  ═══ TLS Tunnel OPEN ═══════════ |
  |                                   |
  |  ⑥ HTTP Upgrade (ichida TLS)     |
  |---------------------------------->|
  |  ⑦ 101 Switching Protocols       |
  |<----------------------------------|
  |                                   |
  |  ═══ WebSocket over TLS ═════════|
```

> WSS = WebSocket + TLS. Productionda **doim** WSS ishlatiladi.

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### 2.1 — Handshake Jarayonini Ko'rish (Debug Server)

```go
// handshake_debug/main.go
package main

import (
	"context"
	"crypto/sha1"
	"encoding/base64"
	"fmt"
	"log"
	"net/http"
	"strings"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

const websocketMagic = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"

// computeAcceptKey — Sec-WebSocket-Accept ni hisoblaydi
// Bu websocket.Accept() ichida avtomatik bo'ladi
// Bu yerda ta'lim maqsadida ko'rsatilmoqda
func computeAcceptKey(clientKey string) string {
	h := sha1.New()
	h.Write([]byte(clientKey + websocketMagic))
	return base64.StdEncoding.EncodeToString(h.Sum(nil))
}

// debugMiddleware — barcha HTTP headerlarni log qiladi
func debugMiddleware(next http.HandlerFunc) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		fmt.Println("\n" + strings.Repeat("=", 60))
		fmt.Println("HANDSHAKE REQUEST:")
		fmt.Println(strings.Repeat("=", 60))
		fmt.Printf("Method: %s\n", r.Method)
		fmt.Printf("URL:    %s\n", r.URL)
		fmt.Printf("Proto:  %s\n", r.Proto)
		fmt.Println("\nHeaders:")
		for name, values := range r.Header {
			for _, value := range values {
				fmt.Printf("  %s: %s\n", name, value)
			}
		}

		// Handshake kalitini ko'rsatish
		clientKey := r.Header.Get("Sec-Websocket-Key")
		if clientKey != "" {
			acceptKey := computeAcceptKey(clientKey)
			fmt.Println("\nKey Calculation:")
			fmt.Printf("  Client Key:   %s\n", clientKey)
			fmt.Printf("  Magic String: %s\n", websocketMagic)
			fmt.Printf("  SHA1 + Base64: %s\n", acceptKey)
		}
		fmt.Println(strings.Repeat("=", 60))

		next(w, r)
	}
}

type ChatMessage struct {
	Event   string `json:"event"`
	Payload string `json:"payload"`
	Time    string `json:"time"`
}

func handleWS(w http.ResponseWriter, r *http.Request) {
	// Subprotocol qo'llab-quvvatlash
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
		Subprotocols:       []string{"chat", "json"},
	})
	if err != nil {
		log.Printf("Accept error: %v", err)
		return
	}
	defer conn.CloseNow()

	// Kelishilgan subprotocolni ko'rish
	negotiated := conn.Subprotocol()
	log.Printf("Negotiated subprotocol: %q", negotiated)

	ctx, cancel := context.WithTimeout(r.Context(), 30*time.Minute)
	defer cancel()

	// Welcome xabar
	welcome := ChatMessage{
		Event:   "connected",
		Payload: fmt.Sprintf("Welcome! Subprotocol: %s", negotiated),
		Time:    time.Now().Format(time.RFC3339),
	}
	if err := wsjson.Write(ctx, conn, welcome); err != nil {
		log.Printf("Write error: %v", err)
		return
	}

	// Echo loop
	for {
		var msg ChatMessage
		if err := wsjson.Read(ctx, conn, &msg); err != nil {
			log.Printf("Client disconnected: %v", err)
			return
		}

		log.Printf("Received: event=%s payload=%s", msg.Event, msg.Payload)

		response := ChatMessage{
			Event:   "echo",
			Payload: msg.Payload,
			Time:    time.Now().Format(time.RFC3339),
		}
		if err := wsjson.Write(ctx, conn, response); err != nil {
			log.Printf("Write error: %v", err)
			return
		}
	}
}

func main() {
	http.HandleFunc("/ws", debugMiddleware(handleWS))
	http.HandleFunc("/", serveHTML)

	log.Println("Debug server: http://localhost:8080")
	log.Println("Watch the terminal to see handshake details!")
	log.Fatal(http.ListenAndServe(":8080", nil))
}

func serveHTML(w http.ResponseWriter, r *http.Request) {
	fmt.Fprint(w, debugHTML)
}

const debugHTML = `<!DOCTYPE html>
<html>
<head><title>Handshake Debug</title>
<style>
  body { font-family: monospace; background: #1a1a2e; color: #eee; padding: 20px; }
  pre  { background: #222; padding: 15px; border-radius: 6px; color: #00ff88; }
  input { width: 300px; padding: 8px; background: #333; color: #eee; border: 1px solid #555; }
  button { padding: 8px 16px; background: #6bcb77; color: #111; border: none; cursor: pointer; }
</style>
</head>
<body>
<h2>WebSocket Handshake Debug</h2>
<p>Open browser DevTools → Network tab → WS filter to see handshake headers</p>
<input id="msg" placeholder="Type message..." />
<button onclick="send()">Send</button>
<pre id="log">Connecting...</pre>
<script>
  const log = (t) => document.getElementById('log').textContent += t + '\n';

  // Subprotocol bilan ulanish
  const ws = new WebSocket('ws://localhost:8080/ws', ['chat', 'json']);

  ws.onopen = () => {
    log('Connected! Protocol: ' + ws.protocol);
    log('--- Handshake complete ---');
  };
  ws.onmessage = (e) => {
    const m = JSON.parse(e.data);
    log('[' + m.time + '] ' + m.event + ': ' + m.payload);
  };
  ws.onclose = (e) => log('Closed: code=' + e.code + ' reason=' + e.reason);
  ws.onerror = () => log('Error!');

  function send() {
    const val = document.getElementById('msg').value;
    ws.send(JSON.stringify({event:'message', payload: val, time: new Date().toISOString()}));
  }
</script>
</body>
</html>`
```

### 2.2 — Origin Tekshirish va Xavfsizlik

```go
// origin_security/main.go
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

// Config — server konfiguratsiyasi
type Config struct {
	AllowedOrigins []string
	MaxMsgSize     int64
	ReadTimeout    time.Duration
	WriteTimeout   time.Duration
	IdleTimeout    time.Duration
}

var defaultConfig = Config{
	AllowedOrigins: []string{
		"myapp.com",
		"*.myapp.com",
		"localhost:3000",
		"localhost:8080",
	},
	MaxMsgSize:  64 * 1024,        // 64 KB
	ReadTimeout: 60 * time.Second,
	WriteTimeout: 10 * time.Second,
	IdleTimeout: 30 * time.Minute,
}

type Server struct {
	cfg Config
}

func NewServer(cfg Config) *Server {
	return &Server{cfg: cfg}
}

type Event struct {
	Type    string      `json:"type"`
	Payload interface{} `json:"payload"`
	Time    string      `json:"time"`
}

func (s *Server) handleWS(w http.ResponseWriter, r *http.Request) {
	// Origin headerini log qilish
	origin := r.Header.Get("Origin")
	log.Printf("Connection attempt from origin: %q, IP: %s", origin, r.RemoteAddr)

	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		OriginPatterns: s.cfg.AllowedOrigins,
		Subprotocols:   []string{"v1", "v2"},
		// Compression yoqish
		CompressionMode: websocket.CompressionContextTakeover,
	})
	if err != nil {
		// Accept xatosi — origin rad etilgan bo'lishi mumkin
		log.Printf("Accept failed (origin=%s): %v", origin, err)
		return
	}
	defer conn.CloseNow()

	// Maksimal xabar o'lchamini cheklash
	conn.SetReadLimit(s.cfg.MaxMsgSize)

	log.Printf("Client connected: %s (subprotocol: %s)", r.RemoteAddr, conn.Subprotocol())

	// Har ulanish uchun unique context
	ctx, cancel := context.WithTimeout(r.Context(), s.cfg.IdleTimeout)
	defer cancel()

	if err := s.serve(ctx, conn, r); err != nil {
		log.Printf("Serve error for %s: %v", r.RemoteAddr, err)
	}
}

func (s *Server) serve(ctx context.Context, conn *websocket.Conn, r *http.Request) error {
	// Welcome
	welcomeCtx, welcomeCancel := context.WithTimeout(ctx, s.cfg.WriteTimeout)
	err := wsjson.Write(welcomeCtx, conn, Event{
		Type:    "welcome",
		Payload: map[string]string{"ip": r.RemoteAddr, "proto": conn.Subprotocol()},
		Time:    time.Now().Format(time.RFC3339),
	})
	welcomeCancel()
	if err != nil {
		return fmt.Errorf("welcome write: %w", err)
	}

	for {
		// Read timeout bilan o'qish
		readCtx, readCancel := context.WithTimeout(ctx, s.cfg.ReadTimeout)
		var event Event
		err := wsjson.Read(readCtx, conn, &event)
		readCancel()

		if err != nil {
			return fmt.Errorf("read: %w", err)
		}

		log.Printf("Event from %s: type=%s", r.RemoteAddr, event.Type)

		// Write timeout bilan yozish
		writeCtx, writeCancel := context.WithTimeout(ctx, s.cfg.WriteTimeout)
		err = wsjson.Write(writeCtx, conn, Event{
			Type:    "ack",
			Payload: event.Payload,
			Time:    time.Now().Format(time.RFC3339),
		})
		writeCancel()

		if err != nil {
			return fmt.Errorf("write: %w", err)
		}
	}
}

func main() {
	srv := NewServer(defaultConfig)
	http.HandleFunc("/ws", srv.handleWS)

	log.Printf("Secure WebSocket server on :8080")
	log.Printf("Allowed origins: %v", defaultConfig.AllowedOrigins)
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### 2.3 — WSS (TLS bilan xavfsiz WebSocket)

```go
// wss_server/main.go
package main

import (
	"context"
	"crypto/tls"
	"log"
	"net/http"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

type Msg struct {
	Text string `json:"text"`
	Time string `json:"time"`
}

func handleWSS(w http.ResponseWriter, r *http.Request) {
	// TLS ma'lumotlarini log qilish
	if r.TLS != nil {
		log.Printf("TLS version: %d, cipher: %d", r.TLS.Version, r.TLS.CipherSuite)
	}

	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		OriginPatterns: []string{"localhost:*"},
	})
	if err != nil {
		log.Printf("Accept error: %v", err)
		return
	}
	defer conn.CloseNow()

	ctx, cancel := context.WithTimeout(r.Context(), 30*time.Minute)
	defer cancel()

	for {
		var msg Msg
		if err := wsjson.Read(ctx, conn, &msg); err != nil {
			break
		}

		response := Msg{
			Text: "Secure echo: " + msg.Text,
			Time: time.Now().Format(time.RFC3339),
		}
		if err := wsjson.Write(ctx, conn, response); err != nil {
			break
		}
	}
}

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("/wss", handleWSS)

	// TLS konfiguratsiyasi
	tlsConfig := &tls.Config{
		MinVersion: tls.VersionTLS12,
		CurvePreferences: []tls.CurveID{
			tls.X25519,
			tls.CurveP256,
		},
		CipherSuites: []uint16{
			tls.TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384,
			tls.TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,
		},
	}

	server := &http.Server{
		Addr:      ":8443",
		Handler:   mux,
		TLSConfig: tlsConfig,
	}

	log.Println("WSS Server on :8443")
	log.Println("Generate cert: openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes")

	// cert.pem va key.pem fayllar kerak
	// Test uchun: go run $(go env GOROOT)/src/crypto/tls/generate_cert.go --host localhost
	log.Fatal(server.ListenAndServeTLS("cert.pem", "key.pem"))
}
```

---

## 🔍 3. Kodni Tahlil qilish

### Debug server log chiqishi:
```
============================================================
HANDSHAKE REQUEST:
============================================================
Method: GET
URL:    /ws
Proto:  HTTP/1.1

Headers:
  Host: localhost:8080
  Upgrade: websocket
  Connection: Upgrade
  Sec-Websocket-Key: 4/JSbG+Vu1JOtL5RLMXANA==
  Sec-Websocket-Version: 13
  Sec-Websocket-Extensions: permessage-deflate
  Sec-Websocket-Protocol: chat, json
  Origin: http://localhost:8080

Key Calculation:
  Client Key:    4/JSbG+Vu1JOtL5RLMXANA==
  Magic String:  258EAFA5-E914-47DA-95CA-C5AB0DC85B11
  SHA1 + Base64: aMEFVmFDIo9Ul7LcVpZS8wFjwzI=
============================================================
```

### Muhim qatorlar tahlili:

```go
conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
    OriginPatterns: s.cfg.AllowedOrigins,
    Subprotocols:   []string{"v1", "v2"},
    CompressionMode: websocket.CompressionContextTakeover,
})
```
> `OriginPatterns` — glob pattern bilan origin tekshiradi. `"*.myapp.com"` → barcha subdomenlar.
> `Subprotocols` — server qo'llab-quvvatlaydigan protokollar ro'yxati. Client yuborgan ro'yxatdan birinchi mos keladigani tanlanadi.
> `CompressionContextTakeover` — eng samarali siqish rejimi. Context saqlanadi → takroriy ma'lumotlar yaxshi siqiladi.

```go
conn.SetReadLimit(s.cfg.MaxMsgSize)
```
> Bu juda muhim! Agar cheklanmasa, yomon niyatli client **1 GB** xabar yuborib serveringizni crash qilishi mumkin. Default: 32 KB.

```go
negotiated := conn.Subprotocol()
```
> Server va client kelishgan subprotocolni qaytaradi. Agar hech biri mos kelmasa — bo'sh string.

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: Origin tekshiruvini o'tkazib yuborish
```go
// XATO — har qanday saytdan ulanish mumkin (CSRF xavfi)
conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
    InsecureSkipVerify: true, // PRODUCTIONDA HECH QACHON!
})

// TO'G'RI
conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
    OriginPatterns: []string{"yourdomain.com", "*.yourdomain.com"},
})
```

### Xato 2: ReadLimit qo'ymaslik
```go
// XATO — hujumchi 1 GB xabar yuboradi → OOM (out of memory)
conn, _ := websocket.Accept(w, r, nil)
// SetReadLimit yo'q!

// TO'G'RI
conn, _ := websocket.Accept(w, r, nil)
conn.SetReadLimit(64 * 1024) // 64 KB maksimum
```

### Xato 3: Handshake xatosini to'g'ri handle qilmaslik
```go
// XATO — 500 qaytarishga urinish (lekin header allaqachon yuborilgan)
conn, err := websocket.Accept(w, r, nil)
if err != nil {
    http.Error(w, "bad request", 400) // ISHLMAYDI! Header allaqachon yuborildi
    return
}

// TO'G'RI — faqat log qiling va return qiling
conn, err := websocket.Accept(w, r, nil)
if err != nil {
    log.Printf("Accept failed: %v", err) // log, keyin return
    return
}
```

### Xato 4: TLS sertifikatini production'da o'tkazib yuborish
```
// XATO — productionda ws:// (shifrlanmagan)
ws://api.myapp.com/ws

// TO'G'RI — productionda wss:// (TLS bilan)
wss://api.myapp.com/ws

// Sertifikat olish (bepul):
// Let's Encrypt → certbot
// Cloudflare → avtomatik TLS
```

### Xato 5: Subprotocol kelishuvini tekshirmaslik
```go
// XATO — subprotocol kelishilganini tekshirmaydi
conn, _ := websocket.Accept(w, r, &websocket.AcceptOptions{
    Subprotocols: []string{"v2"},
})
// Client "v1" yuborsa — conn.Subprotocol() == "" bo'ladi
// Kod hali ham ishlaydi, lekin ikki tomon har xil format kutadi!

// TO'G'RI
conn, _ := websocket.Accept(w, r, &websocket.AcceptOptions{
    Subprotocols: []string{"v2", "v1"},
})
proto := conn.Subprotocol()
if proto == "" {
    conn.Close(websocket.StatusPolicyViolation, "unsupported protocol")
    return
}
log.Printf("Using protocol: %s", proto)
```

---

## 🧪 5. Mashqlar (Tasks)

**Mashq 1 — Oson:**
Debug serverni ishga tushiring va brauzer DevTools → Network → WS tab'da handshake headerlarini ko'ring. `Sec-WebSocket-Key` va `Sec-WebSocket-Accept` qiymatlarini yozing.

**Mashq 2 — O'rta:**
`computeAcceptKey` funksiyasini o'zingiz yozing va brauzer DevTools'dagi `Sec-WebSocket-Accept` bilan solishtiring. Mos kelishini tekshiring.

**Mashq 3 — O'rta:**
Origin tekshiruvchi middleware yozing:
```go
func originMiddleware(allowed []string, next http.HandlerFunc) http.HandlerFunc
```
Agar origin ruxsat etilmagan bo'lsa — `403 Forbidden` qaytarsin.

**Mashq 4 — Qiyin:**
Self-signed sertifikat generatsiya qiling va WSS server ishga tushiring:
```bash
go run $(go env GOROOT)/src/crypto/tls/generate_cert.go --host localhost
```
Keyin `wss://localhost:8443/wss` ga ulaning.

**Mashq 5 — Qiyin:**
Versioned API server yozing:
- `Sec-WebSocket-Protocol: v1` → JSON format ishlatsin
- `Sec-WebSocket-Protocol: v2` → MessagePack format ishlatsin (encoding/json bilan taqlid qiling)
- Boshqa protokol → ulanishni rad etsin

---

## 🚀 6. Mini Project: Handshake Inspector + Connection Registry

**Vazifa:** Barcha WebSocket ulanishlarni real-time kuzatib boruvchi tizim. Admin panel har ulanish haqida: IP, origin, subprotocol, ulanish vaqti, yuborilgan xabarlar sonini ko'rsatadi.

```
┌────────────────────────────────────────────────────────┐
│                Connection Registry                      │
├──────────┬──────────────┬──────────┬─────────┬────────┤
│ ID       │ IP           │ Origin   │ Proto   │ Msgs   │
├──────────┼──────────────┼──────────┼─────────┼────────┤
│ conn-001 │ 127.0.0.1    │ localhost│ chat    │ 42     │
│ conn-002 │ 192.168.1.5  │ myapp.com│ v2      │ 7      │
│ conn-003 │ 10.0.0.1     │ myapp.com│ v1      │ 128    │
└──────────┴──────────────┴──────────┴─────────┴────────┘
```

```go
// registry/main.go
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

// ConnInfo — ulanish haqida ma'lumot
type ConnInfo struct {
	ID         string    `json:"id"`
	IP         string    `json:"ip"`
	Origin     string    `json:"origin"`
	Protocol   string    `json:"protocol"`
	ConnectedAt time.Time `json:"connected_at"`
	MsgCount   int64     `json:"msg_count"`
	BytesRecv  int64     `json:"bytes_recv"`
}

// Registry — barcha ulanishlarni saqlaydi
type Registry struct {
	mu    sync.RWMutex
	conns map[string]*ConnInfo

	// Admin panel uchun WebSocket clientlar
	adminMu      sync.RWMutex
	adminClients map[*websocket.Conn]bool

	counter int64
}

func NewRegistry() *Registry {
	return &Registry{
		conns:        make(map[string]*ConnInfo),
		adminClients: make(map[*websocket.Conn]bool),
	}
}

func (reg *Registry) nextID() string {
	n := atomic.AddInt64(&reg.counter, 1)
	return fmt.Sprintf("conn-%04d", n)
}

func (reg *Registry) register(info *ConnInfo) {
	reg.mu.Lock()
	reg.conns[info.ID] = info
	reg.mu.Unlock()
	reg.notifyAdmins()
}

func (reg *Registry) unregister(id string) {
	reg.mu.Lock()
	delete(reg.conns, id)
	reg.mu.Unlock()
	reg.notifyAdmins()
}

func (reg *Registry) incrementMsg(id string, bytes int64) {
	reg.mu.Lock()
	if info, ok := reg.conns[id]; ok {
		atomic.AddInt64(&info.MsgCount, 1)
		atomic.AddInt64(&info.BytesRecv, bytes)
	}
	reg.mu.Unlock()
	reg.notifyAdmins()
}

func (reg *Registry) snapshot() []ConnInfo {
	reg.mu.RLock()
	defer reg.mu.RUnlock()

	result := make([]ConnInfo, 0, len(reg.conns))
	for _, info := range reg.conns {
		result = append(result, *info)
	}
	return result
}

func (reg *Registry) notifyAdmins() {
	snapshot := reg.snapshot()

	reg.adminMu.RLock()
	defer reg.adminMu.RUnlock()

	for conn := range reg.adminClients {
		go func(c *websocket.Conn) {
			ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
			defer cancel()
			wsjson.Write(ctx, c, map[string]interface{}{
				"type":        "update",
				"connections": snapshot,
				"total":       len(snapshot),
			})
		}(conn)
	}
}

var registry = NewRegistry()

// handleWS — oddiy client ulanishi
func handleWS(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
		Subprotocols:       []string{"chat", "v1", "v2"},
	})
	if err != nil {
		log.Printf("Accept error: %v", err)
		return
	}
	defer conn.CloseNow()

	conn.SetReadLimit(64 * 1024)

	info := &ConnInfo{
		ID:          registry.nextID(),
		IP:          r.RemoteAddr,
		Origin:      r.Header.Get("Origin"),
		Protocol:    conn.Subprotocol(),
		ConnectedAt: time.Now(),
	}

	registry.register(info)
	defer registry.unregister(info.ID)

	log.Printf("[%s] Connected from %s", info.ID, info.IP)

	ctx, cancel := context.WithTimeout(r.Context(), 1*time.Hour)
	defer cancel()

	// Welcome
	wsjson.Write(ctx, conn, map[string]string{
		"type": "welcome",
		"id":   info.ID,
	})

	// Echo loop
	for {
		msgType, data, err := conn.Read(ctx)
		if err != nil {
			log.Printf("[%s] Disconnected: %v", info.ID, err)
			return
		}

		registry.incrementMsg(info.ID, int64(len(data)))

		// Echo back
		if err := conn.Write(ctx, msgType, data); err != nil {
			return
		}
	}
}

// handleAdmin — admin panel WebSocket
func handleAdmin(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	registry.adminMu.Lock()
	registry.adminClients[conn] = true
	registry.adminMu.Unlock()

	defer func() {
		registry.adminMu.Lock()
		delete(registry.adminClients, conn)
		registry.adminMu.Unlock()
	}()

	ctx, cancel := context.WithTimeout(r.Context(), 24*time.Hour)
	defer cancel()

	// Dastlabki holat yuborish
	registry.notifyAdmins()

	// Admin faqat o'qiydi
	for {
		_, _, err := conn.Read(ctx)
		if err != nil {
			break
		}
	}
}

// handleAPIList — REST API orqali ro'yxat
func handleAPIList(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	snapshot := registry.snapshot()
	json.NewEncoder(w).Encode(map[string]interface{}{
		"connections": snapshot,
		"total":       len(snapshot),
	})
}

func main() {
	http.HandleFunc("/ws", handleWS)
	http.HandleFunc("/admin/ws", handleAdmin)
	http.HandleFunc("/api/connections", handleAPIList)
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprint(w, adminHTML)
	})

	log.Println("Registry server: http://localhost:8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}

const adminHTML = `<!DOCTYPE html>
<html>
<head>
<title>Connection Registry</title>
<style>
  body { font-family: monospace; background: #111; color: #eee; padding: 20px; }
  table { width: 100%; border-collapse: collapse; margin-top: 20px; }
  th, td { border: 1px solid #333; padding: 10px; text-align: left; }
  th { background: #222; color: #6bcb77; }
  tr:hover { background: #1a1a2e; }
  .badge { padding: 3px 8px; border-radius: 4px; font-size: 12px; }
  .chat { background: #6bcb77; color: #111; }
  .v1   { background: #ffd93d; color: #111; }
  .v2   { background: #4d96ff; color: #eee; }
  #total { font-size: 24px; color: #6bcb77; margin: 10px 0; }
</style>
</head>
<body>
<h2>WebSocket Connection Registry</h2>
<div id="total">Total: 0</div>
<table>
  <thead>
    <tr><th>ID</th><th>IP</th><th>Origin</th><th>Protocol</th><th>Connected</th><th>Messages</th><th>Bytes</th></tr>
  </thead>
  <tbody id="tbody"></tbody>
</table>
<script>
  const ws = new WebSocket('ws://localhost:8080/admin/ws');
  ws.onmessage = (e) => {
    const data = JSON.parse(e.data);
    document.getElementById('total').textContent = 'Total: ' + data.total;
    const rows = (data.connections || []).map(c => {
      const since = Math.floor((Date.now() - new Date(c.connected_at)) / 1000);
      return '<tr>' +
        '<td>' + c.id + '</td>' +
        '<td>' + c.ip + '</td>' +
        '<td>' + (c.origin || '-') + '</td>' +
        '<td><span class="badge ' + (c.protocol||'') + '">' + (c.protocol || 'none') + '</span></td>' +
        '<td>' + since + 's ago</td>' +
        '<td>' + c.msg_count + '</td>' +
        '<td>' + c.bytes_recv + '</td>' +
        '</tr>';
    }).join('');
    document.getElementById('tbody').innerHTML = rows || '<tr><td colspan="7">No connections</td></tr>';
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
// 1. Structured connection logging
type ConnLogger struct {
    id     string
    logger *slog.Logger
}

func newConnLogger(r *http.Request) *ConnLogger {
    id := uuid.New().String()[:8]
    return &ConnLogger{
        id: id,
        logger: slog.With(
            "conn_id",   id,
            "ip",        r.RemoteAddr,
            "origin",    r.Header.Get("Origin"),
            "ua",        r.UserAgent(),
        ),
    }
}

// 2. Graceful shutdown — barcha ulanishlarni to'g'ri yopish
func gracefulShutdown(registry *Registry) {
    // OS signal kutish
    sigChan := make(chan os.Signal, 1)
    signal.Notify(sigChan, syscall.SIGTERM, syscall.SIGINT)
    <-sigChan

    log.Println("Shutting down — closing all connections...")

    registry.mu.RLock()
    defer registry.mu.RUnlock()
    // Barcha ulanishlarga close frame yuborish
    // (keyingi darslarda to'liq ko'riladi)
}

// 3. Handshake timeout — juda sekin clientlar uchun
srv := &http.Server{
    Addr:         ":8080",
    ReadTimeout:  10 * time.Second,  // Handshake 10 sekundda tugashi kerak
    WriteTimeout: 10 * time.Second,
    IdleTimeout:  120 * time.Second,
}
```

---

## 🔬 Internal Flow — websocket.Accept() Ichida Nima Bo'ladi?

```
websocket.Accept(w, r, opts) chaqirilganda:

Step 1: Validate request
  if r.Method != "GET"             → reject
  if Upgrade != "websocket"        → reject
  if Connection != "Upgrade"       → reject
  if Sec-WebSocket-Version != "13" → reject
  if Origin not in OriginPatterns  → reject (403)

Step 2: Negotiate extensions
  client: "permessage-deflate; client_max_window_bits"
  server: opts.CompressionMode ni tekshiradi
  → kelishilgan extensions tanlanadi

Step 3: Negotiate subprotocol
  client: ["chat", "v1", "v2"]
  server opts.Subprotocols: ["v2", "chat"]
  → birinchi mos: "chat" (client tartibida)

Step 4: Compute accept key
  sha1(clientKey + magic) → base64

Step 5: Hijack HTTP connection
  hj := w.(http.Hijacker)
  netConn, buf, _ := hj.Hijack()
  → Go HTTP server bu ulanishni unutadi

Step 6: Write 101 response
  netConn.Write([]byte(
    "HTTP/1.1 101 Switching Protocols\r\n" +
    "Upgrade: websocket\r\n" +
    "Connection: Upgrade\r\n" +
    "Sec-WebSocket-Accept: " + acceptKey + "\r\n\r\n"
  ))

Step 7: Return *websocket.Conn
  Bu struct ichida:
  - net.Conn (xom TCP)
  - read/write buffers
  - compression state
  - mutex (thread safety)
```

---

## 💣 100,000 Concurrent Connection'da Nima Sinadi?

### Handshake bottleneck:

```
Har handshake:
- SHA1 hisoblash: ~1μs
- Base64 encode: ~0.5μs
- Hijack + write: ~5μs
Jami: ~7μs

100k ulanish bir vaqtda:
100,000 × 7μs = 700ms — faqat handshake!

Lekin Go HTTP server goroutine per connection ishlaydi:
- 100k goroutine spawn: ~2-3 sekund
- Memory: 100k × 8KB = 800MB faqat goroutine stack

Yechim: ulangan clientlar sonini cheklash (rate limiting)
```

### Origin validation bottleneck:
```go
// Glob pattern matching — har ulanishda bajariladi
// "*.myapp.com" pattern uchun regex compile overhead

// Yechim: pattern'larni compile qilib cache qilish
var compiledPatterns []*regexp.Regexp

func init() {
    for _, p := range allowedOrigins {
        // glob → regexp
        pattern := "^" + strings.ReplaceAll(p, "*", ".*") + "$"
        compiledPatterns = append(compiledPatterns, regexp.MustCompile(pattern))
    }
}
```

### TLS Handshake qo'shimcha yuklanish:
```
TLS handshake: ~10ms (birinchi marta)
TLS session resume: ~1ms (session ticket bilan)

100k connection × 10ms = 1000 sekund — hamma bir vaqtda kelsa!

Yechim:
1. TLS session tickets (TLS session reuse)
2. OCSP stapling (sertifikat tekshirish tezlashtirish)
3. Connection pooling (reconnect'da qayta handshake yo'q)
```

---

## 🏗️ Harder Real-World Project: API Gateway with WebSocket Support

**Vazifa:** Nginx o'rniga Go'da yozilgan API Gateway — HTTP va WebSocket so'rovlarni microservice'larga yo'naltiradi va har ulanish uchun audit log yuritadi.

```
              ┌─────────────────────────────┐
[Client] ─────│     Go API Gateway          │
              │                             │
              │  /api/*  → HTTP Proxy       │──→ [Auth Service]
              │  /chat   → WS Proxy         │──→ [Chat Service]
              │  /stream → SSE Proxy        │──→ [Stream Service]
              │                             │
              │  [Audit Log DB]             │
              └─────────────────────────────┘
```

**Kerak bo'ladigan tushunchalar:**
- `httputil.ReverseProxy` — HTTP proxy
- WebSocket proxy (ikki `goroutine`: client↔upstream)
- JWT validation middleware (Lesson 7)
- Rate limiting per IP (Lesson 9)
- Audit logging (PostgreSQL)

---

## 🧠 Senior Insight

### Productionda qayerda ishlatiladi?

**Cloudflare:** WebSocket handshake'ni edge node'da terminatsiya qiladi. TLS decrypt, origin tekshirish — edge'da bo'ladi. Keyin origin serverga oddiy WebSocket forward qiladi. Bu `wss://` → `ws://` konversiyasi deyiladi.

**AWS API Gateway:** WebSocket API ochilganda, AWS har `$connect` routega Lambda trigger qiladi — bu aslida handshake validation. `$disconnect` ham trigger bo'ladi. Siz handshake'ni boshqarolmaysiz — AWS boshqaradi.

### Katta systemlarda eng ko'p uchraydigan xatolar:

```
1. Handshake vaqtida DB query:
   → handleWS() boshida token DB'dan tekshirish
   → 100k ulanish = 100k DB query bir vaqtda
   → Yechim: JWT (stateless) yoki Redis cache

2. Origin whitelist'ni hardcode qilish:
   → Environment o'zgarganda kod o'zgaradi
   → Yechim: env variable yoki config file

3. TLS sertifikat muddati:
   → Sertifikat tugasa — barcha WSS ulanishlar tushadi
   → Yechim: cert-manager (Kubernetes) yoki Let's Encrypt auto-renew
   → Monitoring: sertifikat muddatiga alert qo'yish

4. Load balancer WebSocket'ni tushunmaydi:
   → AWS ALB: sticky sessions yoqilishi kerak
   → Nginx: proxy_http_version 1.1; proxy_set_header Upgrade $http_upgrade;
   → HAProxy: timeout tunnel 1h qo'yish kerak
```

### Oltin qoida:
> **"Handshake — bu ulanishning pasporti. Passport noto'g'ri bo'lsa, kiritma. Passport to'g'ri bo'lsa, keyin ham kuzatib tur. Xavfsizlik bir marta tekshirish bilan tugamaydi."**

---

*Keyingi dars: **Lesson 4 — Oddiy WebSocket Server Yozish (Production Structure)**

*Davom etish uchun: **NEXT** yozing*
