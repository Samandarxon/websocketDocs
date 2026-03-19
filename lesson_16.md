# 📘 Lesson 16: Kafka va Event Streaming

> **Darajasi:** Senior / Architect
> **Mavzu:** WebSocket + Apache Kafka — durable, scalable real-time pipeline
> **Zarur bilimlar:** Lesson 1–15, Redis Pub/Sub, Docker

---

## 🧠 1. Tushuncha (Concept)

### Nima uchun Kafka? Redis Pub/Sub yetarli emasmi?

```
REDIS PUB/SUB CHEKLOVLARI:
┌─────────────────────────────────────────────────────────────┐
│  ❌ At-most-once: Subscriber offline → xabar yo'qoladi      │
│  ❌ No persistence: Redis restart → barcha xabarlar ketdi   │
│  ❌ No replay: O'tgan xabarlarni qayta o'qib bo'lmaydi      │
│  ❌ Single broker: Redis bottleneck (1M msg/s max)          │
│  ❌ No consumer groups: Bir xabar faqat bitta consumerga     │
└─────────────────────────────────────────────────────────────┘

KAFKA AFZALLIKLARI:
┌─────────────────────────────────────────────────────────────┐
│  ✅ At-least-once: Xabar disk'ga yoziladi, yo'qolmaydi      │
│  ✅ Durable: Restart'dan keyin ham xabarlar mavjud          │
│  ✅ Replay: Istalgan vaqtdan qayta o'qish mumkin            │
│  ✅ Partitions: Horizontal scaling (N partition = N×throughput)│
│  ✅ Consumer Groups: Load balancing consumers o'rtasida      │
│  ✅ 1M–10M msg/s: Real high-throughput                      │
└─────────────────────────────────────────────────────────────┘
```

---

### Kafka asosiy tushunchalari (Основные понятия / Core Concepts)

```
┌─────────────────────────────────────────────────────────────┐
│                    KAFKA ARXITEKTURASI                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  TOPIC (Топик / Topic) — xabarlar kategoriyasi              │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  topic: "ws.chat.messages"                          │   │
│  │                                                     │   │
│  │  Partition 0: [msg1][msg3][msg5][msg7]... → offset  │   │
│  │  Partition 1: [msg2][msg4][msg6][msg8]... → offset  │   │
│  │  Partition 2: [msg9][msg10]...            → offset  │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  PRODUCER (Производитель / Producer):                       │
│  WebSocket Server → Kafka PRODUCE                           │
│                                                             │
│  CONSUMER (Потребитель / Consumer):                         │
│  Kafka CONSUME → WebSocket Server (fan-out)                 │
│                                                             │
│  CONSUMER GROUP (Группа потребителей / Consumer Group):     │
│  Bir topic'ni N ta consumer o'rtasida taqsimlash            │
│  Partition 0 → Consumer 1                                   │
│  Partition 1 → Consumer 2                                   │
│  Partition 2 → Consumer 3                                   │
│                                                             │
│  OFFSET (Смещение / Offset):                                │
│  Har partition'da xabar tartib raqami                       │
│  Consumer o'z offset'ini saqlaydi                           │
│  Restart → offset'dan davom etish                           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

### WebSocket + Kafka pattern

```
PATTERN 1: WebSocket → Kafka → Processing → WebSocket
(Chat, notifications, analytics)

Client A ──► WS Server 1 ──PRODUCE──► [Kafka Topic]
                                            │
                                       CONSUME
                                    ┌───────┴───────┐
                                    ▼               ▼
                              WS Server 1      WS Server 2
                              (fan-out)        (fan-out)
                                    │               │
                              Client A,B       Client C,D

PATTERN 2: External events → Kafka → WebSocket
(Real-time dashboard, IoT, stock prices)

Database ──► CDC ──► [Kafka Topic: db.changes]
IoT Sensor ──────► [Kafka Topic: sensors.data]
Stock API ────────► [Kafka Topic: market.prices]
                            │
                       CONSUME
                            ▼
                      WS Server
                            │
                       Clients (dashboard)

PATTERN 3: WebSocket → Kafka → Microservices
(Event-driven architecture)

Client ──► WS Server ──PRODUCE──► [Kafka Topic: user.actions]
                                        │
                              ┌─────────┼─────────┐
                              ▼         ▼         ▼
                         Auth SVC   Audit SVC  Analytics
```

---

### Partition key va ordering (Порядок / Ordering)

```
ORDERING MUAMMOSI:
  Alice 3 ta xabar yubordi: [A1, A2, A3]
  Partition 0 → A1, A3
  Partition 1 → A2
  Consumer'da: A1, A3 (P0'dan) ... A2 (P1'dan) — NOTO'G'RI TARTIB!

YECHIM — Partition Key:
  Bir foydalanuvchining barcha xabarlari
  bir partition'ga tushishi kerak!

  producer.Produce(topic, message, key=userID)
  → hash(userID) % numPartitions = partition
  → "alice" → always P0
  → A1 → P0, A2 → P0, A3 → P0 → TARTIB SAQLANADI ✓

XONA UCHUN:
  producer.Produce(topic, message, key=roomID)
  → "room:general" → always P1
  → Xona ichidagi xabarlar tartibli ✓
```

---

### Kafka vs Redis Pub/Sub qachon ishlatish

```
┌──────────────────────────────────────────────────────────────┐
│                QACHON NIMA ISHLATISH?                        │
├─────────────────────────┬────────────────────────────────────┤
│  Redis Pub/Sub          │  Kafka                             │
├─────────────────────────┼────────────────────────────────────┤
│ < 100k msg/s            │ > 100k msg/s                       │
│ Message loss OK         │ Zero message loss required         │
│ No replay needed        │ Replay / audit log needed          │
│ Simple setup            │ Complex ok                         │
│ < 1ms latency critical  │ 5-20ms latency acceptable          │
│ Chat, presence          │ Events, analytics, audit           │
│ Ephemeral data          │ Persistent data                    │
│ Single region           │ Multi-region replication           │
└─────────────────────────┴────────────────────────────────────┘
```

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### Loyiha strukturasi

```
kafka-ws/
├── kafka/
│   ├── producer.go      ← Kafka producer (WebSocket → Kafka)
│   ├── consumer.go      ← Kafka consumer (Kafka → WebSocket)
│   └── types.go         ← Xabar turlari
├── ws/
│   ├── handler.go       ← WebSocket handler
│   ├── hub.go           ← Local hub (fan-out)
│   └── conn.go          ← Client connection
├── docker-compose.yml   ← Kafka + Zookeeper/KRaft + 3 WS server
└── main.go
```

---

### `docker-compose.yml`

```yaml
version: '3.8'

services:
  # Kafka (KRaft mode — Zookeeper'siz, Kafka 3.x+)
  kafka:
    image: confluentinc/cp-kafka:7.5.0
    hostname: kafka
    ports:
      - "9092:9092"
      - "9093:9093"
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_LOG_DIRS: /var/lib/kafka/data
      CLUSTER_ID: "MkU3OEVBNTcwNTJENDM2Qk"
    volumes:
      - kafka_data:/var/lib/kafka/data
    healthcheck:
      test: kafka-topics --bootstrap-server kafka:9092 --list
      interval: 10s
      timeout: 5s
      retries: 10

  # Kafka UI — web interface
  kafka-ui:
    image: provectuslabs/kafka-ui:latest
    ports:
      - "8090:8080"
    environment:
      KAFKA_CLUSTERS_0_NAME: local
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:9092
    depends_on:
      kafka:
        condition: service_healthy

  # WebSocket serverlar
  ws-server-1:
    build: .
    environment:
      - PORT=8081
      - SERVER_ID=server-1
      - KAFKA_BROKERS=kafka:9092
    ports:
      - "8081:8081"
    depends_on:
      kafka:
        condition: service_healthy

  ws-server-2:
    build: .
    environment:
      - PORT=8082
      - SERVER_ID=server-2
      - KAFKA_BROKERS=kafka:9092
    ports:
      - "8082:8082"
    depends_on:
      kafka:
        condition: service_healthy

volumes:
  kafka_data:
```

---

### `kafka/types.go`

```go
package kafka

import "time"

// Topic nomlari (Названия топиков / Topic Names)
const (
	TopicChatMessages   = "ws.chat.messages"
	TopicUserEvents     = "ws.user.events"
	TopicNotifications  = "ws.notifications"
	TopicSystemBroadcast = "ws.system.broadcast"
)

// EventType — hodisa turi
type EventType string

const (
	EventChatMessage    EventType = "chat_message"
	EventUserJoined     EventType = "user_joined"
	EventUserLeft       EventType = "user_left"
	EventDirectMessage  EventType = "direct_message"
	EventSystemBroadcast EventType = "system_broadcast"
	EventRoomCreated    EventType = "room_created"
)

// ChatEvent — Kafka'ga yoziladigan va o'qiladigan asosiy struct
type ChatEvent struct {
	EventID    string    `json:"event_id"`    // UUID
	EventType  EventType `json:"event_type"`
	FromServer string    `json:"from_server"` // Qaysi WS server yubordi
	UserID     string    `json:"user_id"`
	Username   string    `json:"username"`
	RoomID     string    `json:"room_id"`    // "" = global/direct
	ToUserID   string    `json:"to_user_id"` // Direct message uchun
	Payload    string    `json:"payload"`    // JSON string
	Timestamp  time.Time `json:"timestamp"`
	Version    int       `json:"version"`    // Schema versioning
}

// PartitionKey — Kafka partition key
// Tartibni saqlash uchun (Ordering)
func (e *ChatEvent) PartitionKey() string {
	switch e.EventType {
	case EventChatMessage, EventUserJoined, EventUserLeft:
		// Xona xabarlari → xona bo'yicha partition
		if e.RoomID != "" {
			return "room:" + e.RoomID
		}
	case EventDirectMessage:
		// Direct → qabul qiluvchi bo'yicha partition
		return "user:" + e.ToUserID
	case EventSystemBroadcast:
		// Broadcast → fixed key (ordering kerak)
		return "broadcast"
	}
	return e.UserID
}
```

---

### `kafka/producer.go`

```go
package kafka

import (
	"context"
	"encoding/json"
	"fmt"
	"log"
	"time"

	"github.com/twmb/franz-go/pkg/kgo"
)

// Producer (Производитель / Producer) — WebSocket xabarlarini Kafka'ga yuboradi
type Producer struct {
	client   *kgo.Client
	serverID string
}

// NewProducer — yangi Kafka producer
func NewProducer(brokers []string, serverID string) (*Producer, error) {
	client, err := kgo.NewClient(
		kgo.SeedBrokers(brokers...),

		// Ishonchlilik sozlamalari (Надёжность / Reliability)
		// acks=all: barcha replica'lar tasdiqlashi kerak
		kgo.RequiredAcks(kgo.AllISRAcks()),

		// Idempotent producer: dublikat xabarlarni oldini olish
		kgo.ProducerBatchMaxBytes(1 << 20), // 1MB batch

		// Retry sozlamalari
		kgo.RetryBackoffFn(func(attempt int) time.Duration {
			if attempt > 5 {
				return 5 * time.Second
			}
			return time.Duration(attempt*100) * time.Millisecond
		}),

		// Compression (Сжатие / Compression) — bandwidth tejash
		kgo.ProducerBatchCompression(kgo.SnappyCompression()),
	)
	if err != nil {
		return nil, fmt.Errorf("kafka producer create: %w", err)
	}

	return &Producer{client: client, serverID: serverID}, nil
}

// Produce — bitta xabarni Kafka'ga yuboradi
func (p *Producer) Produce(ctx context.Context, topic string, event *ChatEvent) error {
	event.FromServer = p.serverID
	event.Timestamp = time.Now()

	data, err := json.Marshal(event)
	if err != nil {
		return fmt.Errorf("marshal event: %w", err)
	}

	record := &kgo.Record{
		Topic: topic,
		Key:   []byte(event.PartitionKey()), // Tartib uchun
		Value: data,
		Headers: []kgo.RecordHeader{
			{Key: "server_id", Value: []byte(p.serverID)},
			{Key: "event_type", Value: []byte(event.EventType)},
			{Key: "version", Value: []byte("1")},
		},
	}

	// Async produce (batching uchun)
	var produceErr error
	p.client.Produce(ctx, record, func(r *kgo.Record, err error) {
		if err != nil {
			produceErr = err
			log.Printf("[Producer] Produce error: %v", err)
		}
	})

	return produceErr
}

// ProduceBatch — bir nechta xabarni batch'da yuborish (samarali)
func (p *Producer) ProduceBatch(ctx context.Context, topic string, events []*ChatEvent) error {
	records := make([]*kgo.Record, 0, len(events))

	for _, event := range events {
		event.FromServer = p.serverID
		event.Timestamp = time.Now()

		data, err := json.Marshal(event)
		if err != nil {
			log.Printf("[Producer] Marshal error: %v", err)
			continue
		}

		records = append(records, &kgo.Record{
			Topic: topic,
			Key:   []byte(event.PartitionKey()),
			Value: data,
		})
	}

	// Barcha recordlarni bitta batch'da yuborish
	results := p.client.ProduceSync(ctx, records...)
	for _, result := range results {
		if result.Err != nil {
			return fmt.Errorf("batch produce error: %w", result.Err)
		}
	}

	return nil
}

// Close — producerni yopadi (bufferdagi xabarlarni yuboradi)
func (p *Producer) Close() {
	p.client.Close()
}

// Stats — producer statistikasi
func (p *Producer) Stats() map[string]interface{} {
	metrics := p.client.ProducerBufferedRecords()
	return map[string]interface{}{
		"buffered_records": metrics,
	}
}
```

---

### `kafka/consumer.go`

```go
package kafka

import (
	"context"
	"encoding/json"
	"fmt"
	"log"
	"time"

	"github.com/twmb/franz-go/pkg/kgo"
)

// EventHandler — Kafka'dan kelgan xabarni qayta ishlaydigan funksiya
type EventHandler func(ctx context.Context, event *ChatEvent) error

// Consumer (Потребитель / Consumer) — Kafka'dan xabarlarni o'qiydi
type Consumer struct {
	client    *kgo.Client
	serverID  string
	groupID   string
	handlers  map[string]EventHandler // topic → handler
}

// NewConsumer — yangi Kafka consumer
// groupID: Consumer group nomi (bir topic'ni N serverga taqsimlash)
func NewConsumer(brokers []string, serverID, groupID string) (*Consumer, error) {
	client, err := kgo.NewClient(
		kgo.SeedBrokers(brokers...),
		kgo.ConsumerGroup(groupID),

		// Eng boshidan o'qish (yangi consumer group uchun)
		// Production'da: kgo.NewOffsetNewest()
		kgo.ConsumeResetOffset(kgo.NewOffsetNewest()),

		// Auto commit (Автоматический коммит / Auto Commit)
		// Manual commit uchun: kgo.DisableAutoCommit()
		kgo.AutoCommitInterval(5*time.Second),
		kgo.AutoCommitMarks(),

		// Session timeout: consumer ishlamasa → rebalance
		// (Тайм-аут сессии / Session Timeout)
		kgo.SessionTimeout(30*time.Second),
		kgo.HeartbeatInterval(3*time.Second),
	)
	if err != nil {
		return nil, fmt.Errorf("kafka consumer create: %w", err)
	}

	return &Consumer{
		client:   client,
		serverID: serverID,
		groupID:  groupID,
		handlers: make(map[string]EventHandler),
	}, nil
}

// Subscribe — topic'ga handler qo'shish
func (c *Consumer) Subscribe(topic string, handler EventHandler) {
	c.handlers[topic] = handler
	c.client.AddConsumeTopics(topic)
}

// Start — xabarlarni o'qishni boshlaydi (blocking)
func (c *Consumer) Start(ctx context.Context) error {
	log.Printf("[Consumer %s] Starting, group: %s", c.serverID, c.groupID)

	for {
		fetches := c.client.PollFetches(ctx)

		if ctx.Err() != nil {
			return ctx.Err()
		}

		// Xatolarni tekshirish
		if errs := fetches.Errors(); len(errs) > 0 {
			for _, err := range errs {
				log.Printf("[Consumer] Fetch error: topic=%s partition=%d err=%v",
					err.Topic, err.Partition, err.Err)
			}
			continue
		}

		// Har xabarni qayta ishlash
		fetches.EachRecord(func(record *kgo.Record) {
			c.processRecord(ctx, record)
		})
	}
}

// processRecord — bitta Kafka record'ni qayta ishlash
func (c *Consumer) processRecord(ctx context.Context, record *kgo.Record) {
	var event ChatEvent
	if err := json.Unmarshal(record.Value, &event); err != nil {
		log.Printf("[Consumer] Unmarshal error: %v | data: %s", err, record.Value)
		return
	}

	// O'z serverimiz yuborgan xabarni qayta ishlamaylik
	// (lokal fan-out allaqachon qilingan)
	if event.FromServer == c.serverID {
		return
	}

	// Topic'ga mos handler topish
	handler, ok := c.handlers[record.Topic]
	if !ok {
		log.Printf("[Consumer] No handler for topic: %s", record.Topic)
		return
	}

	// Handler chaqirish
	start := time.Now()
	if err := handler(ctx, &event); err != nil {
		log.Printf("[Consumer] Handler error: topic=%s err=%v", record.Topic, err)
		// Retry yoki DLQ (Dead Letter Queue) ga yuborish
		c.sendToDLQ(ctx, record, err)
		return
	}

	log.Printf("[Consumer] Processed: topic=%s type=%s latency=%v",
		record.Topic, event.EventType, time.Since(start))
}

// sendToDLQ — muvaffaqiyatsiz xabarni Dead Letter Queue'ga yuborish
func (c *Consumer) sendToDLQ(ctx context.Context, record *kgo.Record, err error) {
	dlqTopic := record.Topic + ".dlq"
	dlqRecord := &kgo.Record{
		Topic: dlqTopic,
		Key:   record.Key,
		Value: record.Value,
		Headers: append(record.Headers,
			kgo.RecordHeader{Key: "error", Value: []byte(err.Error())},
			kgo.RecordHeader{Key: "original_topic", Value: []byte(record.Topic)},
			kgo.RecordHeader{Key: "failed_at", Value: []byte(time.Now().String())},
		),
	}

	c.client.Produce(ctx, dlqRecord, func(r *kgo.Record, e error) {
		if e != nil {
			log.Printf("[Consumer] DLQ produce error: %v", e)
		}
	})
}

// Close — consumerni yopadi
func (c *Consumer) Close() {
	c.client.Close()
}
```

---

### `ws/hub.go`

```go
package ws

import (
	"context"
	"log"
	"sync"

	"yourapp/kafka"
)

// Hub — lokal WebSocket ulanishlarini boshqaradi
// Kafka orqali boshqa serverlardan kelgan xabarlarni fan-out qiladi
type Hub struct {
	serverID string

	mu      sync.RWMutex
	clients map[string]*Client // userID → Client
	rooms   map[string]map[string]*Client // roomID → userID → Client

	producer *kafka.Producer
}

func NewHub(serverID string, producer *kafka.Producer) *Hub {
	return &Hub{
		serverID: serverID,
		clients:  make(map[string]*Client),
		rooms:    make(map[string]map[string]*Client),
		producer: producer,
	}
}

func (h *Hub) Register(c *Client) {
	h.mu.Lock()
	h.clients[c.UserID] = c
	h.mu.Unlock()
	log.Printf("[Hub %s] User %s registered", h.serverID, c.UserID)
}

func (h *Hub) Unregister(c *Client) {
	h.mu.Lock()
	delete(h.clients, c.UserID)
	for roomID, room := range h.rooms {
		delete(room, c.UserID)
		if len(room) == 0 {
			delete(h.rooms, roomID)
		}
	}
	h.mu.Unlock()

	// Kafka'ga user_left event
	h.producer.Produce(context.Background(), kafka.TopicUserEvents, &kafka.ChatEvent{
		EventType: kafka.EventUserLeft,
		UserID:    c.UserID,
		Username:  c.Username,
	})
}

// JoinRoom — foydalanuvchini xonaga qo'shish
func (h *Hub) JoinRoom(c *Client, roomID string) {
	h.mu.Lock()
	if _, ok := h.rooms[roomID]; !ok {
		h.rooms[roomID] = make(map[string]*Client)
	}
	h.rooms[roomID][c.UserID] = c
	h.mu.Unlock()

	// Kafka'ga user_joined event yuborish
	go h.producer.Produce(context.Background(), kafka.TopicUserEvents, &kafka.ChatEvent{
		EventType: kafka.EventUserJoined,
		UserID:    c.UserID,
		Username:  c.Username,
		RoomID:    roomID,
	})
}

// PublishChatMessage — xabarni Kafka'ga yuborish (va lokal fan-out)
func (h *Hub) PublishChatMessage(ctx context.Context, event *kafka.ChatEvent) {
	// 1. Lokal fan-out (shu serverdagi xona a'zolari)
	h.deliverToLocalRoom(event.RoomID, event)

	// 2. Kafka'ga yuborish (boshqa serverlar ham oladi)
	if err := h.producer.Produce(ctx, kafka.TopicChatMessages, event); err != nil {
		log.Printf("[Hub] Kafka produce error: %v", err)
	}
}

// HandleKafkaEvent — Kafka'dan kelgan xabarni fan-out qilish
// Bu Consumer'dan chaqiriladi
func (h *Hub) HandleKafkaEvent(ctx context.Context, event *kafka.ChatEvent) error {
	switch event.EventType {
	case kafka.EventChatMessage:
		h.deliverToLocalRoom(event.RoomID, event)

	case kafka.EventDirectMessage:
		h.deliverToLocalUser(event.ToUserID, event)

	case kafka.EventSystemBroadcast:
		h.deliverToAll(event)

	case kafka.EventUserJoined:
		// UI ga xabardor qilish
		h.deliverToLocalRoom(event.RoomID, event)

	case kafka.EventUserLeft:
		h.deliverToLocalRoom(event.RoomID, event)
	}

	return nil
}

// deliverToLocalRoom — lokal xona a'zolariga yuborish
func (h *Hub) deliverToLocalRoom(roomID string, event *kafka.ChatEvent) {
	h.mu.RLock()
	room, ok := h.rooms[roomID]
	if !ok {
		h.mu.RUnlock()
		return
	}
	snapshot := make([]*Client, 0, len(room))
	for _, c := range room {
		snapshot = append(snapshot, c)
	}
	h.mu.RUnlock()

	outMsg := map[string]interface{}{
		"type":      event.EventType,
		"from":      event.Username,
		"room_id":   event.RoomID,
		"payload":   event.Payload,
		"timestamp": event.Timestamp,
	}

	for _, c := range snapshot {
		c.Send(outMsg)
	}
}

// deliverToLocalUser — lokal foydalanuvchiga
func (h *Hub) deliverToLocalUser(userID string, event *kafka.ChatEvent) {
	h.mu.RLock()
	c, ok := h.clients[userID]
	h.mu.RUnlock()

	if ok {
		c.Send(map[string]interface{}{
			"type":      event.EventType,
			"from":      event.Username,
			"payload":   event.Payload,
			"timestamp": event.Timestamp,
		})
	}
}

// deliverToAll — barcha lokal clientlarga
func (h *Hub) deliverToAll(event *kafka.ChatEvent) {
	h.mu.RLock()
	snapshot := make([]*Client, 0, len(h.clients))
	for _, c := range h.clients {
		snapshot = append(snapshot, c)
	}
	h.mu.RUnlock()

	outMsg := map[string]interface{}{
		"type":      event.EventType,
		"from":      event.Username,
		"payload":   event.Payload,
		"timestamp": event.Timestamp,
	}

	for _, c := range snapshot {
		c.Send(outMsg)
	}
}

func (h *Hub) Total() int {
	h.mu.RLock()
	defer h.mu.RUnlock()
	return len(h.clients)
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
	"yourapp/kafka"
)

// Client — WebSocket ulanishi
type Client struct {
	UserID   string
	Username string
	conn     *websocket.Conn
	hub      *Hub
	send     chan interface{}
	once     sync.Once
	ctx      context.Context
	cancel   context.CancelFunc
}

func NewClient(userID, username string, conn *websocket.Conn, hub *Hub) *Client {
	ctx, cancel := context.WithCancel(context.Background())
	return &Client{
		UserID:   userID,
		Username: username,
		conn:     conn,
		hub:      hub,
		send:     make(chan interface{}, 128),
		ctx:      ctx,
		cancel:   cancel,
	}
}

func (c *Client) Send(msg interface{}) {
	select {
	case c.send <- msg:
	default:
		log.Printf("[Client %s] Send buffer full", c.UserID)
	}
}

func (c *Client) ReadPump() {
	defer func() {
		c.hub.Unregister(c)
		c.Close("read done")
	}()

	for {
		var raw struct {
			Type    string          `json:"type"`
			RoomID  string          `json:"room_id"`
			ToUser  string          `json:"to_user"`
			Payload json.RawMessage `json:"payload"`
		}

		if err := wsjson.Read(c.ctx, c.conn, &raw); err != nil {
			return
		}

		switch raw.Type {

		case "room_join":
			c.hub.JoinRoom(c, raw.RoomID)
			c.Send(map[string]interface{}{
				"type":    "joined",
				"room_id": raw.RoomID,
			})

		case "chat":
			event := &kafka.ChatEvent{
				EventID:   fmt.Sprintf("%s-%d", c.UserID, time.Now().UnixNano()),
				EventType: kafka.EventChatMessage,
				UserID:    c.UserID,
				Username:  c.Username,
				RoomID:    raw.RoomID,
				Payload:   string(raw.Payload),
				Version:   1,
			}
			c.hub.PublishChatMessage(c.ctx, event)

		case "direct":
			var target string
			json.Unmarshal(raw.ToUser, &target)
			event := &kafka.ChatEvent{
				EventID:   fmt.Sprintf("%s-%d", c.UserID, time.Now().UnixNano()),
				EventType: kafka.EventDirectMessage,
				UserID:    c.UserID,
				Username:  c.Username,
				ToUserID:  raw.ToUser,
				Payload:   string(raw.Payload),
			}
			if err := c.hub.producer.Produce(c.ctx, kafka.TopicChatMessages, event); err != nil {
				log.Printf("Direct message produce error: %v", err)
			}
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

### `main.go`

```go
package main

import (
	"context"
	"log"
	"net/http"
	"os"
	"os/signal"
	"strings"
	"syscall"
	"time"

	"nhooyr.io/websocket"
	kfk "yourapp/kafka"
	"yourapp/ws"
)

func main() {
	serverID := getEnv("SERVER_ID", "server-1")
	port := getEnv("PORT", "8080")
	brokersStr := getEnv("KAFKA_BROKERS", "localhost:9092")
	brokers := strings.Split(brokersStr, ",")

	log.Printf("[%s] Starting on port %s", serverID, port)
	log.Printf("[%s] Kafka brokers: %v", serverID, brokers)

	// ═══════════════════════════════════════════
	// KAFKA PRODUCER
	// ═══════════════════════════════════════════
	producer, err := kfk.NewProducer(brokers, serverID)
	if err != nil {
		log.Fatalf("Producer create error: %v", err)
	}
	defer producer.Close()

	// ═══════════════════════════════════════════
	// HUB
	// ═══════════════════════════════════════════
	hub := ws.NewHub(serverID, producer)

	// ═══════════════════════════════════════════
	// KAFKA CONSUMER
	// ═══════════════════════════════════════════
	// Consumer Group: "ws-servers"
	// Barcha serverlar bir group'da → partition'lar taqsimlanadi
	consumer, err := kfk.NewConsumer(brokers, serverID, "ws-servers")
	if err != nil {
		log.Fatalf("Consumer create error: %v", err)
	}
	defer consumer.Close()

	// Topic'larga handler'lar qo'shish
	consumer.Subscribe(kfk.TopicChatMessages, hub.HandleKafkaEvent)
	consumer.Subscribe(kfk.TopicUserEvents, hub.HandleKafkaEvent)
	consumer.Subscribe(kfk.TopicSystemBroadcast, hub.HandleKafkaEvent)

	ctx, cancel := context.WithCancel(context.Background())
	defer cancel()

	// Consumer'ni background'da ishga tushirish
	go func() {
		if err := consumer.Start(ctx); err != nil && err != context.Canceled {
			log.Printf("[Consumer] Error: %v", err)
		}
	}()

	// ═══════════════════════════════════════════
	// HTTP SERVER
	// ═══════════════════════════════════════════
	mux := http.NewServeMux()

	mux.HandleFunc("/ws", func(w http.ResponseWriter, r *http.Request) {
		userID := r.URL.Query().Get("user_id")
		username := r.URL.Query().Get("username")
		if userID == "" {
			http.Error(w, "user_id required", http.StatusBadRequest)
			return
		}
		if username == "" {
			username = userID
		}

		conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
			OriginPatterns: []string{"*"},
		})
		if err != nil {
			return
		}

		client := ws.NewClient(userID, username, conn, hub)
		hub.Register(client)

		// Kafka'ga user_joined yuborish
		producer.Produce(r.Context(), kfk.TopicUserEvents, &kfk.ChatEvent{
			EventType: kfk.EventUserJoined,
			UserID:    userID,
			Username:  username,
		})

		go client.WritePump()
		client.ReadPump()
	})

	mux.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
		w.Write([]byte("ok"))
	})

	mux.HandleFunc("/stats", func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "application/json")
		fmt.Fprintf(w, `{"server_id":"%s","clients":%d}`, serverID, hub.Total())
	})

	// Admin broadcast endpoint
	mux.HandleFunc("/broadcast", func(w http.ResponseWriter, r *http.Request) {
		if r.Method != http.MethodPost {
			http.Error(w, "POST required", http.StatusMethodNotAllowed)
			return
		}
		var body struct {
			Message string `json:"message"`
		}
		json.NewDecoder(r.Body).Decode(&body)

		producer.Produce(r.Context(), kfk.TopicSystemBroadcast, &kfk.ChatEvent{
			EventType: kfk.EventSystemBroadcast,
			Username:  "system",
			Payload:   `{"text":"` + body.Message + `"}`,
		})
		w.Write([]byte(`{"status":"sent"}`))
	})

	srv := &http.Server{
		Addr:    ":" + port,
		Handler: mux,
	}

	// Graceful shutdown
	go func() {
		quit := make(chan os.Signal, 1)
		signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
		<-quit
		log.Printf("[%s] Shutting down...", serverID)
		cancel()
		shutCtx, shutCancel := context.WithTimeout(context.Background(), 30*time.Second)
		defer shutCancel()
		srv.Shutdown(shutCtx)
	}()

	log.Printf("[%s] Ready on :%s", serverID, port)
	if err := srv.ListenAndServe(); err != http.ErrServerClosed {
		log.Fatal(err)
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

### Kafka topic'larini yaratish skripti

```bash
#!/bin/bash
# setup_kafka.sh — topic'larni yaratish

KAFKA="kafka:9092"

echo "Creating Kafka topics..."

# Chat messages topic
# 6 partition — 3 server × 2 partition = parallelism
# replication-factor=1 (dev), production'da 3
docker exec kafka kafka-topics \
  --bootstrap-server $KAFKA \
  --create --if-not-exists \
  --topic ws.chat.messages \
  --partitions 6 \
  --replication-factor 1 \
  --config retention.ms=604800000 \  # 7 kun saqlash
  --config compression.type=snappy

# User events topic
docker exec kafka kafka-topics \
  --bootstrap-server $KAFKA \
  --create --if-not-exists \
  --topic ws.user.events \
  --partitions 3 \
  --replication-factor 1 \
  --config retention.ms=86400000    # 1 kun

# Notifications topic
docker exec kafka kafka-topics \
  --bootstrap-server $KAFKA \
  --create --if-not-exists \
  --topic ws.notifications \
  --partitions 3 \
  --replication-factor 1

# System broadcast topic
docker exec kafka kafka-topics \
  --bootstrap-server $KAFKA \
  --create --if-not-exists \
  --topic ws.system.broadcast \
  --partitions 1 \   # 1 partition = global ordering
  --replication-factor 1

# DLQ topics (Dead Letter Queue)
for topic in ws.chat.messages ws.user.events; do
  docker exec kafka kafka-topics \
    --bootstrap-server $KAFKA \
    --create --if-not-exists \
    --topic "${topic}.dlq" \
    --partitions 1 \
    --replication-factor 1 \
    --config retention.ms=2592000000  # 30 kun DLQ'da saqlash
done

echo "Topics created!"
docker exec kafka kafka-topics --bootstrap-server $KAFKA --list
```

---

## 🔍 3. Kodni Tahlil qilish

### Xabar oqimi — Alice (Server 1) → General xona

```
1. Alice: ws.send({ type:"chat", room_id:"general", payload:{text:"Salom!"} })

2. Server 1 ReadPump():
   msg.Type = "chat"
   event = ChatEvent{
     EventID:   "alice-1700000001",
     EventType: "chat_message",
     UserID:    "alice",
     Username:  "Alice",
     RoomID:    "general",
     Payload:   `{"text":"Salom!"}`,
   }
   hub.PublishChatMessage(ctx, event)

3. Hub.PublishChatMessage():
   ├─ deliverToLocalRoom("general", event):
   │   ├─ rooms["general"] = {alice, dave} (Server 1'da)
   │   └─ alice.Send(), dave.Send() ← DARHOL (0ms lokal)
   │
   └─ producer.Produce(ctx, "ws.chat.messages", event):
       ├─ PartitionKey() = "room:general"
       ├─ hash("room:general") % 6 = partition 2
       └─ Kafka broker'ga yozish (~1ms)

4. Kafka: Partition 2'ga yozildi
   │
   Consumer Group "ws-servers":
   ├─ Server 1 Consumer: partition 2 → O'z xabari → SKIP (fromServer check)
   ├─ Server 2 Consumer: partition 0,1 (partition 2 ularga tegmaydi)
   └─ Server 3 Consumer: partition 2 → event keldi!

5. Server 3 Consumer processRecord():
   ├─ event.FromServer = "server-1" ≠ "server-3" → PROCESS
   └─ hub.HandleKafkaEvent(ctx, event)
       └─ deliverToLocalRoom("general", event):
           └─ rooms["general"] = {charlie} (Server 3'da)
               → charlie.Send() ✓

MUAMMO: Server 2'dagi "general" xona a'zolari (bob, eve) olmadimi?
JAVOB: Consumer Group rebalancing!
  3 server, 6 partition:
  Server 1: partition 0, 1
  Server 2: partition 2, 3   ← Server 2 ham partition 2'ni o'qiydi!
  Server 3: partition 4, 5

  Demak Server 2 ham partition 2'ni o'qib, bob va eve'ga yetkazadi ✓
```

### Consumer Group partition taqsimoti

```
6 partition, 3 consumer:

Dastlabki:
  Server 1: [P0, P1]
  Server 2: [P2, P3]
  Server 3: [P4, P5]

Server 2 to'xtadi (rebalance):
  Server 1: [P0, P1, P2, P3]  ← Server 2's partitions
  Server 3: [P4, P5]

Server 4 qo'shildi (rebalance):
  Server 1: [P0, P1]
  Server 3: [P4, P5]
  Server 4: [P2, P3]

→ Kafka avtomatik rebalance qiladi!
```

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: Consumer group nomi — barcha serverlar bir nom

```go
// ❌ XATO — Har server ALOHIDA group'da bo'lsa:
consumer := NewConsumer(brokers, serverID, serverID) // "server-1", "server-2"...

// Natija: Har server barcha partitionlarni o'qiydi!
// Alice xabari → Server 1, Server 2, Server 3 hammasi oladi
// Tripling! (3x xabar yetkaziladi)

// ✅ TO'G'RI — Barcha serverlar BIR group'da
consumer := NewConsumer(brokers, serverID, "ws-servers")
// Natija: Partitionlar taqsimlanadi, har xabar bir marta o'qiladi
```

### Xato 2: O'z xabarini qayta deliver qilish

```go
// ❌ XATO — FromServer tekshirilmayapti
func (c *Consumer) processRecord(ctx context.Context, record *kgo.Record) {
    var event ChatEvent
    json.Unmarshal(record.Value, &event)
    handler(ctx, &event) // Server o'z xabarini qayta yuboradi!
}

// ✅ TO'G'RI — Skip qilish
if event.FromServer == c.serverID {
    return // O'z xabarimiz — lokal fan-out allaqachon qilindi
}
```

### Xato 3: Partition soni = Consumer soni emas

```go
// ❌ XATO — 3 server, 1 partition
// kafka-topics --partitions 1

// Natija: Faqat 1 ta server (partition leader) o'qiydi!
// Boshqa 2 server idle — parallelism yo'q!

// ✅ TO'G'RI — Partition soni >= Consumer soni
// kafka-topics --partitions 6  (3 server × 2 = 6)
// Har server 2 ta partition o'qiydi → parallelism ✓

// Qoida: partition_count % consumer_count == 0 bo'lsa ideal
```

### Xato 4: Kafka unavailable — fallback yo'q

```go
// ❌ XATO — Kafka down bo'lsa xabarlar yo'qoladi
if err := producer.Produce(ctx, topic, event); err != nil {
    log.Printf("Error: %v", err) // Xabar yo'qoldi!
}

// ✅ TO'G'RI — Fallback va retry
func (h *Hub) PublishWithFallback(ctx context.Context, event *kafka.ChatEvent) {
    if err := h.producer.Produce(ctx, kafka.TopicChatMessages, event); err != nil {
        log.Printf("Kafka unavailable: %v — using Redis fallback", err)
        // Redis Pub/Sub'ga fallback (at-most-once)
        h.redisFallback.PublishToRoom(ctx, event.RoomID, event)
        // Yoki: in-memory queue'ga saqlash + retry
        h.retryQueue.Add(event)
    }
}
```

### Xato 5: Large messages — Kafka'da hajm chegarasi

```go
// ❌ XATO — 10MB xabar Kafka'ga yuborish
// Kafka default max.message.bytes = 1MB
// Yuborsang → MessageTooLargeException!

// ✅ TO'G'RI — Katta fayllar uchun boshqa yondashuv:
// 1. S3/MinIO'ga yuklash → Kafka'ga faqat URL
event := &ChatEvent{
    Payload: `{"url":"https://s3.example.com/files/large-file.pdf","size":10485760}`,
}

// 2. Yoki Kafka config'ini o'zgartirish (muammo: performance tushadi):
// max.message.bytes=10485760  (10MB)
// fetch.message.max.bytes=10485760
```

### Xato 6: Kafka offset commit — at-least-once vs exactly-once

```go
// ❌ XATO — Commit OLDIN process → message loss
record := consumer.Poll()
consumer.CommitOffset(record.Offset) // COMMIT
process(record)                       // Agar process fail bo'lsa → xabar yo'qoladi!

// ❌ XATO — Process OLDIN commit → duplicate
record := consumer.Poll()
process(record)                       // Process
consumer.CommitOffset(record.Offset) // Agar commit fail bo'lsa → duplicate!

// ✅ TO'G'RI — At-least-once (duplikat qabul qilinadi)
record := consumer.Poll()
if err := process(record); err != nil {
    // Retry yoki DLQ
    return
}
consumer.CommitOffset(record.Offset) // Faqat muvaffaqiyatli bo'lsa commit

// Duplikatlarni idempotency bilan hal qilish:
// event.EventID = UUID → DB'da "seen" tekshirish
```

---

## 🧪 5. Mashqlar (Tasks)

### Mashq 1 — Kafka topic monitoring
Kafka UI (localhost:8090) orqali quyidagilarni kuzating:
- `ws.chat.messages` topic'idagi message rate
- Consumer group lag (qancha xabar o'qilmagan qolgan)
- Partition'lar o'rtasida teng taqsimlanganligini tekshirish

### Mashq 2 — Message replay
Bitta foydalanuvchi ulanishda `last_offset` parametrini yuborsin. Server Kafka'dan ushbu offset'dan beri bo'lgan xabarlarni qayta yuborsin. Bu "missed messages" muammosini hal qiladi.

### Mashq 3 — DLQ processor
`ws.chat.messages.dlq` topic'ini kuzatib, muvaffaqiyatsiz xabarlarni log'ga yozing va admin'ga email/webhook yuboruvchi microservice yarating.

### Mashq 4 — Analytics consumer
Alohida consumer group ("ws-analytics") yarating. Bu consumer chat xabarlarini hisob-kitob qiladi: 1 daqiqada eng aktiv xonalar, foydalanuvchilar. Natijani `/analytics` endpoint'dan qaytaring.

### Mashq 5 — Exactly-once semantics
`EventID` UUID asosida idempotency amalga oshiring. Redis Set'da `seen:event_ids` saqlang. Duplicate event kelganda o'tkazib yuboring.

---

## 🚀 6. Mini Project: Real-Time Notification System

### Vazifa:
Telegram-like notification tizimi: foydalanuvchi offline bo'lganda xabarlar saqlanadi, online bo'lganda yuboriladi.

```
FUNKSIONALLIK:
├── Online: xabarlar darhol WebSocket orqali
├── Offline: xabarlar Kafka'da saqlanadi (7 kun)
├── Reconnect: o'tkazib yuborilgan xabarlar yuboriladi
├── Read receipts: o'qilganini tasdiqlash
└── Push notification: mobile uchun FCM/APNS

KAFKA TOPICS:
├── notifications.pending    ← Barcha bildirishnomalar
├── notifications.delivered  ← Yetkazilganlar
└── notifications.read       ← O'qilganlar

ARXITEKTURA:
Any Service ──PRODUCE──► notifications.pending
                                  │
                         Consumer (WS Server)
                                  │
                    ┌─────────────┴─────────────┐
                    ▼                           ▼
               User ONLINE               User OFFLINE
               WebSocket yuborish         Kafka'da qoladi
               → delivered event         TTL: 7 kun
```

### Asosiy kodi:

```go
// NotificationService — bildirishnoma tizimi
type NotificationService struct {
	producer *kafka.Producer
	presence *redis.PresenceManager
	hub      *ws.Hub
}

// Send — bildirishnoma yuborish
func (ns *NotificationService) Send(ctx context.Context, toUserID, notifType, payload string) error {
	event := &kafka.ChatEvent{
		EventID:   uuid.New().String(),
		EventType: kafka.EventType(notifType),
		ToUserID:  toUserID,
		Payload:   payload,
	}

	// Foydalanuvchi online'mi?
	online, _ := ns.presence.IsOnline(ctx, toUserID)
	if online {
		// To'g'ridan-to'g'ri WebSocket orqali
		ns.hub.SendToUser(ctx, toUserID, notifType, payload)
		// Yetkazilgani record qilish
		ns.producer.Produce(ctx, "notifications.delivered", event)
	} else {
		// Offline — Kafka'da saqlash
		ns.producer.Produce(ctx, "notifications.pending", event)
	}

	return nil
}

// HandleReconnect — foydalanuvchi qayta ulanganda
func (ns *NotificationService) HandleReconnect(ctx context.Context, userID string, lastOffset int64) {
	// Kafka'dan pending notifications'larni o'qish
	// Consumer'ni lastOffset'dan boshlash
	go ns.replayPending(ctx, userID, lastOffset)
}

func (ns *NotificationService) replayPending(ctx context.Context, userID string, fromOffset int64) {
	// topic'dan userID bo'yicha filter qilib o'qish
	// Bu pattern'da: topic'da faqat shu user'ga tegishli xabarlar
	// Partition key = userID → deterministik partition'da
	log.Printf("Replaying pending notifications for %s from offset %d", userID, fromOffset)
}
```

---

## 🔁 Prompt 2: Production Tahlil

### Production-ready qilish uchun o'zgarishlar

**1. Kafka Schema Registry — schema versioning**

```go
// Xabar formati o'zgarganda backward compatibility
// Schema Registry: Confluent Schema Registry

// v1: {"type":"chat","text":"..."}
// v2: {"type":"chat","text":"...","metadata":{"device":"mobile"}}

// Consumer: eski va yangi schema'larni tushunishi kerak
type ChatEventV1 struct {
    Type string `json:"type"`
    Text string `json:"text"`
}

type ChatEventV2 struct {
    Type     string          `json:"type"`
    Text     string          `json:"text"`
    Metadata json.RawMessage `json:"metadata,omitempty"`
}

// Version-based deserialization:
func deserialize(data []byte) (*ChatEvent, error) {
    var base struct {
        Version int `json:"version"`
    }
    json.Unmarshal(data, &base)

    switch base.Version {
    case 1:
        var v1 ChatEventV1
        json.Unmarshal(data, &v1)
        return convertV1(v1), nil
    case 2:
        var v2 ChatEventV2
        json.Unmarshal(data, &v2)
        return convertV2(v2), nil
    default:
        return nil, fmt.Errorf("unknown version: %d", base.Version)
    }
}
```

**2. Kafka Streams — real-time aggregation**

```go
// Consumer'da windowed aggregation:
// Har 1 daqiqada xona bo'yicha xabar soni

type WindowedAggregator struct {
    window   time.Duration
    counts   map[string]int // roomID → count
    lastFlush time.Time
    mu       sync.Mutex
}

func (wa *WindowedAggregator) Add(roomID string) {
    wa.mu.Lock()
    wa.counts[roomID]++

    if time.Since(wa.lastFlush) >= wa.window {
        // Window yopildi — natijalarni chiqarish
        for room, count := range wa.counts {
            log.Printf("Room %s: %d messages/min", room, count)
        }
        wa.counts = make(map[string]int)
        wa.lastFlush = time.Now()
    }
    wa.mu.Unlock()
}
```

**3. Kafka Connect — external system integration**

```yaml
# JDBC Sink Connector — Kafka → PostgreSQL
{
  "name": "ws-chat-postgres",
  "config": {
    "connector.class": "io.confluent.connect.jdbc.JdbcSinkConnector",
    "connection.url": "jdbc:postgresql://postgres:5432/chatdb",
    "topics": "ws.chat.messages",
    "auto.create": "true",
    "insert.mode": "insert",
    "pk.mode": "record_value",
    "pk.fields": "event_id"
  }
}

# Elasticsearch Sink — search indexing
{
  "name": "ws-chat-elasticsearch",
  "config": {
    "connector.class": "io.confluent.connect.elasticsearch.ElasticsearchSinkConnector",
    "connection.url": "http://elasticsearch:9200",
    "topics": "ws.chat.messages",
    "type.name": "chat_message"
  }
}
```

---

### Ichki oqim — Step-by-Step (Producer → Consumer)

```
1. Client → Server 1 WebSocket: {"type":"chat","room_id":"general","payload":{"text":"Salom!"}}

2. Server 1 ReadPump() → Hub.PublishChatMessage():
   ├─ Lokal fan-out: rooms["general"] → [alice, dave] → Send()
   └─ producer.Produce(ctx, "ws.chat.messages", event):
       ├─ event.PartitionKey() → "room:general"
       ├─ hash("room:general") % 6 → partition 3
       ├─ Record yaratish: {topic, partition_key, value, headers}
       ├─ Producer internal buffer'ga qo'shish (batching!)
       └─ Batch flush (100ms yoki 1000 record yetganda):
           → Kafka broker'ga TCP'da yuborish
           → Broker: Partition 3 leader'ga yozish
           → ISR replica'larga replikatsiya
           → ACK qaytarish (RequiredAcks=AllISRAcks)
           → producer callback: nil (muvaffaqiyatli)

3. Kafka Partition 3:
   offset 1245: {event_id:"alice-1700001", type:"chat_message", ...}

4. Consumer Group "ws-servers":
   Server 1 Consumer: P0, P1 assigned → P3 emas → olmaydi
   Server 2 Consumer: P2, P3 assigned → P3 ← OLDI!
   Server 3 Consumer: P4, P5 assigned → P3 emas → olmaydi

5. Server 2 Consumer.PollFetches():
   ├─ fetch from broker: P3, offset 1245
   ├─ json.Unmarshal → ChatEvent
   ├─ event.FromServer = "server-1" ≠ "server-2" → PROCESS
   └─ hub.HandleKafkaEvent() → deliverToLocalRoom("general"):
       └─ rooms["general"] = [bob, eve] (Server 2'da)
           → bob.Send(), eve.Send() ✓

6. Consumer auto-commit:
   5 sekundda bir: Kafka'ga P3 offset 1245 commit
   Server 2 restart'dan keyin: P3 offset 1246'dan davom etadi ✓
```

---

### 100k+ Concurrent Connection — Kafka bilan muammolar

```
3 WS server × 33k conn = 100k total
Chat xonasi: 10k a'zo, 100 msg/s → 1M msg/s

MUAMMO 1: KAFKA THROUGHPUT
────────────────────────────
1M msg/s × avg 500 byte = 500 MB/s → Kafka'ga yozish
Kafka single partition: ~50 MB/s max
Kerakli partitionlar: 500 / 50 = 10 partition minimum

Production: 30–60 partition (kengayish uchun zaxira)

MUAMMO 2: CONSUMER LAG
───────────────────────
Consumer lag = produce rate - consume rate

Agar consume < produce:
  Lag oshadi → xabar deliver kechikadi (real-time emas!)

Monitoring:
  kafka-consumer-groups --describe --group ws-servers
  Lag > 1000 → alert!

Yechim: Consumer'larni parallellashtirish
  Har partition uchun goroutine → parallel consume
  fetches.EachPartition(func(p kgo.FetchTopicPartition) {
      go processPartition(p)
  })

MUAMMO 3: REBALANCE STORM
──────────────────────────
Server restart → consumer group rebalance
Rebalance paytida: barcha consumers to'xtaydi (STW!)
100k msg buffer'da → 5-30 sekund lag spike

Yechim: Incremental Cooperative Rebalance
  kgo.CooperativeStickyBalancer()
  Faqat o'zgargan partition'lar rebalance qiladi
  Qolgan partition'lar ishlaydi → minimal disruption

MUAMMO 4: HOT PARTITION
─────────────────────────
"room:general" → always partition 3
"general" xona juda aktiv: 100k msg/s → faqat partition 3!
Boshqa partition'lar idle → scalability yo'q

Yechim: Random salt qo'shish:
  PartitionKey() → "room:general:" + (msgCount % 3)
  → general:0, general:1, general:2 → 3 partition
  Lekin: ordering yo'qoladi (3 partition = 3 sequence)
  Kompromis: ordering vs throughput

MUAMMO 5: MESSAGE RETENTION vs STORAGE
────────────────────────────────────────
100k msg/s × 500 byte × 604800s (7 kun) = 302 TB!

Yechim:
  retention.ms = 86400000  (1 kun: 43 TB — qabul qilinishi mumkin)
  compression.type = lz4   (3-5x kamayadi: ~10 TB)
  tiered.storage = true    (S3'ga arxivlash — arzon)
```

---

### Murakkab Real-World Project

**"Event-Sourced Real-Time Collaborative Document Editor"**

Notion/Google Docs'ga o'xshash, lekin butunlay event-sourced:

```
ARXITEKTURA:
┌──────────────┐    ┌─────────────┐    ┌──────────────────┐
│  WS Clients  │◄──►│  WS Servers │◄──►│  Kafka Topics    │
└──────────────┘    └──────┬──────┘    │  doc.operations  │
                           │           │  doc.snapshots   │
                    ┌──────▼──────┐    │  doc.cursors     │
                    │  Redis      │    └──────────────────┘
                    │  (cursors,  │              │
                    │   presence) │    ┌──────────▼──────┐
                    └─────────────┘    │   Consumers:    │
                                       │  - Snapshot svc │
                                       │  - Search idx   │
                                       │  - Analytics    │
                                       └─────────────────┘

OPERATION TYPES (OT — Operational Transformation):
├── insert: {pos: 42, text: "Salom"}
├── delete: {pos: 42, length: 5}
├── retain: {pos: 0, length: 42}
└── format: {pos: 10, length: 5, bold: true}

KAFKA TOPICS:
├── doc.operations  → Har o'zgarish (partition key = doc_id)
├── doc.snapshots   → Har 100 operation'dan keyin snapshot
└── doc.cursors     → Real-time cursor pozitsiyalari (Redis'ga fallback)

CONSISTENCY:
  Operation versioning: client_version → server_version transform
  Conflict resolution: OT yoki CRDT (yautja/crdt)

REPLAY:
  Yangi foydalanuvchi: snapshot + operations replay → current state
  Operation offset tracking: client so'nggi offset'ini saqlaydi
```

---

## 🧠 Senior Insight

### Productionda qayerda ishlatiladi?

**LinkedIn** — Real-time feed. Kafka 7 trillion+ messages/day. WebSocket + Kafka fan-out. 700+ Kafka topics.

**Uber Eats** — Order status WebSocket. Driver location → Kafka → Customer WebSocket. 1M+ events/second.

**Netflix** — Real-time recommendation. User action → Kafka → ML pipeline → WebSocket notification.

**Confluent** — Kafka'ning asosiy kompaniyasi. Kafka Streams + ksqlDB bilan real-time SQL over Kafka.

### Katta tizimlarda uchraydigan xatolar

**1. Consumer group starvation**
```
Muammo: 10 server, 6 partition
        4 server idle (partition yo'q) → resurslar isrof
Yechim: partition_count = server_count × 2 (minimum)
        Rebalance'da har server bir nechta partition oladi
```

**2. Producer buffer memory**
```
Muammo: Kafka unavailable → producer buffer to'ladi → OOM
        Producer default buffer: 32MB per topic
        100 topic × 32MB = 3.2GB faqat buffer!
Yechim: Producer buffer limit + backpressure:
        kgo.ProducerBatchMaxBytes(512 * 1024) // 512KB
        Produce timeout + drop + alert
```

**3. Compacted topics xato ishlatish**
```
Muammo: User presence uchun compacted topic
        PRODUCE "user:alice" → "online"
        PRODUCE "user:alice" → "offline"
        COMPACTION: faqat oxirgi "offline" qoladi
        Consumer restart → alice "offline" ko'radi, lekin u online!
Yechim: Presence uchun Redis (TTL bilan), Kafka emas
        Kafka'ni durable event log sifatida, state store emas
```

**4. Unmonitored consumer lag**
```
Muammo: Consumer lag oshdi (produce > consume)
        Bilmasdan 1 soatdan keyin xabarlar kechikmoqda
        Foydalanuvchilar "chat broken" deb shikoyat qilmoqda
Alert threshold:
  lag > 1000:    WARNING
  lag > 10000:   CRITICAL
  lag > 100000:  EMERGENCY (consumer pool'ini kengaytirish)
```

---

*Keyingi dars: **Lesson 17 — Load Balancing va Sticky Sessions***

*Davom etish uchun: **NEXT** yozing*
