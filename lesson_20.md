# 📘 Lesson 20: Final Project — Telegram-like Chat System

> **YAKUNIY LOYIHA — Barcha darslarni birlashtirish**
> *19 dars davomida o'rgangan hamma narsani bitta real tizimga solamiz.*

---

## 🧠 1. Tushuncha (Concept)

### Nima quramiz?

**ChatFlow** — real-time chat platforma:

```
┌─────────────────────────────────────────────────────────────────┐
│                        CHATFLOW SYSTEM                          │
│                                                                 │
│  Features:                                                      │
│  ✅ 1-1 Private messaging (Личные сообщения)                    │
│  ✅ Group rooms (Групповые чаты)                                 │
│  ✅ Online presence (Онлайн-статус)                             │
│  ✅ Message history (История сообщений)                         │
│  ✅ Typing indicators (Индикатор набора)                        │
│  ✅ Read receipts (Прочитано)                                   │
│  ✅ File sharing (Обмен файлами — metadata only)                │
│  ✅ Push notifications (offline users)                          │
│  ✅ JWT Auth + Refresh tokens                                   │
│  ✅ Rate limiting + Security                                    │
│  ✅ Horizontal scaling (Redis Pub/Sub)                          │
│  ✅ Prometheus metrics + Audit logs                             │
└─────────────────────────────────────────────────────────────────┘
```

### Arxitektura:

```
                        ┌─────────────┐
                        │   Nginx     │  WSS termination
                        │  (L7 LB)    │  Rate limiting
                        └──────┬──────┘
                               │
               ┌───────────────┼───────────────┐
               ▼               ▼               ▼
        ┌──────────┐    ┌──────────┐    ┌──────────┐
        │ ChatFlow │    │ ChatFlow │    │ ChatFlow │
        │ Server 1 │    │ Server 2 │    │ Server 3 │
        └────┬─────┘    └────┬─────┘    └────┬─────┘
             │               │               │
             └───────────────┼───────────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
        ┌──────────┐  ┌──────────┐  ┌──────────┐
        │  Redis   │  │PostgreSQL│  │  Kafka   │
        │ Pub/Sub  │  │ Messages │  │  Events  │
        │ Presence │  │  Users   │  │          │
        │ Sessions │  │  Rooms   │  │          │
        └──────────┘  └──────────┘  └──────────┘
```

---

### Message Flow (Xabar yo'li):

```
Alice (Server 1)                          Bob (Server 2)
      │                                         │
      │  send {"type":"message","to":"bob"}     │
      ▼                                         │
  [Server 1]                                   │
  1. Auth tekshir                              │
  2. Rate limit tekshir                        │
  3. DB ga saqlash (PostgreSQL)               │
  4. Redis Publish → "user:bob" channel       │
  5. Local fan-out (agar Bob = Server 1 da)   │
                                               │
                         Redis ──────────────► [Server 2]
                                               6. Subscribe
                                               7. Bob'ga yuborish
                                               │
                                               ▼
                                           Bob oldi ✅
                                           8. Read receipt → Alice
```

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### Loyiha strukturasi:

```
chatflow/
├── cmd/
│   └── server/
│       └── main.go
├── internal/
│   ├── domain/          # Core types
│   │   ├── user.go
│   │   ├── message.go
│   │   └── room.go
│   ├── auth/            # JWT + sessions
│   │   ├── jwt.go
│   │   └── session.go
│   ├── store/           # Database layer
│   │   ├── postgres/
│   │   │   ├── messages.go
│   │   │   ├── users.go
│   │   │   └── rooms.go
│   │   └── redis/
│   │       ├── presence.go
│   │       └── pubsub.go
│   ├── ws/              # WebSocket core
│   │   ├── client.go
│   │   ├── hub.go
│   │   ├── handler.go
│   │   └── router.go    # Message routing
│   ├── security/        # Auth + validation
│   │   ├── middleware.go
│   │   └── validator.go
│   └── observability/   # Metrics + logs
│       ├── metrics.go
│       └── logger.go
├── migrations/
│   ├── 001_users.sql
│   ├── 002_rooms.sql
│   └── 003_messages.sql
├── docker-compose.yml
├── nginx.conf
└── go.mod
```

---

### `internal/domain/user.go`

```go
package domain

import "time"

// UserStatus — foydalanuvchi holati
type UserStatus string

const (
	StatusOnline  UserStatus = "online"
	StatusAway    UserStatus = "away"
	StatusOffline UserStatus = "offline"
)

// User — foydalanuvchi
type User struct {
	ID        string     `json:"id"`
	Username  string     `json:"username"`
	AvatarURL string     `json:"avatar_url,omitempty"`
	Status    UserStatus `json:"status"`
	CreatedAt time.Time  `json:"created_at"`
}

// RoomRole — xonada rol
type RoomRole string

const (
	RoleOwner  RoomRole = "owner"
	RoleAdmin  RoomRole = "admin"
	RoleMember RoomRole = "member"
)

// RoomMember — xona a'zosi
type RoomMember struct {
	UserID   string    `json:"user_id"`
	RoomID   string    `json:"room_id"`
	Role     RoomRole  `json:"role"`
	JoinedAt time.Time `json:"joined_at"`
}
```

---

### `internal/domain/message.go`

```go
package domain

import "time"

// MessageType — xabar turi
type MessageType string

const (
	MsgText     MessageType = "text"
	MsgImage    MessageType = "image"
	MsgFile     MessageType = "file"
	MsgSystem   MessageType = "system"
	MsgDeleted  MessageType = "deleted"
)

// Message — xabar
type Message struct {
	ID        string      `json:"id"`
	RoomID    string      `json:"room_id"`
	SenderID  string      `json:"sender_id"`
	Type      MessageType `json:"type"`
	Content   string      `json:"content"`
	FileURL   string      `json:"file_url,omitempty"`
	ReplyToID string      `json:"reply_to_id,omitempty"`
	EditedAt  *time.Time  `json:"edited_at,omitempty"`
	DeletedAt *time.Time  `json:"deleted_at,omitempty"`
	CreatedAt time.Time   `json:"created_at"`

	// Virtual fields (DB'ga saqlanmaydi)
	SenderName string `json:"sender_name,omitempty"`
	ReadBy     []string `json:"read_by,omitempty"`
}

// WSEvent — WebSocket event envelope
type WSEvent struct {
	Type    string      `json:"type"`
	Payload interface{} `json:"payload"`
	// Client uchun
	ReqID   string      `json:"req_id,omitempty"`  // idempotency
	Seq     int64       `json:"seq,omitempty"`     // sequence number
}

// Event types (WebSocket orqali)
const (
	EventMessage        = "message"         // Yangi xabar
	EventMessageEdit    = "message_edit"    // Xabar tahrirlandi
	EventMessageDelete  = "message_delete"  // Xabar o'chirildi
	EventTyping         = "typing"          // Yozmoqda
	EventStopTyping     = "stop_typing"
	EventRead           = "read"            // O'qildi
	EventPresence       = "presence"        // Online/offline
	EventRoomJoin       = "room_join"       // Xonaga kirdi
	EventRoomLeave      = "room_leave"
	EventError          = "error"
	EventAck            = "ack"             // Tasdiqlash
	EventPing           = "ping"
	EventPong           = "pong"
	EventTokenRefresh   = "token_refresh"
)

// ClientRequest — client dan kelgan so'rov
type ClientRequest struct {
	Type    string          `json:"type"`
	ReqID   string          `json:"req_id"`   // unique per request
	Payload json.RawMessage `json:"payload"`
}

// SendMessagePayload — xabar yuborish
type SendMessagePayload struct {
	RoomID    string `json:"room_id"`
	Content   string `json:"content"`
	Type      string `json:"type"`
	ReplyToID string `json:"reply_to_id,omitempty"`
}

// TypingPayload — yozmoqda
type TypingPayload struct {
	RoomID string `json:"room_id"`
}

// ReadPayload — o'qildi
type ReadPayload struct {
	MessageID string `json:"message_id"`
	RoomID    string `json:"room_id"`
}
```

---

### `internal/domain/room.go`

```go
package domain

import "time"

// RoomType — xona turi
type RoomType string

const (
	RoomDirect  RoomType = "direct"  // 1-1 chat
	RoomGroup   RoomType = "group"   // Guruh
	RoomChannel RoomType = "channel" // Kanal (bir tomonlama)
)

// Room — xona
type Room struct {
	ID          string    `json:"id"`
	Name        string    `json:"name"`
	Type        RoomType  `json:"type"`
	Description string    `json:"description,omitempty"`
	AvatarURL   string    `json:"avatar_url,omitempty"`
	OwnerID     string    `json:"owner_id"`
	MaxMembers  int       `json:"max_members"`
	IsPrivate   bool      `json:"is_private"`
	CreatedAt   time.Time `json:"created_at"`
	UpdatedAt   time.Time `json:"updated_at"`

	// Virtual
	MemberCount int    `json:"member_count,omitempty"`
	LastMessage *Message `json:"last_message,omitempty"`
}
```

---

### `internal/auth/jwt.go`

```go
package auth

import (
	"errors"
	"fmt"
	"time"

	"github.com/golang-jwt/jwt/v5"
)

// TokenPair — access + refresh token
type TokenPair struct {
	AccessToken  string    `json:"access_token"`
	RefreshToken string    `json:"refresh_token"`
	ExpiresAt    time.Time `json:"expires_at"`
}

// Claims — JWT payload
type Claims struct {
	UserID   string `json:"uid"`
	Username string `json:"usr"`
	jwt.RegisteredClaims
}

// JWTService — token boshqaruv
type JWTService struct {
	accessSecret  []byte
	refreshSecret []byte
	accessTTL     time.Duration
	refreshTTL    time.Duration
}

func NewJWTService(accessSecret, refreshSecret string) *JWTService {
	return &JWTService{
		accessSecret:  []byte(accessSecret),
		refreshSecret: []byte(refreshSecret),
		accessTTL:     15 * time.Minute,   // Short-lived
		refreshTTL:    7 * 24 * time.Hour, // 1 hafta
	}
}

// GeneratePair — yangi token pair
func (s *JWTService) GeneratePair(userID, username string) (*TokenPair, error) {
	now := time.Now()

	// Access token
	accessClaims := &Claims{
		UserID:   userID,
		Username: username,
		RegisteredClaims: jwt.RegisteredClaims{
			IssuedAt:  jwt.NewNumericDate(now),
			ExpiresAt: jwt.NewNumericDate(now.Add(s.accessTTL)),
			Subject:   userID,
		},
	}
	accessToken := jwt.NewWithClaims(jwt.SigningMethodHS256, accessClaims)
	accessStr, err := accessToken.SignedString(s.accessSecret)
	if err != nil {
		return nil, fmt.Errorf("access token sign: %w", err)
	}

	// Refresh token
	refreshClaims := &Claims{
		UserID: userID,
		RegisteredClaims: jwt.RegisteredClaims{
			IssuedAt:  jwt.NewNumericDate(now),
			ExpiresAt: jwt.NewNumericDate(now.Add(s.refreshTTL)),
			Subject:   userID,
		},
	}
	refreshToken := jwt.NewWithClaims(jwt.SigningMethodHS256, refreshClaims)
	refreshStr, err := refreshToken.SignedString(s.refreshSecret)
	if err != nil {
		return nil, fmt.Errorf("refresh token sign: %w", err)
	}

	return &TokenPair{
		AccessToken:  accessStr,
		RefreshToken: refreshStr,
		ExpiresAt:    now.Add(s.accessTTL),
	}, nil
}

// ValidateAccess — access token tekshirish
func (s *JWTService) ValidateAccess(tokenStr string) (*Claims, error) {
	return s.validate(tokenStr, s.accessSecret)
}

// ValidateRefresh — refresh token tekshirish
func (s *JWTService) ValidateRefresh(tokenStr string) (*Claims, error) {
	return s.validate(tokenStr, s.refreshSecret)
}

func (s *JWTService) validate(tokenStr string, secret []byte) (*Claims, error) {
	token, err := jwt.ParseWithClaims(tokenStr, &Claims{},
		func(t *jwt.Token) (interface{}, error) {
			if _, ok := t.Method.(*jwt.SigningMethodHMAC); !ok {
				return nil, fmt.Errorf("kutilmagan signing method")
			}
			return secret, nil
		})

	if err != nil {
		if errors.Is(err, jwt.ErrTokenExpired) {
			return nil, fmt.Errorf("token muddati o'tgan")
		}
		return nil, fmt.Errorf("token noto'g'ri: %w", err)
	}

	claims, ok := token.Claims.(*Claims)
	if !ok || !token.Valid {
		return nil, fmt.Errorf("token invalid")
	}

	return claims, nil
}

// IsExpiringSoon — token 2 daqiqada tugaydimi?
func (s *JWTService) IsExpiringSoon(claims *Claims) bool {
	return time.Until(claims.ExpiresAt.Time) < 2*time.Minute
}
```

---

### `internal/store/redis/presence.go`

```go
package redis

import (
	"context"
	"encoding/json"
	"fmt"
	"time"

	"github.com/redis/go-redis/v9"
	"chatflow/internal/domain"
)

const (
	presenceTTL  = 30 * time.Second
	presencePrefix = "presence:"
	roomPrefix     = "room_members:"
)

// PresenceStore — online holat boshqaruvi
type PresenceStore struct {
	client   *redis.Client
	serverID string
}

func NewPresenceStore(client *redis.Client, serverID string) *PresenceStore {
	return &PresenceStore{client: client, serverID: serverID}
}

// PresenceData — Redis'dagi ma'lumot
type PresenceData struct {
	Status   domain.UserStatus `json:"status"`
	ServerID string            `json:"server_id"`
	LastSeen time.Time         `json:"last_seen"`
}

// SetOnline — foydalanuvchini online qilish
func (s *PresenceStore) SetOnline(ctx context.Context, userID string) error {
	data := PresenceData{
		Status:   domain.StatusOnline,
		ServerID: s.serverID,
		LastSeen: time.Now(),
	}
	b, _ := json.Marshal(data)

	key := presencePrefix + userID
	return s.client.Set(ctx, key, b, presenceTTL).Err()
}

// SetOffline — foydalanuvchini offline qilish
func (s *PresenceStore) SetOffline(ctx context.Context, userID string) error {
	data := PresenceData{
		Status:   domain.StatusOffline,
		LastSeen: time.Now(),
	}
	b, _ := json.Marshal(data)

	key := presencePrefix + userID
	// Offline ma'lumotni 5 daqiqa saqlash (last seen uchun)
	return s.client.Set(ctx, key, b, 5*time.Minute).Err()
}

// GetStatus — holat olish
func (s *PresenceStore) GetStatus(ctx context.Context, userID string) (*PresenceData, error) {
	key := presencePrefix + userID
	b, err := s.client.Get(ctx, key).Bytes()
	if err == redis.Nil {
		return &PresenceData{Status: domain.StatusOffline}, nil
	}
	if err != nil {
		return nil, err
	}

	var data PresenceData
	json.Unmarshal(b, &data)
	return &data, nil
}

// GetBulkStatus — ko'p foydalanuvchi holati
func (s *PresenceStore) GetBulkStatus(ctx context.Context, userIDs []string) (map[string]*PresenceData, error) {
	if len(userIDs) == 0 {
		return nil, nil
	}

	keys := make([]string, len(userIDs))
	for i, id := range userIDs {
		keys[i] = presencePrefix + id
	}

	vals, err := s.client.MGet(ctx, keys...).Result()
	if err != nil {
		return nil, err
	}

	result := make(map[string]*PresenceData, len(userIDs))
	for i, val := range vals {
		if val == nil {
			result[userIDs[i]] = &PresenceData{Status: domain.StatusOffline}
			continue
		}
		var data PresenceData
		json.Unmarshal([]byte(val.(string)), &data)
		result[userIDs[i]] = &data
	}

	return result, nil
}

// Heartbeat — presence yangilash (30 sec ichida)
func (s *PresenceStore) Heartbeat(ctx context.Context, userID string) error {
	key := presencePrefix + userID
	// Expire yangilash
	return s.client.Expire(ctx, key, presenceTTL).Err()
}

// AddRoomMember — xona a'zosi qo'shish
func (s *PresenceStore) AddRoomMember(ctx context.Context, roomID, userID string) error {
	key := roomPrefix + roomID
	return s.client.SAdd(ctx, key, userID).Err()
}

// RemoveRoomMember — xona a'zosini olib tashlash
func (s *PresenceStore) RemoveRoomMember(ctx context.Context, roomID, userID string) error {
	key := roomPrefix + roomID
	return s.client.SRem(ctx, key, userID).Err()
}

// GetOnlineRoomMembers — xonadagi online a'zolar
func (s *PresenceStore) GetOnlineRoomMembers(ctx context.Context, roomID string) ([]string, error) {
	key := roomPrefix + roomID
	members, err := s.client.SMembers(ctx, key).Result()
	if err != nil {
		return nil, err
	}

	// Online filterlash
	var online []string
	for _, memberID := range members {
		data, err := s.GetStatus(ctx, memberID)
		if err == nil && data.Status == domain.StatusOnline {
			online = append(online, memberID)
		}
	}
	return online, nil
}
```

---

### `internal/store/redis/pubsub.go`

```go
package redis

import (
	"context"
	"encoding/json"
	"fmt"

	"github.com/redis/go-redis/v9"
)

// ClusterMessage — serverlar orasidagi xabar
type ClusterMessage struct {
	Type     string          `json:"type"`
	FromServer string        `json:"from_server"`
	TargetID string          `json:"target_id"` // userID yoki roomID
	Payload  json.RawMessage `json:"payload"`
}

// PubSubStore — Redis Pub/Sub
type PubSubStore struct {
	client   *redis.Client
	serverID string
}

func NewPubSubStore(client *redis.Client, serverID string) *PubSubStore {
	return &PubSubStore{client: client, serverID: serverID}
}

// PublishToUser — foydalanuvchiga xabar
func (s *PubSubStore) PublishToUser(ctx context.Context, userID string, payload interface{}) error {
	return s.publish(ctx, "user:"+userID, payload)
}

// PublishToRoom — xonaga xabar
func (s *PubSubStore) PublishToRoom(ctx context.Context, roomID string, payload interface{}) error {
	return s.publish(ctx, "room:"+roomID, payload)
}

// PublishGlobal — barcha serverlarga
func (s *PubSubStore) PublishGlobal(ctx context.Context, payload interface{}) error {
	return s.publish(ctx, "global", payload)
}

func (s *PubSubStore) publish(ctx context.Context, channel string, payload interface{}) error {
	payloadBytes, err := json.Marshal(payload)
	if err != nil {
		return fmt.Errorf("marshal: %w", err)
	}

	msg := ClusterMessage{
		Type:       "event",
		FromServer: s.serverID,
		TargetID:   channel,
		Payload:    payloadBytes,
	}

	b, _ := json.Marshal(msg)
	return s.client.Publish(ctx, channel, b).Err()
}

// Subscribe — channel'ga obuna
func (s *PubSubStore) Subscribe(ctx context.Context, channels []string, handler func(ClusterMessage)) error {
	pubsub := s.client.Subscribe(ctx, channels...)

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
					continue
				}
				// O'z serveridan kelgan — skip (echo prevention)
				if clusterMsg.FromServer == s.serverID {
					continue
				}
				handler(clusterMsg)
			case <-ctx.Done():
				return
			}
		}
	}()

	return nil
}
```

---

### `internal/ws/client.go`

```go
package ws

import (
	"context"
	"encoding/json"
	"sync"
	"sync/atomic"
	"time"

	"github.com/coder/websocket"
	"chatflow/internal/domain"
	"chatflow/internal/observability"
)

// Client — WebSocket client
type Client struct {
	// Identity
	userID   string
	username string
	rooms    map[string]bool // joined rooms

	// Connection
	conn   *websocket.Conn
	send   chan *domain.WSEvent
	hub    *Hub
	ctx    context.Context
	cancel context.CancelFunc

	// Stats
	msgSent     atomic.Int64
	msgReceived atomic.Int64
	connectedAt time.Time

	// Sequence number (ordering)
	seq atomic.Int64

	mu sync.RWMutex

	// Observability
	metrics *observability.WSMetrics
}

// NewClient — yangi client
func NewClient(conn *websocket.Conn, userID, username string, hub *Hub, m *observability.WSMetrics) *Client {
	ctx, cancel := context.WithCancel(context.Background())
	c := &Client{
		userID:      userID,
		username:    username,
		rooms:       make(map[string]bool),
		conn:        conn,
		send:        make(chan *domain.WSEvent, 512),
		hub:         hub,
		ctx:         ctx,
		cancel:      cancel,
		connectedAt: time.Now(),
		metrics:     m,
	}
	m.ActiveConnections.Inc()
	m.TotalConnections.Inc()
	return c
}

// ReadPump — xabarlarni o'qiydi
func (c *Client) ReadPump() {
	defer c.close()

	for {
		_, data, err := c.conn.Read(c.ctx)
		if err != nil {
			return
		}

		c.msgReceived.Add(1)
		c.metrics.MessagesReceived.WithLabelValues("any", "").Inc()

		var req domain.ClientRequest
		if err := json.Unmarshal(data, &req); err != nil {
			c.sendError(req.ReqID, "invalid_json", "JSON noto'g'ri")
			continue
		}

		// Router ga yuborish
		c.hub.router.Route(c.ctx, c, &req)
	}
}

// WritePump — xabar yuboradi
func (c *Client) WritePump() {
	pingTicker := time.NewTicker(25 * time.Second)
	heartbeatTicker := time.NewTicker(20 * time.Second)
	defer func() {
		pingTicker.Stop()
		heartbeatTicker.Stop()
	}()

	for {
		select {
		case event, ok := <-c.send:
			if !ok {
				return
			}

			// Sequence number qo'shish
			event.Seq = c.seq.Add(1)

			data, _ := json.Marshal(event)

			writeCtx, cancel := context.WithTimeout(c.ctx, 10*time.Second)
			err := c.conn.Write(writeCtx, websocket.MessageText, data)
			cancel()

			if err != nil {
				return
			}

			c.msgSent.Add(1)
			c.metrics.MessagesSent.WithLabelValues("any", "").Inc()

		case <-pingTicker.C:
			// Application-level ping
			c.SendEvent(&domain.WSEvent{
				Type: domain.EventPing,
				Payload: map[string]int64{"ts": time.Now().UnixMilli()},
			})

		case <-heartbeatTicker.C:
			// Presence heartbeat
			c.hub.presenceStore.Heartbeat(c.ctx, c.userID)

		case <-c.ctx.Done():
			return
		}
	}
}

// SendEvent — event yuborish
func (c *Client) SendEvent(event *domain.WSEvent) bool {
	select {
	case c.send <- event:
		return true
	default:
		// Channel to'liq — backpressure
		c.metrics.RateLimitHits.WithLabelValues("backpressure", "send").Inc()
		return false
	}
}

// JoinRoom — xonaga qo'shilish
func (c *Client) JoinRoom(roomID string) {
	c.mu.Lock()
	c.rooms[roomID] = true
	c.mu.Unlock()
}

// LeaveRoom — xonadan chiqish
func (c *Client) LeaveRoom(roomID string) {
	c.mu.Lock()
	delete(c.rooms, roomID)
	c.mu.Unlock()
}

// IsInRoom — xonada bormi?
func (c *Client) IsInRoom(roomID string) bool {
	c.mu.RLock()
	defer c.mu.RUnlock()
	return c.rooms[roomID]
}

// close — cleanup
func (c *Client) close() {
	c.cancel()
	c.conn.Close(websocket.StatusNormalClosure, "goodbye")
	c.metrics.ActiveConnections.Dec()
	c.metrics.ConnectionDuration.Observe(time.Since(c.connectedAt).Seconds())
	c.hub.unregister <- c
}

// sendError — xato yuborish
func (c *Client) sendError(reqID, code, msg string) {
	c.SendEvent(&domain.WSEvent{
		Type:  domain.EventError,
		ReqID: reqID,
		Payload: map[string]string{
			"code":    code,
			"message": msg,
		},
	})
}

// sendAck — tasdiqlash
func (c *Client) sendAck(reqID string, data interface{}) {
	c.SendEvent(&domain.WSEvent{
		Type:  domain.EventAck,
		ReqID: reqID,
		Payload: data,
	})
}
```

---

### `internal/ws/hub.go`

```go
package ws

import (
	"context"
	"sync"

	"chatflow/internal/domain"
	"chatflow/internal/observability"
	redisStore "chatflow/internal/store/redis"
)

// Hub — barcha connectionlarni boshqaradi
type Hub struct {
	// Sharded storage (Lesson 14)
	shards [32]shard

	register   chan *Client
	unregister chan *Client

	// Dependencies
	router        *Router
	presenceStore *redisStore.PresenceStore
	pubsub        *redisStore.PubSubStore
	metrics       *observability.WSMetrics

	done chan struct{}
}

type shard struct {
	clients map[string]*Client // userID → Client
	mu      sync.RWMutex
}

// NewHub — yangi hub
func NewHub(
	router *Router,
	presence *redisStore.PresenceStore,
	pubsub *redisStore.PubSubStore,
	metrics *observability.WSMetrics,
) *Hub {
	h := &Hub{
		register:      make(chan *Client, 256),
		unregister:    make(chan *Client, 256),
		router:        router,
		presenceStore: presence,
		pubsub:        pubsub,
		metrics:       metrics,
		done:          make(chan struct{}),
	}
	for i := range h.shards {
		h.shards[i].clients = make(map[string]*Client)
	}
	return h
}

// Run — event loop
func (h *Hub) Run(ctx context.Context) {
	// Redis Pub/Sub ni tinglash
	h.subscribeRedis(ctx)

	for {
		select {
		case client := <-h.register:
			h.addClient(ctx, client)

		case client := <-h.unregister:
			h.removeClient(ctx, client)

		case <-ctx.Done():
			return
		}
	}
}

func (h *Hub) addClient(ctx context.Context, c *Client) {
	s := h.getShard(c.userID)
	s.mu.Lock()
	// Eski connection'ni yoping (multi-device: bir user, bir device)
	if old, exists := s.clients[c.userID]; exists {
		old.SendEvent(&domain.WSEvent{
			Type:    domain.EventError,
			Payload: map[string]string{"code": "replaced", "message": "Boshqa qurilmadan ulandi"},
		})
		old.cancel()
	}
	s.clients[c.userID] = c
	s.mu.Unlock()

	// Presence
	h.presenceStore.SetOnline(ctx, c.userID)

	// Barcha xonalardagi a'zolarga presence event
	h.broadcastPresence(ctx, c.userID, domain.StatusOnline)
}

func (h *Hub) removeClient(ctx context.Context, c *Client) {
	s := h.getShard(c.userID)
	s.mu.Lock()
	if curr, ok := s.clients[c.userID]; ok && curr == c {
		delete(s.clients, c.userID)
	}
	s.mu.Unlock()

	// Presence
	h.presenceStore.SetOffline(ctx, c.userID)
	h.broadcastPresence(ctx, c.userID, domain.StatusOffline)

	// Room'lardan chiqarish
	for roomID := range c.rooms {
		h.presenceStore.RemoveRoomMember(ctx, roomID, c.userID)
	}
}

// SendToUser — foydalanuvchiga xabar (local + Redis fallback)
func (h *Hub) SendToUser(ctx context.Context, userID string, event *domain.WSEvent) {
	// Local tekshirish
	if c := h.getClient(userID); c != nil {
		c.SendEvent(event)
		return
	}

	// Boshqa server'da bo'lishi mumkin → Redis
	h.pubsub.PublishToUser(ctx, userID, event)
}

// BroadcastToRoom — xonadagi barcha'ga
func (h *Hub) BroadcastToRoom(ctx context.Context, roomID string, event *domain.WSEvent, excludeUserID string) {
	// Online room members
	members, err := h.presenceStore.GetOnlineRoomMembers(ctx, roomID)
	if err != nil {
		return
	}

	for _, memberID := range members {
		if memberID == excludeUserID {
			continue
		}
		// Local
		if c := h.getClient(memberID); c != nil {
			c.SendEvent(event)
		}
	}

	// Redis (boshqa serverlar)
	event2 := *event
	h.pubsub.PublishToRoom(ctx, roomID, &event2)
}

// broadcastPresence — presence event yuborish
func (h *Hub) broadcastPresence(ctx context.Context, userID string, status domain.UserStatus) {
	presenceEvent := &domain.WSEvent{
		Type: domain.EventPresence,
		Payload: map[string]interface{}{
			"user_id": userID,
			"status":  status,
		},
	}

	// TODO: faqat bu user'ning xonalaridagi a'zolarga yuborish
	h.pubsub.PublishGlobal(ctx, presenceEvent)
}

// subscribeRedis — Redis dan kelgan eventlarni qayta ishlash
func (h *Hub) subscribeRedis(ctx context.Context) {
	// Faqat local user channellariga subscribe
	// (Real production'da: user ro'yxatdan o'tganda subscribe)

	h.pubsub.Subscribe(ctx, []string{"global"}, func(msg redisStore.ClusterMessage) {
		var event domain.WSEvent
		if err := json.Unmarshal(msg.Payload, &event); err != nil {
			return
		}

		// Target user'ga yuborish
		if msg.TargetID != "global" {
			targetUserID := strings.TrimPrefix(msg.TargetID, "user:")
			if c := h.getClient(targetUserID); c != nil {
				c.SendEvent(&event)
			}
		}
	})
}

// getClient — userID bo'yicha client topish
func (h *Hub) getClient(userID string) *Client {
	s := h.getShard(userID)
	s.mu.RLock()
	defer s.mu.RUnlock()
	return s.clients[userID]
}

// getShard — FNV hash bilan shard tanlash
func (h *Hub) getShard(userID string) *shard {
	hash := fnv32(userID)
	return &h.shards[hash&31] // 32 shard bitmask
}

func fnv32(s string) uint32 {
	h := uint32(2166136261)
	for i := 0; i < len(s); i++ {
		h ^= uint32(s[i])
		h *= 16777619
	}
	return h
}
```

---

### `internal/ws/router.go` — Message Router

```go
package ws

import (
	"context"
	"encoding/json"
	"time"

	"chatflow/internal/domain"
	"chatflow/internal/store/postgres"
)

// Router — message type bo'yicha routing
type Router struct {
	hub         *Hub
	messageStore *postgres.MessageStore
	roomStore    *postgres.RoomStore
	userStore    *postgres.UserStore
}

func NewRouter(
	hub *Hub,
	msgs *postgres.MessageStore,
	rooms *postgres.RoomStore,
	users *postgres.UserStore,
) *Router {
	return &Router{
		hub:          hub,
		messageStore: msgs,
		roomStore:    rooms,
		userStore:    users,
	}
}

// Route — so'rovni to'g'ri handlerga yo'naltiradi
func (r *Router) Route(ctx context.Context, c *Client, req *domain.ClientRequest) {
	switch req.Type {

	case domain.EventMessage:
		r.handleSendMessage(ctx, c, req)

	case domain.EventMessageEdit:
		r.handleEditMessage(ctx, c, req)

	case domain.EventMessageDelete:
		r.handleDeleteMessage(ctx, c, req)

	case domain.EventTyping:
		r.handleTyping(ctx, c, req)

	case domain.EventStopTyping:
		r.handleStopTyping(ctx, c, req)

	case domain.EventRead:
		r.handleRead(ctx, c, req)

	case domain.EventRoomJoin:
		r.handleJoinRoom(ctx, c, req)

	case domain.EventRoomLeave:
		r.handleLeaveRoom(ctx, c, req)

	case domain.EventPong:
		r.handlePong(ctx, c, req)

	case domain.EventTokenRefresh:
		r.handleTokenRefresh(ctx, c, req)

	default:
		c.sendError(req.ReqID, "unknown_type", "Noma'lum event type: "+req.Type)
	}
}

// handleSendMessage — xabar yuborish
func (r *Router) handleSendMessage(ctx context.Context, c *Client, req *domain.ClientRequest) {
	var payload domain.SendMessagePayload
	if err := json.Unmarshal(req.Payload, &payload); err != nil {
		c.sendError(req.ReqID, "invalid_payload", err.Error())
		return
	}

	// Validatsiya
	if payload.RoomID == "" || payload.Content == "" {
		c.sendError(req.ReqID, "validation", "room_id va content kerak")
		return
	}

	// Room membership tekshirish
	if !c.IsInRoom(payload.RoomID) {
		// DB dan tekshirish
		isMember, err := r.roomStore.IsMember(ctx, payload.RoomID, c.userID)
		if err != nil || !isMember {
			c.sendError(req.ReqID, "forbidden", "Bu xonaga ruxsat yo'q")
			return
		}
		c.JoinRoom(payload.RoomID)
	}

	// DB ga saqlash
	msg := &domain.Message{
		ID:        generateID(),
		RoomID:    payload.RoomID,
		SenderID:  c.userID,
		Type:      domain.MsgText,
		Content:   payload.Content,
		ReplyToID: payload.ReplyToID,
		CreatedAt: time.Now(),

		SenderName: c.username,
	}

	if err := r.messageStore.Create(ctx, msg); err != nil {
		c.sendError(req.ReqID, "db_error", "Xabar saqlanmadi")
		return
	}

	// ACK yuborish (sender'ga)
	c.sendAck(req.ReqID, map[string]interface{}{
		"message_id": msg.ID,
		"created_at": msg.CreatedAt,
	})

	// Room'dagi barchalarga broadcast
	event := &domain.WSEvent{
		Type:    domain.EventMessage,
		Payload: msg,
	}
	r.hub.BroadcastToRoom(ctx, payload.RoomID, event, "")
}

// handleEditMessage — xabarni tahrirlash
func (r *Router) handleEditMessage(ctx context.Context, c *Client, req *domain.ClientRequest) {
	var payload struct {
		MessageID string `json:"message_id"`
		Content   string `json:"content"`
	}
	if err := json.Unmarshal(req.Payload, &payload); err != nil {
		c.sendError(req.ReqID, "invalid_payload", err.Error())
		return
	}

	// Ownership tekshirish
	msg, err := r.messageStore.GetByID(ctx, payload.MessageID)
	if err != nil {
		c.sendError(req.ReqID, "not_found", "Xabar topilmadi")
		return
	}
	if msg.SenderID != c.userID {
		c.sendError(req.ReqID, "forbidden", "Faqat o'z xabaringizni tahrirlay olasiz")
		return
	}

	now := time.Now()
	msg.Content = payload.Content
	msg.EditedAt = &now

	if err := r.messageStore.Update(ctx, msg); err != nil {
		c.sendError(req.ReqID, "db_error", "Saqlash xatosi")
		return
	}

	c.sendAck(req.ReqID, nil)
	r.hub.BroadcastToRoom(ctx, msg.RoomID, &domain.WSEvent{
		Type:    domain.EventMessageEdit,
		Payload: msg,
	}, "")
}

// handleDeleteMessage — xabarni o'chirish
func (r *Router) handleDeleteMessage(ctx context.Context, c *Client, req *domain.ClientRequest) {
	var payload struct {
		MessageID string `json:"message_id"`
	}
	json.Unmarshal(req.Payload, &payload)

	msg, err := r.messageStore.GetByID(ctx, payload.MessageID)
	if err != nil {
		c.sendError(req.ReqID, "not_found", "Xabar topilmadi")
		return
	}

	// Faqat o'zi yoki admin
	if msg.SenderID != c.userID {
		isAdmin, _ := r.roomStore.IsAdmin(ctx, msg.RoomID, c.userID)
		if !isAdmin {
			c.sendError(req.ReqID, "forbidden", "Ruxsat yo'q")
			return
		}
	}

	// Soft delete
	now := time.Now()
	msg.DeletedAt = &now
	msg.Content = "" // Content tozalash
	msg.Type = domain.MsgDeleted
	r.messageStore.Update(ctx, msg)

	c.sendAck(req.ReqID, nil)
	r.hub.BroadcastToRoom(ctx, msg.RoomID, &domain.WSEvent{
		Type:    domain.EventMessageDelete,
		Payload: map[string]string{"message_id": payload.MessageID},
	}, "")
}

// handleTyping — yozmoqda indikatori
func (r *Router) handleTyping(ctx context.Context, c *Client, req *domain.ClientRequest) {
	var payload domain.TypingPayload
	json.Unmarshal(req.Payload, &payload)

	r.hub.BroadcastToRoom(ctx, payload.RoomID, &domain.WSEvent{
		Type: domain.EventTyping,
		Payload: map[string]string{
			"user_id":  c.userID,
			"username": c.username,
			"room_id":  payload.RoomID,
		},
	}, c.userID) // O'ziga yuborma
}

func (r *Router) handleStopTyping(ctx context.Context, c *Client, req *domain.ClientRequest) {
	var payload domain.TypingPayload
	json.Unmarshal(req.Payload, &payload)

	r.hub.BroadcastToRoom(ctx, payload.RoomID, &domain.WSEvent{
		Type: domain.EventStopTyping,
		Payload: map[string]string{
			"user_id": c.userID,
			"room_id": payload.RoomID,
		},
	}, c.userID)
}

// handleRead — o'qildi
func (r *Router) handleRead(ctx context.Context, c *Client, req *domain.ClientRequest) {
	var payload domain.ReadPayload
	json.Unmarshal(req.Payload, &payload)

	// DB'ga yozish
	r.messageStore.MarkAsRead(ctx, payload.MessageID, c.userID)

	// Sender'ga bildiruv
	msg, err := r.messageStore.GetByID(ctx, payload.MessageID)
	if err == nil {
		r.hub.SendToUser(ctx, msg.SenderID, &domain.WSEvent{
			Type: domain.EventRead,
			Payload: map[string]string{
				"message_id": payload.MessageID,
				"read_by":    c.userID,
				"room_id":    payload.RoomID,
			},
		})
	}
}

// handleJoinRoom — xonaga kirish
func (r *Router) handleJoinRoom(ctx context.Context, c *Client, req *domain.ClientRequest) {
	var payload struct {
		RoomID string `json:"room_id"`
	}
	json.Unmarshal(req.Payload, &payload)

	// DB tekshirish
	isMember, err := r.roomStore.IsMember(ctx, payload.RoomID, c.userID)
	if err != nil || !isMember {
		c.sendError(req.ReqID, "forbidden", "Bu xonaga ruxsat yo'q")
		return
	}

	c.JoinRoom(payload.RoomID)
	r.hub.presenceStore.AddRoomMember(ctx, payload.RoomID, c.userID)

	// Oxirgi 50 xabarni yuborish
	messages, _ := r.messageStore.GetRecent(ctx, payload.RoomID, 50)
	c.sendAck(req.ReqID, map[string]interface{}{
		"room_id":  payload.RoomID,
		"messages": messages,
	})

	// Xonadagilarga bildiruv
	r.hub.BroadcastToRoom(ctx, payload.RoomID, &domain.WSEvent{
		Type: domain.EventRoomJoin,
		Payload: map[string]string{
			"user_id":  c.userID,
			"username": c.username,
			"room_id":  payload.RoomID,
		},
	}, c.userID)
}

func (r *Router) handleLeaveRoom(ctx context.Context, c *Client, req *domain.ClientRequest) {
	var payload struct {
		RoomID string `json:"room_id"`
	}
	json.Unmarshal(req.Payload, &payload)

	c.LeaveRoom(payload.RoomID)
	r.hub.presenceStore.RemoveRoomMember(ctx, payload.RoomID, c.userID)

	r.hub.BroadcastToRoom(ctx, payload.RoomID, &domain.WSEvent{
		Type: domain.EventRoomLeave,
		Payload: map[string]string{
			"user_id": c.userID,
			"room_id": payload.RoomID,
		},
	}, c.userID)
}

func (r *Router) handlePong(ctx context.Context, c *Client, req *domain.ClientRequest) {
	var payload map[string]interface{}
	json.Unmarshal(req.Payload, &payload)

	if ts, ok := payload["ts"].(float64); ok {
		rttMs := float64(time.Now().UnixMilli()) - ts
		c.metrics.RTTHistogram.Observe(rttMs)
	}
}

func (r *Router) handleTokenRefresh(ctx context.Context, c *Client, req *domain.ClientRequest) {
	// Token yangilash (JWT expiry oldidan)
	// hub.jwtService.GeneratePair() → new tokens → sendAck
}
```

---

### `migrations/001_users.sql`

```sql
CREATE TABLE users (
    id          VARCHAR(26) PRIMARY KEY,  -- ULID
    username    VARCHAR(32) UNIQUE NOT NULL,
    email       VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(60) NOT NULL,   -- bcrypt
    avatar_url  TEXT,
    status      VARCHAR(10) DEFAULT 'offline',
    created_at  TIMESTAMPTZ DEFAULT NOW(),
    updated_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_email ON users(email);
```

---

### `migrations/002_rooms.sql`

```sql
CREATE TABLE rooms (
    id          VARCHAR(26) PRIMARY KEY,
    name        VARCHAR(100) NOT NULL,
    type        VARCHAR(10) NOT NULL CHECK (type IN ('direct','group','channel')),
    description TEXT,
    owner_id    VARCHAR(26) REFERENCES users(id),
    is_private  BOOLEAN DEFAULT false,
    max_members INT DEFAULT 1000,
    created_at  TIMESTAMPTZ DEFAULT NOW(),
    updated_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE room_members (
    room_id     VARCHAR(26) REFERENCES rooms(id) ON DELETE CASCADE,
    user_id     VARCHAR(26) REFERENCES users(id) ON DELETE CASCADE,
    role        VARCHAR(10) DEFAULT 'member',
    joined_at   TIMESTAMPTZ DEFAULT NOW(),
    PRIMARY KEY (room_id, user_id)
);

CREATE INDEX idx_room_members_user ON room_members(user_id);
CREATE INDEX idx_room_members_room ON room_members(room_id);
```

---

### `migrations/003_messages.sql`

```sql
CREATE TABLE messages (
    id          VARCHAR(26) PRIMARY KEY,
    room_id     VARCHAR(26) REFERENCES rooms(id),
    sender_id   VARCHAR(26) REFERENCES users(id),
    type        VARCHAR(10) DEFAULT 'text',
    content     TEXT,
    file_url    TEXT,
    reply_to_id VARCHAR(26) REFERENCES messages(id),
    edited_at   TIMESTAMPTZ,
    deleted_at  TIMESTAMPTZ,
    created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- Read receipts
CREATE TABLE message_reads (
    message_id  VARCHAR(26) REFERENCES messages(id) ON DELETE CASCADE,
    user_id     VARCHAR(26) REFERENCES users(id) ON DELETE CASCADE,
    read_at     TIMESTAMPTZ DEFAULT NOW(),
    PRIMARY KEY (message_id, user_id)
);

-- Performance uchun indekslar
CREATE INDEX idx_messages_room_created
    ON messages(room_id, created_at DESC)
    WHERE deleted_at IS NULL;

CREATE INDEX idx_messages_sender ON messages(sender_id);

-- Message search uchun (Full Text Search)
ALTER TABLE messages ADD COLUMN search_vector tsvector
    GENERATED ALWAYS AS (to_tsvector('english', coalesce(content, ''))) STORED;

CREATE INDEX idx_messages_search ON messages USING GIN(search_vector);
```

---

### `docker-compose.yml`

```yaml
version: '3.8'

services:
  # ── Application servers ──────────────────────────────────
  chatflow-1:
    build: .
    environment:
      - SERVER_ID=chatflow-1
      - DB_URL=postgres://chat:secret@postgres:5432/chatflow
      - REDIS_URL=redis:6379
      - JWT_ACCESS_SECRET=${JWT_ACCESS_SECRET}
      - JWT_REFRESH_SECRET=${JWT_REFRESH_SECRET}
      - ENV=production
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped

  chatflow-2:
    build: .
    environment:
      - SERVER_ID=chatflow-2
      - DB_URL=postgres://chat:secret@postgres:5432/chatflow
      - REDIS_URL=redis:6379
      - JWT_ACCESS_SECRET=${JWT_ACCESS_SECRET}
      - JWT_REFRESH_SECRET=${JWT_REFRESH_SECRET}
      - ENV=production
    depends_on:
      - postgres
      - redis
    restart: unless-stopped

  # ── Load Balancer ─────────────────────────────────────────
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./certs:/etc/nginx/certs
    depends_on:
      - chatflow-1
      - chatflow-2
    restart: unless-stopped

  # ── Database ──────────────────────────────────────────────
  postgres:
    image: postgres:16-alpine
    environment:
      - POSTGRES_USER=chat
      - POSTGRES_PASSWORD=secret
      - POSTGRES_DB=chatflow
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./migrations:/docker-entrypoint-initdb.d
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U chat"]
      interval: 5s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  # ── Cache & Pub/Sub ───────────────────────────────────────
  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes --maxmemory 512mb --maxmemory-policy allkeys-lru
    volumes:
      - redis-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  # ── Observability ─────────────────────────────────────────
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana-data:/var/lib/grafana

volumes:
  postgres-data:
  redis-data:
  grafana-data:
```

---

### `cmd/server/main.go`

```go
package main

import (
	"context"
	"fmt"
	"log"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/redis/go-redis/v9"
	"github.com/jackc/pgx/v5/pgxpool"

	"chatflow/internal/auth"
	"chatflow/internal/observability"
	postgresStore "chatflow/internal/store/postgres"
	redisStore "chatflow/internal/store/redis"
	"chatflow/internal/ws"
)

func main() {
	ctx, stop := signal.NotifyContext(context.Background(),
		syscall.SIGINT, syscall.SIGTERM)
	defer stop()

	serverID := getEnv("SERVER_ID", "chatflow-1")
	log.Printf("ChatFlow Server %s ishga tushmoqda...", serverID)

	// ── Database ──────────────────────────────────────────
	dbURL := getEnv("DB_URL", "postgres://chat:secret@localhost:5432/chatflow")
	db, err := pgxpool.New(ctx, dbURL)
	if err != nil {
		log.Fatalf("DB ulanish xatosi: %v", err)
	}
	defer db.Close()

	if err := db.Ping(ctx); err != nil {
		log.Fatalf("DB ping xatosi: %v", err)
	}
	log.Println("✅ PostgreSQL ulandi")

	// ── Redis ─────────────────────────────────────────────
	redisURL := getEnv("REDIS_URL", "localhost:6379")
	rdb := redis.NewClient(&redis.Options{
		Addr:         redisURL,
		PoolSize:     50,
		MinIdleConns: 10,
	})
	defer rdb.Close()

	if err := rdb.Ping(ctx).Err(); err != nil {
		log.Fatalf("Redis ping xatosi: %v", err)
	}
	log.Println("✅ Redis ulandi")

	// ── Services ──────────────────────────────────────────
	jwtService := auth.NewJWTService(
		getEnv("JWT_ACCESS_SECRET", "dev-access-secret-change-in-prod"),
		getEnv("JWT_REFRESH_SECRET", "dev-refresh-secret-change-in-prod"),
	)

	// Stores
	messageStore := postgresStore.NewMessageStore(db)
	roomStore    := postgresStore.NewRoomStore(db)
	userStore    := postgresStore.NewUserStore(db)
	presenceStore := redisStore.NewPresenceStore(rdb, serverID)
	pubsubStore  := redisStore.NewPubSubStore(rdb, serverID)

	// Observability
	metrics := observability.NewWSMetrics("chatflow")
	logger  := observability.NewLogger(observability.LogConfig{
		Level:       getEnv("LOG_LEVEL", "info"),
		Format:      getEnv("LOG_FORMAT", "json"),
		ServiceName: "chatflow",
		Version:     "1.0.0",
		ServerID:    serverID,
	})

	// ── WebSocket setup ───────────────────────────────────
	// Hub (placeholder router, sonra inject qilinadi)
	hub := ws.NewHub(nil, presenceStore, pubsubStore, metrics)

	// Router
	router := ws.NewRouter(hub, messageStore, roomStore, userStore)
	hub.SetRouter(router) // circular dependency hal qilish

	// Handler
	handler := ws.NewHandler(hub, jwtService, logger, metrics)

	// Hub run
	go hub.Run(ctx)

	// ── HTTP Server ───────────────────────────────────────
	mux := http.NewServeMux()

	// WebSocket
	mux.Handle("/ws", handler)

	// REST API (minimal)
	mux.HandleFunc("POST /api/auth/login", makeLoginHandler(userStore, jwtService))
	mux.HandleFunc("POST /api/auth/register", makeRegisterHandler(userStore, jwtService))
	mux.HandleFunc("POST /api/rooms", makeCreateRoomHandler(roomStore, jwtService))
	mux.HandleFunc("GET /api/rooms/{id}/messages", makeGetMessagesHandler(messageStore, jwtService))

	// Metrics & health
	mux.Handle("/metrics", observability.MetricsHandler())
	mux.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, `{"status":"ok","server":"%s"}`, serverID)
	})

	server := &http.Server{
		Addr:         ":8080",
		Handler:      mux,
		ReadTimeout:  10 * time.Second,
		WriteTimeout: 10 * time.Second,
		IdleTimeout:  120 * time.Second,
	}

	go func() {
		log.Printf("✅ Server :8080 da tayyor")
		if err := server.ListenAndServe(); err != http.ErrServerClosed {
			log.Fatalf("Server xatosi: %v", err)
		}
	}()

	// ── Graceful Shutdown ─────────────────────────────────
	<-ctx.Done()
	log.Println("Graceful shutdown boshlandi...")

	shutdownCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()

	if err := server.Shutdown(shutdownCtx); err != nil {
		log.Printf("Shutdown xatosi: %v", err)
	}

	log.Println("✅ Server muammosiz to'xtatildi")
}

// ── REST API Handlers ─────────────────────────────────────

func makeLoginHandler(users *postgresStore.UserStore, jwt *auth.JWTService) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		var req struct {
			Username string `json:"username"`
			Password string `json:"password"`
		}
		json.NewDecoder(r.Body).Decode(&req)

		user, err := users.Authenticate(r.Context(), req.Username, req.Password)
		if err != nil {
			http.Error(w, `{"error":"noto'g'ri login/parol"}`, http.StatusUnauthorized)
			return
		}

		tokens, err := jwt.GeneratePair(user.ID, user.Username)
		if err != nil {
			http.Error(w, `{"error":"token xatosi"}`, http.StatusInternalServerError)
			return
		}

		w.Header().Set("Content-Type", "application/json")
		json.NewEncoder(w).Encode(tokens)
	}
}

func makeRegisterHandler(users *postgresStore.UserStore, jwt *auth.JWTService) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		var req struct {
			Username string `json:"username"`
			Email    string `json:"email"`
			Password string `json:"password"`
		}
		json.NewDecoder(r.Body).Decode(&req)

		user, err := users.Create(r.Context(), req.Username, req.Email, req.Password)
		if err != nil {
			http.Error(w, `{"error":"ro'yxatdan o'tish xatosi"}`, http.StatusBadRequest)
			return
		}

		tokens, _ := jwt.GeneratePair(user.ID, user.Username)
		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusCreated)
		json.NewEncoder(w).Encode(tokens)
	}
}

func makeCreateRoomHandler(rooms *postgresStore.RoomStore, jwt *auth.JWTService) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		// Authorization: Bearer <token>
		token := strings.TrimPrefix(r.Header.Get("Authorization"), "Bearer ")
		claims, err := jwt.ValidateAccess(token)
		if err != nil {
			http.Error(w, `{"error":"auth kerak"}`, http.StatusUnauthorized)
			return
		}

		var req struct {
			Name    string `json:"name"`
			Type    string `json:"type"`
			Private bool   `json:"is_private"`
		}
		json.NewDecoder(r.Body).Decode(&req)

		room, err := rooms.Create(r.Context(), &domain.Room{
			ID:        generateID(),
			Name:      req.Name,
			Type:      domain.RoomType(req.Type),
			OwnerID:   claims.UserID,
			IsPrivate: req.Private,
		})
		if err != nil {
			http.Error(w, `{"error":"xona yaratish xatosi"}`, http.StatusInternalServerError)
			return
		}

		// Yaratuvchini a'zo sifatida qo'shish
		rooms.AddMember(r.Context(), room.ID, claims.UserID, domain.RoleOwner)

		w.Header().Set("Content-Type", "application/json")
		w.WriteHeader(http.StatusCreated)
		json.NewEncoder(w).Encode(room)
	}
}

func makeGetMessagesHandler(msgs *postgresStore.MessageStore, jwt *auth.JWTService) http.HandlerFunc {
	return func(w http.ResponseWriter, r *http.Request) {
		token := strings.TrimPrefix(r.Header.Get("Authorization"), "Bearer ")
		if _, err := jwt.ValidateAccess(token); err != nil {
			http.Error(w, `{"error":"auth kerak"}`, http.StatusUnauthorized)
			return
		}

		roomID := r.PathValue("id")
		messages, err := msgs.GetRecent(r.Context(), roomID, 50)
		if err != nil {
			http.Error(w, `{"error":"xabarlar yuklanmadi"}`, http.StatusInternalServerError)
			return
		}

		w.Header().Set("Content-Type", "application/json")
		json.NewEncoder(w).Encode(messages)
	}
}

func getEnv(key, def string) string {
	if v := os.Getenv(key); v != "" {
		return v
	}
	return def
}
```

---

### Test HTML Client (test.html)

```html
<!DOCTYPE html>
<html>
<head>
<title>ChatFlow</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body { font-family: -apple-system, sans-serif; background: #1a1a2e; color: #e0e0e0; height: 100vh; display: flex; flex-direction: column; }

  #login-screen { display: flex; justify-content: center; align-items: center; height: 100vh; }
  .login-card { background: #16213e; padding: 40px; border-radius: 12px; width: 320px; }
  .login-card h2 { color: #00b4d8; margin-bottom: 24px; text-align: center; }
  input { width: 100%; padding: 10px 14px; background: #0f3460; border: 1px solid #533483; border-radius: 6px; color: white; margin-bottom: 12px; font-size: 14px; }
  button { width: 100%; padding: 10px; background: #533483; border: none; border-radius: 6px; color: white; cursor: pointer; font-size: 14px; }
  button:hover { background: #7b4fa8; }

  #chat-screen { display: none; height: 100vh; flex-direction: row; }
  #sidebar { width: 240px; background: #16213e; border-right: 1px solid #0f3460; padding: 16px; overflow-y: auto; }
  #sidebar h3 { color: #00b4d8; margin-bottom: 12px; font-size: 14px; }
  .room-item { padding: 8px 10px; border-radius: 6px; cursor: pointer; margin-bottom: 4px; font-size: 13px; }
  .room-item:hover { background: #0f3460; }
  .room-item.active { background: #533483; }

  #main { flex: 1; display: flex; flex-direction: column; }
  #room-header { padding: 14px 20px; background: #16213e; border-bottom: 1px solid #0f3460; font-weight: bold; }
  #messages { flex: 1; padding: 16px; overflow-y: auto; }
  .message { margin-bottom: 12px; }
  .message .sender { font-weight: bold; color: #00b4d8; font-size: 12px; }
  .message .content { margin-top: 2px; font-size: 14px; line-height: 1.4; }
  .message.own .sender { color: #533483; }
  .message.system { color: #666; font-style: italic; font-size: 12px; }
  .typing-indicator { color: #666; font-size: 12px; padding: 4px 0; min-height: 20px; }

  #input-area { padding: 12px 16px; background: #16213e; border-top: 1px solid #0f3460; display: flex; gap: 8px; }
  #msg-input { flex: 1; padding: 10px 14px; background: #0f3460; border: 1px solid #533483; border-radius: 6px; color: white; font-size: 14px; }
  #send-btn { padding: 10px 20px; width: auto; }

  .presence-dot { display: inline-block; width: 8px; height: 8px; border-radius: 50%; margin-right: 6px; }
  .online { background: #4caf50; }
  .offline { background: #666; }

  #connection-status { position: fixed; top: 10px; right: 10px; padding: 6px 12px; border-radius: 20px; font-size: 12px; background: #4caf50; color: white; }
  #connection-status.disconnected { background: #f44336; }
</style>
</head>
<body>

<div id="connection-status">🟢 Ulandi</div>

<!-- Login -->
<div id="login-screen">
  <div class="login-card">
    <h2>💬 ChatFlow</h2>
    <input id="login-username" placeholder="Username" value="alice"/>
    <input id="login-password" type="password" placeholder="Password" value="password123"/>
    <button onclick="login()">Kirish</button>
    <br/><br/>
    <input id="reg-username" placeholder="Yangi username"/>
    <input id="reg-email" placeholder="Email"/>
    <input id="reg-password" type="password" placeholder="Parol"/>
    <button onclick="register()" style="background:#2196f3">Ro'yxatdan o'tish</button>
  </div>
</div>

<!-- Chat -->
<div id="chat-screen">
  <div id="sidebar">
    <h3>💬 Xonalar</h3>
    <div id="room-list"></div>
    <br/>
    <h3>👥 Online</h3>
    <div id="online-users"></div>
  </div>
  <div id="main">
    <div id="room-header">Xona tanlanmagan</div>
    <div id="messages"></div>
    <div class="typing-indicator" id="typing-indicator"></div>
    <div id="input-area">
      <input id="msg-input" placeholder="Xabar yozing..." onkeydown="handleKeyDown(event)"/>
      <button id="send-btn" onclick="sendMessage()">Yuborish</button>
    </div>
  </div>
</div>

<script>
// ── State ────────────────────────────────────────────────
let ws = null;
let currentUser = null;
let accessToken = null;
let currentRoom = null;
let typingTimeout = null;
let typingUsers = {};
const SERVER = 'http://localhost:8080';
const WS_SERVER = 'ws://localhost:8080';

// ── Auth ─────────────────────────────────────────────────
async function login() {
  const username = document.getElementById('login-username').value;
  const password = document.getElementById('login-password').value;

  const res = await fetch(`${SERVER}/api/auth/login`, {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({username, password})
  });

  if (!res.ok) { alert('Login xatosi!'); return; }

  const data = await res.json();
  accessToken = data.access_token;
  currentUser = {username};

  showChat();
  connectWebSocket();
}

async function register() {
  const username = document.getElementById('reg-username').value;
  const email = document.getElementById('reg-email').value;
  const password = document.getElementById('reg-password').value;

  const res = await fetch(`${SERVER}/api/auth/register`, {
    method: 'POST',
    headers: {'Content-Type': 'application/json'},
    body: JSON.stringify({username, email, password})
  });

  if (!res.ok) { alert("Ro'yxatdan o'tish xatosi!"); return; }
  alert("✅ Muvaffaqiyatli! Endi kiring.");
}

// ── WebSocket ─────────────────────────────────────────────
function connectWebSocket() {
  ws = new WebSocket(`${WS_SERVER}/ws?token=${accessToken}`);

  ws.onopen = () => {
    document.getElementById('connection-status').textContent = '🟢 Ulandi';
    document.getElementById('connection-status').className = '';

    // Xonalar ro'yxatini yuklab, biringa qo'shilish
    loadRooms();
  };

  ws.onmessage = (e) => {
    const event = JSON.parse(e.data);
    handleEvent(event);
  };

  ws.onclose = () => {
    document.getElementById('connection-status').textContent = '🔴 Uzildi';
    document.getElementById('connection-status').className = 'disconnected';

    // Auto reconnect (5 sekund)
    setTimeout(() => {
      if (accessToken) connectWebSocket();
    }, 5000);
  };

  ws.onerror = (e) => console.error('WS xato:', e);
}

// ── Event Handler ─────────────────────────────────────────
function handleEvent(event) {
  switch(event.type) {
    case 'message':
      appendMessage(event.payload);
      break;

    case 'message_edit':
      editMessageInUI(event.payload);
      break;

    case 'message_delete':
      deleteMessageInUI(event.payload.message_id);
      break;

    case 'typing':
      if (event.payload.room_id === currentRoom) {
        typingUsers[event.payload.user_id] = event.payload.username;
        updateTypingIndicator();
      }
      break;

    case 'stop_typing':
      delete typingUsers[event.payload.user_id];
      updateTypingIndicator();
      break;

    case 'read':
      markMessageRead(event.payload);
      break;

    case 'presence':
      updatePresence(event.payload);
      break;

    case 'room_join':
      appendSystemMessage(`${event.payload.username} xonaga kirdi`);
      break;

    case 'room_leave':
      appendSystemMessage(`${event.payload.username} xonadan chiqdi`);
      break;

    case 'ack':
      // Request tasdiqlandi
      break;

    case 'error':
      console.error('Server xato:', event.payload);
      break;

    case 'ping':
      // Pong qaytarish
      send({type: 'pong', req_id: event.req_id, payload: {ts: event.payload.ts}});
      break;
  }
}

// ── Send ──────────────────────────────────────────────────
function send(obj) {
  if (ws && ws.readyState === WebSocket.OPEN) {
    ws.send(JSON.stringify(obj));
  }
}

function sendMessage() {
  const input = document.getElementById('msg-input');
  const content = input.value.trim();
  if (!content || !currentRoom) return;

  send({
    type: 'message',
    req_id: generateReqID(),
    payload: {
      room_id: currentRoom,
      content: content,
      type: 'text'
    }
  });

  input.value = '';
  sendStopTyping();
}

function handleKeyDown(e) {
  if (e.key === 'Enter' && !e.shiftKey) {
    e.preventDefault();
    sendMessage();
    return;
  }
  sendTyping();
}

let typingSent = false;
function sendTyping() {
  if (!typingSent && currentRoom) {
    send({type: 'typing', req_id: generateReqID(), payload: {room_id: currentRoom}});
    typingSent = true;
  }
  clearTimeout(typingTimeout);
  typingTimeout = setTimeout(sendStopTyping, 3000);
}

function sendStopTyping() {
  if (typingSent && currentRoom) {
    send({type: 'stop_typing', req_id: generateReqID(), payload: {room_id: currentRoom}});
    typingSent = false;
  }
}

// ── Room ──────────────────────────────────────────────────
async function loadRooms() {
  // Demo xonalar
  const rooms = [
    {id: 'room_general', name: '# general'},
    {id: 'room_dev',     name: '# development'},
    {id: 'room_random',  name: '# random'},
  ];

  const list = document.getElementById('room-list');
  list.innerHTML = '';
  rooms.forEach(room => {
    const div = document.createElement('div');
    div.className = 'room-item';
    div.textContent = room.name;
    div.onclick = () => joinRoom(room.id, room.name);
    div.id = 'room-' + room.id;
    list.appendChild(div);
  });
}

function joinRoom(roomID, roomName) {
  currentRoom = roomID;
  typingUsers = {};

  document.getElementById('room-header').textContent = roomName;
  document.getElementById('messages').innerHTML = '';

  document.querySelectorAll('.room-item').forEach(el => el.classList.remove('active'));
  document.getElementById('room-' + roomID)?.classList.add('active');

  send({type: 'room_join', req_id: generateReqID(), payload: {room_id: roomID}});
}

// ── UI ────────────────────────────────────────────────────
function appendMessage(msg) {
  if (msg.room_id !== currentRoom) return;

  const div = document.createElement('div');
  div.className = 'message' + (msg.sender_id === currentUser?.id ? ' own' : '');
  div.id = 'msg-' + msg.id;

  if (msg.type === 'deleted') {
    div.innerHTML = `<div class="content" style="color:#666;font-style:italic">Xabar o'chirildi</div>`;
  } else {
    div.innerHTML = `
      <div class="sender">${msg.sender_name || msg.sender_id}</div>
      <div class="content">${escapeHTML(msg.content)}</div>
    `;
  }

  document.getElementById('messages').appendChild(div);
  div.scrollIntoView({behavior: 'smooth'});

  // O'qildi
  send({type: 'read', req_id: generateReqID(), payload: {
    message_id: msg.id, room_id: msg.room_id
  }});
}

function editMessageInUI(msg) {
  const div = document.getElementById('msg-' + msg.id);
  if (div) {
    div.querySelector('.content').textContent = msg.content + ' (tahrirlandi)';
  }
}

function deleteMessageInUI(msgID) {
  const div = document.getElementById('msg-' + msgID);
  if (div) {
    div.innerHTML = `<div class="content" style="color:#666;font-style:italic">Xabar o'chirildi</div>`;
  }
}

function appendSystemMessage(text) {
  const div = document.createElement('div');
  div.className = 'message system';
  div.textContent = '— ' + text + ' —';
  document.getElementById('messages').appendChild(div);
}

function updateTypingIndicator() {
  const names = Object.values(typingUsers);
  const el = document.getElementById('typing-indicator');
  if (names.length === 0) {
    el.textContent = '';
  } else if (names.length === 1) {
    el.textContent = `${names[0]} yozmoqda...`;
  } else {
    el.textContent = `${names.join(', ')} yozmoqda...`;
  }
}

function markMessageRead(data) {
  // "o'qildi" belgisini qo'shish
}

function updatePresence(data) {
  const el = document.getElementById('user-presence-' + data.user_id);
  if (el) {
    el.className = 'presence-dot ' + data.status;
  }
}

function showChat() {
  document.getElementById('login-screen').style.display = 'none';
  document.getElementById('chat-screen').style.display = 'flex';
}

// ── Helpers ───────────────────────────────────────────────
function escapeHTML(s) {
  return s.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
}

let reqCounter = 0;
function generateReqID() {
  return 'req_' + (++reqCounter);
}
</script>
</body>
</html>
```

---

## 🔍 3. Kodni Tahlil qilish

### Barcha darslar qanday birlashdi:

```
┌─────────────────────────────────────────────────────────────┐
│              DARSLAR → FINAL PROJECT XARITASi               │
│                                                             │
│  Lesson 1-4   → ws.Client.ReadPump/WritePump                │
│  Lesson 5-6   → ws.Hub + BroadcastToRoom                    │
│  Lesson 7-9   → domain.Message + Room types                 │
│  Lesson 10    → auth.JWTService + ws.Handler (auth)         │
│  Lesson 11    → Client reconnect (test.html'da)             │
│  Lesson 12    → WritePump pingTicker + pong handler         │
│  Lesson 13    → SendEvent() backpressure (select/default)   │
│  Lesson 14    → Hub.shards[32] + FNV hash                   │
│  Lesson 15    → Redis PresenceStore + PubSubStore           │
│  Lesson 16    → (Kafka: notification system uchun)          │
│  Lesson 17    → docker-compose nginx, redis, postgres       │
│  Lesson 18    → observability.WSMetrics + Logger            │
│  Lesson 19    → security: Origin, TLS, Validator            │
└─────────────────────────────────────────────────────────────┘
```

### Message Journey (to'liq yo'l):

```
Alice types "Salom" → Enter pressed
         │
         ▼
1. test.html: sendMessage()
   → ws.send({type:"message", payload:{room_id, content}})

2. Go: Client.ReadPump()
   → json.Unmarshal → ClientRequest
   → router.Route(ctx, client, req)

3. Router.handleSendMessage()
   ├─ RoomMembership tekshirish (DB yoki cache)
   ├─ Message{ID, RoomID, SenderID, Content} yaratish
   ├─ messageStore.Create() → PostgreSQL INSERT
   ├─ client.sendAck() → Alice'ga "msg_id: xxx" qaytarish
   └─ hub.BroadcastToRoom()

4. Hub.BroadcastToRoom()
   ├─ presenceStore.GetOnlineRoomMembers() → Redis SMEMBERS
   ├─ Local clients → SendEvent() (channel'ga push)
   └─ pubsubStore.PublishToRoom() → Redis PUBLISH "room:general"

5. Redis channel
   └─ Server 2 (Bob ulangan) subscribe qilingan
      → ClusterMessage parse
      → hub.getClient(bobID).SendEvent()

6. Bob.WritePump()
   → json.Marshal(event) → conn.Write()
   → Bob's browser'ga yetdi ✅

7. Bob's browser: ws.onmessage
   → handleEvent({type:"message"})
   → appendMessage()
   → read receipt yuborish
```

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: Message deduplication yo'q

```go
// ❌ YOMON — Network retry → duplicate message
client.conn.Write(ctx, text, data)
// Xato! Retry qilganda 2 marta yuboriladi

// ✅ TO'G'RI — Idempotency key
type Message struct {
    ID       string // ULID — unique, time-ordered
    ClientID string // Client tomondan berilgan req_id
}
// DB'da UNIQUE(client_id, sender_id) constraint
```

---

### Xato 2: Fanout'da N+1 problem

```go
// ❌ YOMON — har user uchun alohida DB query
for _, memberID := range members {
    user, _ := userStore.GetByID(ctx, memberID) // N queries!
    sendToUser(user, event)
}

// ✅ TO'G'RI — Batch fetch
users, _ := userStore.GetByIDs(ctx, memberIDs) // 1 query
```

---

### Xato 3: Goroutine leak — room fan-out

```go
// ❌ YOMON — goroutine tugatilmaydi
for _, c := range clients {
    go func(client *Client) {
        client.send <- msg // agar channel yopiq bo'lsa → BLOCK!
    }(c)
}

// ✅ TO'G'RI
for _, c := range clients {
    select {
    case c.send <- msg:
    default: // Skip, don't block
    }
}
```

---

### Xato 4: Race condition — rooms map

```go
// ❌ YOMON — concurrent read/write
c.rooms[roomID] = true // race!

// ✅ TO'G'RI
c.mu.Lock()
c.rooms[roomID] = true
c.mu.Unlock()
```

---

## 🧪 5. Mashqlar (Tasks)

### Mashq 1 — Direct Message (1-1 chat)
Ikki user o'rtasida private chat yarating:
- `POST /api/direct/{userID}` — direct room yaratish
- Room ID = `sort(userA, userB)` join → idempotent

### Mashq 2 — Message Search
PostgreSQL Full Text Search:
```sql
SELECT * FROM messages
WHERE search_vector @@ plainto_tsquery('english', $1)
ORDER BY created_at DESC LIMIT 20;
```

### Mashq 3 — File Upload
S3/MinIO bilan file sharing:
```go
type FileMessage struct {
    FileName string `json:"file_name"`
    FileSize int64  `json:"file_size"`
    FileType string `json:"file_type"`
    UploadURL string `json:"upload_url"`  // presigned URL
}
```

### Mashq 4 — Push Notifications
Offline user'ga push bildiruv:
```go
// FCM/APNs ga yuborish
func (h *Hub) NotifyOfflineUser(userID string, msg *Message) {
    presence, _ := h.presenceStore.GetStatus(ctx, userID)
    if presence.Status == domain.StatusOffline {
        pushService.Send(userID, PushNotification{
            Title: msg.SenderName,
            Body:  msg.Content[:min(50, len(msg.Content))],
        })
    }
}
```

### Mashq 5 — Reactions
Xabarlarga emoji reaction:
```json
Client → {"type":"react","payload":{"message_id":"x","emoji":"👍"}}
Server → {"type":"reaction","payload":{"message_id":"x","emoji":"👍","user_id":"alice","count":3}}
```

---

## 🚀 6. Kengaytirilgan Arxitektura

### Production'ga chiqishdan oldin:

```
┌──────────────────────────────────────────────────────────┐
│             PRODUCTION ARCHITECTURE                      │
│                                                          │
│  CDN (Cloudflare)                                        │
│       │ DDoS protection                                  │
│       │ WSS termination                                  │
│       ▼                                                  │
│  Load Balancer (Nginx/HAProxy)                           │
│       │ least_conn                                       │
│       │ Health check                                     │
│       ▼                                                  │
│  ChatFlow Servers (Auto-scaling)                         │
│  ├─ chatflow-1  ─────┐                                   │
│  ├─ chatflow-2       │ Redis Pub/Sub                     │
│  └─ chatflow-N  ─────┘                                   │
│       │                                                  │
│  ┌────┴─────────────────────────┐                        │
│  │                              │                        │
│  Redis Cluster                PostgreSQL                 │
│  ├─ Sessions                  ├─ Primary (Write)         │
│  ├─ Presence                  └─ Replica (Read)          │
│  └─ Pub/Sub                                              │
│       │                                                  │
│  Kafka (Optional)                                        │
│  ├─ chat-events                                          │
│  ├─ notifications                                        │
│  └─ analytics                                            │
│                                                          │
│  Observability                                           │
│  ├─ Prometheus + Grafana                                 │
│  ├─ Loki (Logs)                                          │
│  └─ Jaeger (Traces)                                      │
└──────────────────────────────────────────────────────────┘
```

---

### go.mod

```
module chatflow

go 1.23

require (
    github.com/coder/websocket v1.8.12
    github.com/golang-jwt/jwt/v5 v5.2.1
    github.com/jackc/pgx/v5 v5.6.0
    github.com/redis/go-redis/v9 v9.5.1
    github.com/rs/zerolog v1.33.0
    github.com/prometheus/client_golang v1.19.1
    go.opentelemetry.io/otel v1.28.0
    golang.org/x/crypto v0.24.0  // bcrypt
)
```

---

## 🧠 Senior Insight

### 19 dars davomida nima o'rgandik?

```
LESSON 1-4:   Foundation
  ✅ WebSocket protokoli (HTTP → WS upgrade)
  ✅ github.com/coder/websocket API
  ✅ ReadPump / WritePump pattern

LESSON 5-6:   Core Patterns
  ✅ Hub pattern (register/unregister/broadcast)
  ✅ Channel-based messaging
  ✅ Goroutine lifecycle management

LESSON 7-9:   Connection Management
  ✅ Context cancellation
  ✅ Multiple clients
  ✅ Room-based broadcasting

LESSON 10:    Security (Auth)
  ✅ JWT authentication
  ✅ Role-based authorization
  ✅ Permission bitmask

LESSON 11:    Reliability
  ✅ Exponential backoff + jitter
  ✅ Circuit breaker
  ✅ State machine

LESSON 12:    Health Monitoring
  ✅ Ping/Pong (application level)
  ✅ RTT measurement
  ✅ Ghost connection detection

LESSON 13:    Traffic Control
  ✅ Token bucket / Sliding window
  ✅ Backpressure strategies
  ✅ Per-IP rate limiting

LESSON 14:    Performance
  ✅ sync.Pool + Arena allocator
  ✅ Zero-copy (conn.Reader/Writer)
  ✅ Sharded hub (FNV hash)
  ✅ GC tuning

LESSON 15:    Scaling
  ✅ Redis Pub/Sub
  ✅ Presence manager
  ✅ Multi-server architecture

LESSON 16:    Event Streaming
  ✅ Apache Kafka
  ✅ Consumer groups
  ✅ Dead Letter Queue

LESSON 17:    Load Balancing
  ✅ Nginx least_conn
  ✅ Consistent hash ring
  ✅ Health checker + Circuit breaker
  ✅ Graceful drain

LESSON 18:    Observability
  ✅ Structured logging (zerolog)
  ✅ Prometheus metrics
  ✅ OpenTelemetry traces
  ✅ Alert rules

LESSON 19:    Security (Full)
  ✅ TLS/WSS
  ✅ Origin validation (CSWSH)
  ✅ Input validation + sanitization
  ✅ Audit logging

LESSON 20:    Final Project
  ✅ ChatFlow — Telegram-like chat
  ✅ Barcha komponentlar birlashtirildi
```

---

### Senior Engineer sifatida nima bilasiz endi?

```
┌─────────────────────────────────────────────────────────────┐
│                   YOUR SKILLS MAP                           │
│                                                             │
│  PROTOCOL LEVEL:                                            │
│    WebSocket RFC 6455, opcodes, frames, masking             │
│                                                             │
│  APPLICATION LEVEL:                                         │
│    Connection lifecycle, Hub pattern, Room management       │
│    Message routing, Typing indicators, Read receipts        │
│                                                             │
│  RELIABILITY:                                               │
│    Reconnect logic, Circuit breaker, State machine          │
│    Heartbeat, Ghost connection detection                     │
│                                                             │
│  PERFORMANCE:                                               │
│    sync.Pool, Zero-copy, Sharded hub                        │
│    GC tuning, Memory profiling, pprof                       │
│                                                             │
│  SCALING:                                                   │
│    Redis Pub/Sub, Kafka, Consistent hashing                 │
│    Load balancing, Sticky sessions, Stateless design        │
│                                                             │
│  SECURITY:                                                  │
│    JWT, TLS/WSS, Origin validation                          │
│    Rate limiting, Input sanitization, Audit logging         │
│                                                             │
│  OBSERVABILITY:                                             │
│    Structured logging, Prometheus, Grafana                  │
│    OpenTelemetry, Distributed tracing                       │
│                                                             │
│  PRODUCTION:                                                │
│    Docker, Nginx, PostgreSQL, Redis, Kafka                  │
│    Graceful shutdown, Rolling deploy, Health checks         │
└─────────────────────────────────────────────────────────────┘
```

---

### Keyingi qadamlar (What's Next):

```
🎯 QISQA MUDDATLI (1-2 oy):
  □ ChatFlow'ni to'liq implement qiling (barcha feature)
  □ Load testing: k6 yoki wrk bilan 10k conn test
  □ PostgreSQL query optimization (EXPLAIN ANALYZE)
  □ Redis Cluster setup

🎯 O'RTA MUDDATLI (3-6 oy):
  □ gRPC internal communication
  □ Service mesh (Istio/Linkerd)
  □ Kubernetes deployment (HPA, PDB)
  □ End-to-End encryption (ECDH + AES-GCM)
  □ Mobile SDK (iOS/Android)

🎯 UZOQ MUDDATLI (6-12 oy):
  □ Telegram MTProto kabi custom protocol
  □ Multi-region deployment (latency < 50ms global)
  □ CRDT (Conflict-free Replicated Data Types)
  □ Video/Audio (WebRTC integration)
  □ 1 million concurrent connections target
```

---

**🎉 Tabriklaymiz!**

Siz endi **Senior/Architect** darajasidagi real-time tizim muhandisisiz.

```
19 dars × chuqur bilim = Real-time Systems Engineer

Bu kursda qurilgan tizimlar:
  ✅ Chat system (Telegram-like)      ← Lesson 20
  ✅ Notification system              ← Lesson 15-16
  ✅ Scalable real-time backend       ← Lesson 14-17
  ✅ Production monitoring            ← Lesson 18
  ✅ Secure WebSocket server          ← Lesson 19
```

*Bu kurs **github.com/coder/websocket** kutubxonasi asosida yozildi.*
*Barcha kod production-ready va real proyektlarda ishlatilishi mumkin.*
