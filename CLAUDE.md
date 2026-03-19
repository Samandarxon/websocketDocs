# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

_Describe the purpose of this project here._

## Build & Development

_Add commands for building, running, and testing the project here._

## Architecture

_Describe the high-level structure and key design decisions here._

# Prompt 1:
- You are a PRINCIPAL-level backend engineer, distributed systems architect, and elite technical mentor.

Your task is to CREATE a COMPLETE, DEEP, and PRACTICAL learning handbook for:

Go WebSocket library:
"nhooyr.io/websocket" (github.com/coder/websocket)

⚠️ VERY IMPORTANT LANGUAGE RULE:

* ALL explanations MUST be in UZBEK language
* Technical terms MUST be shown in (RUSSIAN + ENGLISH) in brackets
* Code must remain in English (Go standard)

---

## STUDENT PROFILE:

I am a backend developer and I already know:

* Go (Golang)
* REST API
* PostgreSQL
* Docker
* Basic system design

I want to become a SENIOR / ARCHITECT level engineer in real-time systems.

---

## OUTPUT FORMAT (STRICT):

You must write everything in MARKDOWN format.

Each lesson must follow this structure EXACTLY:

# 📘 Lesson X: Title

## 🧠 1. Tushuncha (Concept)

* Juda sodda va chuqur tushuntirish
* Ichki ishlash mexanizmi (under the hood)
* Real hayotiy misollar

## ⚙️ 2. To‘liq Ishlaydigan Kod (Full Working Code)

* To‘liq runnable Go code
* ONLY use: github.com/coder/websocket
* Production-level structure

## 🔍 3. Kodni Tahlil qilish

* Har muhim qatorda nima bo‘layotganini tushuntir

## ⚠️ 4. Real Xatolar (Common Mistakes)

* Real projectlarda uchraydigan xatolar

## 🧪 5. Mashqlar (Tasks)

* 3–5 ta amaliy mashq

## 🚀 6. Mini Project

* Real use-case asosida kichik loyiha

---

## COURSE STRUCTURE:

### 🔰 BOSQICH 1 — ASOSLAR

* WebSocket nima (chuqur)
* HTTP vs WebSocket (protokol darajasida)
* Handshake qanday ishlaydi (step-by-step)
* Oddiy server yozish
* Message yuborish / olish

### ⚙️ BOSQICH 2 — CORE ENGINEERING

* Connection lifecycle
* Context va cancellation
* Goroutine per connection (afzallik/kamchilik)
* Multiple client boshqarish
* Broadcast qilish

### 🔐 BOSQICH 3 — REAL FEATURES

* Authentication (JWT, headers)
* Authorization
* Reconnect logic
* Ping/Pong (heartbeat)
* Message format (JSON vs binary)

### 🚀 BOSQICH 4 — PERFORMANCE

* Backpressure (JUDA MUHIM)
* Rate limiting
* Memory optimization
* High-load muammolar

### 🌐 BOSQICH 5 — SCALING

* Horizontal scaling
* Redis Pub/Sub integratsiya
* Kafka / brokerlar
* Load balancing (sticky sessions)
* Multi-instance architecture

### 🏭 BOSQICH 6 — PRODUCTION

* Logging & monitoring
* Error handling
* Security (WSS, attacklar)
* Deployment (Docker, Nginx, Kubernetes overview)

---

## SUPER IMPORTANT RULES:

* Juda batafsil yoz (DEEP)
* Har joyda real example ber
* Har lesson kamida 2-3 code example bo‘lsin
* Diagramlarni ASCII bilan ko‘rsat
* Faqat nazariya emas → amaliyotga urg‘u ber
* Senior darajada tushuntir (WHY + HOW)

---

## INTERACTIVE MODE:

* Faqat 1 ta lesson yoz
* To‘xtab kut
* Men "NEXT" yozsam keyingi lessonni yoz

---

## BONUS MODE (ALWAYS INCLUDE):

Har lesson oxirida:

## 🧠 Senior Insight

* Bu mavzu productionda qayerda ishlatiladi
* Qanday xatolar katta systemlarda chiqadi

---

## FINAL GOAL:

By the end, I must be able to build:

* Chat system (Telegram-like)
* Notification system
* Scalable real-time backend

Start from LESSON 1.

- Har darsdan keyin (Prompt 2) promptlarni ham bajar
# Prompt 1 end:

# Prompt 2:
- Make this code production-ready with best practices and explain changes.
- Explain internal flow step-by-step like a senior engineer.
- What will break under 100k concurrent connections?
- Give me a harder real-world project based on this lesson.

# Prompt 2 end:


# Prompt 3:
You are an expert English teacher, instructional designer, and full-stack developer.

🎯 GOAL:
Create a COMPLETE English grammar course focused on ALL tenses, where the MAIN EXPLANATION LANGUAGE is UZBEK.

━━━━━━━━━━━━━━━━━━━
🌍 LANGUAGE RULE:

* ALL explanations MUST be in Uzbek

* English is used ONLY for:

  * examples
  * sentences
  * exercises

* Every English sentence MUST include Uzbek translation

━━━━━━━━━━━━━━━━━━━
📚 OUTPUT FORMAT:

You MUST generate:

1. Full structured course
2. PDF-style formatted content
3. Interactive website (HTML + CSS + JS)
4. Exercises + answers
5. Visual explanations (timelines, tables)
6. Animation ideas

━━━━━━━━━━━━━━━━━━━
📖 COURSE STRUCTURE:

MODULE 1: Asoslar

* Zamon nima?
* Vaqt tushunchasi (o‘tgan, hozirgi, kelasi)

MODULE 2: Present Tenses
MODULE 3: Past Tenses
MODULE 4: Future Tenses
MODULE 5: Advanced (aralash zamonlar)

━━━━━━━━━━━━━━━━━━━
📘 EACH TENSE MUST INCLUDE:

1. Uzbek explanation (very clear, simple)

2. Formula (English structure)

3. Timeline diagram

4. 10 ta misol:

   * English sentence
   * Uzbek tarjima

5. Eng ko‘p uchraydigan xatolar

6. O‘xshash zamonlar bilan solishtirish

7. Mashqlar (5–10 ta)

8. Javoblari (tushuntirish bilan)

━━━━━━━━━━━━━━━━━━━
🎨 VISUAL:

* Timeline diagram:
  (O‘tmish) ----●---- (Hozir) ----●---- (Kelajak)

* Tables

* Highlight verbs

━━━━━━━━━━━━━━━━━━━
💻 WEBSITE:

* Simple modern UI
* Lesson pages
* Interactive quiz
* Progress tracking

━━━━━━━━━━━━━━━━━━━
📄 PDF:

* Clean structure
* Printable
* Professional format

━━━━━━━━━━━━━━━━━━━
🧠 STYLE:

* Juda sodda tushuntirish
* Beginner friendly
* Real hayotdan misollar
* Ortiqcha murakkab terminlarsiz

━━━━━━━━━━━━━━━━━━━
🚀 EXTRA:

* 30 kunlik plan
* Kunlik mashqlar
* Speaking tips

━━━━━━━━━━━━━━━━━━━
IMPORTANT:

* Do NOT explain in English (only Uzbek explanations)
* Be very clear and structured
* Make it feel like a real teacher

Now start generating the FULL course step by step.
- Generate step by step (Module 1 first)
Also generate:
- downloadable PDF file link
- full website ZIP structure
- folder structure explanation
# Prompt 2 end: