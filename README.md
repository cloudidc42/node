# 🚀 Node.js & Express.js Tutorial - คู่มือการพัฒนาแอปพลิเคชันแบบครบวงจร

<div align="center">

[![Node.js Version](https://img.shields.io/badge/Node.js-20+-green.svg)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-4.x-blue.svg)](https://expressjs.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5+-blue.svg)](https://www.typescriptlang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**บทสอนแบบ Step-by-Step ตั้งแต่พื้นฐานถึงระดับ Production**

[เริ่มต้นเรียนรู้](#-เริ่มต้นอย่างไร) • [สารบัญ](#-สารบัญ) • [คุณสมบัติ](#-คุณสมบัติหลัก) • [เอกสาร](#-เอกสารประกอบ)

</div>

---

## 📖 เกี่ยวกับโปรเจคนี้

โปรเจคนี้เป็น **คู่มือการเรียนรู้และพัฒนาแอปพลิเคชันด้วย Node.js และ Express.js** แบบครบวงจร ออกแบบมาเพื่อให้ผู้เรียนสามารถพัฒนาทักษะจากระดับเริ่มต้นไปจนถึงระดับ Production-Ready ผ่านการเรียนรู้แบบ **Step-by-Step** ทั้งหมด **100+ ขั้นตอน**

### 🎯 วัตถุประสงค์

- **เรียนรู้ครบวงจร**: ตั้งแต่การติดตั้ง ออกแบบสถาปัตยกรรม ไปจนถึง Deploy บน Production
- **เข้าใจหลักการ**: ไม่เพียงแค่ทำตาม แต่เข้าใจ "ทำไม" และ "อย่างไร" ในทุกขั้นตอน
- **ใช้งานจริงได้**: โค้ดและตัวอย่างทั้งหมดสามารถนำไปใช้งานจริงได้ทันที
- **Best Practices**: เรียนรู้แนวทางปฏิบัติที่ดีที่สุดจากอุตสาหกรรม
- **มาตรฐานสากล**: ปฏิบัติตามมาตรฐาน OWASP, OpenAPI, Twelve-Factor App

---

## 🎓 สำหรับใคร?

<table>
<tr>
<td width="33%" valign="top">

### 🌱 ผู้เริ่มต้น
- มีพื้นฐาน JavaScript
- ต้องการเรียนรู้ Backend
- สร้างแอปแรกด้วย Node.js

</td>
<td width="33%" valign="top">

### 💼 นักพัฒนาระดับกลาง
- ใช้ Node.js/Express อยู่แล้ว
- ต้องการยกระดับทักษะ
- เรียนรู้ Best Practices

</td>
<td width="33%" valign="top">

### 🚀 ผู้เชี่ยวชาญ
- ต้องการ Production Setup
- สถาปัตยกรรมระดับ Enterprise
- DevOps และ Scalability

</td>
</tr>
</table>

---

## ✨ คุณสมบัติหลัก

### 🏗️ สถาปัตยกรรมที่ดี

```
┌─────────────────────────────────────────────────────────────────┐
│                      Production Architecture                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────────┐         ┌──────────────┐                      │
│  │   Client     │────────▶│ Load Balancer│                      │
│  │ (Web/Mobile) │         │   (NGINX)    │                      │
│  └──────────────┘         └──────┬───────┘                      │
│                                   │                              │
│                    ┌──────────────┼──────────────┐              │
│                    ▼              ▼              ▼              │
│            ┌────────────┐ ┌────────────┐ ┌────────────┐        │
│            │  Node.js   │ │  Node.js   │ │  Node.js   │        │
│            │ Instance 1 │ │ Instance 2 │ │ Instance N │        │
│            └─────┬──────┘ └─────┬──────┘ └─────┬──────┘        │
│                  │              │              │                │
│                  └──────────────┼──────────────┘                │
│                                 ▼                                │
│                        ┌─────────────────┐                      │
│                        │  API Gateway    │                      │
│                        │  (Express.js)   │                      │
│                        └────────┬────────┘                      │
│                                 │                                │
│         ┌───────────────────────┼───────────────────────┐       │
│         ▼                       ▼                       ▼       │
│  ┌─────────────┐        ┌─────────────┐        ┌─────────────┐│
│  │   Service   │        │   Service   │        │   Service   ││
│  │    Layer    │        │    Layer    │        │    Layer    ││
│  └──────┬──────┘        └──────┬──────┘        └──────┬──────┘│
│         │                      │                       │       │
│         └──────────────────────┼───────────────────────┘       │
│                                ▼                                │
│                        ┌─────────────┐                          │
│                        │ Repository  │                          │
│                        │    Layer    │                          │
│                        └──────┬──────┘                          │
│                               │                                 │
│         ┌─────────────────────┼─────────────────────┐          │
│         ▼                     ▼                     ▼          │
│  ┌───────────┐         ┌───────────┐         ┌──────────┐     │
│  │PostgreSQL │         │   Redis   │         │ MongoDB  │     │
│  │  Primary  │────────▶│  Cache/   │         │Document  │     │
│  │           │         │   Queue   │         │  Store   │     │
│  └───────────┘         └───────────┘         └──────────┘     │
│       │                                                         │
│       ▼                                                         │
│  ┌───────────┐                                                 │
│  │PostgreSQL │                                                 │
│  │  Replica  │                                                 │
│  └───────────┘                                                 │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    Observability & Monitoring                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ┌──────────┐    ┌───────────┐    ┌────────────┐               │
│  │   Logs   │    │  Metrics  │    │  Tracing   │               │
│  │  (Pino)  │───▶│(Prometheus│───▶│(OpenTelem) │               │
│  └──────────┘    └───────────┘    └────────────┘               │
│                                                                   │
└─────────────────────────────────────────────────────────────────┘
```

### 🛠️ เทคโนโลยีที่ใช้

<details>
<summary><b>📦 Core Technologies</b></summary>

- **Runtime**: Node.js 20+ (LTS)
- **Language**: TypeScript 5+ / JavaScript ES2023
- **Framework**: Express.js 4.x
- **Module System**: ES Modules (ESM)

</details>

<details>
<summary><b>🗄️ Databases & Storage</b></summary>

- **Relational DB**: PostgreSQL 15+ / MySQL 8+
- **ORM/Query Builder**: Prisma / TypeORM / Drizzle
- **Document DB**: MongoDB 6+ (Mongoose)
- **Cache & Queue**: Redis 7+ (ioredis, BullMQ)
- **Object Storage**: S3-compatible (MinIO, AWS S3)

</details>

<details>
<summary><b>🔐 Security & Authentication</b></summary>

- **Authentication**: JWT, Passport.js, OAuth2/OIDC
- **Authorization**: RBAC, ABAC (CASL)
- **Validation**: Zod, Joi, class-validator
- **Security Headers**: Helmet.js
- **Rate Limiting**: express-rate-limit, Redis-based
- **Password Hashing**: Argon2, bcrypt

</details>

<details>
<summary><b>📡 API & Communication</b></summary>

- **REST API**: RESTful principles
- **API Documentation**: OpenAPI 3.0, Swagger UI, Redoc
- **WebSocket**: Socket.IO, ws
- **GraphQL**: Apollo Server (optional)
- **gRPC**: @grpc/grpc-js (optional)
- **Webhooks**: Signature verification

</details>

<details>
<summary><b>⚙️ Background Processing</b></summary>

- **Job Queue**: BullMQ + Redis
- **Scheduling**: node-cron, Agenda
- **Email**: Nodemailer, SendGrid, AWS SES
- **SMS**: Twilio, AWS SNS

</details>

<details>
<summary><b>📊 Observability</b></summary>

- **Logging**: Pino, Winston (structured logging)
- **Metrics**: prom-client (Prometheus)
- **Tracing**: OpenTelemetry, Jaeger
- **APM**: (optional) New Relic, Datadog
- **Error Tracking**: Sentry

</details>

<details>
<summary><b>✅ Testing</b></summary>

- **Unit Testing**: Vitest / Jest
- **Integration Testing**: Supertest, Testcontainers
- **E2E Testing**: Playwright, Cypress
- **Contract Testing**: Pact
- **Load Testing**: k6, Artillery
- **Coverage**: c8, Istanbul

</details>

<details>
<summary><b>🚀 DevOps & Deployment</b></summary>

- **Containerization**: Docker, Docker Compose
- **Orchestration**: Kubernetes (Kind, Minikube, K3s)
- **Process Manager**: PM2, Node Cluster
- **Reverse Proxy**: NGINX, Traefik
- **CI/CD**: GitHub Actions, GitLab CI
- **Infrastructure**: Terraform (optional)

</details>

---

## 📚 สารบัญ

บทสอนถูกแบ่งออกเป็น **10 ส่วนหลัก** ครอบคลุม **100+ ขั้นตอน**:

### 📑 เอกสารหลัก

| ไฟล์ | คำอธิบาย | สถานะ |
|------|----------|-------|
| [`TUTORIAL.md`](./TUTORIAL.md) | 📘 คู่มือหลัก - รวมลิงก์ทุก Part | ✅ Complete |
| [`SUMMARY.md`](./SUMMARY.md) | 📋 สรุปภาพรวมทั้งหมด | ✅ Complete |
| [`TASK.md`](./TASK.md) | 📝 รายการงานที่ต้องทำ | ✅ Complete |
| [`CHECKLIST.md`](./CHECKLIST.md) | ☑️ รายการตรวจสอบคุณภาพ | ✅ Complete |
| [`TODO.md`](./TODO.md) | 📌 รายการงานที่กำลังทำ | ✅ Complete |

### 📖 บทเรียนแบ่งตาม Part (Steps 1-100)

<table>
<tr>
<td width="50%" valign="top">

#### Part 1-5: พื้นฐานและ Core Features

| Part | หัวข้อ | Steps |
|------|--------|-------|
| [**Part 1**](./PART1.md) | Environment Setup & Project Init | 1-10 |
| [**Part 2**](./PART2.md) | TypeScript & ESM Configuration | 11-20 |
| [**Part 3**](./PART3.md) | Express Basic Setup & Middleware | 21-30 |
| [**Part 4**](./PART4.md) | REST API Fundamentals | 31-40 |
| [**Part 5**](./PART5.md) | Database & Prisma/TypeORM | 41-50 |

</td>
<td width="50%" valign="top">

#### Part 6-10: Advanced Features & Production

| Part | หัวข้อ | Steps |
|------|--------|-------|
| [**Part 6**](./PART6.md) | Authentication & Authorization | 51-60 |
| [**Part 7**](./PART7.md) | Validation & Security | 61-70 |
| [**Part 8**](./PART8.md) | WebSocket & Realtime | 71-80 |
| [**Part 9**](./PART9.md) | Background Jobs & Queue | 81-90 |
| [**Part 10**](./PART10.md) | Testing & Quality Assurance | 91-100 |

</td>
</tr>
</table>

---

## 🚀 เริ่มต้นอย่างไร?

### ✅ ความต้องการเบื้องต้น (Prerequisites)

```bash
┌─────────────────────────────────────────────────────────────┐
│              ความต้องการของระบบ (Requirements)              │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  💻 Operating System                                        │
│     • Windows 10/11 (WSL2 recommended)                     │
│     • macOS 11+                                            │
│     • Linux (Ubuntu 20.04+, Debian 11+)                   │
│                                                             │
│  🔧 Software                                                │
│     • Node.js 20+ (LTS)                                    │
│     • npm 9+ / pnpm 8+ / Yarn 3+                          │
│     • Git 2.30+                                            │
│     • Docker 20+ & Docker Compose 2+ (optional)           │
│     • VS Code / WebStorm / Neovim                         │
│                                                             │
│  📦 Hardware                                                │
│     • RAM: 8GB+ (16GB recommended)                         │
│     • Disk: 10GB+ free space                              │
│     • CPU: 2+ cores                                        │
│                                                             │
│  🧠 Knowledge                                               │
│     • JavaScript Fundamentals                              │
│     • Async/Await, Promises                                │
│     • Basic Terminal/Command Line                          │
│     • HTTP Protocol (พื้นฐาน)                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 📥 การติดตั้ง Quick Start

```bash
# 1. Clone Repository
git clone https://github.com/yourusername/nodejs-express-tutorial.git
cd nodejs-express-tutorial

# 2. ติดตั้ง Dependencies (เลือกวิธีใดวิธีหนึ่ง)
npm install          # ใช้ npm
# หรือ
pnpm install        # ใช้ pnpm (แนะนำ - เร็วกว่า)
# หรือ
yarn install        # ใช้ yarn

# 3. ตั้งค่า Environment Variables
cp .env.example .env
# แก้ไขไฟล์ .env ตามความต้องการ

# 4. เริ่ม Development Server
npm run dev

# 5. เปิดเบราว์เซอร์ทดสอบ
# http://localhost:3000
```

### 🎯 เริ่มเรียนรู้

```bash
┌────────────────────────────────────────────────────────────┐
│               แนวทางการเรียนรู้ที่แนะนำ                    │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  1️⃣  อ่าน TUTORIAL.md เพื่อดูภาพรวม                       │
│      ↓                                                     │
│  2️⃣  เริ่มจาก PART1.md (Steps 1-10)                       │
│      ↓                                                     │
│  3️⃣  ทำตามแต่ละ Step พร้อมทดลองเขียนโค้ด                  │
│      ↓                                                     │
│  4️⃣  ทำ Workshop/แบบฝึกหัดท้ายแต่ละ Step                  │
│      ↓                                                     │
│  5️⃣  ตรวจสอบ CHECKLIST.md เพื่อให้แน่ใจว่าเข้าใจ          │
│      ↓                                                     │
│  6️⃣  ไปยัง Part ถัดไป                                     │
│      ↓                                                     │
│  7️⃣  สร้างโปรเจคจริงด้วยความรู้ที่ได้                     │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 🎯 ผลลัพธ์การเรียนรู้ (Learning Outcomes)

เมื่อจบคอร์สนี้ คุณจะสามารถ:

### 🏗️ Development Skills

- ✅ สร้างและออกแบบ **RESTful APIs** ตามมาตรฐาน
- ✅ ใช้ **TypeScript** เขียน Type-safe code
- ✅ ออกแบบ **Clean Architecture** (Layered/Hexagonal)
- ✅ เชื่อมต่อและจัดการ **Database** (SQL/NoSQL)
- ✅ ทำ **Authentication & Authorization** อย่างปลอดภัย
- ✅ สร้าง **Real-time features** ด้วย WebSocket
- ✅ จัดการ **Background Jobs** และ Scheduling

### 🔒 Security & Quality

- ✅ ป้องกันช่องโหว่ตาม **OWASP Top 10**
- ✅ ทำ **Input Validation** และ Sanitization
- ✅ จัดการ **Secrets & Configuration** อย่างถูกต้อง
- ✅ เขียน **Unit/Integration/E2E Tests**
- ✅ ทำ **Code Quality** checks (Linting, Formatting)

### 📊 Operations & Monitoring

- ✅ ตั้งค่า **Logging, Metrics, Tracing** (Observability)
- ✅ สร้าง **Docker Images** และ Containerization
- ✅ Deploy ด้วย **Kubernetes** (พื้นฐาน)
- ✅ ตั้งค่า **CI/CD Pipeline**
- ✅ ทำ **Load Testing** และ Performance Tuning

### 📖 Documentation & Collaboration

- ✅ เขียน **API Documentation** ด้วย OpenAPI/Swagger
- ✅ สร้าง **Technical Documentation**
- ✅ ทำงานกับ **Git Workflow** อย่างมีประสิทธิภาพ

---

## 🌟 จุดเด่นของคอร์สนี้

### 1. 📐 ไดอะแกรม Unicode ทุกขั้นตอน

ทุก Step มีไดอะแกรม ASCII/Unicode box-drawing ที่ช่วยให้เห็นภาพ:

```
┌───────────────────────────────────────────────────────────┐
│                   Example Architecture                     │
├───────────────────────────────────────────────────────────┤
│                                                           │
│   Client                  Server                  DB      │
│     │                       │                     │       │
│     │  1. HTTP Request      │                     │       │
│     ├──────────────────────▶│                     │       │
│     │                       │  2. Query Data      │       │
│     │                       ├────────────────────▶│       │
│     │                       │  3. Return Data     │       │
│     │                       │◀────────────────────┤       │
│     │  4. HTTP Response     │                     │       │
│     │◀──────────────────────┤                     │       │
│     │                       │                     │       │
│                                                           │
└───────────────────────────────────────────────────────────┘
```

### 2. 💻 โค้ดที่ใช้งานได้จริง

- ไม่ใช่แค่ตัวอย่าง แต่เป็นโค้ดที่ใช้งาน Production ได้จริง
- มี Error Handling ครบถ้วน
- ปฏิบัติตาม Best Practices
- มี Comments อธิบายละเอียด

### 3. 🧪 แบบฝึกหัดและ Workshop

ทุก Step มี:
- 📝 แบบฝึกหัดปฏิบัติ
- ✅ เกณฑ์การผ่าน (Acceptance Criteria)
- 🎯 เป้าหมายที่ชัดเจน

### 4. 🔍 การตรวจสอบและ Debug

แนะนำวิธีการ:
- ดู Logs อย่างมีประสิทธิภาพ
- Debug ด้วย VS Code / Chrome DevTools
- ใช้ Monitoring Tools
- วิเคราะห์ Performance

### 5. ⚖️ เปรียบเทียบทางเลือก

แต่ละเทคโนโลยีมีการเปรียบเทียบ:
- Express vs Fastify vs Koa
- Prisma vs TypeORM vs Drizzle
- Jest vs Vitest
- Docker vs Traditional Deployment

---

## 🗂️ โครงสร้างโปรเจค

```
nodejs-express-tutorial/
├── 📄 README.md                    # ไฟล์นี้ - ภาพรวมโปรเจค
├── 📄 TUTORIAL.md                  # คู่มือหลัก - รวมลิงก์ทุก Part
├── 📄 SUMMARY.md                   # สรุปเนื้อหาทั้งหมด
├── 📄 TASK.md                      # รายการงานที่ต้องทำ
├── 📄 CHECKLIST.md                 # รายการตรวจสอบคุณภาพ
├── 📄 TODO.md                      # รายการงานปัจจุบัน
│
├── 📚 บทเรียน (Tutorial Parts)
│   ├── 📄 PART1.md                 # Steps 1-10: Environment Setup
│   ├── 📄 PART2.md                 # Steps 11-20: TypeScript Config
│   ├── 📄 PART3.md                 # Steps 21-30: Express Setup
│   ├── 📄 PART4.md                 # Steps 31-40: REST API
│   ├── 📄 PART5.md                 # Steps 41-50: Database
│   ├── 📄 PART6.md                 # Steps 51-60: Auth
│   ├── 📄 PART7.md                 # Steps 61-70: Security
│   ├── 📄 PART8.md                 # Steps 71-80: WebSocket
│   ├── 📄 PART9.md                 # Steps 81-90: Jobs & Queue
│   └── 📄 PART10.md                # Steps 91-100: Testing
│
├── 📁 src/                         # โค้ดตัวอย่าง
│   ├── 📁 api/                     # API Layer (Controllers, Routes)
│   │   ├── 📁 controllers/         # Controllers
│   │   ├── 📁 middlewares/         # Express Middlewares
│   │   ├── 📁 routes/              # Route definitions
│   │   └── 📁 validators/          # Input validators
│   │
│   ├── 📁 core/                    # Core/Domain Layer
│   │   ├── 📁 entities/            # Domain entities
│   │   ├── 📁 interfaces/          # Interfaces/Contracts
│   │   └── 📁 types/               # TypeScript types
│   │
│   ├── 📁 services/                # Business Logic Layer
│   │   ├── 📁 auth/                # Authentication service
│   │   ├── 📁 users/               # User service
│   │   └── 📁 orders/              # Order service
│   │
│   ├── 📁 repositories/            # Data Access Layer
│   │   ├── 📁 prisma/              # Prisma repositories
│   │   └── 📁 redis/               # Redis repositories
│   │
│   ├── 📁 infrastructure/          # Infrastructure concerns
│   │   ├── 📁 database/            # DB connections
│   │   ├── 📁 cache/               # Cache setup
│   │   ├── 📁 queue/               # Job queue setup
│   │   └── 📁 storage/             # File/Object storage
│   │
│   ├── 📁 config/                  # Configuration
│   │   ├── 📄 env.ts               # Environment variables
│   │   ├── 📄 database.ts          # Database config
│   │   └── 📄 logger.ts            # Logger config
│   │
│   ├── 📁 utils/                   # Utilities
│   │   ├── 📄 logger.ts            # Logger utility
│   │   ├── 📄 errors.ts            # Error classes
│   │   └── 📄 validators.ts        # Validation helpers
│   │
│   ├── 📁 workers/                 # Background workers
│   │   ├── 📄 email.worker.ts      # Email worker
│   │   └── 📄 notification.worker.ts
│   │
│   └── 📄 app.ts                   # Express app setup
│   └── 📄 server.ts                # Server entry point
│
├── 📁 tests/                       # Tests
│   ├── 📁 unit/                    # Unit tests
│   ├── 📁 integration/             # Integration tests
│   ├── 📁 e2e/                     # E2E tests
│   └── 📁 fixtures/                # Test fixtures
│
├── 📁 docs/                        # Documentation
│   ├── 📁 api/                     # API docs (OpenAPI/Swagger)
│   ├── 📁 architecture/            # Architecture diagrams
│   └── 📁 guides/                  # Additional guides
│
├── 📁 scripts/                     # Utility scripts
│   ├── 📄 setup.sh                 # Setup script
│   ├── 📄 seed.ts                  # Database seeding
│   └── 📄 migrate.ts               # Database migration
│
├── 📁 docker/                      # Docker files
│   ├── 📄 Dockerfile               # Production Dockerfile
│   ├── 📄 Dockerfile.dev           # Development Dockerfile
│   └── 📄 docker-compose.yml       # Docker Compose
│
├── 📁 k8s/                         # Kubernetes manifests
│   ├── 📄 deployment.yaml          # K8s Deployment
│   ├── 📄 service.yaml             # K8s Service
│   └── 📄 ingress.yaml             # K8s Ingress
│
├── 📁 .github/                     # GitHub specific
│   └── 📁 workflows/               # GitHub Actions CI/CD
│       ├── 📄 ci.yml               # CI pipeline
│       └── 📄 cd.yml               # CD pipeline
│
├── 📄 .env.example                 # Environment variables template
├── 📄 .gitignore                   # Git ignore rules
├── 📄 .eslintrc.js                 # ESLint configuration
├── 📄 .prettierrc                  # Prettier configuration
├── 📄 tsconfig.json                # TypeScript configuration
├── 📄 package.json                 # NPM package definition
├── 📄 pnpm-lock.yaml               # PNPM lock file
├── 📄 vitest.config.ts             # Vitest configuration
└── 📄 LICENSE                      # MIT License
```

---

## 💡 วิธีการใช้งานเอกสาร

### 📖 สำหรับผู้เรียนทั่วไป

1. **เริ่มต้น**: อ่าน `README.md` (ไฟล์นี้) เพื่อเข้าใจภาพรวม
2. **วางแผน**: ดู `TUTORIAL.md` เพื่อดูโครงสร้างทั้งหมด
3. **เรียนรู้**: เริ่มจาก `PART1.md` และทำตามทีละ Step
4. **ฝึกฝน**: ทำ Workshop และแบบฝึกหัดท้ายแต่ละ Step
5. **ตรวจสอบ**: ใช้ `CHECKLIST.md` เช็คความเข้าใจ

### 🎓 สำหรับครูผู้สอน/อาจารย์

1. **วางหลักสูตร**: ใช้ `SUMMARY.md` ออกแบบหลักสูตร
2. **จัดสอน**: แบ่งตาม Part (แต่ละ Part = 1-2 สัปดาห์)
3. **มอบหมายงาน**: ใช้แบบฝึกหัดและ Workshop ในแต่ละ Step
4. **ประเมินผล**: ใช้ `CHECKLIST.md` และ Acceptance Criteria

### 💼 สำหรับทีมพัฒนา

1. **Onboarding**: ให้สมาชิกใหม่อ่าน Part ที่เกี่ยวข้องกับงาน
2. **Best Practices**: ใช้เป็นมาตรฐานในการเขียนโค้ด
3. **Code Review**: อ้างอิงหลักการในคู่มือ
4. **Architecture**: ใช้ Diagram และ Architecture patterns

---

## 🤝 การมีส่วนร่วม (Contributing)

เรายินดีรับ Contribution จากทุกคน!

### วิธีการมีส่วนร่วม

1. **Fork** repository นี้
2. **Clone** ไปยังเครื่องของคุณ
3. **สร้าง Branch** ใหม่ (`git checkout -b feature/amazing-feature`)
4. **Commit** การเปลี่ยนแปลง (`git commit -m 'Add amazing feature'`)
5. **Push** ไปยัง Branch (`git push origin feature/amazing-feature`)
6. **สร้าง Pull Request**

### แนวทางการมีส่วนร่วม

- 📝 แก้ไข Typos หรือข้อผิดพลาด
- 📚 เพิ่มตัวอย่างโค้ดเพิ่มเติม
- 🌐 แปลเป็นภาษาอื่นๆ
- 🎨 ปรับปรุง Diagram และภาพประกอบ
- 💡 เสนอแนวทางใหม่ๆ
- 🐛 รายงานข้อผิดพลาด (Issues)

---

## 📞 ติดต่อและสนับสนุน

### 💬 ช่องทางการติดต่อ

- **GitHub Issues**: [สร้าง Issue ใหม่](https://github.com/yourusername/nodejs-express-tutorial/issues)
- **GitHub Discussions**: [เข้าร่วมการสนทนา](https://github.com/yourusername/nodejs-express-tutorial/discussions)
- **Email**: your.email@example.com

### 🙋 ถาม-ตอบ (FAQ)

<details>
<summary><b>ต้องมีพื้นฐานอะไรบ้างก่อนเรียนคอร์สนี้?</b></summary>

- JavaScript พื้นฐาน (ES6+)
- Async/Await และ Promises
- พื้นฐาน HTTP Protocol
- การใช้ Terminal/Command Line

</details>

<details>
<summary><b>ใช้เวลาเรียนนานแค่ไหน?</b></summary>

- **เรียนพื้นฐาน (Part 1-5)**: 3-4 สัปดาห์
- **เรียนขั้นสูง (Part 6-10)**: 3-4 สัปดาห์
- **รวมทั้งหมด**: 6-8 สัปดาห์ (ถ้าเรียน 10-15 ชม./สัปดาห์)

</details>

<details>
<summary><b>ต้องใช้เครื่องที่มีสเปคสูงไหม?</b></summary>

ไม่จำเป็น สเปคพื้นฐาน:
- RAM 8GB+
- Disk 10GB+ ว่าง
- CPU 2+ cores

</details>

<details>
<summary><b>มี Certificate หรือไม่?</b></summary>

ขณะนี้ยังไม่มี แต่คุณสามารถสร้าง Portfolio จากโปรเจคที่ทำตามคอร์สนี้ได้

</details>

---

## 📜 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

### MIT License Summary

```
┌────────────────────────────────────────────────────────┐
│                    MIT License                         │
├────────────────────────────────────────────────────────┤
│                                                        │
│  ✅ Commercial use    ✅ Modification                  │
│  ✅ Distribution      ✅ Private use                   │
│                                                        │
│  ❌ Liability         ❌ Warranty                      │
│                                                        │
│  ℹ️  License and copyright notice required            │
│                                                        │
└────────────────────────────────────────────────────────┘
```

---

## 🌟 Acknowledgments

### 🙏 ขอบคุณ

- **Node.js Community** - สำหรับ runtime ที่ยอดเยี่ยม
- **Express.js Team** - สำหรับ framework ที่เรียบง่ายแต่ทรงพลัง
- **TypeScript Team** - สำหรับ type safety ที่ดีเยี่ยม
- **Open Source Contributors** - สำหรับเครื่องมือและ libraries ต่างๆ

### 📚 แหล่งอ้างอิง

- [Node.js Documentation](https://nodejs.org/docs)
- [Express.js Documentation](https://expressjs.com/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
- [The Twelve-Factor App](https://12factor.net/)

---

## 🎯 Next Steps

พร้อมเริ่มต้นแล้ว? เลือกจุดเริ่มต้นของคุณ:

<table>
<tr>
<td width="33%" align="center">

### 🌱 ผู้เริ่มต้น

[เริ่มจาก Part 1 →](./PART1.md)

*Environment Setup & Project Init*

</td>
<td width="33%" align="center">

### 💼 ระดับกลาง

[ข้ามไป Part 4 →](./PART4.md)

*REST API Fundamentals*

</td>
<td width="33%" align="center">

### 🚀 ขั้นสูง

[ไปที่ Part 8 →](./PART8.md)

*WebSocket & Realtime*

</td>
</tr>
</table>

---

<div align="center">

### 🚀 Ready to Start Your Journey?

**[📖 อ่าน TUTORIAL.md เพื่อเริ่มต้น](./TUTORIAL.md)**

---

Made with ❤️ by the Node.js Community

**Happy Coding! 🎉**

[![Star this repo](https://img.shields.io/github/stars/yourusername/nodejs-express-tutorial?style=social)](https://github.com/yourusername/nodejs-express-tutorial)

</div>
