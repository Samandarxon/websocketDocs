# 📘 Lesson 15: Horizontal Scaling va Redis Pub/Sub

> **Darajasi:** Senior / Architect
> **Mavzu:** Ko'p server instance'da WebSocket'larni sinxronlashtirish
> **Zarur bilimlar:** Lesson 1–14, Redis asoslari, Docker

---

## 🧠 1. Tushuncha (Concept)

### Horizontal Scaling muammosi (Горизонтальное масштабирование / Horizontal Scaling)

Bitta server 100k ulanish boshqara oladi. Lekin 1M ulanish kerak bo'lsa?

```
BITTA SERVER (Вертикальное / Vertical Scaling):
  CPU: 64 core, RAM: 256GB
  Max: ~500k WebSocket
  Muammo: ↑ narx, ↑ single point of failure

KO'P SERVER (Горизонтальное / Horizontal Scaling):
  Server 1: 100k client
  Server 2: 100k client
  Server 3: 100k client
  ...
  Server N: 100k client
  = N × 100k client ← cheksiz kengayish!
```

**Asosiy muammo:** Alice (Server 1'da) Bob'ga (Server 2'da) xabar yubormoqchi:

```
❌ MUAMMO:

Client Alice ──► Server 1 (Hub 1: {alice, charlie})
                     │
                     │ "Bob'ga yubor"
                     │
                     ▼
              Hub 1'da Bob yo'q!
              Hub 2'da Bob bor!
              Lekin Server 1, Server 2'ni bilmaydi!

✅ YECHIM — Message Broker (Брокер сообщений / Message Broker):

Client Alice ──► Server 1 ──► Redis Pub/Sub ──► Server 2 ──► Client Bob
                                    │
                               Server 3 (subscribe)
                               Server 4 (subscribe)
                               ...
```

---

### Redis Pub/Sub qanday ishlaydi?

```
PUBLISH/SUBSCRIBE PATTERN:

Publisher (Издатель / Publisher):
  PUBLISH channel message
  → Redis barcha subscriberlarga yuboradi

Subscriber (Подписчик / Subscriber):
  SUBSCRIBE channel
  → Redis'dan real-time xabarlar oladi

┌────────────────────────────────────────────────┐
│                  REDIS SERVER                  │
│                                                │
│  channel: "room:general"                       │
│  ┌──────────────────────────────────────────┐  │
│  │  Subscribers: [Server1, Server2, Server3]│  │
│  └──────────────────────────────────────────┘  │
│                                                │
│  PUBLISH room:general "Hello!" →              │
│    Server1 oladi ✓                             │
│    Server2 oladi ✓                             │
│    Server3 oladi ✓                             │
└────────────────────────────────────────────────┘
```

---

### Arxitektura variantlari

```
┌─────────────────────────────────────────────────────────────┐
│             ARXITEKTURA VARIANTLARI                         │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  VARIANT 1: Redis Pub/Sub (Ред ПубСаб / Redis PubSub)       │
│  ─────────────────────────────────────────────────────────  │
│  Pros: Oddiy, tez, real-time                                │
│  Cons: At-most-once (xabar yo'qolishi mumkin)               │
│        Redis restart → barcha xabarlar yo'qoladi            │
│  Ishlatish: Chat, live notifications                        │
│                                                             │
│  VARIANT 2: Redis Streams (Потоки / Streams)                │
│  ─────────────────────────────────────────────────────────  │
│  Pros: Persistent, consumer groups, replay                  │
│  Cons: Biroz murakkabroq                                    │
│  Ishlatish: Audit log, event sourcing                       │
│                                                             │
│  VARIANT 3: Kafka (Кафка / Kafka)                           │
│  ─────────────────────────────────────────────────────────  │
│  Pros: Million+ msg/s, durable, replay, partitions          │
│  Cons: Murakkab setup, latency biroz yuqori (ms)            │
│  Ishlatish: High-throughput, event streaming                │
│                                                             │
│  VARIANT 4: NATS (НАТ / NATS)                               │
│  ─────────────────────────────────────────────────────────  │
│  Pros: Ultra-fast (Go'da yozilgan), oddiy                   │
│  Cons: At-most-once (basic), JetStream bilan at-least-once  │
│  Ishlatish: Microservices, IoT                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

### Sticky Session muammosi (Липкая сессия / Sticky Session)

```
MUAMMO — Load Balancer + WebSocket:

Client ──► Load Balancer ──► Server 1 (WebSocket ulangan)
           │
           Keyingi request ──► Server 2 (WebSocket yo'q!)
                                → 404!

YECHIM 1: Sticky Session (ip_hash):
  Bir xil IP → har doim bir xil server
  Muammo: IP o'zgarsa (mobile) → boshqa server

YECHIM 2: Cookie-based Sticky:
  SERVERID cookie → har doim bir xil server
  Muammo: Server o'chsa → client reconnect + boshqa server

YECHIM 3: Stateless + Redis (ENG YAXSHI):
  WebSocket state'ni serverda emas, Redis'da saqlash
  Har qanday server har qanday client'ga xizmat qila oladi
  Load balancer: round-robin (sticky kerak emas!)
```

---

### WebSocket Cluster arxitekturasi

```
                        ┌─────────────────────┐
                        │    LOAD BALANCER     │
                        │  (Nginx/HAProxy)     │
                        └──────────┬──────────┘
                                   │ Round-robin
              ┌────────────────────┼────────────────────┐
              ▼                    ▼                    ▼
     ┌────────────────┐  ┌────────────────┐  ┌────────────────┐
     │   WS Server 1  │  │   WS Server 2  │  │   WS Server 3  │
     │  {alice,dave}  │  │  {bob,eve}     │  │  {charlie,frank}│
     └───────┬────────┘  └───────┬────────┘  └───────┬────────┘
             │                   │                   │
             └───────────────────┼───────────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │      REDIS CLUSTER       │
                    │   Pub/Sub + State Store  │
                    └─────────────────────────┘

Alice (Server1) → Bob'ga xabar:
1. Server1: Redis PUBLISH "user:bob" "Hello Bob!"
2. Redis → Server2'ga yuboradi (Bob u yerda)
3. Server2: Bob'ga WebSocket orqali yuboradi ✓
```

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### Loyiha strukturasi

```
cluster/
├── redis/
│   ├── pubsub.go       ← Redis Pub/Sub manager
│   └── presence.go     ← Foydalanuvchi qaysi serverda?
├── ws/
│   ├── cluster_hub.go  ← Cluster-aware Hub
│   ├── handler.go      ← WebSocket handler
│   └── conn.go         ← Client connection
├── docker-compose.yml  ← Redis + 3 server
└── main.go
```

---

### `docker-compose.yml`

```yaml
version: '3.8'

services:
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    command: redis-server --save "" --appendonly no
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5

  ws-server-1:
    build: .
    environment:
      - PORT=8081
      - SERVER_ID=server-1
      - REDIS_URL=redis:6379
    ports:
      - "8081:8081"
    depends_on:
      redis:
        condition: service_healthy

  ws-server-2:
    build: .
    environment:
      - PORT=8082
      - SERVER_ID=server-2
      - REDIS_URL=redis:6379
    ports:
      - "8082:8082"
    depends_on:
      redis:
        condition: service_healthy

  ws-server-3:
    build: .
    environment:
      - PORT=8083
      - SERVER_ID=server-3
      - REDIS_URL=redis:6379
    ports:
      - "8083:8083"
    depends_on:
      redis:
        condition: service_healthy

  nginx:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
    depends_on:
      - ws-server-1
      - ws-server-2
      - ws-server-3
```

---

### `nginx.conf` — WebSocket load balancing

```nginx
events {
    worker_connections 10000;
}

http {
    upstream websocket_servers {
        # Round-robin (Циклический / Round-robin)
        # Sticky session KERAK EMAS — Redis bilan stateless!
        server ws-server-1:8081;
        server ws-server-2:8082;
        server ws-server-3:8083;

        # Keepalive — upstream connection'larni qayta ishlatish
        keepalive 100;
    }

    server {
        listen 80;

        location /ws {
            proxy_pass http://websocket_servers;

            # WebSocket upgrade (Обновление / Upgrade)
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

            # Timeout sozlamalari
            proxy_read_timeout 3600s;   # 1 soat idle timeout
            proxy_send_timeout 3600s;
            proxy_connect_timeout 10s;
        }

        location /api {
            proxy_pass http://websocket_servers;
            proxy_set_header X-Real-IP $remote_addr;
        }
    }
}
```

---

### `redis/pubsub.go`

```go
package redis

import (
	"context"
	"encoding/json"
	"fmt"
	"log"
	"time"

	"github.com/redis/go-redis/v9"
)

// ClusterMessage — serverlar o'rtasida yuboriladi
// (Кластерное сообщение / Cluster Message)
type ClusterMessage struct {
	FromServer string          `json:"from_server"` // Yuboruvchi server ID
	ToUser     string          `json:"to_user"`     // "" = broadcast
	ToRoom     string          `json:"to_room"`     // "" = user direct
	Type       string          `json:"type"`        // Xabar turi
	Payload    json.RawMessage `json:"payload"`     // Asosiy ma'lumot
	SentAt     time.Time       `json:"sent_at"`
}

// Channel nomlari
const (
	// Barcha serverlar ushbu channel'ni tinglaydi
	GlobalChannel = "ws:global"

	// Xona channel'lari
	RoomChannelPrefix = "ws:room:"

	// Foydalanuvchi channel'lari (direct message)
	UserChannelPrefix = "ws:user:"
)

// PubSubManager — Redis Pub/Sub boshqaruvi
type PubSubManager struct {
	client    *redis.Client
	serverID  string
	handlers  map[string]func(*ClusterMessage)
	stopCh    chan struct{}
}

// NewPubSubManager — yangi Pub/Sub manager
func NewPubSubManager(redisURL, serverID string) (*PubSubManager, error) {
	opts, err := redis.ParseURL("redis://" + redisURL)
	if err != nil {
		return nil, fmt.Errorf("redis URL parse: %w", err)
	}

	client := redis.NewClient(opts)

	// Ulanishni tekshirish
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()

	if err := client.Ping(ctx).Err(); err != nil {
		return nil, fmt.Errorf("redis ping: %w", err)
	}

	return &PubSubManager{
		client:   client,
		serverID: serverID,
		handlers: make(map[string]func(*ClusterMessage)),
		stopCh:   make(chan struct{}),
	}, nil
}

// Subscribe — channel'ga obuna bo'ladi va handler'ni ro'yxatga oladi
func (pm *PubSubManager) Subscribe(ctx context.Context, handler func(*ClusterMessage), channels ...string) {
	pubsub := pm.client.Subscribe(ctx, channels...)

	go func() {
		defer pubsub.Close()

		ch := pubsub.Channel()
		for {
			select {
			case msg, ok := <-ch:
				if !ok {
					return
				}

				var clusterMsg ClusterMessage
				if err := json.Unmarshal([]byte(msg.Payload), &clusterMsg); err != nil {
					log.Printf("PubSub unmarshal error: %v", err)
					continue
				}

				// O'z serverimizdan kelgan xabarni o'tkazib yuborish
				// (echo oldini olish)
				if clusterMsg.FromServer == pm.serverID {
					continue
				}

				handler(&clusterMsg)

			case <-ctx.Done():
				return
			case <-pm.stopCh:
				return
			}
		}
	}()

	log.Printf("[%s] Subscribed to: %v", pm.serverID, channels)
}

// Publish — channel'ga xabar yuboradi
func (pm *PubSubManager) Publish(ctx context.Context, channel string, msg *ClusterMessage) error {
	msg.FromServer = pm.serverID
	msg.SentAt = time.Now()

	data, err := json.Marshal(msg)
	if err != nil {
		return fmt.Errorf("marshal: %w", err)
	}

	result := pm.client.Publish(ctx, channel, data)
	if result.Err() != nil {
		return fmt.Errorf("publish to %s: %w", channel, result.Err())
	}

	subscribers := result.Val()
	log.Printf("[%s] Published to %s → %d subscribers received",
		pm.serverID, channel, subscribers)

	return nil
}

// PublishToRoom — xonaga xabar yuboradi
func (pm *PubSubManager) PublishToRoom(ctx context.Context, roomID string, msg *ClusterMessage) error {
	return pm.Publish(ctx, RoomChannelPrefix+roomID, msg)
}

// PublishToUser — to'g'ridan-to'g'ri foydalanuvchiga
func (pm *PubSubManager) PublishToUser(ctx context.Context, userID string, msg *ClusterMessage) error {
	return pm.Publish(ctx, UserChannelPrefix+userID, msg)
}

// PublishGlobal — barcha serverlarga
func (pm *PubSubManager) PublishGlobal(ctx context.Context, msg *ClusterMessage) error {
	return pm.Publish(ctx, GlobalChannel, msg)
}

// Stop — Pub/Sub'ni to'xtatadi
func (pm *PubSubManager) Stop() {
	close(pm.stopCh)
	pm.client.Close()
}
```

---

### `redis/presence.go`

```go
package redis

import (
	"context"
	"fmt"
	"time"

	"github.com/redis/go-redis/v9"
)

// PresenceManager — foydalanuvchi qaysi serverda ekanini saqlaydi
// (Менеджер присутствия / Presence Manager)
type PresenceManager struct {
	client   *redis.Client
	serverID string
	ttl      time.Duration
}

func NewPresenceManager(client *redis.Client, serverID string) *PresenceManager {
	return &PresenceManager{
		client:   client,
		serverID: serverID,
		ttl:      5 * time.Minute, // Ulanish tugagandan keyin 5 daqiqa saqlanadi
	}
}

// presenceKey — Redis key
func presenceKey(userID string) string {
	return "presence:" + userID
}

// SetOnline — foydalanuvchi online qiladi
func (pm *PresenceManager) SetOnline(ctx context.Context, userID string) error {
	return pm.client.Set(ctx,
		presenceKey(userID),
		pm.serverID,
		pm.ttl,
	).Err()
}

// SetOffline — foydalanuvchi offline qiladi
func (pm *PresenceManager) SetOffline(ctx context.Context, userID string) error {
	return pm.client.Del(ctx, presenceKey(userID)).Err()
}

// GetServer — foydalanuvchi qaysi serverda ekanini qaytaradi
// "" = offline
func (pm *PresenceManager) GetServer(ctx context.Context, userID string) (string, error) {
	result, err := pm.client.Get(ctx, presenceKey(userID)).Result()
	if err == redis.Nil {
		return "", nil // Offline
	}
	return result, err
}

// IsOnline — foydalanuvchi online'mi?
func (pm *PresenceManager) IsOnline(ctx context.Context, userID string) (bool, error) {
	server, err := pm.GetServer(ctx, userID)
	return server != "", err
}

// Heartbeat — TTL'ni yangilash (ulanish davomida)
func (pm *PresenceManager) Heartbeat(ctx context.Context, userID string) error {
	return pm.client.Expire(ctx, presenceKey(userID), pm.ttl).Err()
}

// SetRoomMember — xona a'zoligini saqlash
func (pm *PresenceManager) SetRoomMember(ctx context.Context, roomID, userID string) error {
	key := fmt.Sprintf("room:%s:members", roomID)
	return pm.client.SAdd(ctx, key, userID).Err()
}

// RemoveRoomMember — xona a'zoligini o'chirish
func (pm *PresenceManager) RemoveRoomMember(ctx context.Context, roomID, userID string) error {
	key := fmt.Sprintf("room:%s:members", roomID)
	return pm.client.SRem(ctx, key, userID).Err()
}

// GetRoomMembers — xona a'zolari ro'yxati
func (pm *PresenceManager) GetRoomMembers(ctx context.Context, roomID string) ([]string, error) {
	key := fmt.Sprintf("room:%s:members", roomID)
	return pm.client.SMembers(ctx, key).Result()
}

// GetOnlineCount — online foydalanuvchilar soni (haqiqiy vaqtda)
func (pm *PresenceManager) GetOnlineCount(ctx context.Context) (int64, error) {
	// "presence:*" pattern bilan barcha keylarni sanash
	var count int64
	iter := pm.client.Scan(ctx, 0, "presence:*", 0).Iterator()
	for iter.Next(ctx) {
		count++
	}
	return count, iter.Err()
}
```

---

### `ws/cluster_hub.go`

```go
package ws

import (
	"context"
	"encoding/json"
	"log"
	"sync"
	"time"

	rdb "yourapp/redis"
)

// ClusterHub — Redis Pub/Sub bilan sinxronlashgan Hub
// (Кластерный концентратор / Cluster Hub)
type ClusterHub struct {
	serverID string

	// Lokal clientlar (bu serverda ulangan)
	mu      sync.RWMutex
	clients map[string]*Client // userID → Client

	// Redis
	pubsub   *rdb.PubSubManager
	presence *rdb.PresenceManager

	// Xonalar (room subscriptions)
	roomsMu sync.RWMutex
	rooms   map[string]map[string]*Client // roomID → userID → Client

	ctx    context.Context
	cancel context.CancelFunc
}

func NewClusterHub(serverID string, pubsub *rdb.PubSubManager, presence *rdb.PresenceManager) *ClusterHub {
	ctx, cancel := context.WithCancel(context.Background())
	hub := &ClusterHub{
		serverID: serverID,
		clients:  make(map[string]*Client),
		rooms:    make(map[string]map[string]*Client),
		pubsub:   pubsub,
		presence: presence,
		ctx:      ctx,
		cancel:   cancel,
	}

	// Redis'dan kelgan xabarlarni tinglash
	hub.subscribeToRedis()

	return hub
}

// subscribeToRedis — Redis channel'larini tinglash
func (h *ClusterHub) subscribeToRedis() {
	// 1. Global channel — barcha serverlarga
	h.pubsub.Subscribe(h.ctx, h.handleClusterMessage, rdb.GlobalChannel)

	// 2. Ushbu serverga tegishli user channel'lar qo'shilganda subscribe bo'linadi
	// (Register() da dinamik subscribe)
}

// handleClusterMessage — Redis'dan kelgan xabarni qayta ishlash
func (h *ClusterHub) handleClusterMessage(msg *rdb.ClusterMessage) {
	switch msg.Type {
	case "room_message":
		// Lokal xona a'zolariga yuborish
		h.deliverToLocalRoom(msg.ToRoom, msg)

	case "user_message":
		// Lokal foydalanuvchiga yuborish
		h.deliverToLocalUser(msg.ToUser, msg)

	case "broadcast":
		// Barcha lokal clientlarga yuborish
		h.deliverToAll(msg)

	case "user_joined":
		// Xonaga yangi foydalanuvchi qo'shildi xabari
		h.deliverToLocalRoom(msg.ToRoom, msg)

	case "user_left":
		// Foydalanuvchi xonadan chiqdi xabari
		h.deliverToLocalRoom(msg.ToRoom, msg)

	default:
		log.Printf("[%s] Unknown cluster message type: %s", h.serverID, msg.Type)
	}
}

// Register — yangi client qo'shish
func (h *ClusterHub) Register(c *Client) {
	h.mu.Lock()
	h.clients[c.UserID] = c
	h.mu.Unlock()

	// Redis'da presence saqlash
	if err := h.presence.SetOnline(h.ctx, c.UserID); err != nil {
		log.Printf("Presence set error: %v", err)
	}

	// Ushbu user uchun alohida channel'ga subscribe bo'lish
	userChannel := rdb.UserChannelPrefix + c.UserID
	h.pubsub.Subscribe(h.ctx, h.handleClusterMessage, userChannel)

	log.Printf("[%s] User %s registered | Total local: %d",
		h.serverID, c.UserID, h.localCount())
}

// Unregister — client'ni o'chirish
func (h *ClusterHub) Unregister(c *Client) {
	h.mu.Lock()
	delete(h.clients, c.UserID)
	h.mu.Unlock()

	// Barcha xonalardan chiqarish
	h.roomsMu.Lock()
	for roomID, room := range h.rooms {
		if _, ok := room[c.UserID]; ok {
			delete(room, c.UserID)
			if len(room) == 0 {
				delete(h.rooms, roomID)
			}
			// Xonaga xabar yuborish
			go h.NotifyRoomUserLeft(roomID, c.UserID)
		}
	}
	h.roomsMu.Unlock()

	// Presence o'chirish
	if err := h.presence.SetOffline(h.ctx, c.UserID); err != nil {
		log.Printf("Presence delete error: %v", err)
	}

	log.Printf("[%s] User %s unregistered | Total local: %d",
		h.serverID, c.UserID, h.localCount())
}

// JoinRoom — foydalanuvchini xonaga qo'shish
func (h *ClusterHub) JoinRoom(c *Client, roomID string) error {
	// Lokal
	h.roomsMu.Lock()
	if _, ok := h.rooms[roomID]; !ok {
		h.rooms[roomID] = make(map[string]*Client)
	}
	h.rooms[roomID][c.UserID] = c
	h.roomsMu.Unlock()

	// Redis'da member saqlash
	if err := h.presence.SetRoomMember(h.ctx, roomID, c.UserID); err != nil {
		return err
	}

	// Xona channel'iga subscribe
	roomChannel := rdb.RoomChannelPrefix + roomID
	h.pubsub.Subscribe(h.ctx, h.handleClusterMessage, roomChannel)

	// Boshqa serverlarga xabar
	return h.pubsub.PublishToRoom(h.ctx, roomID, &rdb.ClusterMessage{
		ToRoom:  roomID,
		ToUser:  "",
		Type:    "user_joined",
		Payload: jsonMarshal(map[string]string{"user_id": c.UserID, "username": c.Username}),
	})
}

// SendToUser — foydalanuvchiga xabar yuborish (istalgan serverda bo'lsin)
func (h *ClusterHub) SendToUser(ctx context.Context, toUserID string, msgType string, payload interface{}) error {
	// 1. Lokal tekshirish (tez yo'l)
	h.mu.RLock()
	localClient, isLocal := h.clients[toUserID]
	h.mu.RUnlock()

	if isLocal {
		// Lokal → to'g'ridan-to'g'ri yuborish
		return localClient.Send(msgType, payload)
	}

	// 2. Redis'da qaysi serverda ekanini tekshirish
	serverID, err := h.presence.GetServer(ctx, toUserID)
	if err != nil {
		return err
	}

	if serverID == "" {
		return fmt.Errorf("user %s is offline", toUserID)
	}

	// 3. Redis orqali yuborish (remote server)
	return h.pubsub.PublishToUser(ctx, toUserID, &rdb.ClusterMessage{
		ToUser:  toUserID,
		Type:    msgType,
		Payload: jsonMarshal(payload),
	})
}

// BroadcastToRoom — xonadagi barcha foydalanuvchilarga (barcha serverlarda)
func (h *ClusterHub) BroadcastToRoom(ctx context.Context, roomID, fromUserID, msgType string, payload interface{}) error {
	// 1. Lokal xona a'zolariga yuborish
	h.deliverToLocalRoom(roomID, &rdb.ClusterMessage{
		FromServer: h.serverID,
		ToRoom:     roomID,
		Type:       msgType,
		Payload:    jsonMarshal(payload),
	})

	// 2. Boshqa serverlarga Redis orqali yuborish
	return h.pubsub.PublishToRoom(ctx, roomID, &rdb.ClusterMessage{
		ToRoom:  roomID,
		Type:    msgType,
		Payload: jsonMarshal(map[string]interface{}{
			"from":    fromUserID,
			"payload": payload,
		}),
	})
}

// BroadcastGlobal — barcha serverlardagi barcha foydalanuvchilarga
func (h *ClusterHub) BroadcastGlobal(ctx context.Context, msgType string, payload interface{}) error {
	// Lokal
	h.deliverToAll(&rdb.ClusterMessage{
		Type:    msgType,
		Payload: jsonMarshal(payload),
	})

	// Remote
	return h.pubsub.PublishGlobal(ctx, &rdb.ClusterMessage{
		Type:    msgType,
		Payload: jsonMarshal(payload),
	})
}

// deliverToLocalRoom — faqat lokal xona a'zolariga
func (h *ClusterHub) deliverToLocalRoom(roomID string, msg *rdb.ClusterMessage) {
	h.roomsMu.RLock()
	room, ok := h.rooms[roomID]
	if !ok {
		h.roomsMu.RUnlock()
		return
	}
	// Snapshot
	clients := make([]*Client, 0, len(room))
	for _, c := range room {
		clients = append(clients, c)
	}
	h.roomsMu.RUnlock()

	outMsg := parseClusterMsg(msg)
	for _, c := range clients {
		c.Send(outMsg.Type, outMsg.Payload)
	}
}

// deliverToLocalUser — lokal foydalanuvchiga
func (h *ClusterHub) deliverToLocalUser(userID string, msg *rdb.ClusterMessage) {
	h.mu.RLock()
	c, ok := h.clients[userID]
	h.mu.RUnlock()

	if ok {
		var payload interface{}
		json.Unmarshal(msg.Payload, &payload)
		c.Send(msg.Type, payload)
	}
}

// deliverToAll — barcha lokal clientlarga
func (h *ClusterHub) deliverToAll(msg *rdb.ClusterMessage) {
	h.mu.RLock()
	clients := make([]*Client, 0, len(h.clients))
	for _, c := range h.clients {
		clients = append(clients, c)
	}
	h.mu.RUnlock()

	var payload interface{}
	json.Unmarshal(msg.Payload, &payload)
	for _, c := range clients {
		c.Send(msg.Type, payload)
	}
}

// NotifyRoomUserLeft — foydalanuvchi xonadan chiqdi
func (h *ClusterHub) NotifyRoomUserLeft(roomID, userID string) {
	h.pubsub.PublishToRoom(h.ctx, roomID, &rdb.ClusterMessage{
		ToRoom:  roomID,
		Type:    "user_left",
		Payload: jsonMarshal(map[string]string{"user_id": userID}),
	})
}

func (h *ClusterHub) localCount() int {
	h.mu.RLock()
	defer h.mu.RUnlock()
	return len(h.clients)
}

func (h *ClusterHub) Stats(ctx context.Context) map[string]interface{} {
	onlineCount, _ := h.presence.GetOnlineCount(ctx)
	return map[string]interface{}{
		"server_id":     h.serverID,
		"local_clients": h.localCount(),
		"total_online":  onlineCount, // Barcha serverlar
	}
}

// Yordamchi funksiyalar
func jsonMarshal(v interface{}) json.RawMessage {
	data, _ := json.Marshal(v)
	return data
}

type parsedMsg struct {
	Type    string
	Payload interface{}
}

func parseClusterMsg(msg *rdb.ClusterMessage) parsedMsg {
	var payload interface{}
	json.Unmarshal(msg.Payload, &payload)
	return parsedMsg{Type: msg.Type, Payload: payload}
}
```

---

### `ws/conn.go`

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
)

// Client — cluster-aware WebSocket ulanishi
type Client struct {
	UserID   string
	Username string
	conn     *websocket.Conn
	hub      *ClusterHub
	send     chan interface{}
	once     sync.Once
	ctx      context.Context
	cancel   context.CancelFunc
}

func NewClient(userID, username string, conn *websocket.Conn, hub *ClusterHub) *Client {
	ctx, cancel := context.WithCancel(context.Background())
	return &Client{
		UserID:   userID,
		Username: username,
		conn:     conn,
		hub:      hub,
		send:     make(chan interface{}, 64),
		ctx:      ctx,
		cancel:   cancel,
	}
}

func (c *Client) Send(msgType string, payload interface{}) error {
	msg := map[string]interface{}{
		"type":    msgType,
		"payload": payload,
		"ts":      time.Now().UnixMilli(),
	}
	select {
	case c.send <- msg:
		return nil
	default:
		return fmt.Errorf("send buffer full for user %s", c.UserID)
	}
}

func (c *Client) ReadPump() {
	defer func() {
		c.hub.Unregister(c)
		c.Close("read done")
	}()

	for {
		var msg struct {
			Type    string          `json:"type"`
			RoomID  string          `json:"room_id"`
			ToUser  string          `json:"to_user"`
			Payload json.RawMessage `json:"payload"`
		}

		if err := wsjson.Read(c.ctx, c.conn, &msg); err != nil {
			return
		}

		switch msg.Type {
		case "room_join":
			if err := c.hub.JoinRoom(c, msg.RoomID); err != nil {
				log.Printf("JoinRoom error: %v", err)
			}

		case "room_message":
			var payload interface{}
			json.Unmarshal(msg.Payload, &payload)
			c.hub.BroadcastToRoom(c.ctx, msg.RoomID, c.UserID, "room_message", map[string]interface{}{
				"from":    c.Username,
				"payload": payload,
			})

		case "direct_message":
			var payload interface{}
			json.Unmarshal(msg.Payload, &payload)
			if err := c.hub.SendToUser(c.ctx, msg.ToUser, "direct_message", map[string]interface{}{
				"from":    c.Username,
				"payload": payload,
			}); err != nil {
				c.Send("error", map[string]string{"message": err.Error()})
			}

		case "broadcast":
			var payload interface{}
			json.Unmarshal(msg.Payload, &payload)
			c.hub.BroadcastGlobal(c.ctx, "broadcast", map[string]interface{}{
				"from":    c.Username,
				"payload": payload,
			})
		}
	}
}

func (c *Client) WritePump() {
	defer c.Close("write done")

	for {
		select {
		case msg, ok := <-c.send:
			if !ok {
				return
			}
			writeCtx, cancel := context.WithTimeout(c.ctx, 10*time.Second)
			err := wsjson.Write(writeCtx, c.conn, msg)
			cancel()
			if err != nil {
				return
			}
		case <-c.ctx.Done():
			return
		}
	}
}

func (c *Client) Close(reason string) {
	c.once.Do(func() {
		c.cancel()
		c.conn.Close(websocket.StatusNormalClosure, reason)
	})
}
```

---

### `ws/handler.go`

```go
package ws

import (
	"encoding/json"
	"log"
	"net/http"

	"nhooyr.io/websocket"
)

// Handler — WebSocket so'rovlarini qabul qiladi
type Handler struct {
	hub *ClusterHub
}

func NewHandler(hub *ClusterHub) *Handler {
	return &Handler{hub: hub}
}

func (h *Handler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	// User ID va username (real loyihada JWT'dan)
	userID := r.URL.Query().Get("user_id")
	username := r.URL.Query().Get("username")

	if userID == "" || username == "" {
		http.Error(w, "user_id and username required", http.StatusBadRequest)
		return
	}

	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		OriginPatterns: []string{"*"},
	})
	if err != nil {
		log.Printf("Accept error: %v", err)
		return
	}

	client := NewClient(userID, username, conn, h.hub)
	h.hub.Register(client)

	// Welcome xabari
	client.Send("welcome", map[string]interface{}{
		"user_id":   userID,
		"username":  username,
		"server_id": h.hub.serverID,
		"message":   "Connected to " + h.hub.serverID,
	})

	go client.WritePump()
	client.ReadPump()
}

func (h *Handler) StatsHandler(w http.ResponseWriter, r *http.Request) {
	stats := h.hub.Stats(r.Context())
	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(stats)
}
```

---

### `main.go`

```go
package main

import (
	"context"
	"log"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/redis/go-redis/v9"
	rdb "yourapp/redis"
	"yourapp/ws"
)

func main() {
	serverID := getEnv("SERVER_ID", "server-1")
	port := getEnv("PORT", "8080")
	redisURL := getEnv("REDIS_URL", "localhost:6379")

	log.Printf("Starting %s on port %s", serverID, port)

	// Redis ulanish
	pubsub, err := rdb.NewPubSubManager(redisURL, serverID)
	if err != nil {
		log.Fatalf("Redis PubSub error: %v", err)
	}
	defer pubsub.Stop()

	// Presence manager (alohida Redis client)
	redisClient := redis.NewClient(&redis.Options{Addr: redisURL})
	presence := rdb.NewPresenceManager(redisClient, serverID)

	// Hub va Handler
	hub := ws.NewClusterHub(serverID, pubsub, presence)
	handler := ws.NewHandler(hub)

	mux := http.NewServeMux()
	mux.Handle("/ws", handler)
	mux.HandleFunc("/stats", handler.StatsHandler)
	mux.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(http.StatusOK)
		w.Write([]byte("ok"))
	})

	srv := &http.Server{
		Addr:         ":" + port,
		Handler:      mux,
		ReadTimeout:  15 * time.Second,
		WriteTimeout: 15 * time.Second,
	}

	// Graceful shutdown
	go func() {
		quit := make(chan os.Signal, 1)
		signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
		<-quit

		log.Printf("[%s] Shutting down...", serverID)
		ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
		defer cancel()
		srv.Shutdown(ctx)
	}()

	log.Printf("[%s] Ready on :%s", serverID, port)
	if err := srv.ListenAndServe(); err != http.ErrServerClosed {
		log.Fatal(err)
	}
}

func getEnv(key, defaultVal string) string {
	if val := os.Getenv(key); val != "" {
		return val
	}
	return defaultVal
}
```

---

### Test — Cluster ishlashini tekshirish

```html
<!DOCTYPE html>
<html>
<head>
<title>Cluster Chat Test</title>
<style>
body{font-family:monospace;background:#0a0a1a;color:#e0e0e0;padding:20px;}
.card{background:#1a1a2e;border:1px solid #333;padding:15px;margin:10px 0;border-radius:8px;}
button{background:#1a3a1a;color:#00ff88;border:1px solid #00ff88;padding:8px 16px;border-radius:4px;cursor:pointer;margin:3px;}
input{background:#050510;color:#e0e0e0;border:1px solid #444;padding:8px;border-radius:4px;width:200px;}
#log{height:300px;overflow-y:auto;background:#050510;padding:10px;font-size:11px;}
.s1{color:#4af;} .s2{color:#4fa;} .s3{color:#fa4;} .sys{color:#888;}
</style>
</head>
<body>
<h1>🌐 Cluster Chat — 3 Server</h1>

<div class="card">
  <h3>Ulanishlar (turli serverlarga!)</h3>
  <input id="user1" value="alice"> <button onclick="connectTo(1, 8081, 'alice', 'Alice')">→ Server 1 (8081)</button><br><br>
  <input id="user2" value="bob"> <button onclick="connectTo(2, 8082, 'bob', 'Bob')">→ Server 2 (8082)</button><br><br>
  <input id="user3" value="charlie"> <button onclick="connectTo(3, 8083, 'charlie', 'Charlie')">→ Server 3 (8083)</button>
</div>

<div class="card">
  <h3>Amallar</h3>
  <button onclick="joinRoom('general')">Xonaga qo'shilish (general)</button>
  <button onclick="sendRoom()">Xonaga xabar</button>
  <button onclick="sendDirect('bob')">Bob'ga to'g'ridan (Server 2)</button>
  <button onclick="broadcastAll()">Hammaga broadcast</button>
</div>

<div class="card">
  <h3>Log <small>(rang = server)</small></h3>
  <div id="log"></div>
</div>

<script>
const ws = { 1: null, 2: null, 3: null };
const colors = { 1: 's1', 2: 's2', 3: 's3' };

function connectTo(num, port, userId, username) {
  ws[num] = new WebSocket(`ws://localhost:${port}/ws?user_id=${userId}&username=${username}`);
  ws[num].onopen = () => addLog(num, `Server ${num} (port ${port}) bilan ulandi`);
  ws[num].onmessage = (e) => {
    const msg = JSON.parse(e.data);
    addLog(num, `← [${msg.type}] ${JSON.stringify(msg.payload)}`);
  };
  ws[num].onclose = () => addLog(num, `Server ${num} uzildi`);
}

function joinRoom(roomId) {
  [1,2,3].forEach(n => {
    if (ws[n] && ws[n].readyState === WebSocket.OPEN) {
      ws[n].send(JSON.stringify({ type: 'room_join', room_id: roomId }));
      addLog(0, `${['','Alice','Bob','Charlie'][n]} → '${roomId}' xonasiga qo'shildi`);
    }
  });
}

function sendRoom() {
  if (ws[1] && ws[1].readyState === WebSocket.OPEN) {
    ws[1].send(JSON.stringify({
      type: 'room_message',
      room_id: 'general',
      payload: { text: 'Salom barcha! (Server 1 dan)' }
    }));
    addLog(1, `→ [room_message] Xonaga xabar yuborildi`);
  }
}

function sendDirect(toUser) {
  if (ws[1] && ws[1].readyState === WebSocket.OPEN) {
    ws[1].send(JSON.stringify({
      type: 'direct_message',
      to_user: toUser,
      payload: { text: `Server 1 dan ${toUser}'ga maxfiy xabar!` }
    }));
    addLog(1, `→ [direct] ${toUser}'ga yuborildi`);
  }
}

function broadcastAll() {
  if (ws[1] && ws[1].readyState === WebSocket.OPEN) {
    ws[1].send(JSON.stringify({
      type: 'broadcast',
      payload: { text: 'Barcha serverlardagi barcha foydalanuvchilarga!' }
    }));
    addLog(1, `→ [broadcast] Global xabar yuborildi`);
  }
}

function addLog(serverNum, msg) {
  const log = document.getElementById('log');
  const t = new Date().toLocaleTimeString('uz', {fractionalSecondDigits:3});
  const cls = serverNum ? colors[serverNum] : 'sys';
  const prefix = serverNum ? `Server${serverNum}` : 'System';
  log.innerHTML += `<div class="${cls}">[${t}][${prefix}] ${msg}</div>`;
  log.scrollTop = log.scrollHeight;
}
</script>
</body>
</html>
```

---

## 🔍 3. Kodni Tahlil qilish

### Alice (Server 1) → Bob (Server 2) xabar oqimi

```
1. Alice: ws[1].send({ type: "direct_message", to_user: "bob", payload: {...} })

2. Server 1 ReadPump():
   ├─ wsjson.Read() → msg = {type:"direct_message", to_user:"bob", payload:{...}}
   └─ hub.SendToUser(ctx, "bob", "direct_message", payload)

3. ClusterHub.SendToUser():
   ├─ hub.mu.RLock()
   ├─ clients["bob"] → YO'Q (Bob Server 2'da!)
   ├─ hub.mu.RUnlock()
   │
   ├─ presence.GetServer(ctx, "bob"):
   │   └─ Redis GET "presence:bob" → "server-2"
   │
   └─ pubsub.PublishToUser(ctx, "bob", ClusterMessage{
           ToUser: "bob",
           Type: "direct_message",
           Payload: {...},
           FromServer: "server-1"
      })

4. Redis:
   └─ PUBLISH "ws:user:bob" "{...ClusterMessage...}"
      → Server 2 receive (subscribed to "ws:user:bob")

5. Server 2 handleClusterMessage():
   ├─ msg.FromServer = "server-1" ≠ "server-2" → process
   ├─ msg.Type = "direct_message"
   └─ deliverToLocalUser("bob", msg)
       ├─ hub.clients["bob"] → Bob's Client ✓
       └─ client.Send("direct_message", payload)
           └─ sendCh <- msg → WritePump → wsjson.Write() → Bob's WebSocket

6. Bob: ws.onmessage → { type: "direct_message", payload: {...} } ✓
```

### Redis Pub/Sub vs polling taqqoslash

```
POLLING (qo'pol yondashuv):
  Server 1: while true { redis.GET("msg_for_bob"); sleep(100ms) }
  Latency: 0–100ms
  Redis load: 10 req/s per connection

REDIS PUB/SUB:
  Server 1: redis.SUBSCRIBE("ws:user:bob") (blocking)
  Xabar kelganda: darhol callback chaqiriladi
  Latency: < 1ms (network RTT)
  Redis load: 0 (idle), 1 (xabar kelganda)

REDIS PUB/SUB vs STREAMS:
  Pub/Sub: At-most-once (subscriber offline bo'lsa → xabar yo'qoladi)
  Streams: At-least-once (saqlangan, keyinroq o'qish mumkin)

  Bizning case: Server DOIM online (agar server o'chsa → client reconnect)
  → Pub/Sub yetarli
```

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: Echo — o'z xabarini qayta qabul qilish

```go
// ❌ XATO — server o'zi PUBLISH qilgan xabarni o'zi ham qabul qiladi
pubsub.Subscribe(ctx, func(msg *ClusterMessage) {
    deliver(msg) // Server 1 publish → Server 1 receive → duplicate!
})

// ✅ TO'G'RI — FromServer tekshirish
pubsub.Subscribe(ctx, func(msg *ClusterMessage) {
    if msg.FromServer == pm.serverID {
        return // O'z xabarimiz — o'tkazib yuborish
    }
    deliver(msg)
})
```

### Xato 2: Redis ulanishi uzilganda Pub/Sub yo'qolishi

```go
// ❌ XATO — Pub/Sub reconnect yo'q
// Redis restart → goroutine chiqib ketadi → xabarlar yo'qoladi

// ✅ TO'G'RI — Auto-reconnect bilan
func (pm *PubSubManager) subscribeWithReconnect(ctx context.Context, channels []string, handler func(*ClusterMessage)) {
    for {
        pubsub := pm.client.Subscribe(ctx, channels...)
        ch := pubsub.Channel()

        for msg := range ch {
            // process message
            _ = msg
        }

        pubsub.Close()

        if ctx.Err() != nil {
            return // Context bekor qilindi → chiqish
        }

        log.Println("Redis PubSub reconnecting...")
        time.Sleep(time.Second) // Reconnect kutish
    }
}
```

### Xato 3: Room'ga subscribe qilishni unutish

```go
// ❌ XATO — Foydalanuvchi xonaga qo'shildi, lekin server subscribe qilmadi
func (h *ClusterHub) JoinRoom(c *Client, roomID string) {
    h.rooms[roomID][c.UserID] = c
    // Redis room channel'iga SUBSCRIBE qilish UNUTILDI!
    // Boshqa serverlardan kelgan xabarlar olinmaydi
}

// ✅ TO'G'RI
func (h *ClusterHub) JoinRoom(c *Client, roomID string) {
    h.rooms[roomID][c.UserID] = c
    // Subscribe
    h.pubsub.Subscribe(h.ctx, h.handleClusterMessage, rdb.RoomChannelPrefix+roomID)
}
```

### Xato 4: Presence TTL'ni yangilamaslik

```go
// ❌ XATO — Presence yozuvi expire bo'ladi, foydalanuvchi "offline" ko'rinadi
// Lekin aslida u hali ulangan!
// Redis SET "presence:alice" "server-1" EX 300
// 5 daqiqadan keyin → key o'chdi → alice "offline"

// ✅ TO'G'RI — Heartbeat bilan TTL yangilash
go func() {
    ticker := time.NewTicker(1 * time.Minute) // TTL'ning 1/5 qismi
    defer ticker.Stop()
    for range ticker.C {
        h.presence.Heartbeat(ctx, c.UserID)
    }
}()
```

### Xato 5: Redis'da N+1 muammo

```go
// ❌ XATO — Har foydalanuvchi uchun alohida Redis so'rov
for _, userID := range roomMembers {
    server, _ := presence.GetServer(ctx, userID)
    // N ta Redis GET → N ta round-trip → sekin!
}

// ✅ TO'G'RI — Pipelining bilan bir paytda
pipe := redisClient.Pipeline()
cmds := make([]*redis.StringCmd, len(roomMembers))
for i, userID := range roomMembers {
    cmds[i] = pipe.Get(ctx, "presence:"+userID)
}
pipe.Exec(ctx)
// Barcha natijalar bir paytda keldi (1 round-trip!)
```

---

## 🧪 5. Mashqlar (Tasks)

### Mashq 1 — Redis Streams bilan at-least-once delivery
Redis Pub/Sub o'rniga Redis Streams ishlatib, xabarlar yo'qolmasligini ta'minlang. Server offline bo'lganda xabarlar Stream'da saqlansin. Qayta ulanganda o'qilmagan xabarlarni o'qisin.

### Mashq 2 — Room member count real-time
`/api/rooms/:roomID/members` endpoint'i yarating. Redis `SCARD` orqali xona a'zolari sonini qaytarsin. Natija 100ms dan tez bo'lishi kerak.

### Mashq 3 — Server health monitoring
Har server Redis'ga o'z "health" yozuvini 10 sekundda yangilab tursin: `server:{id}:health = {cpu, mem, connections}`. Admin'lar barcha serverlar holatini `/cluster/stats` dan ko'rsin.

### Mashq 4 — Graceful server removal
Server o'chirilganda: 1) Yangi ulanish qabul qilmaslik, 2) Barcha clientlarga "server restarting" xabari, 3) Presence'larni o'chirish, 4) Clientlar reconnect qilganda boshqa serverlarga tushsin.

### Mashq 5 — Redis Cluster (Redis Cluster, not our cluster)
Redis'ning o'zini 3 master + 3 replica sifatida Docker'da ishga tushiring. Go klientni `ClusterClient` ga o'zgartiring va sharding'ni tekshiring.

---

## 🚀 6. Mini Project: Real-Time Collaborative Whiteboard (Cluster)

### Vazifa:
3 server instance'da ishlaydigag real-time oq taxtacha (whiteboard). 1000 ta foydalanuvchi bir vaqtda chizishi mumkin.

```
FUNKSIONALLIK:
├── Foydalanuvchi istalgan serverga ulana oladi
├── Chizish harakati barcha serverlarga tarqaladi (< 50ms)
├── Yangi foydalanuvchi taxtaning hozirgi holatini ko'radi
├── Cursor pozitsiyalari real-time ko'rinadi
└── Undo/Redo — barcha serverlarda sinxron

TEXNIK TALABLAR:
├── DrawEvent: {type, x, y, color, thickness, userId}
├── Redis Pub/Sub: draw events broadcast
├── Redis Hash: taxtaning hozirgi holati (last 1000 stroke)
├── Redis List: undo stack (per room)
└── Cursor: 60fps → throttle to 10fps (Redis channel)
```

### Asosiy kodi:

```go
// DrawEvent — chizish hodisasi
type DrawEvent struct {
    Type      string  `json:"type"`       // "draw", "erase", "cursor"
    UserID    string  `json:"user_id"`
    Username  string  `json:"username"`
    X         float64 `json:"x"`
    Y         float64 `json:"y"`
    Color     string  `json:"color"`
    Thickness float64 `json:"thickness"`
    StrokeID  string  `json:"stroke_id"`
}

// WhiteboardHub — taxtani boshqaradi
type WhiteboardHub struct {
    *ClusterHub
    redis *redis.Client

    // Cursor throttle (Дроссель курсора / Cursor Throttle)
    // 60fps → 10fps (Redis yukini kamaytirish)
    cursorThrottle map[string]time.Time
    cursorMu       sync.Mutex
}

func (h *WhiteboardHub) HandleDraw(ctx context.Context, event DrawEvent) error {
    // 1. Redis'da saqlash (yangi foydalanuvchilar uchun)
    data, _ := json.Marshal(event)
    h.redis.LPush(ctx, "whiteboard:strokes", data)
    h.redis.LTrim(ctx, "whiteboard:strokes", 0, 999) // 1000 ta oxirgi stroke

    // 2. Barcha serverlarga broadcast
    return h.BroadcastGlobal(ctx, "draw", event)
}

func (h *WhiteboardHub) HandleCursor(ctx context.Context, event DrawEvent) error {
    // Cursor'ni throttle qilish (60fps → 10fps)
    h.cursorMu.Lock()
    last, ok := h.cursorThrottle[event.UserID]
    now := time.Now()
    if ok && now.Sub(last) < 100*time.Millisecond {
        h.cursorMu.Unlock()
        return nil // Skip — 100ms o'tmagan
    }
    h.cursorThrottle[event.UserID] = now
    h.cursorMu.Unlock()

    return h.BroadcastGlobal(ctx, "cursor", event)
}

func (h *WhiteboardHub) GetCurrentState(ctx context.Context) ([]DrawEvent, error) {
    // Yangi foydalanuvchi ulanganda hozirgi taxtani yuborish
    strokes, err := h.redis.LRange(ctx, "whiteboard:strokes", 0, 999).Result()
    if err != nil {
        return nil, err
    }

    events := make([]DrawEvent, 0, len(strokes))
    for _, s := range strokes {
        var event DrawEvent
        if err := json.Unmarshal([]byte(s), &event); err == nil {
            events = append(events, event)
        }
    }
    return events, nil
}
```

---

## 🔁 Prompt 2: Production Tahlil

### Production-ready qilish uchun o'zgarishlar

**1. Redis Sentinel / Cluster uchun failover**

```go
// Redis Sentinel — Master down bo'lsa avtomatik failover
rdb := redis.NewFailoverClient(&redis.FailoverOptions{
    MasterName:    "mymaster",
    SentinelAddrs: []string{
        "sentinel-1:26379",
        "sentinel-2:26379",
        "sentinel-3:26379",
    },
    // Pub/Sub uchun alohida connection pool
    PoolSize:    20,
    MinIdleConns: 5,
})

// Redis Cluster — sharding bilan
rdb := redis.NewClusterClient(&redis.ClusterOptions{
    Addrs: []string{
        "redis-1:6379",
        "redis-2:6379",
        "redis-3:6379",
    },
})

// Muammo: Redis Cluster'da Pub/Sub cheklangan
// PUBLISH → faqat bitta node'ga boradi
// Yechim: KeySlot'ni belgilash yoki NATS/Kafka ishlatish
```

**2. Message deduplication (Deduplikatsiya / Deduplication)**

```go
// Agar server bir xil xabarni 2 marta olsa?
// (Redis retry, network duplicate)

type DeduplicatedPubSub struct {
    *PubSubManager
    seen   sync.Map // messageID → time.Time
    ttl    time.Duration
}

func (d *DeduplicatedPubSub) handleWithDedup(msg *ClusterMessage) {
    // Message ID: fromServer + sentAt
    msgID := fmt.Sprintf("%s-%d", msg.FromServer, msg.SentAt.UnixNano())

    if _, loaded := d.seen.LoadOrStore(msgID, time.Now()); loaded {
        return // Allaqachon ko'rilgan → o'tkazib yuborish
    }

    // Eski ID'larni tozalash (goroutine'da)
    d.deliver(msg)
}
```

**3. Presence event streaming — kim qachon online bo'ldi**

```go
// Redis Keyspace notifications bilan:
// Presence key o'chganda (user offline) → event trigger

// Redis config:
// CONFIG SET notify-keyspace-events "KEg$lz"

// Go'da:
pubsub := redisClient.PSubscribe(ctx, "__keyevent@0__:expired")
go func() {
    for msg := range pubsub.Channel() {
        key := msg.Payload // "presence:alice"
        if strings.HasPrefix(key, "presence:") {
            userID := strings.TrimPrefix(key, "presence:")
            notifyUserOffline(userID)
        }
    }
}()
```

---

### Ichki oqim — Cluster Message Journey (Step-by-Step)

```
Alice (Server 1) → "general" xonasiga xabar:

1. Alice WebSocket: {"type":"room_message","room_id":"general","payload":{"text":"Salom!"}}

2. Server 1 ReadPump() → hub.BroadcastToRoom(ctx, "general", "alice", "room_message", {...})

3. ClusterHub.BroadcastToRoom():
   ├─ deliverToLocalRoom("general", msg):
   │   ├─ rooms["general"] snapshot: [alice, dave] (Server 1'da)
   │   └─ alice.Send(), dave.Send() → lokal WebSocket ✓
   │
   └─ pubsub.PublishToRoom(ctx, "general", ClusterMessage{
          FromServer: "server-1",
          ToRoom: "general",
          Type: "room_message",
          Payload: {...}
      })

4. Redis:
   └─ PUBLISH "ws:room:general" "{...}"
      Natija: 2 subscribers (Server 2, Server 3)
      → Server 2 receive
      → Server 3 receive

5. Server 2 handleClusterMessage():
   ├─ msg.FromServer = "server-1" ≠ "server-2" → process
   ├─ msg.Type = "room_message"
   └─ deliverToLocalRoom("general", msg):
       ├─ rooms["general"] snapshot: [bob, eve] (Server 2'da)
       └─ bob.Send(), eve.Send() ✓

6. Server 3 handleClusterMessage():
   └─ deliverToLocalRoom("general", msg):
       └─ rooms["general"] snapshot: [charlie] (Server 3'da)
           → charlie.Send() ✓

JAMI LATENCY:
  Server 1 lokal: ~0.1ms
  Redis PUBLISH: ~1ms (local network)
  Server 2/3 deliver: ~0.1ms
  TOTAL P99: < 5ms ← Chat uchun yetarli
```

---

### 100k Concurrent Connection Muammolari (Cluster)

```
3 server × 33k connection = 100k total:

MUAMMO 1: REDIS PUB/SUB THROUGHPUT
─────────────────────────────────────
Redis Pub/Sub max: ~1M msg/s (single instance)
1000 xona × 100 msg/s = 100k msg/s → OK ✅

Lekin: 1000 subscriber per channel
100k msg/s × 1000 subscriber = 100M delivery/s → Redis SATURATED! 💥

Yechim:
  Server'lar channel'ga subscribe (3 ta, N emas)
  Fan-out server tomonida (Redis → Server → local clients)
  = 100k msg/s × 3 server = 300k Redis delivery/s ← OK ✅

MUAMMO 2: PRESENCE LOOKUP LATENCY
───────────────────────────────────
Direct message: presence.GetServer() → Redis GET → ~1ms
1M direct msg/s → 1M Redis GET/s → Redis bottleneck

Yechim 1: Local presence cache
  server.localUsers = map[string]bool // Tez tekshirish
  Lokal bo'lsa → Redis'ga bormasa ham bo'ladi

Yechim 2: Hash ring (Consistent Hashing)
  userID → deterministik server ID (hash)
  "alice" har doim Server 1'da bo'ladi
  Direct message: Redis'ga bormay server ID hisoblash O(1)
  Muammo: Server o'chsa → rehash kerak

MUAMMO 3: CHANNEL PROLIFERATION
──────────────────────────────────
1M foydalanuvchi → 1M "ws:user:*" channel
Redis'da 1M active subscription → memory ko'p

Yechim: Fan-out proxy
  Server per-user channel o'rniga bitta kanal
  "ws:server-1", "ws:server-2", "ws:server-3"
  Har server o'z kanalini tinglaydi
  Xabar: {toUser: "alice", ...} → Server 1 (u erda alice bor)
  Server 1 lokal fan-out qiladi

  1M → 3 ta channel ← 333k x kamaydi!

MUAMMO 4: SPLIT BRAIN
──────────────────────
Redis temporarily unavailable:
  Server 1 va Server 2 bir-birini ko'rmaydi
  Alice (S1) va Bob (S2) xabar ololmaydi
  Lekin lokal ulanishlar ishlaydi

Yechim: Degraded mode
  Redis yo'q → faqat lokal xabarlar ishlaydi
  Redis qayta tiklanganda → missed xabarlar Redis Streams'dan o'qiladi
  (At-least-once delivery bilan)
```

---

### Murakkab Real-World Project

**"Multi-Region WebSocket Mesh Network"**

Dunyoning 5 ta mintaqasida (US, EU, Asia, South America, Africa) WebSocket server'lar. Foydalanuvchilar eng yaqin mintaqaga ulanadi. Mintaqalar o'rtasida xabarlar uzatiladi.

```
ARXITEKTURA:
User (Tokyo) → Asia Edge → [Asia Regional Hub]
                                    │
                               [Global Mesh]
                                    │
User (London) → EU Edge ────► [EU Regional Hub]

MUAMMOLAR:
├── Inter-region latency: US ↔ EU = 80ms, US ↔ Asia = 150ms
│   Yechim: Mintaqa ichida Redis (< 1ms), mintaqalar o'rtasida Kafka (async)
│
├── Message ordering across regions:
│   Vector clocks (Векторные часы / Vector Clocks)
│   Lamport timestamps
│
├── Partition tolerance:
│   Asia region internet uzildi → US va EU ishlaydi
│   Asia region ichidagi xabarlar saqlanadi
│   Qayta ulanishda sync
│
└── Global user directory:
    CockroachDB (globally distributed SQL)
    "alice is in Asia region, server asia-2"
    US server → CockroachDB lookup → route to Asia

YECHIM STACK:
├── Edge: Cloudflare Workers (WebSocket termination)
├── Regional: 3-5 Go server per region
├── Regional bus: Redis (< 1ms latency)
├── Global bus: Apache Kafka (80-150ms, durable)
└── Global state: CockroachDB / Cassandra
```

---

## 🧠 Senior Insight

### Productionda qayerda ishlatiladi?

**Discord** — WebSocket server'lari per-region. Redis'da user presence. Erlang'dan Go'ga ko'chirilgan (2017). Hozir: Elixir + Rust + Go mix.

**Slack** — WebSocket cluster. Redis Pub/Sub (channels). Presence: Cassandra. 10M+ concurrent WebSocket.

**Notion** — Real-time collaboration. Redis + custom CRDT sync. Multi-region (Cloudflare Workers edge).

**Figma** — Operational Transformation + WebSocket cluster. Redis Pub/Sub fan-out. 100k+ concurrent document editors.

### Katta tizimlarda uchraydigan xatolar

**1. Redis hotspot — bitta channel'ga barcha subscribe**
```
Muammo: "global" channel → 10k server subscribe
        1 msg → 10k delivery → Redis CPU maxed
Yechim: Hierarchy: Global → Regional → Local
        1 msg → 5 region × 10 server = 50 delivery
```

**2. Reconnect'da wrong server**
```
Muammo: Alice Server 1'da edi, disconnect bo'ldi
        Reconnect: Load balancer → Server 2'ga yubordi
        Presence: "alice → server-1" (hali o'chirilmagan)
        Bob → alice'ga yubordi → Server 1'ga bordi → alice yo'q!

Yechim:
  Ulanish uzilganda DARHOL presence o'chirish
  Reconnect'da yangi presence o'rnatish
  TTL: qisqa (30s) — cache stale bo'lmasin
```

**3. Message flood attack**
```
Muammo: Attacker bitta xonaga 100k msg/s yuboradi
        Redis PUBLISH 100k msg/s → barcha serverlar saturate
Yechim: Room-level rate limiting (Lesson 13)
        + Redis PUBLISH throttle (Lua script)
        + Attacker ban (IP/userID)
```

**4. Subscribe leak — unsubscribe qilmaslik**
```
Muammo: Foydalanuvchi disconnect bo'ldi
        Lekin "ws:user:alice" channel subscription qoldi
        100k reconnect × subscription = Redis memory bloat
Yechim: Disconnect'da Unsubscribe()
        Connection timeout'da ham cleanup
        Redis'da: automatic cleanup (keyspace notifications)
```

---

*Keyingi dars: **Lesson 16 — Kafka va Event Streaming***

*Davom etish uchun: **NEXT** yozing*
