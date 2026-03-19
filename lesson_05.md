# 📘 Lesson 5: Message Yuborish va Olish (Binary, JSON, Streaming)

> **Bosqich 1 — Asoslar** | Daraja: Mid → Senior
> Paket: `github.com/coder/websocket`

---

## 🧠 1. Tushuncha (Concept)

### WebSocket Message Turlari

WebSocket protokoli xabarlarni ikki asosiy turda yuboradi:

```
WebSocket Message Types
│
├── Text (0x1)   — UTF-8 matn (JSON, XML, plain text)
│     └── Foydalanish: API response, chat, notification
│
└── Binary (0x2) — Xom baytlar (протокол буфера / protocol buffer,
      │             MessagePack, rasmlar, audio)
      └── Foydalanish: fayl uzatish, game state, IoT
```

### JSON vs Binary — Qachon Nima?

```
┌─────────────────┬──────────────────┬─────────────────────┐
│ Mezon           │ JSON             │ Binary (MessagePack) │
├─────────────────┼──────────────────┼─────────────────────┤
│ O'qish osonligi │ Oson (insoniy)   │ Qiyin (baytlar)     │
│ Hajm            │ Katta (+30-50%)  │ Kichik              │
│ Tezlik (encode) │ Sekin            │ Tez (2-5x)          │
│ Debug qilish    │ Oson             │ Tool kerak           │
│ Browser support │ Native           │ Library kerak        │
│ Ishlatish       │ API, chat        │ Game, IoT, stream    │
└─────────────────┴──────────────────┴─────────────────────┘

Bir xil ma'lumot:
  JSON:        {"x":100,"y":200,"z":300}  → 26 bytes
  MessagePack: [binary]                   → 13 bytes (~2x kichik)
```

### Frame va Fragmentation (Fragmentatsiya)

Katta xabarlar bir nechta frame'ga bo'linadi:

```
Kichik xabar (< MTU ~1400 bytes):
  ┌─────────────────────────┐
  │ FIN=1 | TEXT | payload  │  ← bitta frame
  └─────────────────────────┘

Katta xabar (> 1400 bytes):
  ┌──────────────────────────┐
  │ FIN=0 | TEXT | chunk 1  │  ← birinchi frame (davom bor)
  └──────────────────────────┘
  ┌──────────────────────────┐
  │ FIN=0 | CONT | chunk 2  │  ← o'rta frame
  └──────────────────────────┘
  ┌──────────────────────────┐
  │ FIN=1 | CONT | chunk 3  │  ← oxirgi frame
  └──────────────────────────┘

github.com/coder/websocket bu fragmentatsiyani
avtomatik boshqaradi — siz butun xabarni olasiz
```

### Read va Write — Low Level vs High Level

`github.com/coder/websocket` ikki darajada ishlash imkonini beradi:

```
High Level (qulay):
  wsjson.Read(ctx, conn, &v)    ← JSON
  wsjson.Write(ctx, conn, v)    ← JSON

Low Level (nazorat):
  conn.Read(ctx)                ← MessageType + []byte
  conn.Write(ctx, msgType, p)   ← MessageType + []byte
  conn.Reader(ctx, msgType)     ← io.Reader (streaming)
  conn.Writer(ctx, msgType)     ← io.WriteCloser (streaming)
```

### Streaming — Katta Ma'lumot Uchun

```
Oddiy yozish (butun xabar xotiraga):
  data := make([]byte, 100*1024*1024) // 100 MB xotiraga!
  conn.Write(ctx, websocket.MessageBinary, data)

Streaming yozish (qismlarga bo'lib):
  w, _ := conn.Writer(ctx, websocket.MessageBinary)
  io.Copy(w, bigFile) // Xotiraga yuklamaydi
  w.Close()
```

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### 2.1 — JSON Xabarlar (To'liq Misol)

```go
// json_server/main.go
package main

import (
	"context"
	"errors"
	"fmt"
	"log/slog"
	"net/http"
	"os"
	"strings"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

// --- Xabar turlari ---

type MessageType string

const (
	TypeText    MessageType = "text"
	TypeCommand MessageType = "command"
	TypeResult  MessageType = "result"
	TypeError   MessageType = "error"
	TypePing    MessageType = "ping"
	TypePong    MessageType = "pong"
)

// IncomingMessage — clientdan keluvchi xabar
type IncomingMessage struct {
	Type    MessageType     `json:"type"`
	ID      string          `json:"id"`      // client-side ID (idempotency)
	Payload json.RawMessage `json:"payload"` // tur bo'yicha har xil
}

// OutgoingMessage — clientga ketuvchi xabar
type OutgoingMessage struct {
	Type      MessageType `json:"type"`
	ID        string      `json:"id,omitempty"`
	Payload   interface{} `json:"payload"`
	Timestamp time.Time   `json:"timestamp"`
	Error     string      `json:"error,omitempty"`
}

// TextPayload — oddiy matn xabari
type TextPayload struct {
	Content string `json:"content"`
	From    string `json:"from"`
}

// CommandPayload — buyruq xabari
type CommandPayload struct {
	Command string            `json:"command"`
	Args    map[string]string `json:"args"`
}

// --- Server ---

var logger = slog.New(slog.NewTextHandler(os.Stdout, nil))

func handleJSON(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		logger.Error("accept", "err", err)
		return
	}
	defer conn.CloseNow()

	conn.SetReadLimit(256 * 1024) // 256 KB

	ctx, cancel := context.WithTimeout(r.Context(), 30*time.Minute)
	defer cancel()

	// Welcome yuborish
	send(ctx, conn, OutgoingMessage{
		Type:      TypeResult,
		Payload:   map[string]string{"message": "Connected! Send JSON messages."},
		Timestamp: time.Now(),
	})

	for {
		// 1. Raw xabar o'qish
		var incoming IncomingMessage
		if err := wsjson.Read(ctx, conn, &incoming); err != nil {
			if websocket.CloseStatus(err) != -1 {
				logger.Info("client closed", "code", websocket.CloseStatus(err))
				return
			}
			logger.Error("read", "err", err)
			return
		}

		logger.Info("received", "type", incoming.Type, "id", incoming.ID)

		// 2. Tur bo'yicha qayta ishlash
		response := processMessage(incoming)
		response.ID = incoming.ID // client ID ni qaytarish (idempotency)

		// 3. Javob yuborish
		if err := send(ctx, conn, response); err != nil {
			logger.Error("send", "err", err)
			return
		}
	}
}

// processMessage — xabar turini aniqlaydi va javob qaytaradi
func processMessage(msg IncomingMessage) OutgoingMessage {
	switch msg.Type {

	case TypePing:
		return OutgoingMessage{
			Type:      TypePong,
			Payload:   map[string]string{"status": "alive"},
			Timestamp: time.Now(),
		}

	case TypeText:
		var payload TextPayload
		if err := json.Unmarshal(msg.Payload, &payload); err != nil {
			return errResponse("invalid text payload: " + err.Error())
		}

		return OutgoingMessage{
			Type: TypeResult,
			Payload: TextPayload{
				Content: strings.ToUpper(payload.Content), // katta harfga o'tkazish
				From:    "server",
			},
			Timestamp: time.Now(),
		}

	case TypeCommand:
		var payload CommandPayload
		if err := json.Unmarshal(msg.Payload, &payload); err != nil {
			return errResponse("invalid command payload")
		}

		return executeCommand(payload)

	default:
		return errResponse(fmt.Sprintf("unknown message type: %s", msg.Type))
	}
}

func executeCommand(cmd CommandPayload) OutgoingMessage {
	switch cmd.Command {
	case "echo":
		return OutgoingMessage{
			Type:      TypeResult,
			Payload:   cmd.Args,
			Timestamp: time.Now(),
		}
	case "time":
		return OutgoingMessage{
			Type:      TypeResult,
			Payload:   map[string]string{"time": time.Now().Format(time.RFC3339)},
			Timestamp: time.Now(),
		}
	case "reverse":
		text := cmd.Args["text"]
		runes := []rune(text)
		for i, j := 0, len(runes)-1; i < j; i, j = i+1, j-1 {
			runes[i], runes[j] = runes[j], runes[i]
		}
		return OutgoingMessage{
			Type:      TypeResult,
			Payload:   map[string]string{"result": string(runes)},
			Timestamp: time.Now(),
		}
	default:
		return errResponse("unknown command: " + cmd.Command)
	}
}

func errResponse(msg string) OutgoingMessage {
	return OutgoingMessage{
		Type:      TypeError,
		Error:     msg,
		Timestamp: time.Now(),
	}
}

func send(ctx context.Context, conn *websocket.Conn, msg OutgoingMessage) error {
	writeCtx, cancel := context.WithTimeout(ctx, 10*time.Second)
	defer cancel()
	return wsjson.Write(writeCtx, conn, msg)
}

func main() {
	http.HandleFunc("/ws/json", handleJSON)
	http.HandleFunc("/", serveHTML)
	logger.Info("JSON server: http://localhost:8080")
	http.ListenAndServe(":8080", nil)
}
```

### 2.2 — Binary Xabarlar (Raw Bytes)

```go
// binary_server/main.go
package main

import (
	"context"
	"encoding/binary"
	"fmt"
	"log"
	"math"
	"net/http"
	"time"

	"nhooyr.io/websocket"
)

// GameState — o'yinchi holati (binary protocol)
// Biz o'z binary protocol'imizni yaratamiz
//
// Packet format:
// [1 byte: type] [4 byte: player_id] [4 byte: x float32] [4 byte: y float32]
// Jami: 13 bytes — JSON'dan 3x kichik!

const (
	PacketTypeMove  = byte(0x01)
	PacketTypeShoot = byte(0x02)
	PacketTypeHit   = byte(0x03)
	PacketTypeDeath = byte(0x04)
)

type GamePacket struct {
	Type     byte
	PlayerID uint32
	X        float32
	Y        float32
}

// encode — GamePacket → []byte
func (p GamePacket) encode() []byte {
	buf := make([]byte, 13)
	buf[0] = p.Type
	binary.BigEndian.PutUint32(buf[1:5], p.PlayerID)
	binary.BigEndian.PutUint32(buf[5:9], math.Float32bits(p.X))
	binary.BigEndian.PutUint32(buf[9:13], math.Float32bits(p.Y))
	return buf
}

// decode — []byte → GamePacket
func decodePacket(data []byte) (GamePacket, error) {
	if len(data) < 13 {
		return GamePacket{}, fmt.Errorf("packet too short: %d bytes", len(data))
	}
	return GamePacket{
		Type:     data[0],
		PlayerID: binary.BigEndian.Uint32(data[1:5]),
		X:        math.Float32frombits(binary.BigEndian.Uint32(data[5:9])),
		Y:        math.Float32frombits(binary.BigEndian.Uint32(data[9:13])),
	}, nil
}

func handleBinary(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		log.Printf("Accept error: %v", err)
		return
	}
	defer conn.CloseNow()

	conn.SetReadLimit(1024) // Binary packet'lar kichik

	ctx, cancel := context.WithTimeout(r.Context(), 1*time.Hour)
	defer cancel()

	log.Printf("Game client connected: %s", r.RemoteAddr)

	for {
		// Low-level o'qish — MessageType + []byte
		msgType, data, err := conn.Read(ctx)
		if err != nil {
			log.Printf("Read error: %v", err)
			return
		}

		// Faqat binary qabul qilamiz
		if msgType != websocket.MessageBinary {
			log.Printf("Unexpected message type: %v", msgType)
			continue
		}

		// Packet'ni decode qilish
		packet, err := decodePacket(data)
		if err != nil {
			log.Printf("Decode error: %v", err)
			continue
		}

		log.Printf("Packet: type=0x%02x player=%d x=%.2f y=%.2f",
			packet.Type, packet.PlayerID, packet.X, packet.Y)

		// Javob packet
		var response GamePacket
		switch packet.Type {
		case PacketTypeMove:
			// Server o'yinchining yangi koordinatini tasdiqlaydi
			response = GamePacket{
				Type:     PacketTypeMove,
				PlayerID: packet.PlayerID,
				X:        packet.X,
				Y:        packet.Y,
			}
		case PacketTypeShoot:
			// Server "hit" natijasini qaytaradi (oddiy simulatsiya)
			response = GamePacket{
				Type:     PacketTypeHit,
				PlayerID: 999, // maqsad o'yinchi
				X:        packet.X,
				Y:        packet.Y,
			}
		default:
			continue
		}

		// Binary javob yuborish
		if err := conn.Write(ctx, websocket.MessageBinary, response.encode()); err != nil {
			log.Printf("Write error: %v", err)
			return
		}
	}
}

func main() {
	http.HandleFunc("/ws/game", handleBinary)
	log.Println("Game server: :8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### 2.3 — Streaming (Katta Ma'lumot)

```go
// streaming_server/main.go
package main

import (
	"context"
	"encoding/csv"
	"fmt"
	"io"
	"log"
	"net/http"
	"strconv"
	"time"

	"nhooyr.io/websocket"
)

// streamCSV — 1 million qatorli CSV'ni stream qilib yuboradi
// Xotiraga HAMMASI yuklanmaydi — qisma-qisma yuboriladi
func streamCSV(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	ctx, cancel := context.WithTimeout(r.Context(), 5*time.Minute)
	defer cancel()

	log.Printf("Starting CSV stream for %s", r.RemoteAddr)

	// Writer ochish — bitta katta binary xabar boshlaydi
	// (streaming: xabar hali tugamagan, qismlarga yuboryapmiz)
	writer, err := conn.Writer(ctx, websocket.MessageText)
	if err != nil {
		log.Printf("Writer error: %v", err)
		return
	}
	defer writer.Close() // Yopmasa — xabar tugamaydi!

	// CSV writer'ini WebSocket writer'iga bog'laymiz
	csvWriter := csv.NewWriter(writer)

	// Header
	csvWriter.Write([]string{"id", "name", "value", "timestamp"})

	// 1 million qator (xotiraga yuklamaydi!)
	for i := 0; i < 1_000_000; i++ {
		csvWriter.Write([]string{
			strconv.Itoa(i),
			fmt.Sprintf("item_%d", i),
			strconv.FormatFloat(float64(i)*1.5, 'f', 2, 64),
			time.Now().Format(time.RFC3339),
		})

		// Har 10,000 qatorda flush — client qismlarga oladi
		if i%10_000 == 0 {
			csvWriter.Flush()
			if err := csvWriter.Error(); err != nil {
				log.Printf("CSV flush error: %v", err)
				return
			}
			log.Printf("Streamed %d rows...", i)
		}

		// Context cancel bo'lsa to'xtatish
		select {
		case <-ctx.Done():
			return
		default:
		}
	}

	csvWriter.Flush()
	log.Printf("Stream complete!")
}

// streamReader — clientdan katta ma'lumot qabul qilish
func streamReader(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	// SetReadLimit — streaming uchun kattaroq limit
	conn.SetReadLimit(100 * 1024 * 1024) // 100 MB

	ctx, cancel := context.WithTimeout(r.Context(), 5*time.Minute)
	defer cancel()

	// Reader ochish — katta xabarni stream qilib o'qish
	msgType, reader, err := conn.Reader(ctx)
	if err != nil {
		log.Printf("Reader error: %v", err)
		return
	}

	if msgType != websocket.MessageBinary {
		log.Printf("Expected binary, got %v", msgType)
		return
	}

	// io.Copy — xotiraga HAMMASI yuklamaydi
	var totalBytes int64
	buf := make([]byte, 32*1024) // 32 KB buffer
	for {
		n, err := reader.Read(buf)
		totalBytes += int64(n)

		// n bayt qabul qilindi — qayta ishlash mumkin
		// process(buf[:n])

		if err == io.EOF {
			break
		}
		if err != nil {
			log.Printf("Read error: %v", err)
			return
		}
	}

	log.Printf("Received %d bytes total", totalBytes)

	// Tasdiqlash xabari
	conn.Write(ctx, websocket.MessageText,
		[]byte(fmt.Sprintf(`{"received":%d}`, totalBytes)))
}

// progressStream — yuklash progress'ini real-time yuborish
func progressStream(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	ctx, cancel := context.WithTimeout(r.Context(), 10*time.Minute)
	defer cancel()

	// Katta "task" simulatsiyasi
	totalSteps := 100
	for step := 1; step <= totalSteps; step++ {
		progress := map[string]interface{}{
			"step":    step,
			"total":   totalSteps,
			"percent": step * 100 / totalSteps,
			"status":  fmt.Sprintf("Processing chunk %d/%d", step, totalSteps),
		}

		data, _ := json.Marshal(progress)

		writeCtx, cancel := context.WithTimeout(ctx, 5*time.Second)
		err := conn.Write(writeCtx, websocket.MessageText, data)
		cancel()

		if err != nil {
			log.Printf("Write error: %v", err)
			return
		}

		// Har qadam 50ms (simulatsiya)
		time.Sleep(50 * time.Millisecond)

		// Client bekor qildi?
		select {
		case <-ctx.Done():
			return
		default:
		}
	}

	// Tugadi
	conn.Write(ctx, websocket.MessageText, []byte(`{"status":"done"}`))
}

func main() {
	http.HandleFunc("/ws/stream/csv", streamCSV)
	http.HandleFunc("/ws/stream/upload", streamReader)
	http.HandleFunc("/ws/progress", progressStream)
	http.HandleFunc("/", serveHTML)

	log.Println("Streaming server: http://localhost:8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### 2.4 — MessagePack bilan Binary JSON

```go
// msgpack_server/main.go
// Kerakli paket: go get github.com/vmihailenco/msgpack/v5
package main

import (
	"context"
	"log"
	"net/http"
	"time"

	"github.com/vmihailenco/msgpack/v5"
	"nhooyr.io/websocket"
)

// SensorData — IoT sensor ma'lumotlari
type SensorData struct {
	DeviceID    string    `msgpack:"device_id"`
	Temperature float32   `msgpack:"temp"`
	Humidity    float32   `msgpack:"hum"`
	Pressure    float32   `msgpack:"pres"`
	Timestamp   time.Time `msgpack:"ts"`
}

// readMsgpack — MessagePack xabar o'qish
func readMsgpack(ctx context.Context, conn *websocket.Conn, v interface{}) error {
	_, data, err := conn.Read(ctx)
	if err != nil {
		return err
	}
	return msgpack.Unmarshal(data, v)
}

// writeMsgpack — MessagePack xabar yozish
func writeMsgpack(ctx context.Context, conn *websocket.Conn, v interface{}) error {
	data, err := msgpack.Marshal(v)
	if err != nil {
		return err
	}

	writeCtx, cancel := context.WithTimeout(ctx, 10*time.Second)
	defer cancel()

	// Binary MessageType — chunki bu binary format
	return conn.Write(writeCtx, websocket.MessageBinary, data)
}

func handleIoT(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
		Subprotocols:       []string{"msgpack"},
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	if conn.Subprotocol() != "msgpack" {
		conn.Close(websocket.StatusPolicyViolation, "only msgpack supported")
		return
	}

	conn.SetReadLimit(4 * 1024) // IoT packet'lar kichik

	ctx, cancel := context.WithTimeout(r.Context(), 1*time.Hour)
	defer cancel()

	log.Printf("IoT device connected: %s", r.RemoteAddr)

	for {
		var sensor SensorData
		if err := readMsgpack(ctx, conn, &sensor); err != nil {
			log.Printf("IoT read error: %v", err)
			return
		}

		log.Printf("Sensor [%s]: temp=%.1f°C hum=%.1f%% pres=%.1fhPa",
			sensor.DeviceID, sensor.Temperature, sensor.Humidity, sensor.Pressure)

		// Tasdiqlash
		ack := map[string]interface{}{
			"status": "received",
			"ts":     time.Now(),
		}
		if err := writeMsgpack(ctx, conn, ack); err != nil {
			log.Printf("IoT write error: %v", err)
			return
		}
	}
}

func main() {
	http.HandleFunc("/ws/iot", handleIoT)
	log.Println("IoT server: :8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

### 2.5 — To'liq Test Client (barcha turlar)

```html
<!-- test_client.html -->
<!DOCTYPE html>
<html>
<head>
<title>Message Type Test</title>
<style>
  body { font-family: monospace; background: #111; color: #eee; padding: 20px; }
  .tab { display: inline-block; padding: 8px 16px; cursor: pointer; background: #333; margin-right: 4px; }
  .tab.active { background: #6bcb77; color: #111; }
  .panel { display: none; margin-top: 20px; }
  .panel.active { display: block; }
  textarea { width: 100%; height: 100px; background: #222; color: #eee; border: 1px solid #444; padding: 8px; }
  button { padding: 8px 16px; background: #4d96ff; color: #eee; border: none; cursor: pointer; margin: 4px; }
  pre { background: #222; padding: 10px; max-height: 300px; overflow-y: auto; color: #00ff88; }
</style>
</head>
<body>
<h2>WebSocket Message Types</h2>

<div>
  <span class="tab active" onclick="switchTab('json')">JSON</span>
  <span class="tab" onclick="switchTab('binary')">Binary Game</span>
  <span class="tab" onclick="switchTab('stream')">Streaming</span>
</div>

<!-- JSON Panel -->
<div id="json" class="panel active">
  <h3>JSON Messages</h3>
  <textarea id="json-input">{"type":"text","id":"msg-1","payload":{"content":"Salom!","from":"test"}}</textarea>
  <br>
  <button onclick="sendJSON()">Send JSON</button>
  <button onclick="sendCommand()">Send Command</button>
  <button onclick="sendPing()">Ping</button>
  <pre id="json-log">Not connected</pre>
</div>

<!-- Binary Panel -->
<div id="binary" class="panel">
  <h3>Binary Game Protocol</h3>
  <button onclick="sendMove(100, 200)">Move (100, 200)</button>
  <button onclick="sendMove(300, 400)">Move (300, 400)</button>
  <button onclick="sendShoot(150, 250)">Shoot (150, 250)</button>
  <pre id="binary-log">Not connected</pre>
</div>

<!-- Stream Panel -->
<div id="stream" class="panel">
  <h3>Streaming</h3>
  <button onclick="startStream()">Download CSV Stream</button>
  <button onclick="startProgress()">Progress Stream</button>
  <pre id="stream-log">Not connected</pre>
</div>

<script>
// ===== TAB MANAGEMENT =====
function switchTab(name) {
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
  event.target.classList.add('active');
  document.getElementById(name).classList.add('active');
}

// ===== JSON CLIENT =====
const jsonWS = new WebSocket('ws://localhost:8080/ws/json');
jsonWS.onopen = () => jsonLog('Connected to JSON server');
jsonWS.onmessage = (e) => {
  const msg = JSON.parse(e.data);
  jsonLog('[' + msg.type + '] ' + JSON.stringify(msg.payload || msg.error));
};
jsonWS.onclose = () => jsonLog('Disconnected');

function jsonLog(t) {
  const el = document.getElementById('json-log');
  el.textContent += '\n' + new Date().toISOString().slice(11,19) + ' ' + t;
  el.scrollTop = el.scrollHeight;
}

function sendJSON() {
  const val = document.getElementById('json-input').value;
  try {
    JSON.parse(val); // Validate
    jsonWS.send(val);
    jsonLog('Sent: ' + val.slice(0, 50) + '...');
  } catch(e) {
    jsonLog('Invalid JSON: ' + e.message);
  }
}

function sendCommand() {
  jsonWS.send(JSON.stringify({
    type: 'command',
    id: 'cmd-' + Date.now(),
    payload: { command: 'reverse', args: { text: 'Salom Dunyo!' } }
  }));
}

function sendPing() {
  jsonWS.send(JSON.stringify({ type: 'ping', id: 'ping-' + Date.now() }));
}

// ===== BINARY CLIENT =====
const binaryWS = new WebSocket('ws://localhost:8080/ws/game');
binaryWS.binaryType = 'arraybuffer'; // Binary qabul qilish
binaryWS.onopen = () => binaryLog('Connected to Game server');
binaryWS.onmessage = (e) => {
  const pkt = decodePacket(e.data);
  binaryLog('Received: type=0x' + pkt.type.toString(16) +
    ' player=' + pkt.playerId +
    ' x=' + pkt.x.toFixed(1) + ' y=' + pkt.y.toFixed(1));
};

function binaryLog(t) {
  const el = document.getElementById('binary-log');
  el.textContent += '\n' + t;
  el.scrollTop = el.scrollHeight;
}

function encodePacket(type, playerId, x, y) {
  const buf = new ArrayBuffer(13);
  const view = new DataView(buf);
  view.setUint8(0, type);
  view.setUint32(1, playerId, false); // big-endian
  view.setFloat32(5, x, false);
  view.setFloat32(9, y, false);
  return buf;
}

function decodePacket(buf) {
  const view = new DataView(buf);
  return {
    type: view.getUint8(0),
    playerId: view.getUint32(1, false),
    x: view.getFloat32(5, false),
    y: view.getFloat32(9, false),
  };
}

function sendMove(x, y) {
  binaryWS.send(encodePacket(0x01, 1, x, y));
  binaryLog('Sent Move: x=' + x + ' y=' + y);
}

function sendShoot(x, y) {
  binaryWS.send(encodePacket(0x02, 1, x, y));
  binaryLog('Sent Shoot: x=' + x + ' y=' + y);
}

// ===== STREAMING CLIENT =====
function streamLog(t) {
  const el = document.getElementById('stream-log');
  el.textContent += '\n' + t;
  el.scrollTop = el.scrollHeight;
}

function startStream() {
  const ws = new WebSocket('ws://localhost:8080/ws/stream/csv');
  let rowCount = 0;
  streamLog('Starting CSV stream...');

  ws.onmessage = (e) => {
    const lines = e.data.split('\n').filter(l => l);
    rowCount += lines.length;
    // Har 10000 qatorda bir log
    if (rowCount % 10000 < lines.length) {
      streamLog('Received ' + rowCount + ' rows...');
    }
  };
  ws.onclose = () => streamLog('Stream complete! Total rows: ' + rowCount);
}

function startProgress() {
  const ws = new WebSocket('ws://localhost:8080/ws/progress');
  streamLog('Starting progress stream...');

  ws.onmessage = (e) => {
    const d = JSON.parse(e.data);
    if (d.status === 'done') {
      streamLog('Done!');
    } else {
      streamLog('[' + d.percent + '%] ' + d.status);
    }
  };
}
</script>
</body>
</html>
```

---

## 🔍 3. Kodni Tahlil qilish

### Low-level vs High-level o'qish farqi:

```go
// High-level: JSON avtomatik parse qilinadi
var msg IncomingMessage
wsjson.Read(ctx, conn, &msg)

// Low-level: xom baytlar, o'zimiz parse qilamiz
msgType, data, err := conn.Read(ctx)
// msgType: websocket.MessageText yoki websocket.MessageBinary
// data: []byte — xom baytlar
```

### Streaming Writer:

```go
writer, err := conn.Writer(ctx, websocket.MessageText)
// Bu yerda bitta katta xabar BOSHLANADI
// Hali yopilmagan — client kutadi

csvWriter := csv.NewWriter(writer)
for i := 0; i < 1_000_000; i++ {
    csvWriter.Write(row)  // writer'ga yoziladi, TCP'ga ketadi
    // i%10_000 da flush — TCP buffer'dan clientga yuboriladi
}

writer.Close() // Xabar TUGADI — FIN=1 frame yuboriladi
```

### Binary Packet encode/decode:

```go
// encode — struct → []byte
buf := make([]byte, 13)
buf[0] = p.Type                                       // 1 byte
binary.BigEndian.PutUint32(buf[1:5], p.PlayerID)      // 4 byte
binary.BigEndian.PutUint32(buf[5:9], math.Float32bits(p.X))  // 4 byte
binary.BigEndian.PutUint32(buf[9:13], math.Float32bits(p.Y)) // 4 byte
```

> `math.Float32bits` — float32'ni uint32'ga o'tkazadi (baytlar o'zgarmaydi). `binary.BigEndian` — network byte order, barcha platformalarda bir xil.

### Non-blocking context check:

```go
select {
case <-ctx.Done():
    return  // Client uzildi yoki timeout
default:
    // davom et
}
```
> Bu qator `time.Sleep` ichida yoki loop'da context'ni tekshirish uchun. Agar `select` bo'lmasa — client uzilgandan keyin ham loop davom etadi.

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: `conn.Writer()` ni yopmaslik
```go
// XATO — writer yopilmadi, client xabar oxirini bilmaydi!
writer, _ := conn.Writer(ctx, websocket.MessageText)
io.Copy(writer, file)
// writer.Close() unutildi!

// TO'G'RI
writer, _ := conn.Writer(ctx, websocket.MessageText)
defer writer.Close() // DOIM!
io.Copy(writer, file)
```

### Xato 2: Bir vaqtda ikki `Writer` ochish
```go
// XATO — panic! Bir vaqtda faqat bitta writer bo'lishi mumkin
w1, _ := conn.Writer(ctx, websocket.MessageText)
w2, _ := conn.Writer(ctx, websocket.MessageText) // PANIC!

// TO'G'RI — birinchisini yobing
w1, _ := conn.Writer(ctx, websocket.MessageText)
w1.Close()
w2, _ := conn.Writer(ctx, websocket.MessageText) // OK
```

### Xato 3: Binary'ni JSON sifatida o'qish
```go
// XATO — binary packet JSON emas, Unmarshal xato qiladi
var msg MyStruct
wsjson.Read(ctx, conn, &msg) // binary packet → JSON error!

// TO'G'RI — avval turni tekshiring
msgType, data, err := conn.Read(ctx)
if msgType == websocket.MessageBinary {
    decodePacket(data)
} else {
    json.Unmarshal(data, &msg)
}
```

### Xato 4: Katta xabarni xotiraga yuklash
```go
// XATO — 1 GB xabar xotiraga yuklanadi
_, data, err := conn.Read(ctx) // data = []byte{...1 GB...}

// TO'G'RI — streaming reader
_, reader, err := conn.Reader(ctx)
io.Copy(destination, reader) // Xotiraga yuklamaydi
```

### Xato 5: `IncomingMessage.Payload` ni `json.RawMessage` qilmaslik
```go
// XATO — payload turi dinamik, lekin struct'ga to'g'ridan-to'g'ri parse
type IncomingMessage struct {
    Type    string     `json:"type"`
    Payload TextPayload `json:"payload"` // Har doim TextPayload!
}

// TO'G'RI — avval raw saqlang, keyin tur bo'yicha parse qiling
type IncomingMessage struct {
    Type    string          `json:"type"`
    Payload json.RawMessage `json:"payload"` // Keyin type bo'yicha parse
}
```

---

## 🧪 5. Mashqlar (Tasks)

**Mashq 1 — Oson:**
JSON serverga `TypeEcho` qo'shing: payload'ni o'zgartirmasdan qaytarsin. `id` field ham qaytarilsin.

**Mashq 2 — O'rta:**
Binary packet'ga `Health` (float32, 0.0–100.0) field qo'shing. Packet hajmi 17 byte bo'ladi. encode/decode funksiyalarini yangilang.

**Mashq 3 — O'rta:**
`progressStream` funksiyasiga "cancel" xabarini qo'shing: client `{"action":"cancel"}` yuborganda stream to'xtasin.

**Mashq 4 — Qiyin:**
`SensorData` uchun ikki formatni qo'llab-quvvatlang:
- Subprotocol `json` → `wsjson` ishlatsin
- Subprotocol `msgpack` → `msgpack` ishlatsin
Bitta handler ikkala formatni ko'tara olsin.

**Mashq 5 — Qiyin:**
File upload progress server yozing:
- Client binary xabar bo'lib-bo'lib yuboradi (chunked upload)
- Server har chunk'dan keyin `{"received": N, "total": M}` yuboradi
- Upload tugaganida `{"status":"complete","size":N}` qaytaradi

---

## 🚀 6. Mini Project: Real-Time Data Pipeline

**Vazifa:** IoT qurilmalar sensor ma'lumotlarini binary format (MessagePack) da yuboradi → server qayta ishlaydi → dashboard JSON formatda real-time ko'rsatadi.

```
[IoT Device] ──binary──► [WebSocket Server] ──JSON──► [Dashboard]
  (msgpack)               │    │    │               (browser)
                          │    │    │
                     [Aggregate] [Alert] [Store]
                          │              │
                       (Redis)      (PostgreSQL)
```

```go
// pipeline/main.go
package main

import (
	"context"
	"encoding/json"
	"log"
	"net/http"
	"sync"
	"time"

	"github.com/vmihailenco/msgpack/v5"
	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

type SensorReading struct {
	DeviceID    string    `msgpack:"id"   json:"device_id"`
	Temperature float32   `msgpack:"t"    json:"temperature"`
	Humidity    float32   `msgpack:"h"    json:"humidity"`
	Battery     float32   `msgpack:"b"    json:"battery"`
	Timestamp   time.Time `msgpack:"ts"   json:"timestamp"`
}

type Alert struct {
	DeviceID string  `json:"device_id"`
	Type     string  `json:"type"`
	Value    float32 `json:"value"`
	Message  string  `json:"message"`
}

type DashboardEvent struct {
	Event   string      `json:"event"`
	Payload interface{} `json:"payload"`
}

// Pipeline — IoT → Dashboard yo'nalishi
type Pipeline struct {
	mu            sync.RWMutex
	dashboards    map[*websocket.Conn]bool
	latestReadings map[string]SensorReading // device_id → last reading
}

func NewPipeline() *Pipeline {
	return &Pipeline{
		dashboards:    make(map[*websocket.Conn]bool),
		latestReadings: make(map[string]SensorReading),
	}
}

func (p *Pipeline) addDashboard(conn *websocket.Conn) {
	p.mu.Lock()
	defer p.mu.Unlock()
	p.dashboards[conn] = true
}

func (p *Pipeline) removeDashboard(conn *websocket.Conn) {
	p.mu.Lock()
	defer p.mu.Unlock()
	delete(p.dashboards, conn)
}

func (p *Pipeline) process(reading SensorReading) {
	// 1. Saqlash
	p.mu.Lock()
	p.latestReadings[reading.DeviceID] = reading
	p.mu.Unlock()

	// 2. Alert tekshirish
	var alerts []Alert
	if reading.Temperature > 80 {
		alerts = append(alerts, Alert{
			DeviceID: reading.DeviceID,
			Type:     "HIGH_TEMP",
			Value:    reading.Temperature,
			Message:  "Critical temperature!",
		})
	}
	if reading.Battery < 10 {
		alerts = append(alerts, Alert{
			DeviceID: reading.DeviceID,
			Type:     "LOW_BATTERY",
			Value:    reading.Battery,
			Message:  "Battery critical!",
		})
	}

	// 3. Dashboard'larga yuborish
	p.broadcast(DashboardEvent{Event: "reading", Payload: reading})
	for _, alert := range alerts {
		p.broadcast(DashboardEvent{Event: "alert", Payload: alert})
	}
}

func (p *Pipeline) broadcast(event DashboardEvent) {
	p.mu.RLock()
	defer p.mu.RUnlock()

	for conn := range p.dashboards {
		go func(c *websocket.Conn) {
			ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
			defer cancel()
			wsjson.Write(ctx, c, event)
		}(conn)
	}
}

var pipeline = NewPipeline()

// handleIoT — IoT qurilmalar uchun binary endpoint
func handleIoT(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
		Subprotocols:       []string{"msgpack"},
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	conn.SetReadLimit(1024)

	ctx, cancel := context.WithTimeout(r.Context(), 24*time.Hour)
	defer cancel()

	log.Printf("IoT device connected: %s", r.RemoteAddr)

	for {
		_, data, err := conn.Read(ctx)
		if err != nil {
			log.Printf("IoT disconnected: %v", err)
			return
		}

		var reading SensorReading
		if err := msgpack.Unmarshal(data, &reading); err != nil {
			log.Printf("Decode error: %v", err)
			continue
		}

		reading.Timestamp = time.Now()
		pipeline.process(reading)

		// ACK (1 byte)
		conn.Write(ctx, websocket.MessageBinary, []byte{0x01})
	}
}

// handleDashboard — browser'lar uchun JSON endpoint
func handleDashboard(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	pipeline.addDashboard(conn)
	defer pipeline.removeDashboard(conn)

	ctx, cancel := context.WithTimeout(r.Context(), 24*time.Hour)
	defer cancel()

	// Dastlabki holat — barcha qurilmalar
	p.mu.RLock()
	latest := make([]SensorReading, 0, len(pipeline.latestReadings))
	for _, r := range pipeline.latestReadings {
		latest = append(latest, r)
	}
	p.mu.RUnlock()

	wsjson.Write(ctx, conn, DashboardEvent{
		Event:   "initial",
		Payload: latest,
	})

	// Dashboard faqat o'qiydi
	for {
		_, _, err := conn.Read(ctx)
		if err != nil {
			break
		}
	}
}

func main() {
	http.HandleFunc("/ws/iot", handleIoT)
	http.HandleFunc("/ws/dashboard", handleDashboard)
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		http.ServeFile(w, r, "dashboard.html")
	})

	log.Println("Pipeline server: :8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

---

---

# 🔁 Prompt 2 — Senior Engineer Tahlili

## 🏭 Production-Ready Yaxshilanishlar

```go
// 1. Message validation middleware
func validateMessage(msg IncomingMessage) error {
    if msg.Type == "" {
        return errors.New("type is required")
    }
    if len(msg.Payload) > 64*1024 {
        return errors.New("payload too large")
    }
    if msg.ID != "" && len(msg.ID) > 64 {
        return errors.New("id too long")
    }
    return nil
}

// 2. Idempotency (идемпотентность / idempotency) — takroriy xabardan saqlash
type IDCache struct {
    mu   sync.Mutex
    seen map[string]time.Time
}

func (c *IDCache) IsDuplicate(id string) bool {
    c.mu.Lock()
    defer c.mu.Unlock()

    if _, ok := c.seen[id]; ok {
        return true
    }
    c.seen[id] = time.Now()

    // Eski ID'larni tozalash (5 daqiqadan eski)
    for k, t := range c.seen {
        if time.Since(t) > 5*time.Minute {
            delete(c.seen, k)
        }
    }
    return false
}

// Ishlatish:
if idCache.IsDuplicate(incoming.ID) {
    log.Printf("Duplicate message: %s", incoming.ID)
    continue
}

// 3. Compression hajmini o'lchash
type CountingWriter struct {
    io.Writer
    n int64
}
func (cw *CountingWriter) Write(p []byte) (int, error) {
    n, err := cw.Writer.Write(p)
    cw.n += int64(n)
    return n, err
}
```

---

## 🔬 Internal Flow — Binary Packet Yo'li

```
Client (browser) → Server:

1. JavaScript:
   const buf = new ArrayBuffer(13);
   const view = new DataView(buf);
   view.setUint8(0, 0x01);           // type: MOVE
   view.setUint32(1, 42, false);     // player_id: 42
   view.setFloat32(5, 100.5, false); // x: 100.5
   view.setFloat32(9, 200.3, false); // y: 200.3
   ws.send(buf);

2. Browser → TCP:
   WebSocket frame header: [0x82, 0x8D, mask_key...]
   Masked payload: 13 bytes masked bilan

3. Server OS TCP buffer → Go epoll:
   conn.Read() blocks qiladi, epoll signal beradi

4. websocket library:
   Frame parse: FIN=1, opcode=0x2 (binary), mask=1
   Unmask: payload XOR mask_key
   Return: (MessageBinary, []byte{0x01, 0x00, 0x00, 0x00, 0x2A, ...})

5. Go kodi:
   decodePacket(data) → GamePacket{Type:0x01, PlayerID:42, X:100.5, Y:200.3}

6. Process → Response encode → conn.Write(MessageBinary, response)

7. TCP → Client browser
   ws.onmessage event → decodePacket(e.data)
```

---

## 💣 100,000 Concurrent Connection'da Nima Sinadi?

### JSON serialization bottleneck:
```
100k connection, sekundiga 10 xabar:
= 1,000,000 JSON marshal/unmarshal per second

json.Marshal (standart) ~ 500ns per call
1,000,000 × 500ns = 500ms CPU faqat JSON uchun!

Yechim 1: sonic (bytedance) — 3x tez JSON library
  import "github.com/bytedance/sonic"
  sonic.Marshal(v)   // json.Marshal o'rniga

Yechim 2: MessagePack — binary, 2-5x tez
Yechim 3: Protobuf — schema-based, eng tez
```

### Streaming memory muammosi:
```go
// BU kod 100k connection'da OOM qiladi:
conn.SetReadLimit(100 * 1024 * 1024) // 100 MB
// 100k × 100 MB = 10 TB! Imkonsiz

// Yechim: ReadLimit'ni kichik qiling
conn.SetReadLimit(1 * 1024 * 1024) // 1 MB maximum

// Katta fayllar uchun: chunked upload
// Har chunk kichik → server qayta ishlaydi → keyingi chunk
```

### `json.RawMessage` vs immediate unmarshal:
```
Siz 100k xabar qabul qilasiz
Har xabar 2 marta unmarshal qilinadi:
1. IncomingMessage (outer struct)
2. Payload (inner struct)

json.RawMessage trick:
- Birinchi unmarshal: faqat type va id parse qilinadi
- Payload: raw bytes (hali parse qilinmagan)
- Faqat kerak bo'lganda payload parse qilinadi

CPU tejash: ~30-40% kam JSON work
```

---

## 🏗️ Harder Real-World Project: Financial Trading Feed

**Vazifa:** Birja ma'lumotlari tizimi — real-time narx yangilanishlari:

```
[Exchange API] → [Feed Server] → [Trading Clients]
  (WebSocket)       │                (binary)
                    │
             [Price Aggregator]
             [Order Book Manager]
             [Alert Engine]
```

**Protocol:**
```go
// Ultra-compact binary format (24 bytes per tick)
type PriceTick struct {
    Symbol    [8]byte  // "BTC/USDT" → 8 bytes (fixed)
    Price     uint64   // 8 bytes (fixed point, ×10^8)
    Volume    uint64   // 8 bytes
    Timestamp uint32   // 4 bytes (unix seconds)
    Flags     uint32   // 4 bytes (buy/sell, partial fill, etc.)
}
// Jami: 32 bytes — JSON ~80 bytes = 2.5x tejash
```

**Talablar:**
- Sekundiga 10,000 narx yangilanishi
- 10,000 ta concurrent trading client
- Latency < 1ms (server ichida)
- Snapshot + incremental update

Bu loyihani Lesson 9-10 (Performance + Scaling) da to'liq qurasiz.

---

## 🧠 Senior Insight

### Productionda qayerda ishlatiladi?

**Binance WebSocket API:**
JSON format ishlatadi (`aggTrade`, `bookTicker`) — lekin internal tizim binary. Ular JSON'ni public API uchun qoldirgan, chunki developer experience muhim. Internal trading engine — custom binary protocol.

**Unreal Engine / Unity multiplayer:**
Game state binary formatda — UDP yoki WebSocket orqali. Pozitsiya, rotatsiya, animatsiya state — hammasi packed binary struct. JSON ishlatilsa, network bandwidth 3-5x ko'p sarflanadi.

### Katta systemlarda eng ko'p uchraydigan xatolar:

```
1. json.RawMessage o'rniga interface{} ishlatish:
   → interface{} → map[string]interface{} → type assertion
   → Juda sekin va xavfli
   → Yechim: har doim aniq struct yoki json.RawMessage

2. Writer.Close() ni defer qilmaslik:
   → Katta fayl stream qilinadi
   → Panic yoki return → writer yopilmaydi
   → Client abadiy kutadi (hanging connection)

3. Binary packet versioning yo'q:
   → Protocol o'zgarsa → eski client crash
   → Yechim: packet'ga version byte qo'shish
   buf[0] = version // 0x01
   buf[1] = type    // packet type

4. SetReadLimit juda katta:
   → DDoS: hujumchi 1 GB xabar yuboradi
   → Server memory to'ladi → OOM
   → Yechim: domain bo'yicha limit
     IoT: 1 KB
     Chat: 64 KB
     File upload: 1 MB (chunked)
```

### Oltin qoida:
> **"Format tanlash — bu kelishuv tuzish. JSON — insonlar uchun qulay, mashina uchun og'ir. Binary — mashina uchun qulay, insonlar uchun og'ir. Yaxshi arxitektor protocol boundary'ni to'g'ri joyga qo'yadi: tashqi API'da JSON, ichki kommunikatsiyada binary."**

---

*Keyingi dars: **Lesson 6 — Connection Lifecycle (Ulanish Hayot Tsikli)**

*Davom etish uchun: **NEXT** yozing*
