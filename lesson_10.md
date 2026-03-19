# 📘 Lesson 10: Authentication va Authorization (JWT, Headers)

> **Darajasi:** Senior / Architect
> **Mavzu:** WebSocket ulanishlarida kimlik tekshiruvi va ruxsatlar tizimi
> **Zarur bilimlar:** Lesson 1–9, JWT asoslari, HTTP middleware

---

## 🧠 1. Tushuncha (Concept)

### Nima uchun WebSocket Auth qiyin?

HTTP REST API'da har bir so'rov o'z `Authorization` headerini olib keladi — server har safar tekshiradi. WebSocket'da esa boshqacha:

```
HTTP REST:
[Request 1] → Authorization: Bearer xxx → [Check] → Response
[Request 2] → Authorization: Bearer yyy → [Check] → Response

WebSocket:
[Handshake] → Authorization: Bearer xxx → [Check] → Connection OPEN
    ↓
[Message 1] ← (token yo'q, ulanish ochiq)
[Message 2] ← (token yo'q, ulanish ochiq)
[Message N] ← (token yo'q, ulanish ochiq)
```

**Muammo:** Token bir marta tekshiriladi, lekin ulanish soatlab ochiq turadi. Token expire bo'lsa nima qilish kerak?

---

### Auth qayerda amalga oshiriladi?

```
┌─────────────────────────────────────────────────────────────┐
│                    AUTH QATLAMLARI                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. Handshake vaqtida (websocket.Accept() OLDIDAN)          │
│     ✅ Eng to'g'ri joy                                       │
│     ✅ Noto'g'ri foydalanuvchi ulanmasin                     │
│                                                             │
│  2. Birinchi message kelganda                               │
│     ⚠️  Ulanish ochilgan, lekin foydalanuvchi tekshirilmagan │
│     ⚠️  Resource isrof bo'ladi                              │
│                                                             │
│  3. Har bir message kelganda                                │
│     ❌ Juda qimmat (CPU isrof)                              │
│     ❌ Faqat maxsus holatlarda                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**To'g'ri yondashuv:** Token → Handshake vaqtida tekshir → Foydalanuvchi ma'lumotlarini Context'ga yoz → Ulanish davomida foydalanish.

---

### Token qayerdan keladi?

**3 ta usul:**

```
┌─────────────────────────────────────────────────────────────┐
│  USUL 1: Query Parameter (ОТ ПАРАМЕТРА / QUERY PARAM)       │
│                                                             │
│  ws://api.example.com/ws?token=eyJhbGc...                   │
│                                                             │
│  ✅ Browser WebSocket API bilan ishlaydi                     │
│  ⚠️  URL loglarida ko'rinib qoladi (xavfli!)               │
│  ⚠️  Browser history'da saqlanadi                           │
├─────────────────────────────────────────────────────────────┤
│  USUL 2: HTTP Header (ЗАГОЛОВОК / HEADER)                   │
│                                                             │
│  Authorization: Bearer eyJhbGc...                           │
│                                                             │
│  ✅ Xavfsizroq                                              │
│  ❌ Browser WebSocket API header qo'shishni qo'llab-quvvatl.│
│  ✅ Mobile/Desktop app uchun ideal                          │
├─────────────────────────────────────────────────────────────┤
│  USUL 3: Cookie (КУКИ / COOKIE)                             │
│                                                             │
│  Cookie: session=abc123                                     │
│                                                             │
│  ✅ Browser avtomatik yuboradi                              │
│  ✅ HttpOnly flag bilan XSS dan himoya                      │
│  ⚠️  CSRF xujumiga e'tibor berish kerak                     │
└─────────────────────────────────────────────────────────────┘
```

---

### JWT tuzilmasi (Структура / Structure)

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9  ← Header (Base64URL)
.
eyJzdWIiOiJ1c2VyMTIzIiwicm9sZSI6ImFkbWluIiwiZXhwIjoxNzAwMDAwMDAwfQ  ← Payload (Base64URL)
.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c  ← Signature (HMAC-SHA256)

Payload ichida:
{
  "sub": "user123",        // Subject (foydalanuvchi ID)
  "role": "admin",         // Rol
  "exp": 1700000000,       // Expiration time
  "iat": 1699996400,       // Issued at
  "rooms": ["room1", "room2"]  // Qo'shimcha da'volar
}
```

---

### Authorization (Авторизация / Authorization) nima?

- **Authentication (Аутентификация):** "Sen kimsan?" — JWT tekshirish
- **Authorization (Авторизация):** "Senga nima ruxsat bor?" — Role, permission tekshirish

```
┌────────────────────────────────────────────────┐
│          PERMISSION DARAJALARI                 │
├────────────────────────────────────────────────┤
│                                                │
│  GUEST    → Faqat o'qish (read-only)           │
│  USER     → O'qish + yozish (read + write)     │
│  MODERATOR→ + message o'chirish                │
│  ADMIN    → Hamma narsa                        │
│                                                │
│  Room-based:                                   │
│  user123 → [room:public, room:premium-only]    │
│  user456 → [room:public]                       │
│                                                │
└────────────────────────────────────────────────┘
```

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### Loyiha strukturasi

```
auth-ws/
├── main.go
├── auth/
│   ├── jwt.go          ← JWT yaratish/tekshirish
│   └── middleware.go   ← HTTP middleware
├── ws/
│   ├── handler.go      ← WebSocket handler
│   ├── hub.go          ← Connection manager
│   └── conn.go         ← Client connection
└── domain/
    └── user.go         ← User types
```

---

### `domain/user.go`

```go
package domain

// Role (Роль / Role) — foydalanuvchi roli
type Role string

const (
	RoleGuest     Role = "guest"
	RoleUser      Role = "user"
	RoleModerator Role = "moderator"
	RoleAdmin     Role = "admin"
)

// Permission (Разрешение / Permission) — ruxsatlar
type Permission string

const (
	PermRead     Permission = "read"
	PermWrite    Permission = "write"
	PermDelete   Permission = "delete"
	PermBroadcast Permission = "broadcast"
	PermKick     Permission = "kick"
)

// RolePermissions — har bir rolning ruxsatlari
var RolePermissions = map[Role][]Permission{
	RoleGuest:     {PermRead},
	RoleUser:      {PermRead, PermWrite},
	RoleModerator: {PermRead, PermWrite, PermDelete, PermKick},
	RoleAdmin:     {PermRead, PermWrite, PermDelete, PermKick, PermBroadcast},
}

// User (Пользователь / User) — autentifikatsiyadan o'tgan foydalanuvchi
type User struct {
	ID       string
	Username string
	Email    string
	Role     Role
	Rooms    []string // Ruxsat berilgan xonalar
}

// HasPermission — foydalanuvchi ushbu ruxsatga egami?
func (u *User) HasPermission(perm Permission) bool {
	perms, ok := RolePermissions[u.Role]
	if !ok {
		return false
	}
	for _, p := range perms {
		if p == perm {
			return true
		}
	}
	return false
}

// CanAccessRoom — foydalanuvchi ushbu xonaga kira oladimi?
func (u *User) CanAccessRoom(roomID string) bool {
	if u.Role == RoleAdmin {
		return true // Admin hamma joyga kiradi
	}
	for _, r := range u.Rooms {
		if r == roomID {
			return true
		}
	}
	return false
}
```

---

### `auth/jwt.go`

```go
package auth

import (
	"errors"
	"time"

	"github.com/golang-jwt/jwt/v5"
	"yourapp/domain"
)

// Secret key — production'da environment variable'dan olish kerak!
// (Секретный ключ / Secret Key)
var secretKey = []byte("super-secret-key-change-in-production")

// Claims (Утверждения / Claims) — JWT ichidagi ma'lumotlar
type Claims struct {
	UserID   string      `json:"sub"`
	Username string      `json:"username"`
	Email    string      `json:"email"`
	Role     domain.Role `json:"role"`
	Rooms    []string    `json:"rooms"`
	jwt.RegisteredClaims
}

// GenerateToken — yangi JWT token yaratadi
func GenerateToken(user *domain.User, duration time.Duration) (string, error) {
	claims := &Claims{
		UserID:   user.ID,
		Username: user.Username,
		Email:    user.Email,
		Role:     user.Role,
		Rooms:    user.Rooms,
		RegisteredClaims: jwt.RegisteredClaims{
			ExpiresAt: jwt.NewNumericDate(time.Now().Add(duration)),
			IssuedAt:  jwt.NewNumericDate(time.Now()),
			Issuer:    "websocket-app",
		},
	}

	token := jwt.NewWithClaims(jwt.SigningMethodHS256, claims)
	return token.SignedString(secretKey)
}

// ValidateToken — tokenni tekshiradi va Claims qaytaradi
func ValidateToken(tokenString string) (*Claims, error) {
	token, err := jwt.ParseWithClaims(
		tokenString,
		&Claims{},
		func(token *jwt.Token) (interface{}, error) {
			// Algoritm to'g'riligini tekshirish
			// (Проверка алгоритма / Algorithm verification)
			if _, ok := token.Method.(*jwt.SigningMethodHMAC); !ok {
				return nil, errors.New("unexpected signing method")
			}
			return secretKey, nil
		},
	)
	if err != nil {
		return nil, err
	}

	claims, ok := token.Claims.(*Claims)
	if !ok || !token.Valid {
		return nil, errors.New("invalid token")
	}

	return claims, nil
}

// ClaimsToUser — Claims'dan domain.User yasaydi
func ClaimsToUser(claims *Claims) *domain.User {
	return &domain.User{
		ID:       claims.UserID,
		Username: claims.Username,
		Email:    claims.Email,
		Role:     claims.Role,
		Rooms:    claims.Rooms,
	}
}
```

---

### `auth/middleware.go`

```go
package auth

import (
	"context"
	"net/http"
	"strings"
)

// contextKey (Ключ контекста / Context Key) — type-safe context key
type contextKey string

const (
	UserContextKey contextKey = "authenticated_user"
)

// ExtractToken — so'rovdan tokenni ajratib oladi
// Query param → Header → Cookie tartibida izlaydi
func ExtractToken(r *http.Request) string {
	// 1. Query parameter: ?token=xxx
	if token := r.URL.Query().Get("token"); token != "" {
		return token
	}

	// 2. Authorization header: "Bearer xxx"
	if authHeader := r.Header.Get("Authorization"); authHeader != "" {
		parts := strings.SplitN(authHeader, " ", 2)
		if len(parts) == 2 && strings.EqualFold(parts[0], "bearer") {
			return parts[1]
		}
	}

	// 3. Cookie: session_token=xxx
	if cookie, err := r.Cookie("session_token"); err == nil {
		return cookie.Value
	}

	return ""
}

// HTTPMiddleware — REST endpoint'lari uchun auth middleware
func HTTPMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		tokenString := ExtractToken(r)
		if tokenString == "" {
			http.Error(w, "unauthorized: no token provided", http.StatusUnauthorized)
			return
		}

		claims, err := ValidateToken(tokenString)
		if err != nil {
			http.Error(w, "unauthorized: "+err.Error(), http.StatusUnauthorized)
			return
		}

		user := ClaimsToUser(claims)
		ctx := context.WithValue(r.Context(), UserContextKey, user)
		next.ServeHTTP(w, r.WithContext(ctx))
	})
}

// GetUserFromContext — context'dan foydalanuvchini oladi
func GetUserFromContext(ctx context.Context) (*domain.User, bool) {
	user, ok := ctx.Value(UserContextKey).(*domain.User)
	return user, ok
}
```

---

### `ws/conn.go`

```go
package ws

import (
	"context"
	"encoding/json"
	"log"
	"sync"
	"time"

	"nhooyr.io/websocket"
	"nhooyr.io/websocket/wsjson"
	"yourapp/domain"
)

// Message types
const (
	MsgTypeChat      = "chat"
	MsgTypeSystem    = "system"
	MsgTypeError     = "error"
	MsgTypeUserJoined = "user_joined"
	MsgTypeUserLeft  = "user_left"
	MsgTypeKick      = "kick"
	MsgTypeBroadcast = "broadcast"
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
	RoomID    string      `json:"room_id,omitempty"`
	From      string      `json:"from,omitempty"`
	FromRole  domain.Role `json:"from_role,omitempty"`
	Payload   interface{} `json:"payload"`
	Timestamp time.Time   `json:"timestamp"`
}

// Client (Клиент / Client) — autentifikatsiyadan o'tgan ulanish
type Client struct {
	ID     string
	User   *domain.User
	RoomID string
	conn   *websocket.Conn
	send   chan OutgoingMessage
	hub    *Hub
	once   sync.Once
	ctx    context.Context
	cancel context.CancelFunc
}

func NewClient(user *domain.User, conn *websocket.Conn, hub *Hub) *Client {
	ctx, cancel := context.WithCancel(context.Background())
	return &Client{
		ID:   user.ID + "-" + generateID(),
		User: user,
		conn: conn,
		send: make(chan OutgoingMessage, 64),
		hub:  hub,
		ctx:  ctx,
		cancel: cancel,
	}
}

func (c *Client) Close(reason string) {
	c.once.Do(func() {
		c.cancel()
		c.conn.Close(websocket.StatusNormalClosure, reason)
	})
}

// ReadPump — client'dan xabarlarni o'qiydi
func (c *Client) ReadPump() {
	defer func() {
		c.hub.Unregister(c)
		c.Close("read pump stopped")
	}()

	for {
		var msg IncomingMessage
		err := wsjson.Read(c.ctx, c.conn, &msg)
		if err != nil {
			if websocket.CloseStatus(err) == websocket.StatusNormalClosure {
				log.Printf("Client %s disconnected normally", c.User.Username)
			} else {
				log.Printf("Client %s read error: %v", c.User.Username, err)
			}
			return
		}

		c.handleMessage(msg)
	}
}

// handleMessage — xabarni turига qarab yo'naltiradi
func (c *Client) handleMessage(msg IncomingMessage) {
	switch msg.Type {

	case MsgTypeChat:
		// Yozish ruxsatini tekshirish
		if !c.User.HasPermission(domain.PermWrite) {
			c.sendError("permission denied: you cannot write messages")
			return
		}

		// Xona ruxsatini tekshirish
		if msg.RoomID != "" && !c.User.CanAccessRoom(msg.RoomID) {
			c.sendError("permission denied: you cannot access this room")
			return
		}

		var chatPayload struct {
			Text string `json:"text"`
		}
		if err := json.Unmarshal(msg.Payload, &chatPayload); err != nil {
			c.sendError("invalid chat payload")
			return
		}

		// Hub orqali xonaga yuborish
		c.hub.BroadcastToRoom(msg.RoomID, OutgoingMessage{
			Type:      MsgTypeChat,
			RoomID:    msg.RoomID,
			From:      c.User.Username,
			FromRole:  c.User.Role,
			Payload:   chatPayload,
			Timestamp: time.Now(),
		})

	case MsgTypeKick:
		// Faqat moderator va adminlar kick qila oladi
		if !c.User.HasPermission(domain.PermKick) {
			c.sendError("permission denied: only moderators can kick users")
			return
		}

		var kickPayload struct {
			UserID string `json:"user_id"`
			Reason string `json:"reason"`
		}
		if err := json.Unmarshal(msg.Payload, &kickPayload); err != nil {
			c.sendError("invalid kick payload")
			return
		}

		c.hub.KickUser(kickPayload.UserID, kickPayload.Reason, c.User.Username)

	case MsgTypeBroadcast:
		// Faqat adminlar global broadcast qila oladi
		if !c.User.HasPermission(domain.PermBroadcast) {
			c.sendError("permission denied: only admins can broadcast")
			return
		}

		var broadcastPayload struct {
			Text string `json:"text"`
		}
		if err := json.Unmarshal(msg.Payload, &broadcastPayload); err != nil {
			c.sendError("invalid broadcast payload")
			return
		}

		c.hub.BroadcastAll(OutgoingMessage{
			Type:      MsgTypeBroadcast,
			From:      c.User.Username,
			FromRole:  c.User.Role,
			Payload:   broadcastPayload,
			Timestamp: time.Now(),
		})

	default:
		c.sendError("unknown message type: " + msg.Type)
	}
}

// WritePump — client'ga xabarlarni yuboradi
func (c *Client) WritePump() {
	defer c.Close("write pump stopped")

	for {
		select {
		case msg, ok := <-c.send:
			if !ok {
				return
			}

			ctx, cancel := context.WithTimeout(c.ctx, 10*time.Second)
			err := wsjson.Write(ctx, c.conn, msg)
			cancel()

			if err != nil {
				log.Printf("Client %s write error: %v", c.User.Username, err)
				return
			}

		case <-c.ctx.Done():
			return
		}
	}
}

func (c *Client) sendError(message string) {
	select {
	case c.send <- OutgoingMessage{
		Type:      MsgTypeError,
		Payload:   map[string]string{"error": message},
		Timestamp: time.Now(),
	}:
	default:
		log.Printf("Client %s send channel full, dropping error message", c.User.Username)
	}
}

func generateID() string {
	return time.Now().UnixNano().__toString()
}

// generateID soddalashtirilgan versiyasi
func init() {
	// Real loyihada uuid paketidan foydalaning:
	// import "github.com/google/uuid"
	// return uuid.New().String()
}
```

> **Eslatma:** `generateID()` uchun real loyihada `github.com/google/uuid` paketini ishlating.

---

### `ws/hub.go`

```go
package ws

import (
	"log"
	"sync"
)

// Hub (Концентратор / Hub) — barcha ulanishlarni boshqaradi
type Hub struct {
	mu      sync.RWMutex
	clients map[string]*Client // userID → Client
	rooms   map[string]map[string]*Client // roomID → userID → Client
}

func NewHub() *Hub {
	return &Hub{
		clients: make(map[string]*Client),
		rooms:   make(map[string]map[string]*Client),
	}
}

// Register — yangi client'ni ro'yxatga oladi
func (h *Hub) Register(c *Client) {
	h.mu.Lock()
	defer h.mu.Unlock()

	// Avvalgi ulanishni yopish (agar mavjud bo'lsa)
	if existing, ok := h.clients[c.User.ID]; ok {
		log.Printf("User %s reconnected, closing old connection", c.User.Username)
		go existing.Close("replaced by new connection")
	}

	h.clients[c.User.ID] = c

	// Xonaga qo'shish
	if c.RoomID != "" {
		if _, ok := h.rooms[c.RoomID]; !ok {
			h.rooms[c.RoomID] = make(map[string]*Client)
		}
		h.rooms[c.RoomID][c.User.ID] = c
	}

	log.Printf("User %s (%s) connected | Total: %d", c.User.Username, c.User.Role, len(h.clients))
}

// Unregister — client'ni ro'yxatdan chiqaradi
func (h *Hub) Unregister(c *Client) {
	h.mu.Lock()
	defer h.mu.Unlock()

	if existing, ok := h.clients[c.User.ID]; ok && existing.ID == c.ID {
		delete(h.clients, c.User.ID)
	}

	if c.RoomID != "" {
		if room, ok := h.rooms[c.RoomID]; ok {
			delete(room, c.User.ID)
			if len(room) == 0 {
				delete(h.rooms, c.RoomID)
			}
		}
	}

	log.Printf("User %s disconnected | Total: %d", c.User.Username, len(h.clients))
}

// BroadcastToRoom — xonaga xabar yuboradi
func (h *Hub) BroadcastToRoom(roomID string, msg OutgoingMessage) {
	h.mu.RLock()
	room, ok := h.rooms[roomID]
	if !ok {
		h.mu.RUnlock()
		return
	}

	// Snapshot olish (lock-free broadcast uchun)
	snapshot := make([]*Client, 0, len(room))
	for _, c := range room {
		snapshot = append(snapshot, c)
	}
	h.mu.RUnlock()

	// Lock'siz yuborish
	for _, c := range snapshot {
		select {
		case c.send <- msg:
		default:
			log.Printf("Client %s send channel full, dropping room message", c.User.Username)
		}
	}
}

// BroadcastAll — barcha ulanishlarga xabar yuboradi
func (h *Hub) BroadcastAll(msg OutgoingMessage) {
	h.mu.RLock()
	snapshot := make([]*Client, 0, len(h.clients))
	for _, c := range h.clients {
		snapshot = append(snapshot, c)
	}
	h.mu.RUnlock()

	for _, c := range snapshot {
		select {
		case c.send <- msg:
		default:
			log.Printf("Client %s send channel full, dropping broadcast", c.User.Username)
		}
	}
}

// KickUser — foydalanuvchini chiqarib yuboradi
func (h *Hub) KickUser(userID, reason, kickedBy string) {
	h.mu.RLock()
	target, ok := h.clients[userID]
	h.mu.RUnlock()

	if !ok {
		log.Printf("KickUser: user %s not found", userID)
		return
	}

	// Kick xabarini yuborish
	select {
	case target.send <- OutgoingMessage{
		Type: MsgTypeKick,
		From: kickedBy,
		Payload: map[string]string{
			"reason": reason,
		},
	}:
	default:
	}

	// Ulanishni yopish
	go func() {
		target.Close("kicked: " + reason)
	}()

	log.Printf("User %s kicked by %s: %s", target.User.Username, kickedBy, reason)
}

// Stats — hub statistikasini qaytaradi
func (h *Hub) Stats() map[string]interface{} {
	h.mu.RLock()
	defer h.mu.RUnlock()

	roomStats := make(map[string]int)
	for roomID, room := range h.rooms {
		roomStats[roomID] = len(room)
	}

	return map[string]interface{}{
		"total_clients": len(h.clients),
		"total_rooms":   len(h.rooms),
		"rooms":         roomStats,
	}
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
	"time"

	"nhooyr.io/websocket"
	"yourapp/auth"
	"yourapp/domain"
)

// Handler (Обработчик / Handler) — WebSocket so'rovlarini qabul qiladi
type Handler struct {
	hub *Hub
}

func NewHandler(hub *Hub) *Handler {
	return &Handler{hub: hub}
}

// ServeHTTP — WebSocket handshake va auth
func (h *Handler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	// ═══════════════════════════════════════════════════
	// QADAM 1: Token ajratib olish
	// ═══════════════════════════════════════════════════
	tokenString := auth.ExtractToken(r)
	if tokenString == "" {
		http.Error(w, "unauthorized: token required", http.StatusUnauthorized)
		return
	}

	// ═══════════════════════════════════════════════════
	// QADAM 2: Token validatsiyasi (websocket.Accept() OLDIDAN!)
	// ═══════════════════════════════════════════════════
	claims, err := auth.ValidateToken(tokenString)
	if err != nil {
		http.Error(w, "unauthorized: "+err.Error(), http.StatusUnauthorized)
		return
	}

	user := auth.ClaimsToUser(claims)

	// ═══════════════════════════════════════════════════
	// QADAM 3: Xona ruxsatini tekshirish
	// ═══════════════════════════════════════════════════
	roomID := r.URL.Query().Get("room")
	if roomID != "" && !user.CanAccessRoom(roomID) {
		http.Error(w, "forbidden: you cannot access this room", http.StatusForbidden)
		return
	}

	// ═══════════════════════════════════════════════════
	// QADAM 4: WebSocket ulanishini qabul qilish
	// (faqat auth muvaffaqiyatli bo'lgandan keyin!)
	// ═══════════════════════════════════════════════════
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		OriginPatterns: []string{"localhost:*", "*.yourdomain.com"},
		// Subprotocol (Подпротокол / Subprotocol) — ixtiyoriy
		Subprotocols: []string{"chat-v1"},
	})
	if err != nil {
		log.Printf("WebSocket accept error for user %s: %v", user.Username, err)
		return
	}

	// ═══════════════════════════════════════════════════
	// QADAM 5: Client yaratish va ro'yxatga olish
	// ═══════════════════════════════════════════════════
	client := NewClient(user, conn, h.hub)
	client.RoomID = roomID
	h.hub.Register(client)

	// ═══════════════════════════════════════════════════
	// QADAM 6: Ulanish xabarini yuborish
	// ═══════════════════════════════════════════════════
	welcomeMsg := OutgoingMessage{
		Type: MsgTypeSystem,
		Payload: map[string]interface{}{
			"message":  "Welcome, " + user.Username + "!",
			"user_id":  user.ID,
			"role":     user.Role,
			"room":     roomID,
			"permissions": domain.RolePermissions[user.Role],
		},
		Timestamp: time.Now(),
	}
	client.send <- welcomeMsg

	// Xonaga yangi foydalanuvchi kelganini xabardor qilish
	if roomID != "" {
		h.hub.BroadcastToRoom(roomID, OutgoingMessage{
			Type:     MsgTypeUserJoined,
			RoomID:   roomID,
			From:     user.Username,
			FromRole: user.Role,
			Payload: map[string]string{
				"message": user.Username + " joined the room",
			},
			Timestamp: time.Now(),
		})
	}

	// ═══════════════════════════════════════════════════
	// QADAM 7: ReadPump va WritePump ishga tushirish
	// ═══════════════════════════════════════════════════
	go client.WritePump()
	client.ReadPump() // Blocking — goroutine tugaguncha kutadi
}

// TokenHandler — test uchun token yaratuvchi endpoint
func TokenHandler(w http.ResponseWriter, r *http.Request) {
	username := r.URL.Query().Get("username")
	role := domain.Role(r.URL.Query().Get("role"))

	if username == "" {
		http.Error(w, "username required", http.StatusBadRequest)
		return
	}

	if role == "" {
		role = domain.RoleUser
	}

	// Foydalanuvchi simulatsiyasi (real loyihada DB dan olinadi)
	user := &domain.User{
		ID:       "user-" + username,
		Username: username,
		Email:    username + "@example.com",
		Role:     role,
		Rooms:    []string{"public", "general", "room-" + username},
	}

	// Admin uchun barcha xonalar
	if role == domain.RoleAdmin {
		user.Rooms = []string{"public", "general", "premium", "admin-only"}
	}

	token, err := auth.GenerateToken(user, 24*time.Hour)
	if err != nil {
		http.Error(w, "failed to generate token", http.StatusInternalServerError)
		return
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(map[string]interface{}{
		"token":    token,
		"user_id":  user.ID,
		"username": user.Username,
		"role":     user.Role,
		"rooms":    user.Rooms,
		"expires_in": "24h",
	})
}

// StatsHandler — hub statistikasini ko'rsatadi
func (h *Handler) StatsHandler(w http.ResponseWriter, r *http.Request) {
	// Faqat admin ko'rishi mumkin
	user, ok := auth.GetUserFromContext(r.Context())
	if !ok || user.Role != domain.RoleAdmin {
		http.Error(w, "forbidden", http.StatusForbidden)
		return
	}

	w.Header().Set("Content-Type", "application/json")
	json.NewEncoder(w).Encode(h.hub.Stats())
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

	"yourapp/auth"
	"yourapp/ws"
)

func main() {
	hub := ws.NewHub()
	handler := ws.NewHandler(hub)

	mux := http.NewServeMux()

	// Token olish (test uchun — production'da bu yo'l bo'lmaydi!)
	mux.HandleFunc("/auth/token", ws.TokenHandler)

	// WebSocket endpoint — auth middleware YO'Q (handler ichida tekshiriladi)
	mux.Handle("/ws", handler)

	// REST API endpointlari — HTTP middleware bilan
	mux.Handle("/api/stats", auth.HTTPMiddleware(http.HandlerFunc(handler.StatsHandler)))

	// Test sahifasi
	mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		http.ServeFile(w, r, "index.html")
	})

	srv := &http.Server{
		Addr:         ":8080",
		Handler:      mux,
		ReadTimeout:  15 * time.Second,
		WriteTimeout: 15 * time.Second,
	}

	// Graceful shutdown
	go func() {
		quit := make(chan os.Signal, 1)
		signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
		<-quit

		log.Println("Shutting down server...")
		ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
		defer cancel()

		if err := srv.Shutdown(ctx); err != nil {
			log.Fatal("Server forced to shutdown:", err)
		}
	}()

	log.Println("Server starting on :8080")
	log.Println("Get token: http://localhost:8080/auth/token?username=alice&role=admin")
	log.Println("WebSocket: ws://localhost:8080/ws?token=TOKEN&room=general")

	if err := srv.ListenAndServe(); err != http.ErrServerClosed {
		log.Fatal("Server error:", err)
	}
}
```

---

### Test HTML sahifasi (`index.html`)

```html
<!DOCTYPE html>
<html>
<head>
<title>WebSocket Auth Test</title>
<style>
body { font-family: monospace; max-width: 900px; margin: 0 auto; padding: 20px; background: #1a1a2e; color: #e0e0e0; }
.panel { background: #16213e; border: 1px solid #0f3460; padding: 15px; margin: 10px 0; border-radius: 8px; }
input, select, button { background: #0f3460; color: #e0e0e0; border: 1px solid #e94560; padding: 8px; border-radius: 4px; margin: 5px; }
button:hover { background: #e94560; cursor: pointer; }
#log { height: 300px; overflow-y: auto; background: #0a0a1a; padding: 10px; font-size: 12px; }
.msg-system { color: #64b5f6; }
.msg-chat { color: #a5d6a7; }
.msg-error { color: #ef9a9a; }
.msg-kick { color: #ff7043; }
.msg-broadcast { color: #ffd54f; }
.msg-user_joined { color: #80cbc4; }
</style>
</head>
<body>
<h1>🔐 WebSocket Auth Test</h1>

<div class="panel">
  <h3>1. Token olish</h3>
  <input id="username" placeholder="username" value="alice">
  <select id="role">
    <option value="user">User</option>
    <option value="moderator">Moderator</option>
    <option value="admin">Admin</option>
    <option value="guest">Guest</option>
  </select>
  <button onclick="getToken()">Token olish</button>
  <div id="token-display" style="word-break:break-all;margin-top:10px;color:#64b5f6;"></div>
</div>

<div class="panel">
  <h3>2. WebSocket ulanish</h3>
  <input id="room" placeholder="room (masalan: general)" value="public">
  <button onclick="connect()">Ulaning</button>
  <button onclick="disconnect()" style="background:#e94560;">Uzish</button>
  <span id="status">❌ Ulanmagan</span>
</div>

<div class="panel">
  <h3>3. Xabar yuborish</h3>
  <input id="room-msg" placeholder="Room ID" value="public">
  <input id="msg" placeholder="Xabar matni">
  <button onclick="sendChat()">Chat yuborish</button>
  <button onclick="sendBroadcast()">📢 Broadcast (Admin)</button>
  <button onclick="kickUser()">🦵 Kick User</button>
</div>

<div class="panel">
  <h3>Log</h3>
  <div id="log"></div>
</div>

<script>
let ws = null;
let token = null;

async function getToken() {
  const username = document.getElementById('username').value;
  const role = document.getElementById('role').value;
  const res = await fetch(`/auth/token?username=${username}&role=${role}`);
  const data = await res.json();
  token = data.token;
  document.getElementById('token-display').textContent = `Token: ${token.substring(0, 50)}...`;
  log('system', `Token olindi: ${data.username} (${data.role})`);
}

function connect() {
  if (!token) { alert('Avval token oling!'); return; }
  const room = document.getElementById('room').value;

  // Query param orqali token
  ws = new WebSocket(`ws://localhost:8080/ws?token=${token}&room=${room}`);

  ws.onopen = () => {
    document.getElementById('status').textContent = '✅ Ulangan';
    log('system', `WebSocket ulandi! Room: ${room}`);
  };

  ws.onmessage = (e) => {
    const msg = JSON.parse(e.data);
    const payload = typeof msg.payload === 'object' ?
      JSON.stringify(msg.payload) : msg.payload;
    log(msg.type, `[${msg.type}] ${msg.from ? msg.from + ': ' : ''}${payload}`);
  };

  ws.onclose = (e) => {
    document.getElementById('status').textContent = '❌ Ulanmagan';
    log('system', `Ulanish uzildi: ${e.reason || e.code}`);
  };

  ws.onerror = () => log('error', 'WebSocket xatosi!');
}

function disconnect() {
  if (ws) ws.close(1000, 'Manual disconnect');
}

function sendChat() {
  const roomId = document.getElementById('room-msg').value;
  const text = document.getElementById('msg').value;
  send({ type: 'chat', room_id: roomId, payload: { text } });
}

function sendBroadcast() {
  const text = document.getElementById('msg').value;
  send({ type: 'broadcast', payload: { text } });
}

function kickUser() {
  const userId = prompt('Kick qilinuvchi user ID:');
  const reason = prompt('Sabab:');
  if (userId) send({ type: 'kick', payload: { user_id: userId, reason } });
}

function send(data) {
  if (ws && ws.readyState === WebSocket.OPEN) {
    ws.send(JSON.stringify(data));
  } else {
    alert('WebSocket ulanmagan!');
  }
}

function log(type, msg) {
  const div = document.getElementById('log');
  const time = new Date().toLocaleTimeString();
  div.innerHTML += `<div class="msg-${type}">[${time}] ${msg}</div>`;
  div.scrollTop = div.scrollHeight;
}
</script>
</body>
</html>
```

---

## 🔍 3. Kodni Tahlil qilish

### Auth oqimi (Поток аутентификации / Auth Flow)

```
Browser/Client
     │
     │ GET /auth/token?username=alice&role=admin
     ▼
TokenHandler → GenerateToken() → JWT string
     │
     │ {"token": "eyJ..."}
     ▼
Client JWT ni saqlaydi

     │
     │ GET /ws?token=eyJ...&room=general
     │ Upgrade: websocket
     ▼
ServeHTTP()
     │
     ├─ ExtractToken() → "eyJ..."
     │
     ├─ ValidateToken() → Claims{UserID, Role, Rooms, Exp}
     │       │
     │       └─ Exp tekshirish: agar muddati o'tgan → 401 Unauthorized
     │
     ├─ CanAccessRoom("general") → true/false
     │       │
     │       └─ false → 403 Forbidden (WebSocket ochilmaydi!)
     │
     ├─ websocket.Accept() → conn ← shu yerda HTTP → WS o'tadi
     │
     ├─ NewClient(user, conn, hub)
     │
     ├─ hub.Register(client)
     │
     ├─ Welcome message yuborish
     │
     └─ go WritePump() + ReadPump() (blocking)
```

### Permission tekshirish zanjiri

```
handleMessage(msg)
     │
     ├─ type == "chat"
     │       ├─ HasPermission(PermWrite)?
     │       │       └─ NO → sendError("permission denied")
     │       ├─ CanAccessRoom(roomID)?
     │       │       └─ NO → sendError("forbidden")
     │       └─ hub.BroadcastToRoom()
     │
     ├─ type == "kick"
     │       ├─ HasPermission(PermKick)?
     │       │       └─ NO → sendError("only moderators can kick")
     │       └─ hub.KickUser()
     │
     └─ type == "broadcast"
             ├─ HasPermission(PermBroadcast)?
             │       └─ NO → sendError("only admins can broadcast")
             └─ hub.BroadcastAll()
```

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: Token'ni query param'da uzatish (xavfli)

```go
// ❌ XATO — token URL loglarida ko'rinadi!
// ws://api.example.com/ws?token=eyJhbGciOiJIUzI1NiJ9...
// Nginx/Apache access.log:
// GET /ws?token=eyJhbGciOiJIUzI1NiJ9... HTTP/1.1 200

// ✅ TO'G'RI — Production'da cookie ishlatish:
// 1. Login paytida httpOnly cookie o'rnatish
// 2. WebSocket ulanishida cookie avtomatik yuboriladi
// 3. Handler'da: r.Cookie("session_token")

// Yoki: birinchi message'da token yuborish (auth handshake pattern)
```

### Xato 2: Token expire bo'lgandan keyin ulanish ochiq qolishi

```go
// ❌ XATO — Token bir marta tekshiriladi, keyin muddati o'tadi
// 24 soatlik token, 24 soat + 1 minut ulanish ochiq bo'lishi mumkin

// ✅ TO'G'RI — Token refresh pattern:
type Client struct {
    tokenExpiry time.Time // token muddati
    // ...
}

func (c *Client) checkTokenExpiry() {
    ticker := time.NewTicker(5 * time.Minute)
    defer ticker.Stop()

    for {
        select {
        case <-ticker.C:
            if time.Now().After(c.tokenExpiry) {
                c.sendError("token expired, please reconnect")
                c.Close("token expired")
                return
            }
        case <-c.ctx.Done():
            return
        }
    }
}
```

### Xato 3: Origin tekshirmaslik (CSRF xujumi)

```go
// ❌ XATO — har qanday origindan ulanish qabul qilish
conn, err := websocket.Accept(w, r, nil)

// ❌ HAM XATO — Origin'ni faqat client'ga ishonish
origin := r.Header.Get("Origin")
// Browser-dan Origin header'ni o'zgartirish mumkin

// ✅ TO'G'RI — AcceptOptions bilan whitelist
conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
    OriginPatterns: []string{
        "yourdomain.com",
        "*.yourdomain.com",
        "localhost:*", // faqat development uchun
    },
})
```

### Xato 4: Role'ni client'dan qabul qilish

```go
// ❌ JUDA XAVFLI! Client o'z role'ini belgilashi mumkin!
var msg struct {
    Role string `json:"role"` // Hech qachon bunday qilmang!
}

// ✅ TO'G'RI — faqat JWT'dan olish
user := c.User // JWT'dan autentifikatsiya qilingan, ishonchli
if !user.HasPermission(domain.PermDelete) {
    return errors.New("forbidden")
}
```

### Xato 5: Bir foydalanuvchi bir nechta ulanish

```go
// ❌ XATO — bir userID bir nechta ulanishga ega bo'lishi
// Memory leak va xabarlar duplikatsiyasi

// ✅ TO'G'RI — Register'da mavjud ulanishni yopish
func (h *Hub) Register(c *Client) {
    h.mu.Lock()
    defer h.mu.Unlock()

    if existing, ok := h.clients[c.User.ID]; ok {
        // Eski ulanishni yopish
        go existing.Close("replaced by new connection")
    }
    h.clients[c.User.ID] = c
}
```

### Xato 6: JWT secret'ni hardcode qilish

```go
// ❌ XATO
var secretKey = []byte("my-secret")

// ✅ TO'G'RI — environment variable'dan olish
secretKey := []byte(os.Getenv("JWT_SECRET"))
if len(secretKey) == 0 {
    log.Fatal("JWT_SECRET environment variable not set")
}
```

---

## 🧪 5. Mashqlar (Tasks)

### Mashq 1 — Token expiry real-time tekshirish
ReadPump'da har 5 daqiqada token expiry'ni tekshiradigan goroutine qo'shing. Token muddati 1 daqiqadan kam qolsa, client'ga ogohlantirish yuboring.

### Mashq 2 — Rate limiting per user
Har bir foydalanuvchi 1 soniyada ko'pi bilan 5 ta xabar yuborishini cheklang. Limitdan oshganda xatoli xabar yuboring, ulanishni uzmang.

### Mashq 3 — Refresh token WebSocket orqali
Client yangi token yubora oladigan `token_refresh` message turini qo'shing. Server token'ni tekshirib, foydalanuvchi ma'lumotlarini yangilaydi.

### Mashq 4 — IP-based ban tizimi
BannedIPs ro'yxatini saqlang. Handler'da `r.RemoteAddr`'ni tekshirib, banlangan IP'lardan ulanishni rad qiling.

### Mashq 5 — Audit log
Har bir muhim amalni (ulanish, uzilish, kick, broadcast) vaqt tamg'asi bilan log fayliga yozing. Fayl hajmi 10MB'dan oshsa yangi fayl yarating (log rotation).

---

## 🚀 6. Mini Project: Rolga Asoslangan Real-Time Kontent Moderatsiya Tizimi

### Vazifa:
Online yangiliklar platformasi uchun real-time kontent moderatsiya tizimi yarating.

### Funksionallik:

```
FOYDALANUVCHI ROLLARI:
├── reader    → Faqat o'qish
├── author    → Maqola komentariya yozish
├── moderator → Komentariyalarni yashirish/ko'rsatish
└── admin     → Hamma + moderatorlarni boshqarish

XABAR TURLARI:
├── comment_new    → Yangi komentariya (author+)
├── comment_hide   → Yashirish (moderator+)
├── comment_show   → Ko'rsatish (moderator+)
├── user_warn      → Ogohlantirish (moderator+)
├── user_ban       → Ban (admin)
└── mod_action_log → Moderator harakatlari (moderator+ ko'radi)
```

### Arxitektura:

```
                    ┌─────────────────┐
                    │   JWT Auth      │
                    │  (role-based)   │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
         ┌────▼───┐    ┌─────▼──┐    ┌─────▼──┐
         │ Reader │    │ Author │    │  Mod   │
         │  Hub   │    │  Hub   │    │  Hub   │
         └────┬───┘    └────┬───┘    └────┬───┘
              │              │              │
              └──────────────┼──────────────┘
                             │
                    ┌────────▼────────┐
                    │  Content Store  │
                    │ (in-memory map) │
                    └─────────────────┘
```

### Asosiy kod qismi:

```go
// ModerationHub — rol asosidagi hub
type ModerationHub struct {
    mu      sync.RWMutex
    clients map[string]*ModClient

    // Yashirilgan komentariyalar IDlari
    hiddenComments map[string]bool

    // Ban'langan userlar
    bannedUsers map[string]time.Time // userID → ban tugash vaqti
}

type ModClient struct {
    *Client
    ArticleID string // qaysi maqolani ko'rmoqda
}

// HideComment — komentariyani yashiradi
func (h *ModerationHub) HideComment(commentID, moderatorID string) {
    h.mu.Lock()
    h.hiddenComments[commentID] = true
    h.mu.Unlock()

    // Barcha readerlarga yashirishni xabardor qilish
    h.broadcastByRole([]domain.Role{domain.RoleUser, domain.RoleGuest}, OutgoingMessage{
        Type:    "comment_hidden",
        Payload: map[string]string{"comment_id": commentID},
    })

    // Moderatorlarga kim yashirganini ko'rsatish
    h.broadcastByRole([]domain.Role{domain.RoleModerator, domain.RoleAdmin}, OutgoingMessage{
        Type: "mod_action_log",
        Payload: map[string]string{
            "action":      "hide",
            "comment_id":  commentID,
            "moderator_id": moderatorID,
        },
    })
}

// broadcastByRole — faqat ma'lum rollarga yuborish
func (h *ModerationHub) broadcastByRole(roles []domain.Role, msg OutgoingMessage) {
    h.mu.RLock()
    snapshot := make([]*ModClient, 0)
    for _, c := range h.clients {
        for _, role := range roles {
            if c.User.Role == role {
                snapshot = append(snapshot, c)
                break
            }
        }
    }
    h.mu.RUnlock()

    for _, c := range snapshot {
        select {
        case c.send <- msg:
        default:
        }
    }
}
```

---

## 🔁 Prompt 2: Production Tahlil

### Production-ready qilish uchun o'zgarishlar

**1. Token cache (Redis)**

```go
// Har xabardan token tekshirmaslik uchun:
// Token → SHA256 → Redis cache → 5 daqiqa TTL
// Birinchi tekshiruv: DB/JWT parse → cache saqlash
// Keyingi tekshiruvlar: faqat cache'dan

type TokenCache struct {
    redis  *redis.Client
    local  *sync.Map // L1 cache
}

func (tc *TokenCache) Validate(token string) (*Claims, error) {
    // L1: in-memory
    if claims, ok := tc.local.Load(token); ok {
        return claims.(*Claims), nil
    }

    // L2: Redis
    // L3: JWT parse
    // Natijani L1 va L2'ga saqlash
}
```

**2. Token revocation (Bekor qilish / Revocation)**

```go
// Logout paytida token'ni blacklist'ga qo'shish
// JWT stateless — blacklist zarur!

type TokenBlacklist struct {
    redis *redis.Client
}

func (tb *TokenBlacklist) Revoke(tokenID string, expiry time.Duration) error {
    return tb.redis.Set(ctx, "revoked:"+tokenID, 1, expiry).Err()
}

func (tb *TokenBlacklist) IsRevoked(tokenID string) bool {
    result := tb.redis.Exists(ctx, "revoked:"+tokenID)
    return result.Val() > 0
}

// JWT'da jti (JWT ID) claim qo'shish
// Logout endpoint'da jti'ni blacklist'ga qo'shish
// Har tekshiruvda blacklist'ni ko'rish
```

**3. Connection rate limiting per IP**

```go
type IPLimiter struct {
    mu    sync.Mutex
    conns map[string]int // IP → active connections
    max   int            // max connections per IP
}

func (l *IPLimiter) Allow(ip string) bool {
    l.mu.Lock()
    defer l.mu.Unlock()

    if l.conns[ip] >= l.max {
        return false
    }
    l.conns[ip]++
    return true
}
```

---

### Ichki oqim (Internal Flow) — Step-by-Step

```
1. Client → GET /ws?token=eyJ...&room=general
            Upgrade: websocket
            Connection: Upgrade
            Sec-WebSocket-Key: dGhlIHNhbXBsZQ==

2. ServeHTTP() chaqiriladi
   └─ ExtractToken() → r.URL.Query().Get("token") → "eyJ..."

3. ValidateToken("eyJ...")
   └─ jwt.ParseWithClaims()
      ├─ Header decode: {"alg": "HS256"}
      ├─ Payload decode: {"sub": "user123", "role": "admin", "exp": 17...}
      ├─ Signature verify: HMAC-SHA256(header.payload, secretKey) == sig?
      │     └─ Mos kelsa → valid
      └─ exp tekshirish: time.Now() < exp → valid

4. CanAccessRoom("general")
   └─ user.Rooms = ["public", "general"] → "general" bor → true

5. websocket.Accept()
   └─ Sec-WebSocket-Accept header hisoblash
   └─ 101 Switching Protocols yuborish
   └─ HTTP hijacking → raw TCP connection

6. NewClient() → Client struct
7. hub.Register(client)
   └─ h.clients["user123"] = client
   └─ h.rooms["general"]["user123"] = client

8. Welcome message → client.send channel → WritePump → wsjson.Write()

9. BroadcastToRoom("general", UserJoined) → barcha room a'zolari

10. go WritePump() // background goroutine
    ReadPump()     // blocking — shu goroutine'da ishlaydi

11. Message keldi: {"type":"chat","room_id":"general","payload":{"text":"Salom!"}}
    └─ wsjson.Read() → IncomingMessage
    └─ handleMessage()
       └─ HasPermission(PermWrite) → true (admin)
       └─ CanAccessRoom("general") → true
       └─ hub.BroadcastToRoom() → barcha clientlarga

12. Client uzildi → ReadPump return → Unregister → BroadcastToRoom(UserLeft)
```

---

### 100k Concurrent Connection Muammolari

```
100,000 ta ulanish + JWT auth:

MUAMMO 1: JWT PARSE CPU ISROF
────────────────────────────
JWT parse: ~50µs per token
100k ulanish: 50µs × 100,000 = 5 sekund (handshake vaqtida)
Spike vaqtida: 10k ulanish/sekund → 500ms faqat parsing uchun

Yechim: Token cache (Redis/in-memory)
─────────────────────────────────────
Cache hit: ~1µs (50x tez!)
SHA256(token) → cache key
TTL: min(token_expiry, 5min)

MUAMMO 2: SECRETS MANAGEMENT
─────────────────────────────
100k ulanish, 10 server → har bir serverda secretKey kerak
Secret rotation qiyin (eski tokenlar invalid bo'ladi)

Yechim: Key rotation
─────────────────────
JWT header'da "kid" (key ID) qo'shish:
{"alg":"HS256","kid":"v2"}
Server bir nechta key saqlaydi:
keys["v1"] = oldKey (deprecated, lekin valid)
keys["v2"] = currentKey

MUAMMO 3: BLACKLIST SCALABILITY
────────────────────────────────
100k ulanish, har daqiqa logout → Redis'da katta set
O(1) lookup, lekin memory o'sadi

Yechim: Bloom filter
─────────────────────
Probabilistic data structure
False positive: ~1% (acceptable)
Memory: 10M token uchun ~12MB (vs Redis'da ~500MB)

MUAMMO 4: ROLE CHECK PER MESSAGE
──────────────────────────────────
1M message/sekund × 3 permission check = 3M operations/sekund
Har check: map lookup O(1), lekin cache miss CPU-ga og'ir

Yechim: Permission bitmask (битовая маска / Bitmask)
──────────────────────────────────────────────────────
const (
    PermRead     = 1 << 0  // 0001
    PermWrite    = 1 << 1  // 0010
    PermDelete   = 1 << 2  // 0100
    PermBroadcast= 1 << 3  // 1000
    PermKick     = 1 << 4  // 10000
)

type UserPerms uint32

func (p UserPerms) Has(perm uint32) bool {
    return p&perm != 0
}

// Admin: 11111 = 31
// User:  00011 = 3
// Guest: 00001 = 1

// Check: client.perms.Has(PermWrite) → single bitwise AND!
// CPU instruksiyasi darajasida — juda tez!
```

---

### Murakkab Real-World Project

**"Multi-tenant Real-Time Collaboration Platform"**

Bir nechta kompaniya (tenant) uchun Notion/Google Docs-ga o'xshash real-time muharrir.

```
TALABLAR:
├── 1000 ta tenant (kompaniya)
├── Har tenant uchun alohida data isolation
├── Har tenant o'z rollarini sozlay oladi
├── Document-level permissions
├── Real-time cursor tracking
└── Conflict resolution (CRDT/OT)

MURAKKAB TOMONLARI:
├── Tenant isolation: tenant_id JWT'da, hub shard'langan tenant bo'yicha
├── Dynamic roles: DB'dan rol ta'riflari (hardcode emas)
├── Document lock: kim yozyapti → boshqalarga ko'rsatish
├── Cursor broadcast: 10ms'da bir marta (throttled)
└── History: har o'zgarish saqlash (event sourcing)

ARXITEKTURA:
Client → Auth (JWT + tenant_id) → TenantHub → DocumentRoom
                                      │
                                 TenantDB (izolatsiya)
                                      │
                               Redis (tenant prefix)
                                      │
                              Kafka (tenant.documentId topic)
```

Bu loyiha quyidagilarni birlashtiradi:
- JWT multi-tenant auth
- Dynamic permission tizimi
- Real-time cursors
- CRDT conflict resolution
- Event sourcing + replay

---

## 🧠 Senior Insight

### Productionda qayerda ishlatiladi?

**Slack** — har kanal o'z WebSocket connection'iga ega. Token workspace-scoped JWT, channel-level permissions.

**GitHub** — Notifications WebSocket'dan keladi. Personal access token (PAT) WebSocket handshake'da tekshiriladi.

**Figma** — Document collaboration. JWT'da document_id va permissions. Real-time cursors millisekund darajada.

**Binance/Coinbase** — Market data WebSocket public (auth yo'q), trading WebSocket private (JWT required). API key + secret HMAC.

### Katta tizimlarda uchraydigan xatolar

**1. JWT Secret Leak (Sizib chiqish / Leak)**
```
Muammo: Secret environment variable'da, lekin Docker image'ga o'tib ketgan
Yechim: Vault (HashiCorp), AWS Secrets Manager, sealed secrets
```

**2. Token Refresh Race Condition**
```
Muammo: 10 ta parallel request, hammasi bir vaqtda token refresh qiladi
Yechim: Single-flight pattern — birinchi request refresh qiladi,
        qolganlar kutadi va natijani oladi
```

**3. Permission Cache Stale (Eskirgan / Stale)**
```
Muammo: User admin'dan user'ga o'tkazildi,
        lekin cache'dagi eski token 5 daqiqa admin sifatida ishlaydi
Yechim: 1) Kalta TTL (30 sekund)
        2) Token revocation + WebSocket notify
        3) Permission version → token'da version,
           DB'da current version → mos kelmasа refresh
```

**4. Multi-region token validation**
```
Muammo: US va EU region, secret sync qilish qiyin
Yechim: Asymmetric JWT (RS256/ES256)
        Private key faqat auth serverda
        Public key hamma regionda (tez download)
        Rotation: muddatli public key (certificate-like)
```

---

*Keyingi dars: **Lesson 11 — Reconnect Logic (Avtomatik Qayta Ulanish)**

*Davom etish uchun: **NEXT** yozing*
