# 📘 Lesson 9: Multiple Client Boshqarish va Broadcast

> **Bosqich 2 — Core Engineering** | Daraja: Senior
> Paket: `github.com/coder/websocket`

---

## 🧠 1. Tushuncha (Concept)

### Multiple Client — Asosiy Muammo

Real-time tizimda ko'p clientlar bir vaqtda ulangan. Muammolar:

```
1. Concurrency — bir vaqtda yozish/o'qish → race condition
2. Memory — har client state → leak xavfi
3. Broadcast — N clientga xabar → qanday samarali?
4. Fanout — bitta xabar → ko'p kanal → koordinatsiya
5. Slow client — bitta sekin client → hammani bloklaydi?
```

---

### Hub Pattern — Markaziy Boshqaruv

```
                    ┌──────────────────────────────┐
                    │             HUB              │
                    │                              │
[Client A] ────────►│  register(conn)              │
[Client B] ────────►│  unregister(conn)            │
[Client C] ────────►│  broadcast(msg)              │
                    │  sendTo(id, msg)             │
                    │  rooms[id] → sub-hub         │
                    │                              │
                    └──────────────────────────────┘

Hub ichidagi ma'lumot:
  clients: map[string]*Conn  → barcha ulanishlar
  rooms:   map[string]*Room  → xonalar
  mu:      sync.RWMutex      → thread safety
```

---

### Broadcast Strategiyalari

```
Strategy 1: Sequential (ketma-ket)
  for _, c := range clients {
      c.Send(msg)  // Har client navbatda
  }
  Muammo: 10k client × 1ms = 10 sekund!

Strategy 2: Parallel goroutine per client
  for _, c := range clients {
      go c.Send(msg)  // Har client uchun goroutine
  }
  Muammo: 10k xabar → 10k goroutine spike!

Strategy 3: Fan-out via channels (tavsiya etiladi)
  for _, c := range clients {
      c.send <- msg  // Non-blocking channel push
  }
  Yaxshi: goroutine yo'q, tez, non-blocking

Strategy 4: Sharded Hub
  Clients 16 ta shard'ga bo'linadi (hash bo'yicha)
  Har shard mustaqil broadcast qiladi
  Lock contention kamayadi
```

---

### Slow Client Problem

```
Muammo:
  Client A: tez (fiber internet) → xabarni darhol oladi
  Client B: sekin (3G) → xabar buffer'da to'planadi

  Agar Client B'ning send buffer to'lsa:
  Strategy 1 (sequential): Client B broadcast'ni bloklaydi!
  Hammaning xabari kechikadi.

Yechim: Non-blocking send + drop policy

  Drop oldest:  Eng eski xabarni o'chirib yangi qo'yadi
  Drop newest:  Yangi xabarni o'tkazib yuboradi (default)
  Disconnect:   Sekin client'ni uzadi

Qaysi siyosat?
  Chat app:      Drop oldest (oxirgi xabar muhimroq)
  Game state:    Drop oldest (eski pozitsiya bekor)
  Finansial:     Disconnect (hech bir tick yo'qolmasin)
  Notification:  Drop newest (foydalanuvchi backlog ko'rmasin)
```

---

### Fan-out Pattern

```
Bitta manba → ko'p kanal:

                     ┌──► [Room A subscribers]
[Message Source] ────┼──► [Room B subscribers]
                     └──► [User notifications]

Implementatsiya:
  Har "topic" → bitta channel (pub/sub pattern)
  Subscriber goroutine: <-topic.ch → process → send to clients
```

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### 2.1 — Production-Ready Hub

```go
// hub/hub.go
package hub

import (
	"context"
	"fmt"
	"log/slog"
	"sync"
	"sync/atomic"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

const (
	sendBufferSize = 256
	writeTimeout   = 10 * time.Second
)

// Message — hub orqali yuriydigan xabar
type Message struct {
	Type      string      `json:"type"`
	From      string      `json:"from"`
	Payload   interface{} `json:"payload"`
	Timestamp time.Time   `json:"timestamp"`
	RoomID    string      `json:"room_id,omitempty"`
}

// Client — bitta WebSocket ulanishi
type Client struct {
	id     string
	conn   *websocket.Conn
	send   chan Message
	hub    *Hub
	roomID string

	mu     sync.Mutex
	closed bool

	// Metrics
	msgSent    atomic.Int64
	msgDropped atomic.Int64
	joinedAt   time.Time
}

func newClient(id string, conn *websocket.Conn, hub *Hub) *Client {
	return &Client{
		id:       id,
		conn:     conn,
		send:     make(chan Message, sendBufferSize),
		hub:      hub,
		joinedAt: time.Now(),
	}
}

// Send — xabarni non-blocking yuborish
func (c *Client) Send(msg Message) bool {
	c.mu.Lock()
	defer c.mu.Unlock()

	if c.closed {
		return false
	}

	select {
	case c.send <- msg:
		return true
	default:
		// Buffer to'la — drop + metric
		c.msgDropped.Add(1)
		return false
	}
}

// SendOrDrop — buffer to'la bo'lsa eng eskisini o'chirib yangi qo'yadi
func (c *Client) SendOrDrop(msg Message) {
	c.mu.Lock()
	defer c.mu.Unlock()

	if c.closed {
		return
	}

	select {
	case c.send <- msg:
		return
	default:
		// Buffer to'la → eng eskisini o'chirib yangi qo'yamiz
		select {
		case <-c.send: // Eng eski xabarni o'chirish
		default:
		}
		c.send <- msg
		c.msgDropped.Add(1)
	}
}

// WritePump — clientga yozuvchi goroutine
func (c *Client) WritePump(ctx context.Context) {
	defer func() {
		c.mu.Lock()
		c.closed = true
		c.mu.Unlock()
		c.conn.CloseNow()
	}()

	for {
		select {
		case msg, ok := <-c.send:
			if !ok {
				c.conn.Close(websocket.StatusNormalClosure, "")
				return
			}

			writeCtx, cancel := context.WithTimeout(ctx, writeTimeout)
			err := wsjson.Write(writeCtx, c.conn, msg)
			cancel()

			if err != nil {
				return
			}
			c.msgSent.Add(1)

		case <-ctx.Done():
			c.conn.Close(websocket.StatusGoingAway, "server shutdown")
			return
		}
	}
}

// ReadPump — clientdan o'quvchi goroutine
func (c *Client) ReadPump(ctx context.Context, onMsg func(Message)) {
	defer c.hub.Unregister(c)

	c.conn.SetReadLimit(256 * 1024)

	for {
		var msg Message
		if err := wsjson.Read(ctx, c.conn, &msg); err != nil {
			if websocket.CloseStatus(err) == -1 {
				// Unexpected error
			}
			return
		}

		// Sender'ni serverda belgilash
		msg.From = c.id
		msg.Timestamp = time.Now()

		onMsg(msg)
	}
}

// Stats — client statistikasi
func (c *Client) Stats() ClientStats {
	return ClientStats{
		ID:         c.id,
		RoomID:     c.roomID,
		JoinedAt:   c.joinedAt,
		UptimeSec:  int64(time.Since(c.joinedAt).Seconds()),
		MsgSent:    c.msgSent.Load(),
		MsgDropped: c.msgDropped.Load(),
		BufferUsed: int64(len(c.send)),
		BufferCap:  int64(cap(c.send)),
	}
}

// ClientStats — statistika tuzilmasi
type ClientStats struct {
	ID         string    `json:"id"`
	RoomID     string    `json:"room_id"`
	JoinedAt   time.Time `json:"joined_at"`
	UptimeSec  int64     `json:"uptime_sec"`
	MsgSent    int64     `json:"msg_sent"`
	MsgDropped int64     `json:"msg_dropped"`
	BufferUsed int64     `json:"buffer_used"`
	BufferCap  int64     `json:"buffer_cap"`
}

// --- HUB ---

// Hub — barcha clientlarni boshqaradi
type Hub struct {
	mu      sync.RWMutex
	clients map[string]*Client

	logger *slog.Logger

	// Metrics
	totalRegistered   atomic.Int64
	totalUnregistered atomic.Int64
	totalBroadcasts   atomic.Int64
	totalDropped      atomic.Int64
}

func NewHub(logger *slog.Logger) *Hub {
	return &Hub{
		clients: make(map[string]*Client),
		logger:  logger.With("component", "hub"),
	}
}

// Register — yangi client
func (h *Hub) Register(c *Client) {
	h.mu.Lock()
	h.clients[c.id] = c
	count := len(h.clients)
	h.mu.Unlock()

	h.totalRegistered.Add(1)
	h.logger.Info("client registered", "id", c.id, "total", count)
}

// Unregister — client ketdi
func (h *Hub) Unregister(c *Client) {
	h.mu.Lock()
	_, exists := h.clients[c.id]
	if exists {
		delete(h.clients, c.id)
	}
	count := len(h.clients)
	h.mu.Unlock()

	if !exists {
		return
	}

	h.totalUnregistered.Add(1)
	h.logger.Info("client unregistered", "id", c.id, "total", count)
}

// Broadcast — barcha clientlarga yuborish
func (h *Hub) Broadcast(msg Message) {
	h.totalBroadcasts.Add(1)

	// Lock qisqa vaqtga — snapshot olamiz
	h.mu.RLock()
	clients := make([]*Client, 0, len(h.clients))
	for _, c := range h.clients {
		clients = append(clients, c)
	}
	h.mu.RUnlock()

	// Lock'siz yuborish
	dropped := 0
	for _, c := range clients {
		if !c.Send(msg) {
			dropped++
		}
	}

	if dropped > 0 {
		h.totalDropped.Add(int64(dropped))
		h.logger.Warn("broadcast drops",
			"dropped", dropped,
			"total", len(clients))
	}
}

// BroadcastExcept — bitta clientdan tashqari hammaga
func (h *Hub) BroadcastExcept(msg Message, excludeID string) {
	h.mu.RLock()
	clients := make([]*Client, 0, len(h.clients))
	for id, c := range h.clients {
		if id != excludeID {
			clients = append(clients, c)
		}
	}
	h.mu.RUnlock()

	for _, c := range clients {
		c.Send(msg)
	}
}

// SendTo — bitta clientga
func (h *Hub) SendTo(targetID string, msg Message) bool {
	h.mu.RLock()
	c, ok := h.clients[targetID]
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

// AllStats — barcha clientlar statistikasi
func (h *Hub) AllStats() []ClientStats {
	h.mu.RLock()
	defer h.mu.RUnlock()

	stats := make([]ClientStats, 0, len(h.clients))
	for _, c := range h.clients {
		stats = append(stats, c.Stats())
	}
	return stats
}

// HubStats — hub umumiy statistikasi
func (h *Hub) HubStats() map[string]interface{} {
	return map[string]interface{}{
		"active_clients":     h.Count(),
		"total_registered":   h.totalRegistered.Load(),
		"total_unregistered": h.totalUnregistered.Load(),
		"total_broadcasts":   h.totalBroadcasts.Load(),
		"total_dropped":      h.totalDropped.Load(),
	}
}
```

### 2.2 — Sharded Hub (Lock Contention Kamaytirish)

```go
// hub/sharded_hub.go
package hub

import (
	"fmt"
	"hash/fnv"
	"sync"
)

const defaultShards = 16

// ShardedHub — clientlarni N shard'ga bo'lib boshqaradi
// Lock contention kamaytiradi
type ShardedHub struct {
	shards []*Hub
	n      int
	logger *slog.Logger
}

func NewShardedHub(shards int, logger *slog.Logger) *ShardedHub {
	if shards <= 0 {
		shards = defaultShards
	}
	// Power of 2 bo'lishi kerak (hash modulo tez bo'lishi uchun)
	shards = nextPow2(shards)

	sh := &ShardedHub{
		shards: make([]*Hub, shards),
		n:      shards,
		logger: logger,
	}
	for i := 0; i < shards; i++ {
		sh.shards[i] = NewHub(logger.With("shard", i))
	}
	return sh
}

// shard — client ID'dan shard indeksini hisoblaydi
func (sh *ShardedHub) shard(clientID string) *Hub {
	h := fnv.New32a()
	h.Write([]byte(clientID))
	return sh.shards[h.Sum32()&uint32(sh.n-1)]
}

// Register — to'g'ri shard'ga ro'yxatdan o'tkazish
func (sh *ShardedHub) Register(c *Client) {
	sh.shard(c.id).Register(c)
}

// Unregister
func (sh *ShardedHub) Unregister(c *Client) {
	sh.shard(c.id).Unregister(c)
}

// SendTo — to'g'ri shard'da qidirish
func (sh *ShardedHub) SendTo(targetID string, msg Message) bool {
	return sh.shard(targetID).SendTo(targetID, msg)
}

// Broadcast — barcha shard'larga parallel broadcast
func (sh *ShardedHub) Broadcast(msg Message) {
	var wg sync.WaitGroup
	for _, shard := range sh.shards {
		wg.Add(1)
		shard := shard // closure uchun
		go func() {
			defer wg.Done()
			shard.Broadcast(msg)
		}()
	}
	wg.Wait()
}

// Count — barcha shard'lardagi clientlar
func (sh *ShardedHub) Count() int {
	total := 0
	for _, shard := range sh.shards {
		total += shard.Count()
	}
	return total
}

// Stats — barcha shard statistikasi
func (sh *ShardedHub) Stats() map[string]interface{} {
	shardStats := make([]map[string]interface{}, sh.n)
	for i, shard := range sh.shards {
		shardStats[i] = shard.HubStats()
	}
	return map[string]interface{}{
		"shards":      sh.n,
		"total_conns": sh.Count(),
		"shard_stats": shardStats,
	}
}

// nextPow2 — 2 ning kuchiga yaxlitlash
func nextPow2(n int) int {
	n--
	n |= n >> 1
	n |= n >> 2
	n |= n >> 4
	n |= n >> 8
	n |= n >> 16
	return n + 1
}
```

### 2.3 — Room-based Chat (To'liq Implementatsiya)

```go
// roomchat/main.go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"log/slog"
	"net/http"
	"os"
	"sync"
	"sync/atomic"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
)

// --- Types ---

type MsgType string

const (
	MsgChat    MsgType = "chat"
	MsgJoin    MsgType = "join"
	MsgLeave   MsgType = "leave"
	MsgSystem  MsgType = "system"
	MsgPrivate MsgType = "private"
	MsgRooms   MsgType = "rooms"
	MsgHistory MsgType = "history"
)

type ChatMsg struct {
	Type      MsgType `json:"type"`
	From      string  `json:"from"`
	To        string  `json:"to,omitempty"`  // private uchun
	Room      string  `json:"room,omitempty"`
	Content   string  `json:"content"`
	Timestamp string  `json:"timestamp"`
}

// --- Room ---

type Room struct {
	mu      sync.RWMutex
	id      string
	clients map[string]*RoomClient
	history []ChatMsg // oxirgi 50 xabar
	maxHistory int
}

func NewRoom(id string) *Room {
	return &Room{
		id:         id,
		clients:    make(map[string]*RoomClient),
		history:    make([]ChatMsg, 0, 50),
		maxHistory: 50,
	}
}

func (r *Room) addClient(c *RoomClient) {
	r.mu.Lock()
	r.clients[c.id] = c
	r.mu.Unlock()
}

func (r *Room) removeClient(id string) {
	r.mu.Lock()
	delete(r.clients, id)
	r.mu.Unlock()
}

func (r *Room) count() int {
	r.mu.RLock()
	defer r.mu.RUnlock()
	return len(r.clients)
}

func (r *Room) addHistory(msg ChatMsg) {
	r.mu.Lock()
	defer r.mu.Unlock()
	r.history = append(r.history, msg)
	if len(r.history) > r.maxHistory {
		r.history = r.history[1:] // Eng eskisini o'chirish
	}
}

func (r *Room) getHistory() []ChatMsg {
	r.mu.RLock()
	defer r.mu.RUnlock()
	result := make([]ChatMsg, len(r.history))
	copy(result, r.history)
	return result
}

func (r *Room) broadcast(msg ChatMsg, excludeID string) {
	r.mu.RLock()
	clients := make([]*RoomClient, 0, len(r.clients))
	for id, c := range r.clients {
		if id != excludeID {
			clients = append(clients, c)
		}
	}
	r.mu.RUnlock()

	for _, c := range clients {
		c.send(msg)
	}
}

// --- RoomManager ---

type RoomManager struct {
	mu    sync.RWMutex
	rooms map[string]*Room
}

func NewRoomManager() *RoomManager {
	return &RoomManager{rooms: make(map[string]*Room)}
}

func (rm *RoomManager) getOrCreate(roomID string) *Room {
	rm.mu.RLock()
	r, ok := rm.rooms[roomID]
	rm.mu.RUnlock()
	if ok {
		return r
	}

	rm.mu.Lock()
	defer rm.mu.Unlock()
	if r, ok = rm.rooms[roomID]; ok {
		return r
	}
	r = NewRoom(roomID)
	rm.rooms[roomID] = r
	return r
}

func (rm *RoomManager) list() []map[string]interface{} {
	rm.mu.RLock()
	defer rm.mu.RUnlock()
	result := make([]map[string]interface{}, 0, len(rm.rooms))
	for id, r := range rm.rooms {
		result = append(result, map[string]interface{}{
			"id":    id,
			"count": r.count(),
		})
	}
	return result
}

// --- RoomClient ---

type RoomClient struct {
	id       string
	username string
	conn     *websocket.Conn
	sendCh   chan ChatMsg
	rooms    map[string]*Room // qaysi xonalarda
	mu       sync.Mutex
	closed   bool
}

func newRoomClient(id, username string, conn *websocket.Conn) *RoomClient {
	return &RoomClient{
		id:       id,
		username: username,
		conn:     conn,
		sendCh:   make(chan ChatMsg, 256),
		rooms:    make(map[string]*Room),
	}
}

func (rc *RoomClient) send(msg ChatMsg) bool {
	rc.mu.Lock()
	defer rc.mu.Unlock()
	if rc.closed {
		return false
	}
	select {
	case rc.sendCh <- msg:
		return true
	default:
		return false
	}
}

func (rc *RoomClient) joinRoom(r *Room) {
	rc.mu.Lock()
	rc.rooms[r.id] = r
	rc.mu.Unlock()
	r.addClient(rc)
}

func (rc *RoomClient) leaveRoom(r *Room) {
	rc.mu.Lock()
	delete(rc.rooms, r.id)
	rc.mu.Unlock()
	r.removeClient(rc.id)
}

func (rc *RoomClient) leaveAll() {
	rc.mu.Lock()
	rooms := make([]*Room, 0, len(rc.rooms))
	for _, r := range rc.rooms {
		rooms = append(rooms, r)
	}
	rc.mu.Unlock()

	for _, r := range rooms {
		r.removeClient(rc.id)
	}
}

// --- Server ---

var (
	logger      = slog.New(slog.NewTextHandler(os.Stdout, nil))
	roomManager = NewRoomManager()
	clientID    atomic.Int64

	// Barcha clientlar (private message uchun)
	allClientsMu sync.RWMutex
	allClients   = make(map[string]*RoomClient)
)

func registerGlobal(rc *RoomClient) {
	allClientsMu.Lock()
	allClients[rc.id] = rc
	allClientsMu.Unlock()
}

func unregisterGlobal(rc *RoomClient) {
	allClientsMu.Lock()
	delete(allClients, rc.id)
	allClientsMu.Unlock()
}

func findClient(id string) (*RoomClient, bool) {
	allClientsMu.RLock()
	defer allClientsMu.RUnlock()
	c, ok := allClients[id]
	return c, ok
}

func handleChat(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	username := r.URL.Query().Get("username")
	if username == "" {
		username = fmt.Sprintf("user%d", clientID.Add(1))
	}

	id := fmt.Sprintf("client-%06d", clientID.Load())
	rc := newRoomClient(id, username, conn)

	registerGlobal(rc)
	defer func() {
		rc.mu.Lock()
		rc.closed = true
		rc.mu.Unlock()
		rc.leaveAll()
		unregisterGlobal(rc)
		logger.Info("client left", "id", id, "username", username)
	}()

	ctx, cancel := context.WithTimeout(r.Context(), 24*time.Hour)
	defer cancel()

	logger.Info("client connected", "id", id, "username", username)

	// Auto-join general room
	generalRoom := roomManager.getOrCreate("general")
	rc.joinRoom(generalRoom)
	generalRoom.broadcast(ChatMsg{
		Type: MsgJoin, From: "system",
		Content:   fmt.Sprintf("%s joined #general", username),
		Room:      "general",
		Timestamp: time.Now().Format(time.RFC3339),
	}, "")

	// History yuborish
	rc.send(ChatMsg{
		Type:    MsgHistory,
		From:    "system",
		Room:    "general",
		Content: fmt.Sprintf("%d", len(generalRoom.getHistory())),
	})
	for _, msg := range generalRoom.getHistory() {
		rc.send(msg)
	}

	errc := make(chan error, 2)

	// WritePump
	go func() {
		for {
			select {
			case msg, ok := <-rc.sendCh:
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

	// ReadPump
	go func() {
		conn.SetReadLimit(4 * 1024)
		for {
			var msg ChatMsg
			if err := wsjson.Read(ctx, conn, &msg); err != nil {
				errc <- err
				return
			}
			msg.From = username
			msg.Timestamp = time.Now().Format(time.RFC3339)
			handleChatMessage(ctx, rc, msg)
		}
	}()

	<-errc

	// Leave notification
	rc.mu.Lock()
	rooms := make([]*Room, 0, len(rc.rooms))
	for _, r := range rc.rooms {
		rooms = append(rooms, r)
	}
	rc.mu.Unlock()

	for _, r := range rooms {
		r.broadcast(ChatMsg{
			Type: MsgLeave, From: "system",
			Content:   fmt.Sprintf("%s left #%s", username, r.id),
			Room:      r.id,
			Timestamp: time.Now().Format(time.RFC3339),
		}, rc.id)
	}
}

func handleChatMessage(ctx context.Context, rc *RoomClient, msg ChatMsg) {
	switch msg.Type {

	case MsgChat:
		// Xona broadcast
		rc.mu.Lock()
		room, ok := rc.rooms[msg.Room]
		rc.mu.Unlock()

		if !ok {
			rc.send(ChatMsg{
				Type: MsgSystem, From: "system",
				Content: fmt.Sprintf("You're not in room #%s", msg.Room),
			})
			return
		}

		room.addHistory(msg)
		room.broadcast(msg, "") // o'ziga ham yuborish

	case MsgPrivate:
		// Private xabar
		target, ok := findClient(msg.To)
		if !ok {
			rc.send(ChatMsg{
				Type: MsgSystem, From: "system",
				Content: fmt.Sprintf("User %s not found", msg.To),
			})
			return
		}
		target.send(msg)
		rc.send(msg) // O'ziga ham (sent confirmation)

	case MsgJoin:
		// Xonaga qo'shilish
		roomID := msg.Room
		if roomID == "" {
			return
		}
		room := roomManager.getOrCreate(roomID)
		rc.joinRoom(room)

		// History
		for _, h := range room.getHistory() {
			rc.send(h)
		}

		room.broadcast(ChatMsg{
			Type: MsgJoin, From: "system",
			Content:   fmt.Sprintf("%s joined #%s", rc.username, roomID),
			Room:      roomID,
			Timestamp: time.Now().Format(time.RFC3339),
		}, "")

	case MsgLeave:
		roomID := msg.Room
		rc.mu.Lock()
		room, ok := rc.rooms[roomID]
		rc.mu.Unlock()

		if !ok {
			return
		}
		rc.leaveRoom(room)
		room.broadcast(ChatMsg{
			Type: MsgLeave, From: "system",
			Content:   fmt.Sprintf("%s left #%s", rc.username, roomID),
			Room:      roomID,
			Timestamp: time.Now().Format(time.RFC3339),
		}, "")

	case MsgRooms:
		// Xonalar ro'yxati
		rooms := roomManager.list()
		data, _ := json.Marshal(rooms)
		rc.send(ChatMsg{
			Type: MsgRooms, From: "system",
			Content: string(data),
		})
	}
}

func main() {
	http.HandleFunc("/ws/chat", handleChat)
	http.HandleFunc("/", serveHTML)
	logger.Info("Chat server: http://localhost:8080")
	http.ListenAndServe(":8080", nil)
}
```

### 2.4 — Fanout Pattern (Pub/Sub)

```go
// fanout/fanout.go
package fanout

import (
	"context"
	"log/slog"
	"sync"
	"sync/atomic"
)

// Topic — bitta pub/sub kanali
type Topic struct {
	mu          sync.RWMutex
	name        string
	subscribers map[string]chan []byte
	published   atomic.Int64
	logger      *slog.Logger
}

func NewTopic(name string, logger *slog.Logger) *Topic {
	return &Topic{
		name:        name,
		subscribers: make(map[string]chan []byte),
		logger:      logger.With("topic", name),
	}
}

// Subscribe — topic'ga obuna bo'lish
func (t *Topic) Subscribe(id string, bufSize int) <-chan []byte {
	ch := make(chan []byte, bufSize)
	t.mu.Lock()
	t.subscribers[id] = ch
	t.mu.Unlock()
	t.logger.Debug("subscribed", "id", id, "total", t.Count())
	return ch
}

// Unsubscribe — obunani bekor qilish
func (t *Topic) Unsubscribe(id string) {
	t.mu.Lock()
	if ch, ok := t.subscribers[id]; ok {
		close(ch)
		delete(t.subscribers, id)
	}
	t.mu.Unlock()
}

// Publish — barcha obunachilarga yuborish
func (t *Topic) Publish(data []byte) int {
	t.published.Add(1)

	t.mu.RLock()
	subs := make([]chan []byte, 0, len(t.subscribers))
	for _, ch := range t.subscribers {
		subs = append(subs, ch)
	}
	t.mu.RUnlock()

	sent := 0
	for _, ch := range subs {
		select {
		case ch <- data:
			sent++
		default:
			// Subscriber sekin — skip
		}
	}
	return sent
}

// Count — obunachlar soni
func (t *Topic) Count() int {
	t.mu.RLock()
	defer t.mu.RUnlock()
	return len(t.subscribers)
}

// Broker — bir nechta topic'ni boshqaradi
type Broker struct {
	mu     sync.RWMutex
	topics map[string]*Topic
	logger *slog.Logger
}

func NewBroker(logger *slog.Logger) *Broker {
	return &Broker{
		topics: make(map[string]*Topic),
		logger: logger,
	}
}

func (b *Broker) Topic(name string) *Topic {
	b.mu.RLock()
	t, ok := b.topics[name]
	b.mu.RUnlock()
	if ok {
		return t
	}

	b.mu.Lock()
	defer b.mu.Unlock()
	if t, ok = b.topics[name]; ok {
		return t
	}
	t = NewTopic(name, b.logger)
	b.topics[name] = t
	return t
}

func (b *Broker) Publish(topicName string, data []byte) int {
	return b.Topic(topicName).Publish(data)
}

func (b *Broker) Subscribe(topicName, subID string, bufSize int) <-chan []byte {
	return b.Topic(topicName).Subscribe(subID, bufSize)
}

func (b *Broker) Unsubscribe(topicName, subID string) {
	b.mu.RLock()
	t, ok := b.topics[topicName]
	b.mu.RUnlock()
	if ok {
		t.Unsubscribe(subID)
	}
}

// Stats
func (b *Broker) Stats() map[string]interface{} {
	b.mu.RLock()
	defer b.mu.RUnlock()
	topics := make(map[string]interface{})
	for name, t := range b.topics {
		topics[name] = map[string]interface{}{
			"subscribers": t.Count(),
			"published":   t.published.Load(),
		}
	}
	return topics
}
```

```go
// fanout/server.go
package main

import (
	"context"
	"encoding/json"
	"fmt"
	"log"
	"net/http"
	"sync/atomic"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"

	"myapp/fanout"
)

var (
	broker  = fanout.NewBroker(logger)
	subID   atomic.Int64
)

type FanoutMsg struct {
	Action string `json:"action"` // "subscribe", "unsubscribe", "publish"
	Topic  string `json:"topic"`
	Data   string `json:"data"`
}

func handleFanout(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	id := fmt.Sprintf("sub-%06d", subID.Add(1))
	ctx, cancel := context.WithTimeout(r.Context(), 1*time.Hour)
	defer cancel()

	// Client'ning obuna bo'lgan topic'lari
	subscriptions := make(map[string]context.CancelFunc)
	defer func() {
		// Chiqishda barcha obunalarni bekor qilish
		for topic := range subscriptions {
			broker.Unsubscribe(topic, id)
		}
	}()

	send := make(chan interface{}, 256)
	errc := make(chan error, 2)

	// WritePump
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

	// ReadPump (subscribe/unsubscribe/publish buyruqlari)
	go func() {
		for {
			var msg FanoutMsg
			if err := wsjson.Read(ctx, conn, &msg); err != nil {
				errc <- err
				return
			}

			switch msg.Action {
			case "subscribe":
				if _, ok := subscriptions[msg.Topic]; ok {
					send <- map[string]string{
						"type": "error",
						"msg":  "already subscribed to " + msg.Topic,
					}
					continue
				}

				ch := broker.Subscribe(msg.Topic, id, 128)
				topicCtx, topicCancel := context.WithCancel(ctx)
				subscriptions[msg.Topic] = topicCancel

				// Bu topic uchun forwarder goroutine
				go func(topic string, ch <-chan []byte) {
					for {
						select {
						case data, ok := <-ch:
							if !ok {
								return
							}
							select {
							case send <- map[string]interface{}{
								"type":  "message",
								"topic": topic,
								"data":  string(data),
								"ts":    time.Now().Format(time.RFC3339),
							}:
							default:
							}
						case <-topicCtx.Done():
							return
						}
					}
				}(msg.Topic, ch)

				send <- map[string]string{
					"type":  "subscribed",
					"topic": msg.Topic,
				}
				log.Printf("[%s] subscribed to %s", id, msg.Topic)

			case "unsubscribe":
				cancel, ok := subscriptions[msg.Topic]
				if !ok {
					send <- map[string]string{
						"type": "error",
						"msg":  "not subscribed to " + msg.Topic,
					}
					continue
				}
				cancel() // Forwarder goroutine'ni to'xtatish
				broker.Unsubscribe(msg.Topic, id)
				delete(subscriptions, msg.Topic)
				send <- map[string]string{
					"type":  "unsubscribed",
					"topic": msg.Topic,
				}

			case "publish":
				data, _ := json.Marshal(map[string]interface{}{
					"from": id,
					"data": msg.Data,
					"ts":   time.Now().Format(time.RFC3339),
				})
				n := broker.Publish(msg.Topic, data)
				send <- map[string]interface{}{
					"type":       "published",
					"topic":      msg.Topic,
					"recipients": n,
				}

			case "stats":
				send <- map[string]interface{}{
					"type":  "stats",
					"stats": broker.Stats(),
				}
			}
		}
	}()

	<-errc
	close(send)
}

func main() {
	http.HandleFunc("/ws/fanout", handleFanout)
	http.HandleFunc("/", serveHTML)
	log.Println("Fanout server: http://localhost:8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

---

## 🔍 3. Kodni Tahlil qilish

### Snapshot pattern — lock qisqa ushlanadi:

```go
func (h *Hub) Broadcast(msg Message) {
    // 1. Lock olib — tez snapshot
    h.mu.RLock()
    clients := make([]*Client, 0, len(h.clients))
    for _, c := range h.clients {
        clients = append(clients, c)
    }
    h.mu.RUnlock()
    // Lock darhol qo'yildi!

    // 2. Lock'siz yuborish (sekin bo'lishi mumkin)
    for _, c := range clients {
        c.Send(msg)
    }
}
```
> Agar lock bilan yuborsak — broadcast davomida register/unregister kutadi. Snapshot bilan — lock minimal vaqt ushlanadi.

### Sharded Hub — hash by client ID:

```go
func (sh *ShardedHub) shard(clientID string) *Hub {
    h := fnv.New32a()
    h.Write([]byte(clientID))
    return sh.shards[h.Sum32()&uint32(sh.n-1)]
    // & (n-1) = fast modulo (n = power of 2)
}
```
> FNV hash — tez, distributed. `& (n-1)` — 2 ning kuchi bo'lganda `%` dan 2x tez. 16 shard → lock contention 16x kamayadi.

### Fanout forwarder goroutine:

```go
go func(topic string, ch <-chan []byte) {
    for {
        select {
        case data, ok := <-ch:
            if !ok { return } // Topic channel yopildi
            send <- formatted_msg
        case <-topicCtx.Done():
            return // Unsubscribe yoki context cancel
        }
    }
}(msg.Topic, ch)
```
> Har topic subscription uchun bitta forwarder goroutine. `topicCtx.Cancel()` → bu goroutine to'xtaydi. Connection yopilganda barcha topic cancel'lar chaqiriladi → hamma forwarder to'xtaydi.

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: Broadcast paytida lock ushlab turish
```go
// XATO — broadcast davomida lock ushlanadi
// Yangi client register qila olmaydi!
h.mu.Lock()
for _, c := range h.clients {
    c.Send(msg) // Har biri 10ms kutishi mumkin → jami N×10ms lock!
}
h.mu.Unlock()

// TO'G'RI — snapshot olib lock qo'yish
h.mu.RLock()
snapshot := make([]*Client, 0, len(h.clients))
for _, c := range h.clients { snapshot = append(snapshot, c) }
h.mu.RUnlock()
for _, c := range snapshot { c.Send(msg) }
```

### Xato 2: Room'dan chiqmasdan conn yopilishi
```go
// XATO — conn yopildi, lekin room'dan o'chirilmadi
// Room hali ham bu clientga xabar yuborishga urinadi
func handleWS(w http.ResponseWriter, r *http.Request) {
    conn, _ := websocket.Accept(w, r, nil)
    defer conn.CloseNow()
    room.addClient(client)
    // defer room.removeClient(client.id) — UNUTILDI!
    serve(conn)
}

// TO'G'RI
defer func() {
    room.removeClient(client.id)
    conn.CloseNow()
}()
```

### Xato 3: Fanout'da slow subscriber hammani bloklaydi
```go
// XATO — slow subscriber → Publish blocks
for _, ch := range subscribers {
    ch <- data // slow subscriber → bu blocks!
}

// TO'G'RI — non-blocking publish
for _, ch := range subscribers {
    select {
    case ch <- data:
    default: // Slow → skip
    }
}
```

### Xato 4: Xona tarixini himoyasiz qilish
```go
// XATO — history slice'ga to'g'ridan-to'g'ri qo'shish
// Ko'p goroutine bir vaqtda yozsa — panic!
room.history = append(room.history, msg)

// TO'G'RI — mutex bilan himoya
func (r *Room) addHistory(msg ChatMsg) {
    r.mu.Lock()
    defer r.mu.Unlock()
    r.history = append(r.history, msg)
    if len(r.history) > r.maxHistory {
        r.history = r.history[1:]
    }
}
```

### Xato 5: Double-check locking yo'q
```go
// XATO — race condition: ikki goroutine bir vaqtda room yaratishi mumkin
func (rm *RoomManager) getOrCreate(id string) *Room {
    rm.mu.RLock()
    r, ok := rm.rooms[id]
    rm.mu.RUnlock()
    if !ok {
        r = NewRoom(id)
        rm.mu.Lock()
        rm.rooms[id] = r // Ikkinchi goroutine ham bu yerga keldi!
        rm.mu.Unlock()
    }
    return r
}

// TO'G'RI — double-check
func (rm *RoomManager) getOrCreate(id string) *Room {
    rm.mu.RLock()
    r, ok := rm.rooms[id]
    rm.mu.RUnlock()
    if ok { return r }

    rm.mu.Lock()
    defer rm.mu.Unlock()
    if r, ok = rm.rooms[id]; ok { return r } // Double-check!
    r = NewRoom(id)
    rm.rooms[id] = r
    return r
}
```

---

## 🧪 5. Mashqlar (Tasks)

**Mashq 1 — Oson:**
Room-based chat'ni ishga tushiring. 3 ta brauzer tab'ida 3 xil username bilan ulaning. "general" xonasida gaplashing. Bir browser tab'ini yobing va "leave" notification'ni kuzating.

**Mashq 2 — O'rta:**
`Room` ga `topic` (mavzu) field qo'shing. Room yaratilganda topic beriladi. Client xonaga qo'shilganda xona haqida ma'lumot oladi:
```json
{"type": "room_info", "id": "general", "topic": "General Chat", "count": 5}
```

**Mashq 3 — O'rta:**
`ShardedHub` ga `BroadcastToShard(shardIndex, msg)` qo'shing — faqat bitta shard'dagi clientlarga yuborish. Qaysi holatlarda bu foydali?

**Mashq 4 — Qiyin:**
Fanout broker'ga **wildcards** qo'shing:
```
Subscribe("sports.*")  → "sports.football", "sports.tennis" ham keladi
Subscribe("*.breaking") → "news.breaking", "sports.breaking" ham keladi
```

**Mashq 5 — Qiyin:**
Room'ga **moderator** tizimi qo'shing:
- Har xonaning bitta moderatori bor (birinchi kirgan)
- Moderator boshqa userlarni `kick` qila oladi
- Kick bo'lgan user 60 soniya xonaga kira olmaydi (`ban map` bilan)

---

## 🚀 6. Mini Project: Real-Time Auction System

**Vazifa:** Real-time kimoshdi savdosi — ko'p kishi bir vaqtda narx takliflarini yuboradi.

```
[Bidder A: $100] ──►
[Bidder B: $150] ──► [Auction Room] ──► Barcha bidder'larga broadcast
[Bidder C: $200] ──►
                          │
                    [Auction Timer]
                    60 sekund countdown
                    (har sekund broadcast)
```

```go
// auction/main.go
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

type BidMsg struct {
	Type    string  `json:"type"`    // "bid", "join", "status"
	Amount  float64 `json:"amount"`
	Bidder  string  `json:"bidder"`
	Message string  `json:"message"`
}

type AuctionState struct {
	mu          sync.RWMutex
	ItemID      string   `json:"item_id"`
	ItemName    string   `json:"item_name"`
	StartPrice  float64  `json:"start_price"`
	CurrentBid  float64  `json:"current_bid"`
	CurrentWinner string `json:"current_winner"`
	BidCount    int      `json:"bid_count"`
	TimeLeft    int      `json:"time_left"`
	Active      bool     `json:"active"`
	Bids        []BidMsg `json:"recent_bids"`
}

func (a *AuctionState) placeBid(bidder string, amount float64) (bool, string) {
	a.mu.Lock()
	defer a.mu.Unlock()

	if !a.Active {
		return false, "Auction ended"
	}
	if amount <= a.CurrentBid {
		return false, fmt.Sprintf("Bid must be > $%.2f", a.CurrentBid)
	}

	a.CurrentBid = amount
	a.CurrentWinner = bidder
	a.BidCount++

	bid := BidMsg{
		Type:    "bid",
		Amount:  amount,
		Bidder:  bidder,
		Message: fmt.Sprintf("%s bid $%.2f", bidder, amount),
	}
	a.Bids = append(a.Bids, bid)
	if len(a.Bids) > 10 {
		a.Bids = a.Bids[1:]
	}
	return true, ""
}

type AuctionRoom struct {
	mu      sync.RWMutex
	bidders map[string]chan BidMsg
	state   *AuctionState
}

func NewAuctionRoom(item string, startPrice float64, duration int) *AuctionRoom {
	room := &AuctionRoom{
		bidders: make(map[string]chan BidMsg),
		state: &AuctionState{
			ItemID:     fmt.Sprintf("item-%d", time.Now().Unix()),
			ItemName:   item,
			StartPrice: startPrice,
			CurrentBid: startPrice,
			TimeLeft:   duration,
			Active:     true,
		},
	}
	go room.timer(duration)
	return room
}

func (ar *AuctionRoom) timer(seconds int) {
	ticker := time.NewTicker(time.Second)
	defer ticker.Stop()

	for ar.state.TimeLeft > 0 {
		<-ticker.C
		ar.state.mu.Lock()
		ar.state.TimeLeft--
		timeLeft := ar.state.TimeLeft
		ar.state.mu.Unlock()

		ar.broadcast(BidMsg{
			Type:    "timer",
			Message: fmt.Sprintf("%d seconds left", timeLeft),
		})
	}

	ar.state.mu.Lock()
	ar.state.Active = false
	winner := ar.state.CurrentWinner
	amount := ar.state.CurrentBid
	ar.state.mu.Unlock()

	ar.broadcast(BidMsg{
		Type:    "ended",
		Bidder:  winner,
		Amount:  amount,
		Message: fmt.Sprintf("Auction ended! Winner: %s with $%.2f", winner, amount),
	})
}

func (ar *AuctionRoom) addBidder(id string) chan BidMsg {
	ch := make(chan BidMsg, 32)
	ar.mu.Lock()
	ar.bidders[id] = ch
	ar.mu.Unlock()
	return ch
}

func (ar *AuctionRoom) removeBidder(id string) {
	ar.mu.Lock()
	delete(ar.bidders, id)
	ar.mu.Unlock()
}

func (ar *AuctionRoom) broadcast(msg BidMsg) {
	ar.mu.RLock()
	chs := make([]chan BidMsg, 0, len(ar.bidders))
	for _, ch := range ar.bidders {
		chs = append(chs, ch)
	}
	ar.mu.RUnlock()

	for _, ch := range chs {
		select {
		case ch <- msg:
		default:
		}
	}
}

var (
	auction     = NewAuctionRoom("Vintage Watch", 100.0, 120)
	bidderCount atomic.Int64
)

func handleAuction(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.CloseNow()

	bidderID := fmt.Sprintf("bidder-%03d", bidderCount.Add(1))
	ch := auction.addBidder(bidderID)
	defer auction.removeBidder(bidderID)

	ctx, cancel := context.WithTimeout(r.Context(), 10*time.Minute)
	defer cancel()

	errc := make(chan error, 2)

	// WritePump
	go func() {
		// Dastlabki holat
		auction.state.mu.RLock()
		stateCopy := *auction.state
		auction.state.mu.RUnlock()
		wsjson.Write(ctx, conn, stateCopy)

		for {
			select {
			case msg, ok := <-ch:
				if !ok {
					errc <- nil
					return
				}
				writeCtx, wcancel := context.WithTimeout(ctx, 5*time.Second)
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

	// ReadPump
	go func() {
		for {
			var msg BidMsg
			if err := wsjson.Read(ctx, conn, &msg); err != nil {
				errc <- err
				return
			}

			if msg.Type == "bid" {
				ok, reason := auction.state.placeBid(bidderID, msg.Amount)
				if ok {
					auction.broadcast(BidMsg{
						Type:    "new_bid",
						Bidder:  bidderID,
						Amount:  msg.Amount,
						Message: fmt.Sprintf("New bid: $%.2f by %s", msg.Amount, bidderID),
					})
				} else {
					// Faqat shu clientga xato
					select {
					case ch <- BidMsg{
						Type:    "bid_rejected",
						Message: reason,
					}:
					default:
					}
				}
			}
		}
	}()

	<-errc
}

func main() {
	http.HandleFunc("/ws/auction", handleAuction)
	http.HandleFunc("/", serveHTML)
	log.Println("Auction server: http://localhost:8080")
	log.Fatal(http.ListenAndServe(":8080", nil))
}
```

---

---

# 🔁 Prompt 2 — Senior Engineer Tahlili

## 🏭 Production-Ready Yaxshilanishlar

```go
// 1. Hub metrics (Prometheus)
var (
    hubActiveClients = promauto.NewGauge(prometheus.GaugeOpts{
        Name: "ws_hub_active_clients",
        Help: "Number of active WebSocket clients",
    })
    hubBroadcastDuration = promauto.NewHistogram(prometheus.HistogramOpts{
        Name:    "ws_hub_broadcast_duration_seconds",
        Buckets: prometheus.DefBuckets,
    })
    hubDroppedMessages = promauto.NewCounter(prometheus.CounterOpts{
        Name: "ws_hub_dropped_messages_total",
    })
)

func (h *Hub) Broadcast(msg Message) {
    timer := prometheus.NewTimer(hubBroadcastDuration)
    defer timer.ObserveDuration()
    // ... broadcast logic
}

// 2. Broadcast batching — bir vaqtda ko'p xabar bo'lsa
type BatchBroadcaster struct {
    hub     *Hub
    queue   chan Message
    maxBatch int
    maxWait  time.Duration
}

func (bb *BatchBroadcaster) run(ctx context.Context) {
    batch := make([]Message, 0, bb.maxBatch)
    timer := time.NewTimer(bb.maxWait)

    for {
        select {
        case msg := <-bb.queue:
            batch = append(batch, msg)
            if len(batch) >= bb.maxBatch {
                bb.flushBatch(batch)
                batch = batch[:0]
                timer.Reset(bb.maxWait)
            }
        case <-timer.C:
            if len(batch) > 0 {
                bb.flushBatch(batch)
                batch = batch[:0]
            }
            timer.Reset(bb.maxWait)
        case <-ctx.Done():
            return
        }
    }
}

// 3. Dead client cleanup
func (h *Hub) CleanupDead() {
    h.mu.Lock()
    defer h.mu.Unlock()
    for id, c := range h.clients {
        if c.closed {
            delete(h.clients, id)
        }
    }
}
```

---

## 🔬 Internal Flow — Broadcast Yo'li (10k Clients)

```
1. Xabar keldi: producer.Publish(msg)

2. Hub.Broadcast(msg):
   RLock → snapshot (10k pointer) → RUnlock
   Snapshot: ~80 KB (10k × 8 bytes pointer)
   Time: ~10μs

3. 10k Client.Send() loop:
   Har biri: mutex lock + channel push
   Non-blocking: ~100ns per client
   10k × 100ns = 1ms total

4. 10k WritePump goroutine uyg'onadi:
   Go scheduler: epoll event → goroutine wake
   Parallel execution: GOMAXPROCS=8 → 8 ta bir vaqtda

5. Har WritePump:
   context.WithTimeout(10s) → wsjson.Write()
   JSON marshal → frame encode → TCP send
   Per client: ~100μs (local network)

6. Jami broadcast latency:
   snapshot: 10μs + send to channel: 1ms + write: 100μs
   = ~1.1ms (ideal sharoitda)

Bottleneck:
   10k goroutine wake → scheduler load
   TCP send → network stack → kernel buffer
```

---

## 💣 100,000 Concurrent Connection'da Nima Sinadi?

### Broadcast O(n) muammosi:

```
100k clients, sekundiga 10 broadcast:
= 1M Client.Send() per second

Har Send():
- sync.Mutex Lock/Unlock: ~50ns
- Channel push: ~50ns
- Total: ~100ns

1M × 100ns = 100ms CPU/second

Bu 1 CPU core'ning 10% — yaxshi!

Lekin:
- Snapshot: 100k × 8 bytes = 800 KB per broadcast
- 10 broadcast/sec → 8 MB/s allocation
- GC pressure: stop-the-world pause oshadi
```

### Sharded Hub qancha yordam beradi?

```
16 shard'li Hub:

Register/Unregister:
  1 Hub: 1 lock per op
  16 shard: 1 lock per op (to'g'ri shard'da)
  ✅ 16x kamroq contention

Broadcast:
  1 Hub: 1 RLock + N sends
  16 shard: 16 RLock + N/16 sends per shard + parallel
  ✅ Lock time 16x qisqa
  ✅ Parallel execution (16 goroutine)

SendTo:
  1 Hub: O(1) lookup
  16 shard: O(1) lookup (hash → shard → map)
  ✅ Bir xil tezlik

Memory:
  1 Hub: 1 map
  16 shard: 16 map → ~16x overhead (metadata)
  ⚠️ Minimal
```

### Room scaling muammosi:

```
1M room × 10 member = 10M connections

Hub per room:
  1M Hub struct × 500 bytes = 500 MB
  1M sync.RWMutex × 24 bytes = 24 MB
  Acceptable!

Lekin:
  1M room, har 10 sekund broadcast →
  100k broadcast/second → 100k goroutine spawn/second
  → GC nightmare

Yechim: Room'larni "lazy" yaratish va GC qilish
  Empty room → delete after 5 min
  Background cleaner goroutine
```

---

## 🏗️ Harder Real-World Project: Collaborative Whiteboard

**Vazifa:** Ko'p kishi bir vaqtda rasm chizadi. Har chiziq real-time boshqalarga ko'rinadi.

```
[User A draws line] ──► [Whiteboard Room] ──► [All users see line]
[User B draws circle] ──► [Whiteboard Room] ──► [All users see circle]

State sync:
  - Yangi user qo'shilsa → butun canvas state oladi
  - Delta sync: faqat o'zgargan qismlar
  - Undo/Redo: operation log
  - Conflict resolution: last-write-wins
```

**Data structure:**

```go
type DrawOperation struct {
    ID        string    `json:"id"`
    Type      string    `json:"type"`   // "line", "circle", "text", "erase"
    UserID    string    `json:"user_id"`
    Points    []Point   `json:"points"`
    Color     string    `json:"color"`
    Thickness float32   `json:"thickness"`
    Timestamp int64     `json:"timestamp"`
    Undone    bool      `json:"undone"`
}

// Canvas state: ordered operation log
// New user: replay all non-undone operations
// Real-time: broadcast each new operation
// Undo: mark operation as undone + broadcast undo event
```

Bu loyihani Lesson 10-12 dan keyin to'liq qurasiz.

---

## 🧠 Senior Insight

### Productionda qayerda ishlatiladi?

**Slack Channels:** Har channel — bitta Room. Slack'da bir kanal maksimal 1M+ member bo'lishi mumkin. Ular sharded hub'dan foydalanadi + Redis Pub/Sub (keyingi darsda). Bitta server node 50k+ connection ko'tara olmaydi — Redis orqali tarqatiladi.

**Twitch Chat:** Har stream — bitta Room. Popular stream'larda 100k+ viewer bir vaqtda chat yozadi. Ular fan-out pattern ishlatadi: bitta "ingestion" server → Redis → ko'p "delivery" server → clientlar.

### Katta systemlarda eng ko'p uchraydigan xatolar:

```
1. Room'da history limitini qo'ymaslik:
   → Populyar room 1M xabar to'playdi
   → Yangi user qo'shilsa → 1M xabar yuboriladi → timeout
   → Yechim: maxHistory = 50-100, pagination API orqali

2. Broadcast'da dead client:
   → Client uzildi, lekin hub'dan o'chirilmadi
   → Broadcast har safar dead client'ga urinadi
   → WritePump error → eventually cleanup
   → Yechim: explicit cleanup + periodic dead client scan

3. Private message'da user lookup:
   → Global allClients map → O(1) lookup — yaxshi
   → Lekin 100k user → map 800KB+ RAM
   → Yechim: Redis hash (distributed lookup)

4. Room join storm:
   → Server restart → 10k user bir vaqtda reconnect
   → Hammasi "general" room'ga join qiladi
   → 10k join notification broadcast → 10k × 10k = 100M sends!
   → Yechim: join notification throttling
              Exponential backoff reconnect
              "silent join" option

5. Fanout'da hot topic:
   → Bir topic'ga 50k subscriber
   → Publish → 50k channel push
   → Yechim: tiered fan-out
     Level 1: 100 "super-subscriber" server
     Level 2: har server o'z clientlariga deliver qiladi
```

### Oltin qoida:
> **"Broadcast — bu megafon. Megafon 10 kishiga mos, 10,000 kishiga emas. Katta sistemalarda broadcast'ni minimal qilib, targeted message'larni maksimal qiling. Har xabar 'kimga kerak?' degan savoldan o'tishi kerak."**

---

*Keyingi dars: **Lesson 10 — Authentication va Authorization (JWT, Headers)**

*Davom etish uchun: **NEXT** yozing*
