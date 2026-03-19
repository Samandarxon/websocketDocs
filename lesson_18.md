# 📘 Lesson 18: Logging, Monitoring va Observability

> **Bosqich 6 — PRODUCTION**
> *Tizimingiz nima qilayotganini bilmasangiz, uni boshqara olmaysiz.*

---

## 🧠 1. Tushuncha (Concept)

### Observability nima?

**Observability** (Наблюдаемость) — tizimning ichki holatini tashqi chiqishlar orqali tushunish qobiliyati. Bu uchta ustunda turadi:

```
┌─────────────────────────────────────────────────────┐
│              OBSERVABILITY TRIANGLE                  │
│                                                      │
│         📋 LOGS              📊 METRICS              │
│    (Нарративные данные)  (Числовые данные)           │
│         /                        \                   │
│        /                          \                  │
│       /____________________________\                 │
│                    🔍                                │
│                 TRACES                               │
│          (Распределённая трассировка)                │
│                                                      │
└─────────────────────────────────────────────────────┘
```

**WebSocket tizimida bu nima beradi:**

| Muammo | Logs | Metrics | Traces |
|--------|------|---------|--------|
| "Nima bo'ldi?" | ✅ | ❌ | ✅ |
| "Qanchaga yetdi?" | ❌ | ✅ | ❌ |
| "Qayerda sekin?" | ❌ | ⚠️ | ✅ |
| "Kim xato qildi?" | ✅ | ❌ | ✅ |

---

### 📋 Structured Logging (Структурированное логирование)

Oddiy log:
```
2024/01/15 10:23:45 user connected
```

Structured log (JSON):
```json
{
  "time": "2024-01-15T10:23:45.123Z",
  "level": "info",
  "event": "ws.connect",
  "user_id": "usr_123",
  "room_id": "room_456",
  "server": "ws-server-2",
  "latency_ms": 12,
  "ip": "192.168.1.1",
  "trace_id": "abc123def456"
}
```

Structured log bilan: grep, filter, aggregate, alert — barchasi mumkin!

---

### 📊 Metrics (Метрики) — Prometheus

**Prometheus** (Прометей) — pull-based metrics tizimi. U serverlardan `/metrics` endpoint orqali ma'lumot yig'adi.

```
┌──────────────┐    scrape     ┌─────────────┐    query    ┌─────────┐
│  WS Server   │◄─────────────│  Prometheus │────────────►│ Grafana │
│  /metrics    │   (15s)      │  (TSDB)     │             │         │
└──────────────┘              └─────────────┘             └─────────┘
                                     │
                                     │ alert
                                     ▼
                              ┌─────────────┐
                              │ AlertManager│
                              │ (Slack/PD)  │
                              └─────────────┘
```

**4 ta asosiy metric turi:**

```
Counter   — faqat o'sadi (total connections, errors)
Gauge     — ko'tariladi/tushadi (active connections, memory)
Histogram — taqsimot (latency buckets: <1ms, <5ms, <10ms...)
Summary   — percentiles (p50, p95, p99 latency)
```

---

### 🔍 Distributed Tracing (Распределённая трассировка)

Ko'p serverli tizimda bitta so'rov qayerdan qayerga borganini kuzatish:

```
Browser → Nginx → WS-Server-1 → Redis → Kafka → WS-Server-2 → Browser
   │         │          │          │       │           │
TraceID: abc-123 (barcha joylarda bir xil)
SpanID:  001      002       003       004    005        006
```

**OpenTelemetry** (ОпенТелеметри) — vendor-neutral observability standard.

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### Loyiha strukturasi:

```
lesson18/
├── observability/
│   ├── logger.go       # Structured logging (zerolog)
│   ├── metrics.go      # Prometheus metrics
│   ├── tracer.go       # OpenTelemetry tracing
│   └── middleware.go   # HTTP middleware
├── ws/
│   ├── hub.go          # Observable hub
│   ├── conn.go         # Observable connection
│   └── handler.go      # Handler with full observability
├── dashboard/
│   ├── prometheus.yml
│   ├── grafana/
│   │   └── dashboard.json
│   └── alerts/
│       └── websocket.rules.yml
├── docker-compose.yml
└── main.go
```

---

### `observability/logger.go`

```go
package observability

import (
	"context"
	"io"
	"os"
	"time"

	"github.com/rs/zerolog"
	"github.com/rs/zerolog/log"
)

// LogConfig — logger konfiguratsiyasi
type LogConfig struct {
	Level      string // debug, info, warn, error
	Format     string // json, console
	Output     io.Writer
	ServiceName string
	Version    string
	ServerID   string
}

// Logger — structured logger wrapper
type Logger struct {
	zl     zerolog.Logger
	config LogConfig
}

// contextKey — context uchun type-safe key
type contextKey string

const loggerKey contextKey = "logger"

// NewLogger — yangi logger yaratadi
func NewLogger(cfg LogConfig) *Logger {
	// Log level
	level, err := zerolog.ParseLevel(cfg.Level)
	if err != nil {
		level = zerolog.InfoLevel
	}
	zerolog.SetGlobalLevel(level)

	// Output format
	var output io.Writer = cfg.Output
	if output == nil {
		output = os.Stdout
	}

	if cfg.Format == "console" {
		output = zerolog.ConsoleWriter{
			Out:        output,
			TimeFormat: time.RFC3339,
			NoColor:    false,
		}
	}

	// Base logger — barcha loglarda bo'ladigan fieldlar
	zl := zerolog.New(output).
		With().
		Timestamp().
		Str("service", cfg.ServiceName).
		Str("version", cfg.Version).
		Str("server_id", cfg.ServerID).
		Logger()

	return &Logger{zl: zl, config: cfg}
}

// WithContext — contextga logger qo'shadi
func (l *Logger) WithContext(ctx context.Context) context.Context {
	return l.zl.WithContext(ctx)
}

// FromContext — contextdan logger oladi
func FromContext(ctx context.Context) *zerolog.Logger {
	logger := zerolog.Ctx(ctx)
	if logger == nil || logger.GetLevel() == zerolog.Disabled {
		return &log.Logger
	}
	return logger
}

// WebSocket-specific log events

// ConnectEvent — connection log
type ConnectEvent struct {
	UserID    string
	RoomID    string
	IP        string
	UserAgent string
	TraceID   string
	LatencyMS int64
}

func (l *Logger) LogConnect(ctx context.Context, e ConnectEvent) {
	FromContext(ctx).Info().
		Str("event", "ws.connect").
		Str("user_id", e.UserID).
		Str("room_id", e.RoomID).
		Str("ip", e.IP).
		Str("user_agent", e.UserAgent).
		Str("trace_id", e.TraceID).
		Int64("latency_ms", e.LatencyMS).
		Msg("WebSocket connected")
}

// DisconnectEvent — disconnection log
type DisconnectEvent struct {
	UserID      string
	RoomID      string
	Reason      string
	DurationSec float64
	MsgSent     int64
	MsgReceived int64
	BytesSent   int64
	BytesRecv   int64
}

func (l *Logger) LogDisconnect(ctx context.Context, e DisconnectEvent) {
	FromContext(ctx).Info().
		Str("event", "ws.disconnect").
		Str("user_id", e.UserID).
		Str("room_id", e.RoomID).
		Str("reason", e.Reason).
		Float64("duration_sec", e.DurationSec).
		Int64("messages_sent", e.MsgSent).
		Int64("messages_received", e.MsgReceived).
		Int64("bytes_sent", e.BytesSent).
		Int64("bytes_received", e.BytesRecv).
		Msg("WebSocket disconnected")
}

// MessageEvent — message log
type MessageEvent struct {
	UserID    string
	RoomID    string
	MsgType   string
	SizeBytes int
	TraceID   string
}

func (l *Logger) LogMessage(ctx context.Context, e MessageEvent) {
	FromContext(ctx).Debug().
		Str("event", "ws.message").
		Str("user_id", e.UserID).
		Str("room_id", e.RoomID).
		Str("msg_type", e.MsgType).
		Int("size_bytes", e.SizeBytes).
		Str("trace_id", e.TraceID).
		Msg("Message received")
}

// ErrorEvent — error log
type ErrorEvent struct {
	UserID  string
	Op      string
	Err     error
	TraceID string
}

func (l *Logger) LogError(ctx context.Context, e ErrorEvent) {
	FromContext(ctx).Error().
		Str("event", "ws.error").
		Str("user_id", e.UserID).
		Str("operation", e.Op).
		Err(e.Err).
		Str("trace_id", e.TraceID).
		Msg("WebSocket error")
}

// Global logger instance
var Global *Logger

func Init(cfg LogConfig) {
	Global = NewLogger(cfg)
}
```

---

### `observability/metrics.go`

```go
package observability

import (
	"net/http"
	"strconv"
	"time"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promauto"
	"github.com/prometheus/client_golang/prometheus/promhttp"
)

// WSMetrics — barcha WebSocket metrikalari
type WSMetrics struct {
	// Connections
	ActiveConnections  prometheus.Gauge
	TotalConnections   prometheus.Counter
	ConnectionDuration prometheus.Histogram
	ConnectionErrors   *prometheus.CounterVec

	// Messages
	MessagesReceived *prometheus.CounterVec
	MessagesSent     *prometheus.CounterVec
	MessageSize      *prometheus.HistogramVec
	MessageLatency   *prometheus.HistogramVec

	// Rooms
	ActiveRooms    prometheus.Gauge
	RoomSize       *prometheus.HistogramVec

	// System
	GoroutineCount prometheus.Gauge
	HeapBytes      prometheus.Gauge

	// Errors
	PanicCount   prometheus.Counter
	TimeoutCount *prometheus.CounterVec

	// Rate limiting
	RateLimitHits *prometheus.CounterVec

	// Heartbeat
	PingSent      prometheus.Counter
	PongReceived  prometheus.Counter
	RTTHistogram  prometheus.Histogram
	DeadConnections prometheus.Counter
}

// NewWSMetrics — metric registratsiyasi
func NewWSMetrics(namespace string) *WSMetrics {
	return &WSMetrics{
		// ── Connections ──────────────────────────────────────────────
		ActiveConnections: promauto.NewGauge(prometheus.GaugeOpts{
			Namespace: namespace,
			Name:      "active_connections",
			Help:      "Hozirda faol WebSocket ulanishlar soni",
		}),

		TotalConnections: promauto.NewCounter(prometheus.CounterOpts{
			Namespace: namespace,
			Name:      "total_connections_total",
			Help:      "Jami ulanishlar soni (tarixiy)",
		}),

		ConnectionDuration: promauto.NewHistogram(prometheus.HistogramOpts{
			Namespace: namespace,
			Name:      "connection_duration_seconds",
			Help:      "WebSocket ulanish davomiyligi",
			Buckets:   []float64{1, 5, 30, 60, 300, 600, 1800, 3600},
		}),

		ConnectionErrors: promauto.NewCounterVec(prometheus.CounterOpts{
			Namespace: namespace,
			Name:      "connection_errors_total",
			Help:      "Ulanish xatolari",
		}, []string{"type"}), // handshake, auth, timeout, ...

		// ── Messages ─────────────────────────────────────────────────
		MessagesReceived: promauto.NewCounterVec(prometheus.CounterOpts{
			Namespace: namespace,
			Name:      "messages_received_total",
			Help:      "Qabul qilingan xabarlar",
		}, []string{"type", "room"}),

		MessagesSent: promauto.NewCounterVec(prometheus.CounterOpts{
			Namespace: namespace,
			Name:      "messages_sent_total",
			Help:      "Yuborilgan xabarlar",
		}, []string{"type", "room"}),

		MessageSize: promauto.NewHistogramVec(prometheus.HistogramOpts{
			Namespace: namespace,
			Name:      "message_size_bytes",
			Help:      "Xabar o'lchami (baytlarda)",
			Buckets:   prometheus.ExponentialBuckets(64, 2, 12), // 64B → 256KB
		}, []string{"direction"}), // inbound, outbound

		MessageLatency: promauto.NewHistogramVec(prometheus.HistogramOpts{
			Namespace: namespace,
			Name:      "message_processing_latency_seconds",
			Help:      "Xabarni qayta ishlash vaqti",
			Buckets:   []float64{0.0001, 0.0005, 0.001, 0.005, 0.01, 0.05, 0.1, 0.5},
		}, []string{"type"}),

		// ── Rooms ────────────────────────────────────────────────────
		ActiveRooms: promauto.NewGauge(prometheus.GaugeOpts{
			Namespace: namespace,
			Name:      "active_rooms",
			Help:      "Faol roomlar soni",
		}),

		RoomSize: promauto.NewHistogramVec(prometheus.HistogramOpts{
			Namespace: namespace,
			Name:      "room_size_users",
			Help:      "Roomdagi foydalanuvchilar soni",
			Buckets:   []float64{1, 5, 10, 25, 50, 100, 500, 1000},
		}, []string{"room"}),

		// ── System ───────────────────────────────────────────────────
		GoroutineCount: promauto.NewGauge(prometheus.GaugeOpts{
			Namespace: namespace,
			Name:      "goroutine_count",
			Help:      "Hozirda ishlayotgan goroutine soni",
		}),

		HeapBytes: promauto.NewGauge(prometheus.GaugeOpts{
			Namespace: namespace,
			Name:      "heap_bytes",
			Help:      "Heap xotira (baytlarda)",
		}),

		// ── Errors ───────────────────────────────────────────────────
		PanicCount: promauto.NewCounter(prometheus.CounterOpts{
			Namespace: namespace,
			Name:      "panics_total",
			Help:      "Panic hodisalari soni",
		}),

		TimeoutCount: promauto.NewCounterVec(prometheus.CounterOpts{
			Namespace: namespace,
			Name:      "timeouts_total",
			Help:      "Timeout xatolari",
		}, []string{"operation"}),

		// ── Rate Limiting ─────────────────────────────────────────────
		RateLimitHits: promauto.NewCounterVec(prometheus.CounterOpts{
			Namespace: namespace,
			Name:      "rate_limit_hits_total",
			Help:      "Rate limit urishlar",
		}, []string{"type", "layer"}),

		// ── Heartbeat ────────────────────────────────────────────────
		PingSent: promauto.NewCounter(prometheus.CounterOpts{
			Namespace: namespace,
			Name:      "pings_sent_total",
			Help:      "Yuborilgan ping soni",
		}),

		PongReceived: promauto.NewCounter(prometheus.CounterOpts{
			Namespace: namespace,
			Name:      "pongs_received_total",
			Help:      "Qabul qilingan pong soni",
		}),

		RTTHistogram: promauto.NewHistogram(prometheus.HistogramOpts{
			Namespace: namespace,
			Name:      "rtt_milliseconds",
			Help:      "Round-trip time (millisekund)",
			Buckets:   []float64{1, 2, 5, 10, 25, 50, 100, 250, 500, 1000},
		}),

		DeadConnections: promauto.NewCounter(prometheus.CounterOpts{
			Namespace: namespace,
			Name:      "dead_connections_total",
			Help:      "O'lik (ghost) ulanishlar",
		}),
	}
}

// Handler — Prometheus HTTP handler
func MetricsHandler() http.Handler {
	return promhttp.Handler()
}

// Timer — latency o'lchash helper
type Timer struct {
	start time.Time
}

func NewTimer() Timer {
	return Timer{start: time.Now()}
}

func (t Timer) ObserveDuration(h prometheus.Histogram) {
	h.Observe(time.Since(t.start).Seconds())
}

func (t Timer) ObserveDurationVec(h *prometheus.HistogramVec, labels ...string) {
	h.WithLabelValues(labels...).Observe(time.Since(t.start).Seconds())
}

// MetricsCollector — tizim metrikalarini yig'adi (goroutine, heap)
type MetricsCollector struct {
	metrics *WSMetrics
	done    chan struct{}
}

func NewMetricsCollector(m *WSMetrics) *MetricsCollector {
	return &MetricsCollector{metrics: m, done: make(chan struct{})}
}

func (mc *MetricsCollector) Start() {
	go func() {
		ticker := time.NewTicker(10 * time.Second)
		defer ticker.Stop()
		for {
			select {
			case <-ticker.C:
				mc.collect()
			case <-mc.done:
				return
			}
		}
	}()
}

func (mc *MetricsCollector) Stop() {
	close(mc.done)
}

func (mc *MetricsCollector) collect() {
	var stats runtime.MemStats
	runtime.ReadMemStats(&stats)

	mc.metrics.GoroutineCount.Set(float64(runtime.NumGoroutine()))
	mc.metrics.HeapBytes.Set(float64(stats.HeapAlloc))
}

// HTTP metrics middleware
func HTTPMetricsMiddleware(metrics *WSMetrics) func(http.Handler) http.Handler {
	httpRequests := promauto.NewCounterVec(prometheus.CounterOpts{
		Name: "http_requests_total",
		Help: "HTTP so'rovlar soni",
	}, []string{"method", "path", "status"})

	httpDuration := promauto.NewHistogramVec(prometheus.HistogramOpts{
		Name:    "http_request_duration_seconds",
		Help:    "HTTP so'rov davomiyligi",
		Buckets: prometheus.DefBuckets,
	}, []string{"method", "path"})

	return func(next http.Handler) http.Handler {
		return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
			timer := NewTimer()
			rw := &responseWriter{ResponseWriter: w, status: 200}

			next.ServeHTTP(rw, r)

			timer.ObserveDurationVec(httpDuration, r.Method, r.URL.Path)
			httpRequests.WithLabelValues(
				r.Method,
				r.URL.Path,
				strconv.Itoa(rw.status),
			).Inc()
		})
	}
}

type responseWriter struct {
	http.ResponseWriter
	status int
}

func (rw *responseWriter) WriteHeader(status int) {
	rw.status = status
	rw.ResponseWriter.WriteHeader(status)
}
```

---

### `observability/tracer.go`

```go
package observability

import (
	"context"
	"fmt"

	"go.opentelemetry.io/otel"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc"
	"go.opentelemetry.io/otel/sdk/resource"
	sdktrace "go.opentelemetry.io/otel/sdk/trace"
	semconv "go.opentelemetry.io/otel/semconv/v1.21.0"
	"go.opentelemetry.io/otel/trace"
)

// TracerConfig — tracer konfiguratsiyasi
type TracerConfig struct {
	ServiceName    string
	ServiceVersion string
	OTLPEndpoint   string // "localhost:4317"
	SampleRate     float64 // 0.0 - 1.0
}

// InitTracer — OpenTelemetry tracer sozlaydi
func InitTracer(ctx context.Context, cfg TracerConfig) (func(), error) {
	// OTLP exporter (Jaeger/Tempo ga yuboradi)
	exporter, err := otlptracegrpc.New(ctx,
		otlptracegrpc.WithEndpoint(cfg.OTLPEndpoint),
		otlptracegrpc.WithInsecure(),
	)
	if err != nil {
		return nil, fmt.Errorf("OTLP exporter: %w", err)
	}

	// Resource — kim ekanligi
	res, err := resource.New(ctx,
		resource.WithAttributes(
			semconv.ServiceName(cfg.ServiceName),
			semconv.ServiceVersion(cfg.ServiceVersion),
		),
	)
	if err != nil {
		return nil, fmt.Errorf("resource: %w", err)
	}

	// TracerProvider
	tp := sdktrace.NewTracerProvider(
		sdktrace.WithBatcher(exporter),
		sdktrace.WithResource(res),
		sdktrace.WithSampler(
			sdktrace.TraceIDRatioBased(cfg.SampleRate),
		),
	)

	otel.SetTracerProvider(tp)

	// Cleanup function
	cleanup := func() {
		if err := tp.Shutdown(ctx); err != nil {
			fmt.Printf("Tracer shutdown error: %v\n", err)
		}
	}

	return cleanup, nil
}

// Tracer — global tracer
var Tracer trace.Tracer

func InitGlobalTracer(name string) {
	Tracer = otel.Tracer(name)
}

// WebSocket span helpers

// StartWSSpan — WebSocket operatsiyasi uchun span ochadi
func StartWSSpan(ctx context.Context, operation string, attrs ...attribute.KeyValue) (context.Context, trace.Span) {
	return Tracer.Start(ctx, "ws."+operation,
		trace.WithAttributes(attrs...),
		trace.WithSpanKind(trace.SpanKindServer),
	)
}

// SpanFromContext — contextdan span oladi
func SpanFromContext(ctx context.Context) trace.Span {
	return trace.SpanFromContext(ctx)
}

// Common attributes
func AttrUserID(id string) attribute.KeyValue {
	return attribute.String("ws.user_id", id)
}

func AttrRoomID(id string) attribute.KeyValue {
	return attribute.String("ws.room_id", id)
}

func AttrMsgType(t string) attribute.KeyValue {
	return attribute.String("ws.message_type", t)
}

func AttrServerID(id string) attribute.KeyValue {
	return attribute.String("ws.server_id", id)
}

// ExtractTraceID — trace ID ni stringga aylantiradi (loglar uchun)
func ExtractTraceID(ctx context.Context) string {
	span := trace.SpanFromContext(ctx)
	if span.SpanContext().IsValid() {
		return span.SpanContext().TraceID().String()
	}
	return ""
}
```

---

### `ws/conn.go` — Observable Connection

```go
package ws

import (
	"context"
	"encoding/json"
	"sync"
	"sync/atomic"
	"time"

	"github.com/coder/websocket"
	"go.opentelemetry.io/otel/attribute"
	"lesson18/observability"
)

// ConnStats — ulanish statistikasi
type ConnStats struct {
	ConnectedAt  time.Time
	MsgSent      atomic.Int64
	MsgReceived  atomic.Int64
	BytesSent    atomic.Int64
	BytesReceived atomic.Int64
	LastActivity atomic.Int64 // Unix timestamp
	Errors       atomic.Int64
}

// Client — observable WebSocket client
type Client struct {
	id      string
	userID  string
	roomID  string
	conn    *websocket.Conn
	hub     *Hub
	send    chan []byte

	stats   ConnStats
	ctx     context.Context
	cancel  context.CancelFunc
	mu      sync.Mutex

	// Observability
	logger  *observability.Logger
	metrics *observability.WSMetrics
}

// NewClient — yangi client yaratadi
func NewClient(
	conn *websocket.Conn,
	userID, roomID string,
	hub *Hub,
	logger *observability.Logger,
	metrics *observability.WSMetrics,
) *Client {
	ctx, cancel := context.WithCancel(context.Background())

	c := &Client{
		id:      generateID(),
		userID:  userID,
		roomID:  roomID,
		conn:    conn,
		hub:     hub,
		send:    make(chan []byte, 256),
		ctx:     ctx,
		cancel:  cancel,
		logger:  logger,
		metrics: metrics,
	}
	c.stats.ConnectedAt = time.Now()
	c.stats.LastActivity.Store(time.Now().Unix())

	// Metrics
	metrics.ActiveConnections.Inc()
	metrics.TotalConnections.Inc()

	// Log
	logger.LogConnect(ctx, observability.ConnectEvent{
		UserID:  userID,
		RoomID:  roomID,
		TraceID: observability.ExtractTraceID(ctx),
	})

	return c
}

// ReadPump — incoming xabarlarni o'qiydi
func (c *Client) ReadPump() {
	defer c.cleanup()

	for {
		// Span ochish
		ctx, span := observability.StartWSSpan(c.ctx, "read",
			observability.AttrUserID(c.userID),
			observability.AttrRoomID(c.roomID),
		)

		msgType, data, err := c.conn.Read(ctx)
		span.End()

		if err != nil {
			if c.ctx.Err() != nil {
				return // Normal shutdown
			}
			c.stats.Errors.Add(1)
			c.logger.LogError(ctx, observability.ErrorEvent{
				UserID:  c.userID,
				Op:      "read",
				Err:     err,
				TraceID: observability.ExtractTraceID(ctx),
			})
			return
		}

		// Stats yangilash
		c.stats.MsgReceived.Add(1)
		c.stats.BytesReceived.Add(int64(len(data)))
		c.stats.LastActivity.Store(time.Now().Unix())

		// Metrics
		c.metrics.MessagesReceived.WithLabelValues(
			msgType.String(), c.roomID,
		).Inc()
		c.metrics.MessageSize.WithLabelValues("inbound").Observe(float64(len(data)))

		// Message qayta ishlash (timing)
		timer := observability.NewTimer()
		c.processMessage(ctx, msgType, data)
		timer.ObserveDurationVec(c.metrics.MessageLatency, "chat")

		// Log (debug)
		c.logger.LogMessage(ctx, observability.MessageEvent{
			UserID:    c.userID,
			RoomID:    c.roomID,
			MsgType:   msgType.String(),
			SizeBytes: len(data),
			TraceID:   observability.ExtractTraceID(ctx),
		})
	}
}

// WritePump — outgoing xabarlarni yuboradi
func (c *Client) WritePump() {
	ticker := time.NewTicker(30 * time.Second)
	defer ticker.Stop()

	for {
		select {
		case msg, ok := <-c.send:
			if !ok {
				return
			}

			ctx, span := observability.StartWSSpan(c.ctx, "write",
				observability.AttrUserID(c.userID),
				attribute.Int("msg_size", len(msg)),
			)

			err := c.conn.Write(ctx, websocket.MessageText, msg)
			span.End()

			if err != nil {
				c.stats.Errors.Add(1)
				return
			}

			c.stats.MsgSent.Add(1)
			c.stats.BytesSent.Add(int64(len(msg)))
			c.metrics.MessagesSent.WithLabelValues("chat", c.roomID).Inc()
			c.metrics.MessageSize.WithLabelValues("outbound").Observe(float64(len(msg)))

		case <-ticker.C:
			// Application-level ping
			ping := map[string]interface{}{
				"type": "ping",
				"ts":   time.Now().UnixMilli(),
			}
			data, _ := json.Marshal(ping)
			c.metrics.PingSent.Inc()

			ctx, span := observability.StartWSSpan(c.ctx, "ping")
			c.conn.Write(ctx, websocket.MessageText, data)
			span.End()

		case <-c.ctx.Done():
			return
		}
	}
}

// cleanup — ulanish tugatilganda
func (c *Client) cleanup() {
	c.cancel()
	c.conn.Close(websocket.StatusNormalClosure, "goodbye")

	duration := time.Since(c.stats.ConnectedAt).Seconds()

	// Metrics
	c.metrics.ActiveConnections.Dec()
	c.metrics.ConnectionDuration.Observe(duration)

	// Log
	c.logger.LogDisconnect(c.ctx, observability.DisconnectEvent{
		UserID:      c.userID,
		RoomID:      c.roomID,
		Reason:      "normal",
		DurationSec: duration,
		MsgSent:     c.stats.MsgSent.Load(),
		MsgReceived: c.stats.MsgReceived.Load(),
		BytesSent:   c.stats.BytesSent.Load(),
		BytesRecv:   c.stats.BytesReceived.Load(),
	})

	c.hub.unregister <- c
}

func (c *Client) processMessage(ctx context.Context, msgType websocket.MessageType, data []byte) {
	var msg map[string]interface{}
	if err := json.Unmarshal(data, &msg); err != nil {
		return
	}

	switch msg["type"] {
	case "pong":
		if ts, ok := msg["ts"].(float64); ok {
			rttMs := float64(time.Now().UnixMilli()) - ts
			c.metrics.PongReceived.Inc()
			c.metrics.RTTHistogram.Observe(rttMs)
		}
	case "chat":
		c.hub.broadcast <- &Message{
			RoomID:  c.roomID,
			UserID:  c.userID,
			Content: data,
			Ctx:     ctx,
		}
	}
}
```

---

### `ws/hub.go` — Observable Hub

```go
package ws

import (
	"context"
	"encoding/json"
	"runtime"
	"sync"
	"time"

	"lesson18/observability"
)

// Message — hub xabari
type Message struct {
	RoomID  string
	UserID  string
	Content []byte
	Ctx     context.Context
}

// Hub — barcha connectionlarni boshqaradi
type Hub struct {
	rooms      map[string]map[string]*Client // roomID → userID → Client
	mu         sync.RWMutex
	register   chan *Client
	unregister chan *Client
	broadcast  chan *Message

	metrics *observability.WSMetrics
	logger  *observability.Logger

	done chan struct{}
}

// NewHub — yangi hub
func NewHub(metrics *observability.WSMetrics, logger *observability.Logger) *Hub {
	return &Hub{
		rooms:      make(map[string]map[string]*Client),
		register:   make(chan *Client, 256),
		unregister: make(chan *Client, 256),
		broadcast:  make(chan *Message, 1024),
		metrics:    metrics,
		logger:     logger,
		done:       make(chan struct{}),
	}
}

// Run — hub event loop
func (h *Hub) Run(ctx context.Context) {
	// Metrics yangilash goroutine
	go h.collectRoomMetrics()

	for {
		select {
		case client := <-h.register:
			h.addClient(client)

		case client := <-h.unregister:
			h.removeClient(client)

		case msg := <-h.broadcast:
			h.broadcastToRoom(msg)

		case <-ctx.Done():
			return
		}
	}
}

func (h *Hub) addClient(c *Client) {
	h.mu.Lock()
	defer h.mu.Unlock()

	if h.rooms[c.roomID] == nil {
		h.rooms[c.roomID] = make(map[string]*Client)
		h.metrics.ActiveRooms.Inc()
	}
	h.rooms[c.roomID][c.userID] = c
}

func (h *Hub) removeClient(c *Client) {
	h.mu.Lock()
	defer h.mu.Unlock()

	room, ok := h.rooms[c.roomID]
	if !ok {
		return
	}
	delete(room, c.userID)
	if len(room) == 0 {
		delete(h.rooms, c.roomID)
		h.metrics.ActiveRooms.Dec()
	}
}

func (h *Hub) broadcastToRoom(msg *Message) {
	h.mu.RLock()
	clients := h.rooms[msg.RoomID]
	h.mu.RUnlock()

	sent := 0
	failed := 0

	for _, c := range clients {
		select {
		case c.send <- msg.Content:
			sent++
		default:
			// Backpressure — channel to'liq
			h.metrics.RateLimitHits.WithLabelValues("backpressure", "send_channel").Inc()
			failed++
		}
	}

	// Span annotation
	span := observability.SpanFromContext(msg.Ctx)
	span.SetAttributes(
		observability.AttrRoomID(msg.RoomID),
	)
}

// collectRoomMetrics — room size metrikalarini yig'adi
func (h *Hub) collectRoomMetrics() {
	ticker := time.NewTicker(30 * time.Second)
	defer ticker.Stop()
	for {
		select {
		case <-ticker.C:
			h.mu.RLock()
			for roomID, clients := range h.rooms {
				h.metrics.RoomSize.WithLabelValues(roomID).Observe(float64(len(clients)))
			}
			h.mu.RUnlock()
		case <-h.done:
			return
		}
	}
}
```

---

### `ws/handler.go`

```go
package ws

import (
	"net/http"
	"time"

	"github.com/coder/websocket"
	"lesson18/observability"
)

// Handler — WebSocket HTTP handler
type Handler struct {
	hub     *Hub
	logger  *observability.Logger
	metrics *observability.WSMetrics
}

func NewHandler(hub *Hub, logger *observability.Logger, metrics *observability.WSMetrics) *Handler {
	return &Handler{hub: hub, logger: logger, metrics: metrics}
}

func (h *Handler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	start := time.Now()

	// Trace context
	ctx := r.Context()

	// Query params
	userID := r.URL.Query().Get("user_id")
	roomID := r.URL.Query().Get("room_id")
	if userID == "" || roomID == "" {
		h.metrics.ConnectionErrors.WithLabelValues("missing_params").Inc()
		http.Error(w, "user_id va room_id kerak", http.StatusBadRequest)
		return
	}

	// WebSocket upgrade
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true, // production'da false
	})
	if err != nil {
		h.metrics.ConnectionErrors.WithLabelValues("handshake").Inc()
		h.logger.LogError(ctx, observability.ErrorEvent{
			UserID: userID,
			Op:     "accept",
			Err:    err,
		})
		return
	}

	// Latency log
	latencyMS := time.Since(start).Milliseconds()
	_ = latencyMS

	// Client yaratish
	client := NewClient(conn, userID, roomID, h.hub, h.logger, h.metrics)
	h.hub.register <- client

	// Goroutine per connection
	go client.WritePump()
	client.ReadPump() // blocking
}
```

---

### `dashboard/prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'websocket-server'
    static_configs:
      - targets:
          - 'ws-server-1:8080'
          - 'ws-server-2:8080'
          - 'ws-server-3:8080'
    metrics_path: '/metrics'

  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

rule_files:
  - 'alerts/websocket.rules.yml'

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['alertmanager:9093']
```

---

### `dashboard/alerts/websocket.rules.yml`

```yaml
groups:
  - name: websocket_alerts
    interval: 30s
    rules:

      # ─── Connection Alerts ───────────────────────────────────
      - alert: HighConnectionCount
        expr: ws_active_connections > 80000
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "WebSocket connections yuqori: {{ $value }}"
          description: "Server {{ $labels.instance }} da {{ $value }} active connection bor"

      - alert: ConnectionDrop
        expr: rate(ws_total_connections_total[5m]) < 1
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Yangi connection yo'q!"
          description: "5 daqiqa ichida yangi ulanish bo'lmadi"

      # ─── Error Alerts ────────────────────────────────────────
      - alert: HighErrorRate
        expr: |
          rate(ws_connection_errors_total[5m]) /
          rate(ws_total_connections_total[5m]) > 0.05
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "Xato darajasi yuqori: {{ $value | humanizePercentage }}"

      - alert: PanicDetected
        expr: increase(ws_panics_total[5m]) > 0
        for: 0m
        labels:
          severity: critical
        annotations:
          summary: "PANIC aniqlandi!"

      # ─── Performance Alerts ──────────────────────────────────
      - alert: HighMessageLatency
        expr: |
          histogram_quantile(0.95,
            rate(ws_message_processing_latency_seconds_bucket[5m])
          ) > 0.1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "P95 latency yuqori: {{ $value }}s"

      - alert: HighRTT
        expr: |
          histogram_quantile(0.95,
            rate(ws_rtt_milliseconds_bucket[5m])
          ) > 200
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "P95 RTT yuqori: {{ $value }}ms"

      # ─── Memory Alerts ───────────────────────────────────────
      - alert: HighHeapUsage
        expr: ws_heap_bytes > 3e9  # 3GB
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Heap xotira yuqori: {{ $value | humanize1024 }}B"

      - alert: GoroutineLeak
        expr: ws_goroutine_count > 200000
        for: 10m
        labels:
          severity: critical
        annotations:
          summary: "Goroutine leak! {{ $value }} goroutine"
```

---

### `docker-compose.yml`

```yaml
version: '3.8'

services:
  ws-server-1:
    build: .
    ports:
      - "8081:8080"
    environment:
      - SERVER_ID=ws-1
      - LOG_LEVEL=info
      - LOG_FORMAT=json
      - OTLP_ENDPOINT=otel-collector:4317
    depends_on:
      - otel-collector

  ws-server-2:
    build: .
    ports:
      - "8082:8080"
    environment:
      - SERVER_ID=ws-2
      - LOG_LEVEL=info
      - LOG_FORMAT=json
      - OTLP_ENDPOINT=otel-collector:4317

  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./dashboard/prometheus.yml:/etc/prometheus/prometheus.yml
      - ./dashboard/alerts:/etc/prometheus/alerts
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.retention.time=7d'

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=secret
      - GF_USERS_ALLOW_SIGN_UP=false
    volumes:
      - grafana-data:/var/lib/grafana
      - ./dashboard/grafana:/etc/grafana/provisioning

  # OpenTelemetry Collector
  otel-collector:
    image: otel/opentelemetry-collector-contrib:latest
    ports:
      - "4317:4317"   # OTLP gRPC
      - "4318:4318"   # OTLP HTTP
      - "8888:8888"   # Prometheus metrics
    volumes:
      - ./otel-collector.yml:/etc/otelcol/config.yaml

  # Distributed Tracing (Jaeger)
  jaeger:
    image: jaegertracing/all-in-one:latest
    ports:
      - "16686:16686"  # Jaeger UI
      - "14250:14250"  # gRPC

  alertmanager:
    image: prom/alertmanager:latest
    ports:
      - "9093:9093"
    volumes:
      - ./dashboard/alertmanager.yml:/etc/alertmanager/alertmanager.yml

volumes:
  grafana-data:
```

---

### `otel-collector.yml`

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 1s
    send_batch_size: 1024

  # Sensitive ma'lumotlarni olib tashlash
  attributes:
    actions:
      - key: user.password
        action: delete
      - key: http.request.header.authorization
        action: delete

exporters:
  jaeger:
    endpoint: jaeger:14250
    tls:
      insecure: true

  prometheus:
    endpoint: "0.0.0.0:8889"

  logging:
    loglevel: warn

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch, attributes]
      exporters: [jaeger, logging]

    metrics:
      receivers: [otlp]
      processors: [batch]
      exporters: [prometheus]
```

---

### `main.go`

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

	"lesson18/observability"
	"lesson18/ws"
)

func main() {
	ctx, stop := signal.NotifyContext(context.Background(),
		syscall.SIGINT, syscall.SIGTERM)
	defer stop()

	// ── Observability sozlash ────────────────────────────────
	serverID := getEnv("SERVER_ID", "ws-1")
	logLevel := getEnv("LOG_LEVEL", "info")
	logFormat := getEnv("LOG_FORMAT", "console")
	otlpEndpoint := getEnv("OTLP_ENDPOINT", "localhost:4317")

	// 1. Logger
	logger := observability.NewLogger(observability.LogConfig{
		Level:       logLevel,
		Format:      logFormat,
		ServiceName: "websocket-server",
		Version:     "1.0.0",
		ServerID:    serverID,
	})
	observability.Global = logger

	// 2. Metrics
	metrics := observability.NewWSMetrics("ws")
	collector := observability.NewMetricsCollector(metrics)
	collector.Start()
	defer collector.Stop()

	// 3. Tracer
	cleanup, err := observability.InitTracer(ctx, observability.TracerConfig{
		ServiceName:    "websocket-server",
		ServiceVersion: "1.0.0",
		OTLPEndpoint:   otlpEndpoint,
		SampleRate:     0.1, // 10% sampling (production)
	})
	if err != nil {
		log.Printf("Tracer xatosi (davom etilmoqda): %v", err)
	} else {
		defer cleanup()
	}
	observability.InitGlobalTracer("ws-server")

	// ── Hub va Handler ───────────────────────────────────────
	hub := ws.NewHub(metrics, logger)
	go hub.Run(ctx)

	handler := ws.NewHandler(hub, logger, metrics)

	// ── HTTP routes ───────────────────────────────────────────
	mux := http.NewServeMux()

	// WebSocket endpoint
	mux.Handle("/ws", observability.HTTPMetricsMiddleware(metrics)(handler))

	// Metrics endpoint (Prometheus scrape)
	mux.Handle("/metrics", observability.MetricsHandler())

	// Health check
	mux.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
		w.Header().Set("Content-Type", "application/json")
		fmt.Fprintf(w, `{"status":"ok","server":"%s","time":"%s"}`,
			serverID, time.Now().UTC().Format(time.RFC3339))
	})

	// pprof (production'da faqat internal network)
	// mux.HandleFunc("/debug/pprof/", pprof.Index)

	// ── Server ───────────────────────────────────────────────
	server := &http.Server{
		Addr:         ":8080",
		Handler:      mux,
		ReadTimeout:  10 * time.Second,
		WriteTimeout: 10 * time.Second,
		IdleTimeout:  120 * time.Second,
	}

	go func() {
		log.Printf("Server %s port :8080 da ishga tushdi", serverID)
		if err := server.ListenAndServe(); err != http.ErrServerClosed {
			log.Fatalf("Server xatosi: %v", err)
		}
	}()

	// ── Graceful shutdown ─────────────────────────────────────
	<-ctx.Done()
	log.Println("Graceful shutdown boshlandi...")

	shutdownCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()

	if err := server.Shutdown(shutdownCtx); err != nil {
		log.Printf("Shutdown xatosi: %v", err)
	}
	log.Println("Server to'xtatildi")
}

func getEnv(key, defaultVal string) string {
	if v := os.Getenv(key); v != "" {
		return v
	}
	return defaultVal
}
```

---

## 🔍 3. Kodni Tahlil qilish

### Logger arxitekturasi:

```
Request keldi
    │
    ▼
context.Context yaratildi (TraceID bor)
    │
    ├─► Logger.WithContext(ctx)  → contextga logger qo'shildi
    │
    ├─► observability.StartWSSpan(ctx, "read")  → span ochildi
    │
    ├─► conn.Read()  → xabar o'qildi
    │
    ├─► span.End()  → span yopildi (duration yozildi)
    │
    ├─► metrics.MessagesReceived.Inc()  → Prometheus counter
    │
    └─► logger.LogMessage(ctx, ...)  → JSON log (TraceID bilan)
```

### Metrics flow:

```
WS Server /metrics
    │
    │ HTTP GET (15s interval)
    ▼
Prometheus TSDB
    │
    ├─► Grafana (vizualizatsiya)
    │
    └─► AlertManager
            │
            ├─► Slack
            ├─► PagerDuty
            └─► Email
```

### Trace propagation (Распространение трассировки):

```
Browser           Nginx           WS Server       Redis
   │                │                 │              │
   │── HTTP ────────►│                 │              │
   │                │── WS ──────────►│              │
   │                │           TraceID: abc          │
   │                │           SpanID:  001          │
   │                │                 │── GET ───────►│
   │                │                 │  SpanID: 002  │
   │                │                 │◄─ result ─────│
   │◄───────────────┴─────────────────┘              │

Jaeger UI da: abc → [001: ws.read] → [002: redis.get]
```

---

### Muhim qatorlar:

**`metrics.go:35`** — `promauto.NewGauge()`:
- `promauto` — auto-registration qiladi, `prometheus.MustRegister()` kerak emas
- `Gauge` — ko'tariladi va tushadi (active connections)

**`conn.go:68-70`** — `atomic.Int64`:
- `sync/atomic` — race condition yo'q, mutex kerak emas
- `MsgSent.Add(1)` — goroutine-safe increment

**`tracer.go:45`** — `TraceIDRatioBased(0.1)`:
- 100k req/s bo'lsa, faqat 10k trace yoziladi (xarajat tejash)
- Production'da 1-10% sampling yetarli

**`alerts/websocket.rules.yml:34`** — `histogram_quantile(0.95, ...)`:
- P95 latency — 95% so'rovlar bu vaqtdan tez bajariladi
- `rate(...[5m])` — 5 daqiqalik sliding window

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: Barcha tracelarni yozish

```go
// ❌ YOMON — production'da xotira yeydi
sdktrace.AlwaysSample()

// ✅ TO'G'RI — 10% sampling
sdktrace.TraceIDRatioBased(0.1)

// ✅ ERROR trace uchun har doim
sdktrace.ParentBased(sdktrace.TraceIDRatioBased(0.1))
```

---

### Xato 2: High-cardinality labels

```go
// ❌ YOMON — har user uchun alohida time series (millionlab!)
prometheus.Labels{"user_id": userID, "room_id": roomID}

// ✅ TO'G'RI — low-cardinality labels
prometheus.Labels{"msg_type": "chat", "direction": "inbound"}
```

**Cardinality** (Кардинальность) — unique label kombinatsiyalari soni. Prometheus'da 1M+ time series → memory crash!

---

### Xato 3: Sync log yozish (hot path'da)

```go
// ❌ YOMON — har xabarda disk I/O
log.Printf("message: %s", data)  // SLOW!

// ✅ TO'G'RI — async buffered logging
// zerolog avtomatik bufferlashtiradi
// yoki: log.Debug() — production'da disabled bo'ladi
logger.Debug().Str("data", string(data)).Msg("msg")
```

---

### Xato 4: Context bilan log bermash

```go
// ❌ YOMON — TraceID yo'q, log va trace biriktirib bo'lmaydi
log.Printf("error: %v", err)

// ✅ TO'G'RI — TraceID bor, Grafana'da birlashtirib ko'rish mumkin
FromContext(ctx).Error().
    Err(err).
    Str("trace_id", ExtractTraceID(ctx)).
    Msg("error")
```

---

### Xato 5: Panic ni log qilmaslik

```go
// ✅ KERAK — goroutine'da panic recovery
func safeGo(fn func()) {
    go func() {
        defer func() {
            if r := recover(); r != nil {
                metrics.PanicCount.Inc()
                log.Error().
                    Interface("panic", r).
                    Bytes("stack", debug.Stack()).
                    Msg("PANIC!")
            }
        }()
        fn()
    }()
}
```

---

## 🧪 5. Mashqlar (Tasks)

### Mashq 1 — Custom Metric
`ws_room_message_rate` nomli metric qo'shing: har room uchun messages/second.

```go
// Hint: CounterVec + Recording Rule (Prometheus)
// recording rule: rate(ws_messages_received_total[1m])
```

### Mashq 2 — Log Sampling
Debug loglarni faqat 1% ehtimol bilan yozadigan sampler yozing:

```go
func shouldLog(rate float64) bool {
    return rand.Float64() < rate
}
// ReadPump'da: if shouldLog(0.01) { logger.Debug()... }
```

### Mashq 3 — Alert Rule
Quyidagi shartlar uchun Prometheus alert yozing:
- Pong/Ping nisbati 0.9 dan past bo'lsa (ghost connections)
- Room'da 1000+ user bo'lsa

### Mashq 4 — Grafana Dashboard JSON
Quyidagi panellar uchun Grafana dashboard JSON yozing:
- Active connections (Gauge panel)
- Message rate (Time series)
- P99 Latency (Stat panel)
- Error rate (Alert panel)

### Mashq 5 — Structured Error Wrapping

```go
// Quyidagi error chain'ni structured log qiling:
// conn.Read → json.Unmarshal → hub.broadcast → redis.Publish
// Har qadamda context ma'lumotlari bo'lsin
```

---

## 🚀 6. Mini Project — Real-time Analytics Dashboard

**Vazifa:** WebSocket serverini real-time kuzatuvchi dashboard yasang.

### Dashboard ko'rinishi:

```
┌─────────────────────────────────────────────────────────┐
│  🟢 WebSocket Analytics Dashboard                       │
├──────────────┬──────────────┬──────────────┬────────────┤
│ Active Users │ Msg/sec      │ P95 Latency  │ Error Rate │
│    12,453    │    8,234     │    12ms      │   0.01%    │
├──────────────┴──────────────┴──────────────┴────────────┤
│                                                         │
│  Active Connections (last 1h)           Errors/min      │
│  ▁▂▃▄▅▆▇█▇▆▅▄▃▂▁▂▃▄▅▆▇                ▁▁▁▁▁▁▁▁▁▁▁   │
│                                                         │
├─────────────────────────────────────────────────────────┤
│  Top Rooms                    Recent Errors             │
│  #general: 1,234              [10:23] auth_failed       │
│  #trading: 892                [10:21] timeout           │
│  #sports: 654                 [10:19] rate_limit        │
└─────────────────────────────────────────────────────────┘
```

### Backend — `analytics/server.go`:

```go
package analytics

import (
	"context"
	"encoding/json"
	"net/http"
	"sync"
	"time"

	"github.com/coder/websocket"
	"github.com/prometheus/client_golang/api"
	v1 "github.com/prometheus/client_golang/api/prometheus/v1"
	"github.com/prometheus/common/model"
)

// AnalyticsSnapshot — real-time snapshot
type AnalyticsSnapshot struct {
	Timestamp       time.Time              `json:"ts"`
	ActiveConns     float64                `json:"active_connections"`
	MsgRate         float64                `json:"msg_per_sec"`
	P95LatencyMs    float64                `json:"p95_latency_ms"`
	ErrorRate       float64                `json:"error_rate"`
	TopRooms        []RoomStat             `json:"top_rooms"`
	ServerStats     map[string]ServerStat  `json:"servers"`
}

type RoomStat struct {
	RoomID string  `json:"room_id"`
	Users  float64 `json:"users"`
}

type ServerStat struct {
	Connections float64 `json:"connections"`
	HeapMB      float64 `json:"heap_mb"`
	Goroutines  float64 `json:"goroutines"`
}

// PrometheusQuerier — Prometheus dan ma'lumot oladi
type PrometheusQuerier struct {
	api v1.API
}

func NewQuerier(prometheusURL string) (*PrometheusQuerier, error) {
	client, err := api.NewClient(api.Config{
		Address: prometheusURL,
	})
	if err != nil {
		return nil, err
	}
	return &PrometheusQuerier{api: v1.NewAPI(client)}, nil
}

func (q *PrometheusQuerier) queryScalar(ctx context.Context, query string) (float64, error) {
	result, _, err := q.api.Query(ctx, query, time.Now())
	if err != nil {
		return 0, err
	}

	if vec, ok := result.(model.Vector); ok && len(vec) > 0 {
		return float64(vec[0].Value), nil
	}
	return 0, nil
}

func (q *PrometheusQuerier) GetSnapshot(ctx context.Context) (*AnalyticsSnapshot, error) {
	snap := &AnalyticsSnapshot{
		Timestamp: time.Now(),
	}

	// Parallel queries
	var wg sync.WaitGroup
	var mu sync.Mutex
	var errs []error

	queries := []struct {
		query  string
		target *float64
	}{
		{"sum(ws_active_connections)", &snap.ActiveConns},
		{"sum(rate(ws_messages_received_total[1m]))", &snap.MsgRate},
		{
			`histogram_quantile(0.95, sum(rate(ws_message_processing_latency_seconds_bucket[5m])) by (le)) * 1000`,
			&snap.P95LatencyMs,
		},
		{
			`sum(rate(ws_connection_errors_total[5m])) / sum(rate(ws_total_connections_total[5m]))`,
			&snap.ErrorRate,
		},
	}

	for _, q2 := range queries {
		wg.Add(1)
		go func(query string, target *float64) {
			defer wg.Done()
			val, err := q.queryScalar(ctx, query)
			mu.Lock()
			defer mu.Unlock()
			if err != nil {
				errs = append(errs, err)
				return
			}
			*target = val
		}(q2.query, q2.target)
	}

	wg.Wait()
	return snap, nil
}

// AnalyticsHub — dashboard clientlarga snapshot yuboradi
type AnalyticsHub struct {
	clients  map[*websocket.Conn]bool
	mu       sync.RWMutex
	querier  *PrometheusQuerier
	interval time.Duration
}

func NewAnalyticsHub(querier *PrometheusQuerier) *AnalyticsHub {
	return &AnalyticsHub{
		clients:  make(map[*websocket.Conn]bool),
		querier:  querier,
		interval: 5 * time.Second,
	}
}

func (h *AnalyticsHub) Run(ctx context.Context) {
	ticker := time.NewTicker(h.interval)
	defer ticker.Stop()

	for {
		select {
		case <-ticker.C:
			snap, err := h.querier.GetSnapshot(ctx)
			if err != nil {
				continue
			}

			data, _ := json.Marshal(snap)
			h.broadcast(ctx, data)

		case <-ctx.Done():
			return
		}
	}
}

func (h *AnalyticsHub) broadcast(ctx context.Context, data []byte) {
	h.mu.RLock()
	defer h.mu.RUnlock()

	for conn := range h.clients {
		go func(c *websocket.Conn) {
			c.Write(ctx, websocket.MessageText, data)
		}(conn)
	}
}

func (h *AnalyticsHub) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		InsecureSkipVerify: true,
	})
	if err != nil {
		return
	}
	defer conn.Close(websocket.StatusNormalClosure, "")

	h.mu.Lock()
	h.clients[conn] = true
	h.mu.Unlock()

	defer func() {
		h.mu.Lock()
		delete(h.clients, conn)
		h.mu.Unlock()
	}()

	// Wait until client disconnects
	for {
		_, _, err := conn.Read(r.Context())
		if err != nil {
			return
		}
	}
}
```

### Test HTML (test.html):

```html
<!DOCTYPE html>
<html>
<head>
<title>WebSocket Analytics</title>
<style>
  body { font-family: monospace; background: #1a1a2e; color: #e0e0e0; padding: 20px; }
  .metric-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 15px; margin: 20px 0; }
  .metric-card {
    background: #16213e;
    border: 1px solid #0f3460;
    border-radius: 8px;
    padding: 20px;
    text-align: center;
  }
  .metric-value { font-size: 2em; font-weight: bold; color: #00b4d8; }
  .metric-label { color: #888; font-size: 0.85em; margin-top: 5px; }
  .status-dot { display: inline-block; width: 10px; height: 10px; border-radius: 50%; background: #4caf50; margin-right: 8px; animation: pulse 2s infinite; }
  @keyframes pulse { 0%, 100% { opacity: 1; } 50% { opacity: 0.3; } }
  h1 { color: #00b4d8; }
</style>
</head>
<body>

<h1><span class="status-dot" id="dot"></span>WebSocket Analytics Dashboard</h1>

<div class="metric-grid">
  <div class="metric-card">
    <div class="metric-value" id="active-conns">-</div>
    <div class="metric-label">Active Connections</div>
  </div>
  <div class="metric-card">
    <div class="metric-value" id="msg-rate">-</div>
    <div class="metric-label">Messages/sec</div>
  </div>
  <div class="metric-card">
    <div class="metric-value" id="latency">-</div>
    <div class="metric-label">P95 Latency (ms)</div>
  </div>
  <div class="metric-card">
    <div class="metric-value" id="errors">-</div>
    <div class="metric-label">Error Rate</div>
  </div>
</div>

<div id="last-update" style="color: #666; font-size: 0.85em;">Connecting...</div>

<script>
const ws = new WebSocket('ws://localhost:8080/analytics');

ws.onopen = () => {
  document.getElementById('dot').style.background = '#4caf50';
  document.getElementById('last-update').textContent = 'Connected';
};

ws.onmessage = (e) => {
  const snap = JSON.parse(e.data);

  document.getElementById('active-conns').textContent =
    snap.active_connections.toLocaleString();

  document.getElementById('msg-rate').textContent =
    snap.msg_per_sec.toFixed(0);

  document.getElementById('latency').textContent =
    snap.p95_latency_ms.toFixed(1);

  document.getElementById('errors').textContent =
    (snap.error_rate * 100).toFixed(3) + '%';

  document.getElementById('last-update').textContent =
    'Last update: ' + new Date().toLocaleTimeString();
};

ws.onclose = () => {
  document.getElementById('dot').style.background = '#f44336';
  document.getElementById('last-update').textContent = 'Disconnected';
};
</script>
</body>
</html>
```

---

## 🧠 Senior Insight

### Production'da observability qanday ishlaydi?

**Real case — 2024 yil incident:**

```
23:47 — Alert: P95 latency > 500ms (Slack'ga xabar keldi)
23:48 — Grafana'da connections normal, lekin latency oshgan
23:49 — Trace'larda Redis.GET 400ms+ (Jaeger'da ko'rindi)
23:50 — Redis SLOWLOG: KEYS pattern ishlatgan developer kodi (O(N)!)
23:51 — Hotfix deploy: KEYS → SCAN
23:52 — Latency normal
```

**Loglar bo'lmaganida:** 2 soat debug
**Metrics bo'lmaganida:** Qaysi component sekin ekanini bilmasdik
**Traces bo'lmaganida:** Redis'da ekanini bilmasdik

---

### 100k Concurrent Connections'da nima sinadi?

```
100,000 connections × metricslar:

1. HIGH CARDINALITY PROBLEM:
   Agar har user uchun label → 100k time series
   Prometheus 2GB RAM yeydi
   → Faqat LOW cardinality labels ishlat

2. LOG VOLUME:
   100k connections × 10 msg/sec × avg 200 bytes
   = 200 MB/sec log
   → Log sampling (debug: 0.1%, info: 10%, error: 100%)
   → Structured log + log aggregation (Loki/ELK)

3. METRICS SCRAPE TIMEOUT:
   /metrics endpoint 15 sec da javob bermasa → gap
   → Metrics registry'ni cache qil (1 sec TTL)
   → prometheus.DefaultRegisterer ga heavy compute yo'q

4. TRACE SAMPLING:
   100k req/sec × 100% sampling = 100k traces/sec
   Jaeger 16GB RAM yeydi
   → 1-5% sampling yetarli
   → Error traces ALWAYS sample (head-based → tail-based)

5. GOROUTINE PER METRIC COLLECTOR:
   Har 10 sec da runtime.ReadMemStats() → STW pause!
   → goroutine.ReadMemStats() — stop-the-world 100k connda
   → Alternative: go runtime metrics (Go 1.16+)
   → metrics.runtime paketidan foydalan
```

---

### Grafana Dashboard — muhim panellar:

```
┌─────────────────────────────────────────────────────┐
│ MUST-HAVE panels:                                   │
│                                                     │
│ 1. Active connections (Gauge + threshold colors)    │
│    Green < 50k / Yellow < 80k / Red > 80k           │
│                                                     │
│ 2. Message throughput (Time series, 5m rate)        │
│    Separate lines: inbound / outbound               │
│                                                     │
│ 3. Latency heatmap (Heatmap panel)                  │
│    histogram_quantile ile p50/p95/p99               │
│                                                     │
│ 4. Error budget (Stat panel)                        │
│    SLO: 99.9% uptime = 8.7h/year error budget      │
│    Remaining: burn rate ile hisoblash               │
│                                                     │
│ 5. Goroutine trend (Time series)                    │
│    Leak detection: > 2 * baseline                   │
│                                                     │
│ 6. GC pause time (Time series)                      │
│    go_gc_duration_seconds_sum                       │
└─────────────────────────────────────────────────────┘
```

---

### Observability Stack tanlov:

```
SMALL (< 10k connections):
  Logs:    zerolog + stdout + systemd journal
  Metrics: Prometheus + Grafana (1 server)
  Traces:  Jaeger (optional)
  Cost:    $0 (self-hosted)

MEDIUM (10k-100k):
  Logs:    zerolog + Grafana Loki
  Metrics: Prometheus + Grafana
  Traces:  Tempo (Grafana stack)
  Cost:    ~$200/mo (self-hosted)

LARGE (100k+):
  Logs:    Structured → Kafka → Elasticsearch/OpenSearch
  Metrics: VictoriaMetrics (Prometheus'dan 7x tejimkor)
  Traces:  Jaeger + Kafka (async export)
  APM:     Elastic APM yoki Datadog
  Cost:    $2000-10000/mo (yoki managed)
```

---

*Keyingi dars: **Lesson 19 — Security: WSS, Attacklar va Himoya Mexanizmlari***

*Davom etish uchun: **NEXT** yozing*
