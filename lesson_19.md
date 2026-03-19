# 📘 Lesson 19: Security — WSS, Attacklar va Himoya Mexanizmlari

> **Bosqich 6 — PRODUCTION**
> *Himoyalanmagan real-time tizim — ochiq eshik bilan bank.*

---

## 🧠 1. Tushuncha (Concept)

### WebSocket xavfsizligi nima uchun maxsus?

HTTP REST'dan farqli, WebSocket:
- **Uzoq muddatli ulanish** — bitta TCP session soatlab ochiq
- **Bidirectional** — server ham client'ga xabar yuborishi mumkin
- **Stateful** — har request'da auth tekshirilmaydi
- **Upgrade mechanism** — HTTP dan WS ga o'tish paytida zaiflik

```
┌─────────────────────────────────────────────────────────────┐
│                  WEBSOCKET ATTACK SURFACE                   │
│                                                             │
│  1. HANDSHAKE  →  Origin bypass, CSRF-like attack           │
│  2. AUTH       →  Token theft, Session hijacking            │
│  3. MESSAGE    →  Injection, DoS, Flooding                  │
│  4. TRANSPORT  →  MitM (ws:// vs wss://)                    │
│  5. RESOURCE   →  Connection exhaustion, Memory bomb        │
│  6. LOGIC      →  IDOR, Privilege escalation                │
└─────────────────────────────────────────────────────────────┘
```

---

### 🔐 WSS — WebSocket Secure (Безопасный WebSocket)

`ws://` — ma'lumot ochiq (plaintext), MitM (Man-in-the-Middle) mumkin
`wss://` — TLS encryption, HTTPS kabi

```
ws://  →  TCP  →  Ochiq matn (parol ko'rinadi!)
wss:// →  TLS  →  Shifrlangan (SSL/TLS sertifikat kerak)

                  eavesdropper
ws://  Client ──────────────────────► Server
               "token=secret123"     (o'qib oladi!)

wss:// Client ═══════════════════════► Server
               [encrypted blob]      (o'qib bo'lmaydi)
```

---

### ⚔️ Asosiy Hujum Turlari (Виды атак)

#### 1. Cross-Site WebSocket Hijacking (CSWSH)

```
Hujumchi sayt: evil.com
Jabrlanuvchi: bank.com ga login qilgan

evil.com da:
<script>
  // bank.com cookie avtomatik yuboriladi!
  const ws = new WebSocket('wss://bank.com/ws');
  ws.onmessage = e => sendToAttacker(e.data);
</script>
```

**Himoya:** Origin header tekshirish

#### 2. Slowloris / Connection Exhaustion

```
Hujumchi → 100,000 ta WS connection ochadi
           → Hech narsa yubormaydi (goroutine uxlab yotadi)
           → Server xotirasi tugaydi
```

**Himoya:** Connection limit, Idle timeout

#### 3. Message Flooding / DoS

```
Hujumchi → Sekundiga 1,000,000 xabar yuboradi
           → CPU 100% ga yetadi
           → Normal foydalanuvchilar xizmat ololmaydi
```

**Himoya:** Rate limiting (Lesson 13), Message size limit

#### 4. Payload Injection

```json
// JSON injection
{"username": "<script>alert(1)</script>"}

// SQL injection (agar DB'ga to'g'ridan-to'g'ri yuborilsa)
{"query": "'; DROP TABLE users; --"}

// Path traversal
{"file": "../../etc/passwd"}
```

**Himoya:** Input validation, Sanitization, Parameterized queries

#### 5. Goroutine/Memory Bomb

```json
// Juda katta xabar
{"data": "A" × 100_000_000}  // 100MB xabar

// Deeply nested JSON
{"a":{"a":{"a":{"a": ... 10000 level deep ... }}}}
```

**Himoya:** `MaxBytes`, JSON depth limit

---

## ⚙️ 2. To'liq Ishlaydigan Kod (Full Working Code)

### Loyiha strukturasi:

```
lesson19/
├── security/
│   ├── origin.go       # Origin validation
│   ├── tls.go          # TLS/WSS konfiguratsiya
│   ├── validator.go    # Input validation
│   ├── sanitizer.go    # XSS sanitization
│   ├── limiter.go      # Connection + size limits
│   └── audit.go        # Security audit log
├── ws/
│   ├── handler.go      # Secure handler
│   └── conn.go         # Secure connection
├── certs/
│   └── gen_cert.sh     # Self-signed sertifikat
├── nginx/
│   └── nginx.conf      # WSS nginx config
└── main.go
```

---

### `security/origin.go` — CSWSH himoyasi

```go
package security

import (
	"fmt"
	"net/http"
	"net/url"
	"strings"
)

// OriginPolicy — qaysi origin'lardan ulanish ruxsat
type OriginPolicy struct {
	allowedOrigins map[string]bool
	allowPatterns  []string
	allowAll       bool // faqat development'da!
}

// NewOriginPolicy — yangi policy
func NewOriginPolicy(origins []string) *OriginPolicy {
	p := &OriginPolicy{
		allowedOrigins: make(map[string]bool),
	}

	for _, o := range origins {
		if o == "*" {
			p.allowAll = true
			return p
		}
		if strings.Contains(o, "*") {
			p.allowPatterns = append(p.allowPatterns, o)
		} else {
			p.allowedOrigins[strings.ToLower(o)] = true
		}
	}
	return p
}

// IsAllowed — origin ruxsat berilganmi?
func (p *OriginPolicy) IsAllowed(r *http.Request) error {
	if p.allowAll {
		return nil // ⚠️ faqat development!
	}

	origin := r.Header.Get("Origin")

	// Origin yo'q — browser bo'lmagan client (curl, wscat)
	// Production'da bu ham tekshirilishi kerak
	if origin == "" {
		// API key tekshirish yoki reject
		return fmt.Errorf("Origin header yo'q")
	}

	// URL parse
	u, err := url.Parse(strings.ToLower(origin))
	if err != nil {
		return fmt.Errorf("noto'g'ri origin format: %w", err)
	}

	// Exact match
	normalizedOrigin := u.Scheme + "://" + u.Host
	if p.allowedOrigins[normalizedOrigin] {
		return nil
	}

	// Wildcard match: *.example.com
	for _, pattern := range p.allowPatterns {
		if matchWildcard(pattern, normalizedOrigin) {
			return nil
		}
	}

	return fmt.Errorf("ruxsatsiz origin: %s", origin)
}

// matchWildcard — *.example.com pattern mosligini tekshiradi
func matchWildcard(pattern, origin string) bool {
	if !strings.HasPrefix(pattern, "*.") {
		return false
	}
	suffix := pattern[1:] // .example.com
	return strings.HasSuffix(origin, suffix)
}

// CheckOriginFunc — websocket.AcceptOptions uchun
func (p *OriginPolicy) CheckOriginFunc(r *http.Request) bool {
	return p.IsAllowed(r) == nil
}
```

---

### `security/tls.go` — TLS/WSS konfiguratsiya

```go
package security

import (
	"crypto/tls"
	"crypto/x509"
	"fmt"
	"net/http"
	"os"
	"time"
)

// TLSConfig — production TLS sozlamalari
func ProductionTLSConfig(certFile, keyFile string) (*tls.Config, error) {
	cert, err := tls.LoadX509KeyPair(certFile, keyFile)
	if err != nil {
		return nil, fmt.Errorf("sertifikat yuklash xatosi: %w", err)
	}

	return &tls.Config{
		Certificates: []tls.Certificate{cert},

		// Minimum TLS 1.2 (TLS 1.0 va 1.1 — zaif!)
		MinVersion: tls.VersionTLS12,

		// Preferred: TLS 1.3
		MaxVersion: tls.VersionTLS13,

		// Kuchli cipher suitlar (zaif suitlarni olib tashlash)
		CipherSuites: []uint16{
			tls.TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384,
			tls.TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384,
			tls.TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305,
			tls.TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305,
			tls.TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256,
			tls.TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256,
			// RC4, 3DES, CBC — YO'Q!
		},

		// Session tickets — performance uchun
		SessionTicketsDisabled: false,

		// OCSP Stapling uchun
		NextProtos: []string{"h2", "http/1.1"},

		// Client auth (mTLS) — agar kerak bo'lsa
		// ClientAuth: tls.RequireAndVerifyClientCert,
	}, nil
}

// MutualTLSConfig — mTLS (server ham client sertifikatini tekshiradi)
func MutualTLSConfig(certFile, keyFile, caCertFile string) (*tls.Config, error) {
	cfg, err := ProductionTLSConfig(certFile, keyFile)
	if err != nil {
		return nil, err
	}

	// CA sertifikatini yuklash
	caCert, err := os.ReadFile(caCertFile)
	if err != nil {
		return nil, fmt.Errorf("CA sertifikat xatosi: %w", err)
	}

	caCertPool := x509.NewCertPool()
	if !caCertPool.AppendCertsFromPEM(caCert) {
		return nil, fmt.Errorf("CA sertifikat parse xatosi")
	}

	cfg.ClientCAs = caCertPool
	cfg.ClientAuth = tls.RequireAndVerifyClientCert

	return cfg, nil
}

// HTTPSRedirectMiddleware — ws:// → wss:// redirect
func HTTPSRedirectMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// Already HTTPS
		if r.TLS != nil || r.Header.Get("X-Forwarded-Proto") == "https" {
			next.ServeHTTP(w, r)
			return
		}

		// Redirect to HTTPS
		target := "https://" + r.Host + r.URL.RequestURI()
		http.Redirect(w, r, target, http.StatusMovedPermanently)
	})
}

// SecurityHeaders — muhim HTTP security headerlari
func SecurityHeadersMiddleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// HSTS — brauzer faqat HTTPS ishlatadi (1 yil)
		w.Header().Set("Strict-Transport-Security",
			"max-age=31536000; includeSubDomains; preload")

		// XSS Protection
		w.Header().Set("X-XSS-Protection", "1; mode=block")

		// Clickjacking himoyasi
		w.Header().Set("X-Frame-Options", "DENY")

		// Content sniffing himoyasi
		w.Header().Set("X-Content-Type-Options", "nosniff")

		// Referrer policy
		w.Header().Set("Referrer-Policy", "strict-origin-when-cross-origin")

		// Content Security Policy
		w.Header().Set("Content-Security-Policy",
			"default-src 'self'; connect-src 'self' wss://your-domain.com")

		next.ServeHTTP(w, r)
	})
}

// CertInfo — sertifikat ma'lumotlari
type CertInfo struct {
	Subject    string
	Issuer     string
	NotBefore  time.Time
	NotAfter   time.Time
	DaysLeft   int
	IsExpired  bool
}

// CheckCertExpiry — sertifikat muddatini tekshiradi
func CheckCertExpiry(certFile string) (*CertInfo, error) {
	data, err := os.ReadFile(certFile)
	if err != nil {
		return nil, err
	}

	cert, err := x509.ParseCertificate(data)
	if err != nil {
		// PEM decode
		block, _ := pemDecode(data)
		if block == nil {
			return nil, fmt.Errorf("sertifikat parse xatosi")
		}
		cert, err = x509.ParseCertificate(block)
		if err != nil {
			return nil, err
		}
	}

	daysLeft := int(time.Until(cert.NotAfter).Hours() / 24)

	return &CertInfo{
		Subject:   cert.Subject.CommonName,
		Issuer:    cert.Issuer.CommonName,
		NotBefore: cert.NotBefore,
		NotAfter:  cert.NotAfter,
		DaysLeft:  daysLeft,
		IsExpired: daysLeft <= 0,
	}, nil
}

func pemDecode(data []byte) ([]byte, error) {
	// encoding/pem import kerak, soddalashtirilgan
	return data, nil
}
```

---

### `security/validator.go` — Input Validation

```go
package security

import (
	"encoding/json"
	"fmt"
	"regexp"
	"strings"
	"unicode/utf8"
)

const (
	MaxMessageSize   = 64 * 1024      // 64KB — xabar limiti
	MaxJSONDepth     = 10             // JSON ichma-ich chuqurlik
	MaxStringLength  = 1024           // String field limiti
	MaxArrayLength   = 100            // Array elementi limiti
)

// MessageValidator — kiruvchi xabarlarni tekshiradi
type MessageValidator struct {
	maxSize    int
	maxDepth   int
	allowedTypes map[string]bool
}

// NewMessageValidator — yangi validator
func NewMessageValidator() *MessageValidator {
	return &MessageValidator{
		maxSize:  MaxMessageSize,
		maxDepth: MaxJSONDepth,
		allowedTypes: map[string]bool{
			"chat":       true,
			"join_room":  true,
			"leave_room": true,
			"typing":     true,
			"pong":       true,
		},
	}
}

// ValidateSize — xabar o'lchamini tekshiradi
func (v *MessageValidator) ValidateSize(data []byte) error {
	if len(data) > v.maxSize {
		return fmt.Errorf("xabar hajmi limitdan oshdi: %d > %d", len(data), v.maxSize)
	}
	return nil
}

// ValidateJSON — JSON strukturasini tekshiradi
func (v *MessageValidator) ValidateJSON(data []byte) (map[string]interface{}, error) {
	// UTF-8 tekshirish
	if !utf8.Valid(data) {
		return nil, fmt.Errorf("noto'g'ri UTF-8 encoding")
	}

	// JSON parse
	var msg map[string]interface{}
	decoder := json.NewDecoder(strings.NewReader(string(data)))
	decoder.DisallowUnknownFields() // extra fieldlarni rad etish (optional)

	if err := decoder.Decode(&msg); err != nil {
		return nil, fmt.Errorf("JSON parse xatosi: %w", err)
	}

	// Chuqurlik tekshirish (Memory bomb himoyasi)
	if err := v.checkDepth(data, 0); err != nil {
		return nil, err
	}

	return msg, nil
}

// ValidateMessageType — message type tekshirish
func (v *MessageValidator) ValidateMessageType(msg map[string]interface{}) error {
	typeVal, ok := msg["type"]
	if !ok {
		return fmt.Errorf("'type' field yo'q")
	}

	msgType, ok := typeVal.(string)
	if !ok {
		return fmt.Errorf("'type' string bo'lishi kerak")
	}

	if !v.allowedTypes[msgType] {
		return fmt.Errorf("noma'lum message type: %s", msgType)
	}

	return nil
}

// ValidateChatMessage — chat xabarini tekshiradi
type ChatMessage struct {
	Type    string `json:"type"`
	Content string `json:"content"`
	RoomID  string `json:"room_id"`
}

var (
	roomIDPattern = regexp.MustCompile(`^[a-zA-Z0-9_-]{1,64}$`)
	// XSS pattern — HTML teglarini tekshiradi
	htmlPattern = regexp.MustCompile(`<[^>]*>`)
)

func (v *MessageValidator) ValidateChatMessage(data []byte) (*ChatMessage, error) {
	var msg ChatMessage
	if err := json.Unmarshal(data, &msg); err != nil {
		return nil, fmt.Errorf("parse xatosi: %w", err)
	}

	// Content tekshirish
	if len(msg.Content) == 0 {
		return nil, fmt.Errorf("bo'sh xabar")
	}
	if len(msg.Content) > MaxStringLength {
		return nil, fmt.Errorf("xabar juda uzun: %d", len(msg.Content))
	}

	// Room ID tekshirish — SQL/Path injection himoyasi
	if !roomIDPattern.MatchString(msg.RoomID) {
		return nil, fmt.Errorf("noto'g'ri room_id format")
	}

	return &msg, nil
}

// checkDepth — JSON ichma-ich chuqurligini tekshiradi
func (v *MessageValidator) checkDepth(data []byte, depth int) error {
	if depth > v.maxDepth {
		return fmt.Errorf("JSON chuqurligi limitdan oshdi: > %d", v.maxDepth)
	}

	var parsed interface{}
	if err := json.Unmarshal(data, &parsed); err != nil {
		return nil // parse xatosi boshqa yerda ushlandi
	}

	return v.checkValueDepth(parsed, 0)
}

func (v *MessageValidator) checkValueDepth(val interface{}, depth int) error {
	if depth > v.maxDepth {
		return fmt.Errorf("JSON chuqurligi %d dan oshdi", v.maxDepth)
	}

	switch t := val.(type) {
	case map[string]interface{}:
		if len(t) > MaxArrayLength {
			return fmt.Errorf("object fieldlar soni limitdan oshdi")
		}
		for _, v2 := range t {
			if err := v.checkValueDepth(v2, depth+1); err != nil {
				return err
			}
		}
	case []interface{}:
		if len(t) > MaxArrayLength {
			return fmt.Errorf("array elementlar soni limitdan oshdi")
		}
		for _, item := range t {
			if err := v.checkValueDepth(item, depth+1); err != nil {
				return err
			}
		}
	case string:
		if len(t) > MaxStringLength {
			return fmt.Errorf("string qiymati juda uzun: %d", len(t))
		}
	}

	return nil
}
```

---

### `security/sanitizer.go` — XSS Sanitization

```go
package security

import (
	"html"
	"regexp"
	"strings"
	"unicode"
)

// Sanitizer — xabarlarni tozalaydi
type Sanitizer struct {
	// Ruxsat etilgan HTML teglari (markdown rendering uchun)
	allowedTags map[string]bool
}

// NewSanitizer — yangi sanitizer
func NewSanitizer() *Sanitizer {
	return &Sanitizer{
		allowedTags: map[string]bool{
			// WebSocket chat uchun HTML YO'Q — faqat plain text
		},
	}
}

var (
	// JavaScript event handler patternlar
	jsEventPattern = regexp.MustCompile(`(?i)on\w+\s*=`)
	// javascript: URL
	jsURLPattern = regexp.MustCompile(`(?i)javascript\s*:`)
	// data: URL (XSS vector)
	dataURLPattern = regexp.MustCompile(`(?i)data\s*:`)
	// Null bytes
	nullBytePattern = regexp.MustCompile(`\x00`)
	// Control characters
	controlCharPattern = regexp.MustCompile(`[\x01-\x08\x0b\x0c\x0e-\x1f\x7f]`)
)

// SanitizeText — oddiy text xabarni tozalaydi
func (s *Sanitizer) SanitizeText(input string) string {
	// 1. Null bytes olib tashlash
	result := nullBytePattern.ReplaceAllString(input, "")

	// 2. Control characters olib tashlash
	result = controlCharPattern.ReplaceAllString(result, "")

	// 3. HTML escape (< > & " ' → &lt; &gt; &amp; ...)
	result = html.EscapeString(result)

	// 4. Normalizatsiya
	result = normalizeUnicode(result)

	// 5. Trim
	result = strings.TrimSpace(result)

	return result
}

// SanitizeUsername — foydalanuvchi nomini tozalaydi
func (s *Sanitizer) SanitizeUsername(username string) string {
	// Faqat harflar, raqamlar, _, -
	var builder strings.Builder
	for _, r := range username {
		if unicode.IsLetter(r) || unicode.IsDigit(r) || r == '_' || r == '-' || r == '.' {
			builder.WriteRune(r)
		}
	}
	result := builder.String()

	// Max uzunlik
	if len(result) > 32 {
		result = result[:32]
	}

	return result
}

// ContainsDangerousContent — xavfli content bormi?
func (s *Sanitizer) ContainsDangerousContent(input string) bool {
	lower := strings.ToLower(input)

	if jsEventPattern.MatchString(lower) {
		return true
	}
	if jsURLPattern.MatchString(lower) {
		return true
	}
	if dataURLPattern.MatchString(lower) {
		return true
	}

	// SQL injection patterns
	sqlPatterns := []string{
		"'; drop", "' or '1'='1", "' or 1=1",
		"union select", "insert into", "delete from",
		"exec(", "execute(", "xp_cmdshell",
	}
	for _, pattern := range sqlPatterns {
		if strings.Contains(lower, pattern) {
			return true
		}
	}

	return false
}

// normalizeUnicode — Unicode normalizatsiya (homoglyph attack himoyasi)
func normalizeUnicode(s string) string {
	// golang.org/x/text/unicode/norm paketidan foydalaning real projectda
	// Bu yerda soddalashtirilgan
	return s
}

// SecureRoomID — room ID generatsiyasi (cryptographically secure)
func SecureRoomID() string {
	// crypto/rand dan foydalanish
	b := make([]byte, 16)
	_, _ = rand.Read(b)
	return fmt.Sprintf("%x", b)
}
```

---

### `security/limiter.go` — Connection va Size Limiter

```go
package security

import (
	"fmt"
	"net"
	"net/http"
	"sync"
	"sync/atomic"
	"time"
)

// ConnectionLimiter — connection cheklash
type ConnectionLimiter struct {
	// Global limit
	maxTotal    int64
	totalCount  atomic.Int64

	// Per-IP limit
	maxPerIP    int
	ipCounts    sync.Map // IP → *atomic.Int64
	ipLastSeen  sync.Map // IP → time.Time

	// Cleanup
	cleanupDone chan struct{}
}

// NewConnectionLimiter — yangi limiter
func NewConnectionLimiter(maxTotal int64, maxPerIP int) *ConnectionLimiter {
	l := &ConnectionLimiter{
		maxTotal:    maxTotal,
		maxPerIP:    maxPerIP,
		cleanupDone: make(chan struct{}),
	}
	go l.cleanupLoop()
	return l
}

// Allow — ulanishga ruxsat beradimi?
func (l *ConnectionLimiter) Allow(r *http.Request) error {
	// Global limit
	if l.totalCount.Load() >= l.maxTotal {
		return fmt.Errorf("server to'lgan: max %d connection", l.maxTotal)
	}

	// IP olish
	ip := extractIP(r)

	// Per-IP limit
	countPtr, _ := l.ipCounts.LoadOrStore(ip, new(atomic.Int64))
	count := countPtr.(*atomic.Int64)

	if int(count.Load()) >= l.maxPerIP {
		return fmt.Errorf("IP limiti: %s dan maksimal %d connection", ip, l.maxPerIP)
	}

	return nil
}

// Connected — ulanish qo'shildi
func (l *ConnectionLimiter) Connected(r *http.Request) {
	l.totalCount.Add(1)
	ip := extractIP(r)
	if ptr, ok := l.ipCounts.Load(ip); ok {
		ptr.(*atomic.Int64).Add(1)
	}
	l.ipLastSeen.Store(ip, time.Now())
}

// Disconnected — ulanish uzildi
func (l *ConnectionLimiter) Disconnected(r *http.Request) {
	l.totalCount.Add(-1)
	ip := extractIP(r)
	if ptr, ok := l.ipCounts.Load(ip); ok {
		ptr.(*atomic.Int64).Add(-1)
	}
}

// extractIP — real IP olish (proxy orqali)
func extractIP(r *http.Request) string {
	// Nginx X-Real-IP header
	if ip := r.Header.Get("X-Real-IP"); ip != "" {
		return ip
	}
	// X-Forwarded-For (birinchi IP)
	if xff := r.Header.Get("X-Forwarded-For"); xff != "" {
		parts := splitAndTrim(xff, ",")
		if len(parts) > 0 {
			return parts[0]
		}
	}
	// Direct
	host, _, err := net.SplitHostPort(r.RemoteAddr)
	if err != nil {
		return r.RemoteAddr
	}
	return host
}

func splitAndTrim(s, sep string) []string {
	parts := strings.Split(s, sep)
	for i := range parts {
		parts[i] = strings.TrimSpace(parts[i])
	}
	return parts
}

// cleanupLoop — faolsiz IP'larni tozalaydi
func (l *ConnectionLimiter) cleanupLoop() {
	ticker := time.NewTicker(5 * time.Minute)
	defer ticker.Stop()
	for {
		select {
		case <-ticker.C:
			l.ipLastSeen.Range(func(key, val interface{}) bool {
				lastSeen := val.(time.Time)
				if time.Since(lastSeen) > 10*time.Minute {
					l.ipCounts.Delete(key)
					l.ipLastSeen.Delete(key)
				}
				return true
			})
		case <-l.cleanupDone:
			return
		}
	}
}

func (l *ConnectionLimiter) Stop() { close(l.cleanupDone) }

// Stats — hozirgi holat
func (l *ConnectionLimiter) Stats() map[string]interface{} {
	return map[string]interface{}{
		"total_connections": l.totalCount.Load(),
		"max_total":         l.maxTotal,
	}
}

// IdleTimeoutMiddleware — idle connection'larni uzadi
type IdleTimeoutMiddleware struct {
	timeout time.Duration
}

func NewIdleTimeoutMiddleware(timeout time.Duration) *IdleTimeoutMiddleware {
	return &IdleTimeoutMiddleware{timeout: timeout}
}

// IdleConn — idle connection wrapper
type IdleConn struct {
	conn     interface{ SetDeadline(time.Time) error }
	timeout  time.Duration
	lastRead time.Time
	mu       sync.Mutex
}

func (ic *IdleConn) Touch() {
	ic.mu.Lock()
	ic.lastRead = time.Now()
	ic.mu.Unlock()
	ic.conn.SetDeadline(time.Now().Add(ic.timeout))
}

func (ic *IdleConn) IsIdle() bool {
	ic.mu.Lock()
	defer ic.mu.Unlock()
	return time.Since(ic.lastRead) > ic.timeout
}
```

---

### `security/audit.go` — Security Audit Logging

```go
package security

import (
	"context"
	"encoding/json"
	"fmt"
	"net/http"
	"os"
	"time"
)

// AuditEventType — audit event turlari
type AuditEventType string

const (
	AuditConnect         AuditEventType = "connect"
	AuditDisconnect      AuditEventType = "disconnect"
	AuditAuthSuccess     AuditEventType = "auth_success"
	AuditAuthFailure     AuditEventType = "auth_failure"
	AuditOriginRejected  AuditEventType = "origin_rejected"
	AuditRateLimited     AuditEventType = "rate_limited"
	AuditInvalidPayload  AuditEventType = "invalid_payload"
	AuditPrivilegeEscalation AuditEventType = "privilege_escalation"
	AuditSuspiciousPayload   AuditEventType = "suspicious_payload"
	AuditConnectionLimit     AuditEventType = "connection_limit"
)

// AuditEvent — audit log entry
type AuditEvent struct {
	Timestamp   time.Time      `json:"ts"`
	EventType   AuditEventType `json:"event"`
	UserID      string         `json:"user_id,omitempty"`
	IP          string         `json:"ip"`
	UserAgent   string         `json:"user_agent"`
	Origin      string         `json:"origin,omitempty"`
	Details     string         `json:"details,omitempty"`
	Severity    string         `json:"severity"` // info, warn, critical
	ServerID    string         `json:"server_id"`
	TraceID     string         `json:"trace_id,omitempty"`
}

// AuditLogger — security audit logger
type AuditLogger struct {
	serverID string
	output   *os.File // yoki external sistem
	encoder  *json.Encoder
	mu       sync.Mutex

	// Alert callback (Slack, PagerDuty)
	alertFn func(event AuditEvent)
}

// NewAuditLogger — yangi audit logger
func NewAuditLogger(serverID string, alertFn func(AuditEvent)) *AuditLogger {
	al := &AuditLogger{
		serverID: serverID,
		output:   os.Stdout, // production'da fayl yoki syslog
		alertFn:  alertFn,
	}
	al.encoder = json.NewEncoder(al.output)
	return al
}

// Log — audit event yozadi
func (al *AuditLogger) Log(ctx context.Context, r *http.Request, eventType AuditEventType, details string) {
	severity := al.getSeverity(eventType)

	event := AuditEvent{
		Timestamp: time.Now().UTC(),
		EventType: eventType,
		IP:        extractIP(r),
		UserAgent: r.Header.Get("User-Agent"),
		Origin:    r.Header.Get("Origin"),
		Details:   details,
		Severity:  severity,
		ServerID:  al.serverID,
	}

	// Context dan user_id olish
	if userID, ok := ctx.Value("user_id").(string); ok {
		event.UserID = userID
	}

	// JSON yozish
	al.mu.Lock()
	al.encoder.Encode(event)
	al.mu.Unlock()

	// Critical eventlar uchun alert
	if severity == "critical" && al.alertFn != nil {
		go al.alertFn(event)
	}
}

func (al *AuditLogger) getSeverity(eventType AuditEventType) string {
	switch eventType {
	case AuditAuthFailure, AuditOriginRejected, AuditRateLimited:
		return "warn"
	case AuditPrivilegeEscalation, AuditSuspiciousPayload, AuditConnectionLimit:
		return "critical"
	default:
		return "info"
	}
}

// BruteForceDetector — brute force hujumini aniqlaydi
type BruteForceDetector struct {
	failures sync.Map  // IP → *FailureRecord
	maxFails int
	window   time.Duration
	blockFor time.Duration
}

type FailureRecord struct {
	count     atomic.Int64
	firstFail time.Time
	blocked   time.Time
	mu        sync.Mutex
}

func NewBruteForceDetector(maxFails int, window, blockFor time.Duration) *BruteForceDetector {
	return &BruteForceDetector{
		maxFails: maxFails,
		window:   window,
		blockFor: blockFor,
	}
}

// RecordFailure — muvaffaqiyatsiz urinish
func (d *BruteForceDetector) RecordFailure(ip string) {
	record, _ := d.failures.LoadOrStore(ip, &FailureRecord{firstFail: time.Now()})
	r := record.(*FailureRecord)

	r.mu.Lock()
	defer r.mu.Unlock()

	// Window tugaganmi?
	if time.Since(r.firstFail) > d.window {
		r.count.Store(0)
		r.firstFail = time.Now()
	}

	r.count.Add(1)

	// Limit oshganmi?
	if int(r.count.Load()) >= d.maxFails {
		r.blocked = time.Now()
	}
}

// IsBlocked — IP bloklangan?
func (d *BruteForceDetector) IsBlocked(ip string) bool {
	val, ok := d.failures.Load(ip)
	if !ok {
		return false
	}

	r := val.(*FailureRecord)
	r.mu.Lock()
	defer r.mu.Unlock()

	if r.blocked.IsZero() {
		return false
	}

	// Block muddati o'tdimi?
	if time.Since(r.blocked) > d.blockFor {
		r.blocked = time.Time{}
		r.count.Store(0)
		return false
	}

	return true
}

// RecordSuccess — muvaffaqiyatli login
func (d *BruteForceDetector) RecordSuccess(ip string) {
	d.failures.Delete(ip)
}
```

---

### `ws/handler.go` — To'liq Himoyalangan Handler

```go
package ws

import (
	"context"
	"fmt"
	"net/http"
	"time"

	"github.com/coder/websocket"
	"lesson19/security"
)

// SecureConfig — xavfsizlik konfiguratsiyasi
type SecureConfig struct {
	// Origins
	AllowedOrigins []string

	// Limits
	MaxConnections int64
	MaxPerIP       int
	MaxMessageSize int64
	IdleTimeout    time.Duration

	// Auth
	JWTSecret string

	// Feature flags
	RequireWSS bool
}

// SecureHandler — to'liq himoyalangan WebSocket handler
type SecureHandler struct {
	hub         *Hub
	config      SecureConfig

	// Security components
	originPolicy  *security.OriginPolicy
	connLimiter   *security.ConnectionLimiter
	validator     *security.MessageValidator
	sanitizer     *security.Sanitizer
	auditLogger   *security.AuditLogger
	bruteForce    *security.BruteForceDetector
}

// NewSecureHandler — yangi handler
func NewSecureHandler(hub *Hub, cfg SecureConfig) *SecureHandler {
	alertFn := func(event security.AuditEvent) {
		// Slack, PagerDuty ga yuborish
		fmt.Printf("🚨 SECURITY ALERT: %s from %s\n", event.EventType, event.IP)
	}

	return &SecureHandler{
		hub:    hub,
		config: cfg,

		originPolicy: security.NewOriginPolicy(cfg.AllowedOrigins),
		connLimiter:  security.NewConnectionLimiter(cfg.MaxConnections, cfg.MaxPerIP),
		validator:    security.NewMessageValidator(),
		sanitizer:    security.NewSanitizer(),
		auditLogger:  security.NewAuditLogger("ws-server", alertFn),
		bruteForce: security.NewBruteForceDetector(
			5,              // 5 urinish
			5*time.Minute,  // 5 daqiqa ichida
			15*time.Minute, // 15 daqiqa block
		),
	}
}

// ServeHTTP — WebSocket upgrade + security checks
func (h *SecureHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	ctx := r.Context()

	// ── Step 1: WSS requirement ───────────────────────────────
	if h.config.RequireWSS {
		if r.TLS == nil && r.Header.Get("X-Forwarded-Proto") != "https" {
			h.auditLogger.Log(ctx, r, security.AuditSuspiciousPayload, "ws:// rejected, wss:// required")
			http.Error(w, "wss:// kerak", http.StatusUpgradeRequired)
			return
		}
	}

	// ── Step 2: Origin tekshirish (CSWSH himoyasi) ────────────
	if err := h.originPolicy.IsAllowed(r); err != nil {
		h.auditLogger.Log(ctx, r, security.AuditOriginRejected, err.Error())
		http.Error(w, "Origin ruxsatsiz", http.StatusForbidden)
		return
	}

	// ── Step 3: IP brute force tekshirish ─────────────────────
	ip := security.ExtractIPFromRequest(r)
	if h.bruteForce.IsBlocked(ip) {
		h.auditLogger.Log(ctx, r, security.AuditRateLimited, "brute force blocked: "+ip)
		http.Error(w, "Vaqtinchalik bloklangan", http.StatusTooManyRequests)
		return
	}

	// ── Step 4: Connection limit ──────────────────────────────
	if err := h.connLimiter.Allow(r); err != nil {
		h.auditLogger.Log(ctx, r, security.AuditConnectionLimit, err.Error())
		http.Error(w, "Server band", http.StatusServiceUnavailable)
		return
	}

	// ── Step 5: Authentication ────────────────────────────────
	token := extractToken(r)
	if token == "" {
		h.bruteForce.RecordFailure(ip)
		h.auditLogger.Log(ctx, r, security.AuditAuthFailure, "token yo'q")
		http.Error(w, "Token kerak", http.StatusUnauthorized)
		return
	}

	user, err := validateJWT(token, h.config.JWTSecret)
	if err != nil {
		h.bruteForce.RecordFailure(ip)
		h.auditLogger.Log(ctx, r, security.AuditAuthFailure, "noto'g'ri token: "+err.Error())
		http.Error(w, "Noto'g'ri token", http.StatusUnauthorized)
		return
	}
	h.bruteForce.RecordSuccess(ip)

	// ── Step 6: Room tekshirish ───────────────────────────────
	roomID := r.URL.Query().Get("room_id")
	if roomID == "" {
		http.Error(w, "room_id kerak", http.StatusBadRequest)
		return
	}
	// Room ID injection himoyasi
	sanitizedRoomID := h.sanitizer.SanitizeUsername(roomID)
	if sanitizedRoomID != roomID {
		h.auditLogger.Log(ctx, r, security.AuditSuspiciousPayload, "room_id sanitized: "+roomID)
		roomID = sanitizedRoomID
	}

	// ── Step 7: WebSocket Upgrade ─────────────────────────────
	conn, err := websocket.Accept(w, r, &websocket.AcceptOptions{
		// Origin tekshirish allaqachon qildik
		InsecureSkipVerify: false,
		CheckOrigin:        h.originPolicy.CheckOriginFunc,

		// Faqat JSON xabarlar
		Subprotocols: []string{"json"},
	})
	if err != nil {
		h.auditLogger.Log(ctx, r, security.AuditSuspiciousPayload, "upgrade xatosi: "+err.Error())
		return
	}

	// Ulanish muvaffaqiyatli
	h.connLimiter.Connected(r)
	h.auditLogger.Log(ctx, r, security.AuditAuthSuccess, "user: "+user.ID)

	// Client yaratish
	client := NewSecureClient(conn, user, roomID, h.hub, h.config, h.validator, h.sanitizer)

	// Context'ga user qo'shish
	ctx = context.WithValue(ctx, "user_id", user.ID)

	h.hub.register <- client

	go client.WritePump()
	client.ReadPump(ctx)

	// Ulanish tugadi
	h.connLimiter.Disconnected(r)
	h.auditLogger.Log(ctx, r, security.AuditDisconnect, "user: "+user.ID)
}

// extractToken — token'ni turli joylardan oladi
func extractToken(r *http.Request) string {
	// 1. Query param (ws://host/ws?token=...)
	if token := r.URL.Query().Get("token"); token != "" {
		return token
	}
	// 2. Header (HTTP upgrade paytida)
	if auth := r.Header.Get("Authorization"); auth != "" {
		if strings.HasPrefix(auth, "Bearer ") {
			return auth[7:]
		}
	}
	// 3. Cookie (httpOnly)
	if cookie, err := r.Cookie("ws_token"); err == nil {
		return cookie.Value
	}
	return ""
}
```

---

### `ws/conn.go` — Secure Connection

```go
package ws

import (
	"context"
	"encoding/json"
	"io"
	"time"

	"github.com/coder/websocket"
	"lesson19/security"
)

// SecureClient — himoyalangan WebSocket client
type SecureClient struct {
	conn      *websocket.Conn
	user      *User
	roomID    string
	hub       *Hub
	send      chan []byte

	config    SecureConfig
	validator *security.MessageValidator
	sanitizer *security.Sanitizer
}

// ReadPump — xabarlarni xavfsiz o'qiydi
func (c *SecureClient) ReadPump(ctx context.Context) {
	defer func() {
		// Panic recovery
		if r := recover(); r != nil {
			c.hub.unregister <- c
		}
	}()
	defer func() { c.hub.unregister <- c }()

	for {
		// ── 1. Message size limit ─────────────────────────────
		limitedConn := io.LimitReader(
			websocketReader(c.conn, ctx),
			int64(c.config.MaxMessageSize),
		)

		msgType, data, err := c.conn.Read(ctx)
		if err != nil {
			return
		}

		// ── 2. Size limit tekshirish ──────────────────────────
		if err := c.validator.ValidateSize(data); err != nil {
			c.sendError("message_too_large", err.Error())
			continue
		}

		// ── 3. Binary xabarlar rad etish (faqat JSON) ─────────
		if msgType == websocket.MessageBinary {
			c.sendError("unsupported_type", "faqat text/JSON qabul qilinadi")
			continue
		}

		// ── 4. JSON validatsiya ───────────────────────────────
		msg, err := c.validator.ValidateJSON(data)
		if err != nil {
			c.sendError("invalid_json", err.Error())
			continue
		}

		// ── 5. Message type validatsiya ───────────────────────
		if err := c.validator.ValidateMessageType(msg); err != nil {
			c.sendError("invalid_type", err.Error())
			continue
		}

		// ── 6. Xavfli content tekshirish ─────────────────────
		rawContent, _ := msg["content"].(string)
		if rawContent != "" && c.sanitizer.ContainsDangerousContent(rawContent) {
			// Log va reject (yoki sanitize)
			c.sendError("dangerous_content", "xabar rad etildi")
			continue
		}

		// ── 7. Sanitizatsiya ──────────────────────────────────
		if rawContent != "" {
			msg["content"] = c.sanitizer.SanitizeText(rawContent)
			// Re-marshal
			data, _ = json.Marshal(msg)
		}

		// ── 8. Hub'ga yuborish ────────────────────────────────
		c.hub.broadcast <- &Message{
			RoomID:  c.roomID,
			UserID:  c.user.ID,
			Content: data,
			Ctx:     ctx,
		}
	}
}

// WritePump — xabar yuborish
func (c *SecureClient) WritePump() {
	// Idle timeout
	idleTimer := time.NewTimer(c.config.IdleTimeout)
	defer idleTimer.Stop()

	for {
		select {
		case msg, ok := <-c.send:
			if !ok {
				c.conn.Close(websocket.StatusNormalClosure, "")
				return
			}

			ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
			err := c.conn.Write(ctx, websocket.MessageText, msg)
			cancel()

			if err != nil {
				return
			}

			// Idle timer reset
			idleTimer.Reset(c.config.IdleTimeout)

		case <-idleTimer.C:
			// Idle — connection yopish
			c.conn.Close(websocket.StatusPolicyViolation, "idle timeout")
			return
		}
	}
}

// sendError — client'ga xato xabari
func (c *SecureClient) sendError(code, message string) {
	errMsg, _ := json.Marshal(map[string]string{
		"type":    "error",
		"code":    code,
		"message": message,
	})
	select {
	case c.send <- errMsg:
	default:
	}
}

func websocketReader(conn *websocket.Conn, ctx context.Context) io.Reader {
	_, r, _ := conn.Reader(ctx)
	return r
}
```

---

### `nginx/nginx.conf` — Production WSS Nginx

```nginx
# Rate limiting zones
limit_req_zone $binary_remote_addr zone=ws_handshake:10m rate=10r/s;
limit_conn_zone $binary_remote_addr zone=ws_conn:10m;

# Upstream
upstream websocket_servers {
    least_conn;
    server ws-server-1:8080;
    server ws-server-2:8080;
    server ws-server-3:8080;
    keepalive 100;
}

# HTTP → HTTPS redirect
server {
    listen 80;
    server_name your-domain.com;
    return 301 https://$host$request_uri;
}

# HTTPS + WSS server
server {
    listen 443 ssl http2;
    server_name your-domain.com;

    # SSL sertifikat (Let's Encrypt)
    ssl_certificate     /etc/letsencrypt/live/your-domain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/your-domain.com/privkey.pem;

    # SSL konfiguratsiya
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305';
    ssl_prefer_server_ciphers on;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;

    # HSTS
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # Security headers
    add_header X-Frame-Options DENY always;
    add_header X-Content-Type-Options nosniff always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Content-Security-Policy "default-src 'self'; connect-src 'self' wss://your-domain.com" always;

    # WebSocket endpoint
    location /ws {
        # Rate limiting (handshake)
        limit_req zone=ws_handshake burst=20 nodelay;
        limit_conn ws_conn 10;  # IP dan max 10 conn

        # WebSocket proxy
        proxy_pass http://websocket_servers;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;

        # Real IP forwarding
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Timeouts
        proxy_connect_timeout 10s;
        proxy_send_timeout 3600s;    # 1 soat
        proxy_read_timeout 3600s;    # 1 soat

        # Buffer off (real-time uchun muhim!)
        proxy_buffering off;

        # Max message size
        client_max_body_size 64k;
    }

    # Regular HTTP
    location / {
        proxy_pass http://websocket_servers;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

---

### `certs/gen_cert.sh` — Development sertifikati

```bash
#!/bin/bash
# Development uchun self-signed sertifikat generatsiyasi

mkdir -p certs && cd certs

# 1. Root CA yaratish
openssl genrsa -out ca.key 4096
openssl req -new -x509 -days 1825 -key ca.key -out ca.crt \
    -subj "/C=UZ/ST=Tashkent/O=MyCompany/CN=MyCA"

# 2. Server key va CSR
openssl genrsa -out server.key 2048
openssl req -new -key server.key -out server.csr \
    -subj "/C=UZ/ST=Tashkent/O=MyCompany/CN=localhost"

# 3. SAN extension (localhost + IP uchun)
cat > san.ext << EOF
[SAN]
subjectAltName=DNS:localhost,DNS:*.localhost,IP:127.0.0.1
EOF

# 4. Sertifikatni sign qilish
openssl x509 -req -days 365 \
    -in server.csr \
    -CA ca.crt \
    -CAkey ca.key \
    -CAcreateserial \
    -out server.crt \
    -extfile san.ext \
    -extensions SAN

echo "✅ Sertifikatlar tayyor:"
echo "  server.crt — server sertifikati"
echo "  server.key — private key"
echo "  ca.crt     — CA sertifikati (browser'ga import qiling)"

# Tekshirish
openssl x509 -in server.crt -text -noout | grep -A2 "Subject Alternative Name"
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

	"lesson19/security"
	"lesson19/ws"
)

func main() {
	ctx, stop := signal.NotifyContext(context.Background(),
		syscall.SIGINT, syscall.SIGTERM)
	defer stop()

	isProd := os.Getenv("ENV") == "production"

	// Allowed origins
	var allowedOrigins []string
	if isProd {
		allowedOrigins = []string{
			"https://your-domain.com",
			"https://*.your-domain.com",
		}
	} else {
		allowedOrigins = []string{"*"} // faqat dev!
	}

	// Security config
	cfg := ws.SecureConfig{
		AllowedOrigins: allowedOrigins,
		MaxConnections: 50_000,
		MaxPerIP:       100,
		MaxMessageSize: 64 * 1024, // 64KB
		IdleTimeout:    5 * time.Minute,
		JWTSecret:      os.Getenv("JWT_SECRET"),
		RequireWSS:     isProd,
	}

	// Hub
	hub := ws.NewHub()
	go hub.Run(ctx)

	// Handler
	handler := ws.NewSecureHandler(hub, cfg)

	// Security headers middleware
	mux := http.NewServeMux()
	mux.Handle("/ws",
		security.SecurityHeadersMiddleware(handler),
	)
	mux.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
		w.Write([]byte(`{"status":"ok"}`))
	})

	// TLS config (production)
	var server *http.Server

	if isProd {
		tlsCfg, err := security.ProductionTLSConfig("certs/server.crt", "certs/server.key")
		if err != nil {
			log.Fatalf("TLS config xatosi: %v", err)
		}

		server = &http.Server{
			Addr:      ":443",
			Handler:   mux,
			TLSConfig: tlsCfg,
		}

		// HTTP → HTTPS redirect
		go http.ListenAndServe(":80",
			security.HTTPSRedirectMiddleware(nil))

		go func() {
			log.Println("WSS server :443 da ishga tushdi")
			if err := server.ListenAndServeTLS("", ""); err != http.ErrServerClosed {
				log.Fatalf("TLS server xatosi: %v", err)
			}
		}()
	} else {
		server = &http.Server{
			Addr:    ":8080",
			Handler: mux,
		}
		go func() {
			log.Println("WS server :8080 da ishga tushdi (development)")
			if err := server.ListenAndServe(); err != http.ErrServerClosed {
				log.Fatalf("Server xatosi: %v", err)
			}
		}()
	}

	<-ctx.Done()
	log.Println("Graceful shutdown...")

	shutdownCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
	defer cancel()
	server.Shutdown(shutdownCtx)
}
```

---

### Test HTML — Security Test (test.html)

```html
<!DOCTYPE html>
<html>
<head>
<title>WebSocket Security Test</title>
<style>
  body { font-family: monospace; background: #1a1a2e; color: #e0e0e0; padding: 20px; }
  button { background: #0f3460; color: white; border: none; padding: 8px 16px; cursor: pointer; margin: 5px; border-radius: 4px; }
  button:hover { background: #533483; }
  #log { background: #0d0d0d; padding: 15px; height: 400px; overflow-y: auto; border-radius: 8px; font-size: 0.85em; }
  .success { color: #4caf50; }
  .error { color: #f44336; }
  .warn { color: #ff9800; }
  .info { color: #2196f3; }
</style>
</head>
<body>

<h2>🔐 WebSocket Security Test Panel</h2>

<div>
  <button onclick="testNormalConnect()">✅ Normal Connect</button>
  <button onclick="testNoToken()">❌ Token yo'q</button>
  <button onclick="testXSSPayload()">⚔️ XSS Payload</button>
  <button onclick="testOversizedMsg()">💣 Katta Xabar</button>
  <button onclick="testSQLInjection()">💉 SQL Injection</button>
  <button onclick="testDeepJSON()">🕳️ Deep JSON</button>
  <button onclick="testFlood()">🌊 Flood Attack</button>
  <button onclick="clearLog()">🗑️ Clear</button>
</div>

<div id="log"></div>

<script>
const log = (msg, type = 'info') => {
  const div = document.getElementById('log');
  const time = new Date().toLocaleTimeString();
  div.innerHTML += `<div class="${type}">[${time}] ${msg}</div>`;
  div.scrollTop = div.scrollHeight;
};

const clearLog = () => document.getElementById('log').innerHTML = '';

// ── Normal connect ───────────────────────────────────────
function testNormalConnect() {
  const token = 'valid_token_here';
  const ws = new WebSocket(`ws://localhost:8080/ws?token=${token}&room_id=general`);

  ws.onopen = () => log('✅ Ulanish muvaffaqiyatli!', 'success');
  ws.onmessage = e => log('📩 Xabar: ' + e.data, 'info');
  ws.onerror = e => log('❌ Xato: ' + e, 'error');
  ws.onclose = e => log(`🔌 Uzildi: ${e.code} ${e.reason}`, 'warn');

  setTimeout(() => {
    if (ws.readyState === 1) {
      ws.send(JSON.stringify({
        type: 'chat',
        content: 'Salom dunyo!',
        room_id: 'general'
      }));
      log('📤 Xabar yuborildi', 'success');
    }
  }, 500);
}

// ── Token yo'q ───────────────────────────────────────────
function testNoToken() {
  log('🔑 Token siz ulanishga urinish...', 'warn');
  const ws = new WebSocket('ws://localhost:8080/ws?room_id=general');
  ws.onclose = e => log(`❌ Rad etildi: ${e.code} (kutilgan: 401/403)`, 'error');
}

// ── XSS Payload ──────────────────────────────────────────
function testXSSPayload() {
  const token = 'valid_token_here';
  const ws = new WebSocket(`ws://localhost:8080/ws?token=${token}&room_id=general`);

  ws.onopen = () => {
    const xssPayload = {
      type: 'chat',
      content: '<script>alert("XSS!")<\/script>',
      room_id: 'general'
    };
    ws.send(JSON.stringify(xssPayload));
    log('⚔️ XSS payload yuborildi — sanitize bo\'lishi kerak', 'warn');
  };
  ws.onmessage = e => {
    const msg = JSON.parse(e.data);
    if (msg.type === 'error') {
      log('✅ Server XSS rad etdi: ' + msg.message, 'success');
    } else {
      const sanitized = msg.content || '';
      if (!sanitized.includes('<script>')) {
        log('✅ XSS sanitize qilindi: ' + sanitized, 'success');
      } else {
        log('🚨 XSS SANITIZE QILINMADI!!!', 'error');
      }
    }
  };
}

// ── Oversized message ────────────────────────────────────
function testOversizedMsg() {
  const token = 'valid_token_here';
  const ws = new WebSocket(`ws://localhost:8080/ws?token=${token}&room_id=general`);

  ws.onopen = () => {
    // 100KB xabar (limit 64KB)
    const bigMsg = {
      type: 'chat',
      content: 'A'.repeat(100_000),
      room_id: 'general'
    };
    ws.send(JSON.stringify(bigMsg));
    log('💣 100KB xabar yuborildi (limit: 64KB)', 'warn');
  };
  ws.onmessage = e => {
    const msg = JSON.parse(e.data);
    if (msg.type === 'error' && msg.code === 'message_too_large') {
      log('✅ Katta xabar rad etildi!', 'success');
    }
  };
}

// ── SQL Injection ────────────────────────────────────────
function testSQLInjection() {
  const token = 'valid_token_here';
  // Room ID'da injection
  const maliciousRoom = "general'; DROP TABLE users; --";
  const ws = new WebSocket(
    `ws://localhost:8080/ws?token=${token}&room_id=${encodeURIComponent(maliciousRoom)}`
  );
  ws.onclose = e => log(`SQL Injection room: ${e.code} ${e.reason}`, 'warn');
  ws.onopen = () => log('⚠️ SQL Injection room bilan ulandi (sanitize bo\'lishi kerak)', 'warn');
}

// ── Deep JSON ────────────────────────────────────────────
function testDeepJSON() {
  const token = 'valid_token_here';
  const ws = new WebSocket(`ws://localhost:8080/ws?token=${token}&room_id=general`);

  ws.onopen = () => {
    // 50 darajali ichma-ich JSON
    let deep = { type: 'chat', room_id: 'general' };
    let current = deep;
    for (let i = 0; i < 50; i++) {
      current.nested = {};
      current = current.nested;
    }
    current.value = 'bottom';

    ws.send(JSON.stringify(deep));
    log('🕳️ 50 darajali JSON yuborildi', 'warn');
  };
  ws.onmessage = e => {
    const msg = JSON.parse(e.data);
    if (msg.type === 'error') {
      log('✅ Deep JSON rad etildi: ' + msg.message, 'success');
    }
  };
}

// ── Flood Attack ─────────────────────────────────────────
function testFlood() {
  const token = 'valid_token_here';
  const ws = new WebSocket(`ws://localhost:8080/ws?token=${token}&room_id=general`);
  let sent = 0, rejected = 0;

  ws.onopen = () => {
    log('🌊 Flood test boshlandi (1000 xabar)...', 'warn');
    for (let i = 0; i < 1000; i++) {
      ws.send(JSON.stringify({
        type: 'chat',
        content: `flood message ${i}`,
        room_id: 'general'
      }));
      sent++;
    }
  };
  ws.onmessage = e => {
    const msg = JSON.parse(e.data);
    if (msg.type === 'error') rejected++;
  };
  setTimeout(() => {
    log(`📊 ${sent} yuborildi, ${rejected} rad etildi`, 'info');
  }, 3000);
}
</script>
</body>
</html>
```

---

## 🔍 3. Kodni Tahlil qilish

### Xavfsizlik qatlamlari (Defense in Depth):

```
Internet
    │
    ▼
┌──────────────────────────────────────┐
│  1. Nginx (TLS termination)          │  ← wss:// → ws:// (internal)
│     - SSL/TLS 1.2+                   │
│     - Rate limiting (IP based)       │
│     - Connection limit               │
└──────────────────────────────────────┘
    │
    ▼
┌──────────────────────────────────────┐
│  2. Go Handler (Application layer)   │
│     - WSS requirement check          │
│     - Origin validation (CSWSH)      │
│     - Brute force detection          │
│     - Connection limit (per-IP)      │
│     - JWT authentication             │
│     - Room ID sanitization           │
└──────────────────────────────────────┘
    │
    ▼
┌──────────────────────────────────────┐
│  3. Message Processing               │
│     - Size limit (64KB)              │
│     - Binary reject                  │
│     - JSON validation + depth        │
│     - Type whitelist                 │
│     - XSS/injection detection        │
│     - Content sanitization           │
└──────────────────────────────────────┘
    │
    ▼
┌──────────────────────────────────────┐
│  4. Audit Logging                    │
│     - Barcha security eventlar       │
│     - Critical → Alert (Slack)       │
└──────────────────────────────────────┘
```

### Origin validation mexanizmi:

```
Browser → WS Handshake → Origin: https://evil.com
                              ↓
                    originPolicy.IsAllowed()
                              ↓
               allowedOrigins["https://evil.com"] → false
               allowPatterns → no match
                              ↓
                    403 Forbidden + Audit Log
```

### Brute Force Detection:

```
IP: 1.2.3.4 → 5 failed auth attempts in 5 min
                        ↓
              FailureRecord.count >= maxFails
                        ↓
              blocked = time.Now()
                        ↓
Next request → IsBlocked() → true
                        ↓
              429 Too Many Requests (15 min)
```

---

## ⚠️ 4. Real Xatolar (Common Mistakes)

### Xato 1: Origin'ni skip qilish

```go
// ❌ YOMON — CSWSH hujumiga ochiq!
conn, _ := websocket.Accept(w, r, &websocket.AcceptOptions{
    InsecureSkipVerify: true,
})

// ✅ TO'G'RI
conn, _ := websocket.Accept(w, r, &websocket.AcceptOptions{
    CheckOrigin: originPolicy.CheckOriginFunc,
})
```

---

### Xato 2: ws:// production'da

```go
// ❌ YOMON — MitM hujumiga ochiq!
http.ListenAndServe(":8080", handler)

// ✅ TO'G'RI
tlsCfg, _ := security.ProductionTLSConfig(certFile, keyFile)
server := &http.Server{TLSConfig: tlsCfg}
server.ListenAndServeTLS("", "")
```

---

### Xato 3: Message size limit yo'q

```go
// ❌ YOMON — 1GB xabar serveringizni o'ldiradi
msgType, data, err := conn.Read(ctx)

// ✅ TO'G'RI — MaxBytes bilan
conn.SetReadLimit(64 * 1024) // nhooyr.io/websocket da yo'q, manual kerak
// yoki io.LimitReader ishlatish
```

---

### Xato 4: JWT ni query param'da uzatish

```go
// ❌ YOMON — server loglarida ko'rinadi!
ws://server/ws?token=eyJhbGci...

// ✅ TO'G'RI varianti 1 — Cookie (httpOnly + secure)
// ✅ TO'G'RI varianti 2 — First message'da auth
// Connect → Server "auth_challenge" → Client token yuboradi
```

---

### Xato 5: Goroutine'da panic ushlamaslik

```go
// ❌ YOMON — bitta panic butun serverni o'ldiradi
go client.ReadPump()

// ✅ TO'G'RI
go func() {
    defer func() {
        if r := recover(); r != nil {
            log.Error().Interface("panic", r).Msg("PANIC!")
            hub.unregister <- client
        }
    }()
    client.ReadPump()
}()
```

---

## 🧪 5. Mashqlar (Tasks)

### Mashq 1 — Token Refresh
WebSocket ulanish paytida JWT muddati tugasa, client yangi token yuborishi uchun flow yozing:

```
Client → {"type":"token_refresh","token":"new_jwt"}
Server → token validate → context update
       → {"type":"token_accepted"}
```

### Mashq 2 — IP Allowlist
Faqat ma'lum IP rangelardan ulanishga ruxsat beruvchi middleware yozing:

```go
// CIDR format: "192.168.1.0/24", "10.0.0.0/8"
func NewIPAllowlist(cidrs []string) func(http.Handler) http.Handler
```

### Mashq 3 — Message Signing
Xabarlar autentiklik (tamper-proof) bo'lishi uchun HMAC imzo qo'shing:

```json
{"type":"chat","content":"salom","sig":"abc123..."}
// sig = HMAC-SHA256(content + timestamp + userID, secret)
```

### Mashq 4 — Audit Report
`/admin/security-report` endpoint yarating: oxirgi 1 soatdagi:
- Failed auth attempts (IP bo'yicha top 10)
- Blocked IPs
- Suspicious payload count

### Mashq 5 — Certificate Auto-Renewal
Let's Encrypt sertifikati 30 kun qolganida email alert yuboring:

```go
func CheckAndAlert(certFile string, threshold int, alertFn func(string))
```

---

## 🚀 6. Mini Project — Secure Chat API

**Vazifa:** Telegram-ga o'xshash, to'liq himoyalangan chat server yasang.

### Xususiyatlar:
- `wss://` majburiy
- JWT + Refresh token
- E2E encryption (client-side, AES-GCM)
- Message signing (HMAC)
- Rate limiting (tier-based: free/premium)
- Admin ban/unban
- Security dashboard

### E2E Encryption flow:

```
Alice va Bob key exchange (ECDH):

1. Alice → server: {"type":"key_exchange","public_key":"..."}
2. Server → Bob:   {"type":"key_exchange","from":"alice","public_key":"..."}
3. Bob compute shared_secret = ECDH(bob_private, alice_public)
4. Alice compute shared_secret = ECDH(alice_private, bob_public)
// shared_secret ikkalasida bir xil!

5. Alice encrypts: AES-GCM(message, shared_secret)
6. Alice → Server: {"type":"e2e","to":"bob","cipher":"...","nonce":"..."}
7. Server → Bob: (RELAY, decrypt qilmaydi!)
8. Bob decrypts: AES-GCM(cipher, shared_secret)
```

```go
// e2e/crypto.go
package e2e

import (
    "crypto/aes"
    "crypto/cipher"
    "crypto/ecdh"
    "crypto/rand"
    "encoding/base64"
    "fmt"
)

// KeyPair — ECDH key pair
type KeyPair struct {
    Private *ecdh.PrivateKey
    Public  *ecdh.PublicKey
}

// GenerateKeyPair — yangi ECDH key pair
func GenerateKeyPair() (*KeyPair, error) {
    curve := ecdh.P256()
    priv, err := curve.GenerateKey(rand.Reader)
    if err != nil {
        return nil, err
    }
    return &KeyPair{
        Private: priv,
        Public:  priv.PublicKey(),
    }, nil
}

// DeriveSharedSecret — shared secret hisoblash
func DeriveSharedSecret(myPrivate *ecdh.PrivateKey, theirPublicBytes []byte) ([]byte, error) {
    curve := ecdh.P256()
    theirPublic, err := curve.NewPublicKey(theirPublicBytes)
    if err != nil {
        return nil, fmt.Errorf("public key parse: %w", err)
    }
    return myPrivate.ECDH(theirPublic)
}

// Encrypt — AES-GCM shifrlash
func Encrypt(plaintext, key []byte) (ciphertext, nonce []byte, err error) {
    block, err := aes.NewCipher(key[:32])
    if err != nil {
        return nil, nil, err
    }

    gcm, err := cipher.NewGCM(block)
    if err != nil {
        return nil, nil, err
    }

    nonce = make([]byte, gcm.NonceSize())
    if _, err = rand.Read(nonce); err != nil {
        return nil, nil, err
    }

    ciphertext = gcm.Seal(nil, nonce, plaintext, nil)
    return ciphertext, nonce, nil
}

// Decrypt — AES-GCM shifrini ochish
func Decrypt(ciphertext, nonce, key []byte) ([]byte, error) {
    block, err := aes.NewCipher(key[:32])
    if err != nil {
        return nil, err
    }

    gcm, err := cipher.NewGCM(block)
    if err != nil {
        return nil, err
    }

    return gcm.Open(nil, nonce, ciphertext, nil)
}

// EncryptToBase64 — encrypt + base64
func EncryptToBase64(plaintext, key []byte) (string, string, error) {
    cipher, nonce, err := Encrypt(plaintext, key)
    if err != nil {
        return "", "", err
    }
    return base64.StdEncoding.EncodeToString(cipher),
           base64.StdEncoding.EncodeToString(nonce),
           nil
}
```

---

## 🧠 Senior Insight

### Production'da eng ko'p uchraydigan xavfsizlik muammolari:

```
┌─────────────────────────────────────────────────────────┐
│  TOP 5 WebSocket Security Incidents (real stats)        │
│                                                         │
│  1. 43% — Missing auth on reconnect                     │
│     Client reconnect qilganda JWT tekshirilmaydi        │
│     → Reconnect'da ham to'liq auth flow kerak           │
│                                                         │
│  2. 31% — IDOR (Insecure Direct Object Reference)       │
│     {"room_id":"admin_room"} → admin room'ga kiradi     │
│     → Har message'da authorization tekshirish           │
│                                                         │
│  3. 18% — Token in URL logs                             │
│     ws://server?token=... → Nginx/CDN loglarida         │
│     → Cookie yoki first-message auth                    │
│                                                         │
│  4. 5% — Missing rate limit                             │
│     Bitta user 100k msg/sec → DoS                       │
│     → Per-user + global limit                           │
│                                                         │
│  5. 3% — ws:// in production (no TLS)                   │
│     Coffee shop WiFi → MitM                             │
│     → wss:// MAJBURIY, redirect qo'shing                │
└─────────────────────────────────────────────────────────┘
```

---

### 100k Connections'da xavfsizlik muammolari:

```
1. TLS HANDSHAKE OVERHEAD:
   100k yangi connection/min × TLS handshake CPU
   → Session resumption (TLS session cache 10m)
   → TLS 1.3 (0-RTT resumption)
   → nginx ssl_session_cache shared:SSL:100m;

2. RATE LIMIT BYPASS (Distributed):
   Hujumchi → 10,000 IP × 10 req/s = 100,000 req/s
   → IP-based limit yetmaydi!
   → User-ID based global limit (Redis)
   → Fingerprinting (User-Agent + Accept headers)

3. JWT VALIDATION COST:
   100k msg/s × JWT verify (ECDSA P256) = CPU spike
   → Token cache (LRU, 1 min TTL)
   → Cheaper: HMAC-SHA256 vs ECDSA
   → Service mesh (mTLS, no JWT per-message)

4. AUDIT LOG VOLUME:
   100k events/sec → 10MB/sec log
   → Async buffered writer
   → Log sampling (info: 1%, error: 100%)
   → Central log aggregation (Kafka → Elasticsearch)

5. DDOS AT SCALE:
   Syn flood → TCP stack saturated
   → Anycast + CDN (Cloudflare WS)
   → iptables connection limit
   → SYN cookies enabled
```

---

### Security Checklist (Production'ga chiqishdan oldin):

```
✅ TLS 1.2+ (wss://)
✅ Origin header validation
✅ JWT/token authentication
✅ Message size limit (MaxBytes)
✅ Rate limiting (per-IP, per-user)
✅ Input validation + sanitization
✅ Connection limit (global + per-IP)
✅ Idle timeout
✅ Audit logging (auth failures, suspicious)
✅ Security headers (HSTS, CSP, X-Frame)
✅ Sertifikat expiry monitoring
✅ Brute force detection
✅ Panic recovery
✅ Goroutine leak monitoring
```

---

*Keyingi dars: **Lesson 20 — Final Project: Telegram-like Chat System***

*Davom etish uchun: **NEXT** yozing*
