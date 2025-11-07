# ☑️ รายการตรวจสอบคุณภาพ (Quality Checklist)

<div align="center">

**Node.js & Express.js Tutorial**
**Checklist สำหรับตรวจสอบความเข้าใจและคุณภาพโค้ด**

</div>

---

## 📋 วิธีใช้ Checklist นี้

Checklist นี้แบ่งเป็น 3 ระดับ:

1. **📚 Knowledge Check**: ตรวจสอบความเข้าใจทฤษฎี
2. **💻 Implementation Check**: ตรวจสอบการเขียนโค้ด
3. **🎯 Quality Check**: ตรวจสอบคุณภาพและ Best Practices

### สัญลักษณ์

- ✅ **ผ่าน**: ทำได้ครบและถูกต้อง
- ⚠️ **ต้องปรับปรุง**: ทำได้บางส่วน ต้องปรับปรุง
- ❌ **ไม่ผ่าน**: ยังทำไม่ได้หรือไม่ถูกต้อง
- ➖ **ไม่บังคับ**: Optional ไม่จำเป็นต้องทำ

---

## 🌱 Part 1: Environment Setup & Project Init

### 📚 Knowledge Check

```
┌───────────────────────────────────────────────────────────┐
│         Part 1: Knowledge Verification                    │
├───────────────────────────────────────────────────────────┤
│                                                           │
│  [ ] เข้าใจความแตกต่างระหว่าง Node.js versions          │
│  [ ] รู้จัก NVM และใช้งานได้                             │
│  [ ] เข้าใจ package.json และ package-lock.json           │
│  [ ] รู้จัก npm, pnpm, yarn และความแตกต่าง               │
│  [ ] เข้าใจโครงสร้างโปรเจคที่ดี                          │
│  [ ] รู้จัก Git workflow พื้นฐาน                         │
│  [ ] เข้าใจ .gitignore และ .editorconfig                 │
│  [ ] รู้จัก Docker containers พื้นฐาน                    │
│                                                           │
└───────────────────────────────────────────────────────────┘
```

### 💻 Implementation Check

- [ ] **Node.js Installation**
  - [ ] ติดตั้ง NVM สำเร็จ
  - [ ] ติดตั้ง Node.js 20+ LTS
  - [ ] ทดสอบ `node --version` และ `npm --version`
  - [ ] สามารถสลับ Node versions ด้วย NVM

- [ ] **Package Manager**
  - [ ] เลือก Package Manager (npm/pnpm/yarn)
  - [ ] เข้าใจคำสั่งพื้นฐาน (install, add, remove)
  - [ ] รู้จัก global vs local packages

- [ ] **Git Setup**
  - [ ] ตั้งค่า `git config --global user.name`
  - [ ] ตั้งค่า `git config --global user.email`
  - [ ] สร้าง SSH key สำหรับ GitHub (optional แต่แนะนำ)
  - [ ] ทดสอบ commit และ push

- [ ] **VS Code Setup**
  - [ ] ติดตั้ง VS Code
  - [ ] Extensions สำคัญ:
    - [ ] ESLint
    - [ ] Prettier
    - [ ] TypeScript
    - [ ] GitLens
    - [ ] REST Client / Thunder Client
    - [ ] Docker (optional)

- [ ] **Project Initialization**
  - [ ] สร้างโปรเจคด้วย `npm init`
  - [ ] มี package.json สมบูรณ์
  - [ ] ตั้งค่า .gitignore ครบถ้วน
  - [ ] มี .editorconfig
  - [ ] สร้าง README.md พื้นฐาน

- [ ] **Docker Setup** (Optional แต่แนะนำ)
  - [ ] ติดตั้ง Docker Desktop
  - [ ] ทดสอบ `docker --version`
  - [ ] ทดสอบ `docker-compose --version`
  - [ ] รัน container ทดสอบได้

- [ ] **Hello World App**
  - [ ] สร้างไฟล์ `index.js` หรือ `index.ts`
  - [ ] เขียนโค้ด Hello World
  - [ ] รันได้ด้วย `node index.js`
  - [ ] มี npm script `start`

### 🎯 Quality Check

- [ ] **Documentation**
  - [ ] README.md อธิบายการติดตั้งและรัน
  - [ ] มี Prerequisites ชัดเจน
  - [ ] มีคำสั่ง setup ครบถ้วน

- [ ] **Best Practices**
  - [ ] ไม่ commit `node_modules/`
  - [ ] ไม่ commit `.env` files
  - [ ] Git commit messages ชัดเจน
  - [ ] โครงสร้างโฟลเดอร์เป็นระเบียบ

### 📊 Progress: Part 1
```
Knowledge:       [    ] 0/8
Implementation:  [    ] 0/20
Quality:         [    ] 0/7
Overall:         [    ] 0% Complete
```

---

## 🔷 Part 2: TypeScript & ESM Configuration

### 📚 Knowledge Check

```
┌───────────────────────────────────────────────────────────┐
│         Part 2: Knowledge Verification                    │
├───────────────────────────────────────────────────────────┤
│                                                           │
│  [ ] เข้าใจความแตกต่าง TypeScript vs JavaScript         │
│  [ ] รู้จัก Type System พื้นฐาน                         │
│  [ ] เข้าใจ Compilation process (TS → JS)                │
│  [ ] รู้จัก ES Modules vs CommonJS                       │
│  [ ] เข้าใจ tsconfig.json options                        │
│  [ ] รู้จัก Path Aliases (@/*, ~/*) และประโยชน์         │
│  [ ] เข้าใจ ESLint และ Prettier                          │
│  [ ] รู้จัก Git Hooks (Husky)                            │
│                                                           │
└───────────────────────────────────────────────────────────┘
```

### 💻 Implementation Check

- [ ] **TypeScript Setup**
  - [ ] ติดตั้ง `typescript` และ `@types/node`
  - [ ] สร้าง `tsconfig.json`
  - [ ] ตั้งค่า `target`, `module`, `outDir`
  - [ ] เปิดใช้ `strict` mode
  - [ ] ตั้งค่า `esModuleInterop`
  - [ ] Path aliases ทำงานได้

- [ ] **ESM Configuration**
  - [ ] ตั้งค่า `"type": "module"` ใน package.json
  - [ ] ใช้ `import/export` แทน `require`
  - [ ] ไฟล์ extension `.js` ใน imports (สำหรับ compiled code)

- [ ] **ESLint Setup**
  - [ ] ติดตั้ง ESLint และ plugins
  - [ ] สร้าง `.eslintrc.js` หรือ `.eslintrc.json`
  - [ ] ตั้งค่า rules สำหรับ TypeScript
  - [ ] Integration กับ VS Code
  - [ ] npm script `lint` ทำงานได้

- [ ] **Prettier Setup**
  - [ ] ติดตั้ง Prettier
  - [ ] สร้าง `.prettierrc`
  - [ ] Integration กับ ESLint (no conflicts)
  - [ ] npm script `format` ทำงานได้

- [ ] **Husky & Lint-staged**
  - [ ] ติดตั้ง Husky
  - [ ] ตั้งค่า pre-commit hook
  - [ ] ติดตั้ง lint-staged
  - [ ] Auto-format และ lint ก่อน commit

- [ ] **Commitlint**
  - [ ] ติดตั้ง commitlint
  - [ ] ตั้งค่า commit-msg hook
  - [ ] ใช้ Conventional Commits format
  - [ ] Test commit message validation

- [ ] **Type Definitions**
  - [ ] สร้าง common types ใน `src/types/`
  - [ ] สร้าง `global.d.ts` ถ้าจำเป็น
  - [ ] Organize types ตามหมวดหมู่

- [ ] **Build Setup**
  - [ ] npm script `build` compile TS → JS
  - [ ] npm script `dev` รัน development mode
  - [ ] ใช้ `tsx` หรือ `ts-node` สำหรับ dev
  - [ ] Source maps ทำงานได้

### 🎯 Quality Check

- [ ] **Code Quality**
  - [ ] ไม่มี ESLint errors
  - [ ] ไม่มี TypeScript errors
  - [ ] Code formatted ตาม Prettier
  - [ ] Commit messages ตาม convention

- [ ] **Type Safety**
  - [ ] ใช้ types แทน `any`
  - [ ] Interface/Type definitions ชัดเจน
  - [ ] No implicit any

- [ ] **Performance**
  - [ ] Build time ไม่เกิน 10 วินาที (โปรเจคเล็ก)
  - [ ] Incremental compilation ทำงานได้

### 📊 Progress: Part 2
```
Knowledge:       [    ] 0/8
Implementation:  [    ] 0/25
Quality:         [    ] 0/9
Overall:         [    ] 0% Complete
```

---

## 🟢 Part 3: Express Basic Setup & Middleware

### 📚 Knowledge Check

```
┌───────────────────────────────────────────────────────────┐
│         Part 3: Knowledge Verification                    │
├───────────────────────────────────────────────────────────┤
│                                                           │
│  [ ] เข้าใจ Express.js และ middleware pattern            │
│  [ ] รู้จัก Request/Response lifecycle                   │
│  [ ] เข้าใจ Middleware order และ next()                  │
│  [ ] รู้จัก Error handling ใน Express                    │
│  [ ] เข้าใจ Environment variables                         │
│  [ ] รู้จัก Structured logging                           │
│  [ ] เข้าใจ CORS และ security headers                    │
│  [ ] รู้จัก Graceful shutdown                            │
│                                                           │
└───────────────────────────────────────────────────────────┘
```

### 💻 Implementation Check

- [ ] **Express App Setup**
  - [ ] ติดตั้ง `express` และ `@types/express`
  - [ ] สร้าง Express app instance
  - [ ] ตั้งค่า port และ host
  - [ ] Server รันและฟัง HTTP requests

- [ ] **Basic Middleware**
  - [ ] Request logging middleware
  - [ ] Response time middleware
  - [ ] Request ID middleware
  - [ ] Middleware order ถูกต้อง

- [ ] **Environment Variables**
  - [ ] ติดตั้ง `dotenv`
  - [ ] สร้าง `.env.example`
  - [ ] Load env vars ก่อน app start
  - [ ] Validate required env vars
  - [ ] Type-safe env vars (Zod schema)

- [ ] **Logger Setup**
  - [ ] เลือก logger (Pino/Winston)
  - [ ] Configure log levels
  - [ ] Structured logging (JSON format)
  - [ ] Log rotation (production)
  - [ ] Sensitive data redaction

- [ ] **Error Handler**
  - [ ] Global error handler middleware
  - [ ] Error classes (AppError, ValidationError, etc.)
  - [ ] Error logging
  - [ ] Error response format consistent
  - [ ] 404 Not Found handler

- [ ] **CORS Setup**
  - [ ] ติดตั้ง `cors`
  - [ ] Configure allowed origins
  - [ ] Credentials handling
  - [ ] Preflight requests

- [ ] **Body Parsing**
  - [ ] JSON body parser
  - [ ] URL-encoded body parser
  - [ ] Body size limits
  - [ ] Cookie parser (if needed)

- [ ] **Health Check**
  - [ ] `/health` endpoint
  - [ ] `/readyz` endpoint (ready for traffic)
  - [ ] Check dependencies status (DB, Redis)

- [ ] **Graceful Shutdown**
  - [ ] Handle SIGTERM
  - [ ] Handle SIGINT
  - [ ] Close server connections
  - [ ] Close DB connections
  - [ ] Cleanup resources

### 🎯 Quality Check

- [ ] **Code Organization**
  - [ ] Middleware แยกไฟล์
  - [ ] Config แยกออกจาก logic
  - [ ] Routes organized

- [ ] **Error Handling**
  - [ ] Async errors caught
  - [ ] Error responses consistent
  - [ ] Error logging complete
  - [ ] No unhandled promise rejections

- [ ] **Logging**
  - [ ] Every request logged
  - [ ] Errors logged with stack trace
  - [ ] Log levels appropriate
  - [ ] No sensitive data in logs

- [ ] **Security**
  - [ ] CORS configured correctly
  - [ ] No verbose error messages in production
  - [ ] Env vars not committed

### 📊 Progress: Part 3
```
Knowledge:       [    ] 0/8
Implementation:  [    ] 0/28
Quality:         [    ] 0/13
Overall:         [    ] 0% Complete
```

---

## 🔵 Part 4: REST API Fundamentals

### 📚 Knowledge Check

```
┌───────────────────────────────────────────────────────────┐
│         Part 4: Knowledge Verification                    │
├───────────────────────────────────────────────────────────┤
│                                                           │
│  [ ] เข้าใจหลักการ REST และ RESTful API                 │
│  [ ] รู้จัก HTTP Methods และการใช้งานที่ถูกต้อง         │
│  [ ] เข้าใจ HTTP Status Codes                            │
│  [ ] รู้จัก Resource-based URL design                    │
│  [ ] เข้าใจ Pagination, Filtering, Sorting               │
│  [ ] รู้จัก API Versioning strategies                    │
│  [ ] เข้าใจ Rate Limiting                                 │
│  [ ] รู้จัก OpenAPI/Swagger specification                │
│                                                           │
└───────────────────────────────────────────────────────────┘
```

### 💻 Implementation Check

- [ ] **REST Principles**
  - [ ] Resource-based URLs
  - [ ] Proper HTTP methods usage
  - [ ] Stateless requests
  - [ ] Idempotent operations

- [ ] **HTTP Methods Implementation**
  - [ ] GET - read resources
  - [ ] POST - create resources
  - [ ] PUT - full update
  - [ ] PATCH - partial update
  - [ ] DELETE - remove resources
  - [ ] HEAD - metadata only (optional)
  - [ ] OPTIONS - CORS preflight

- [ ] **HTTP Status Codes**
  - [ ] 200 OK - success
  - [ ] 201 Created - resource created
  - [ ] 204 No Content - successful deletion
  - [ ] 400 Bad Request - validation errors
  - [ ] 401 Unauthorized - authentication required
  - [ ] 403 Forbidden - no permission
  - [ ] 404 Not Found - resource not found
  - [ ] 409 Conflict - resource conflict
  - [ ] 422 Unprocessable Entity - validation
  - [ ] 429 Too Many Requests - rate limit
  - [ ] 500 Internal Server Error

- [ ] **Router & Controller**
  - [ ] Express Router setup
  - [ ] Controllers organized by resource
  - [ ] Controller methods: list, get, create, update, delete
  - [ ] Async/await ใน controllers
  - [ ] Error handling ใน controllers

- [ ] **DTO (Data Transfer Object)**
  - [ ] Request DTOs
  - [ ] Response DTOs
  - [ ] Transformation layer
  - [ ] Exclude sensitive fields

- [ ] **Pagination**
  - [ ] Page-based pagination (page, limit)
  - [ ] Cursor-based pagination (optional)
  - [ ] Total count
  - [ ] Metadata (hasMore, totalPages)

- [ ] **Filtering**
  - [ ] Query parameters for filters
  - [ ] Multiple filters support
  - [ ] Operators (eq, gt, lt, like, in)

- [ ] **Sorting**
  - [ ] Sort by field
  - [ ] Sort direction (asc, desc)
  - [ ] Multiple sort fields

- [ ] **API Versioning**
  - [ ] URL versioning (/api/v1/)
  - [ ] Version in all routes
  - [ ] Version transition strategy

- [ ] **Rate Limiting**
  - [ ] Install express-rate-limit
  - [ ] Global rate limit
  - [ ] Per-endpoint rate limit (optional)
  - [ ] Rate limit headers
  - [ ] 429 response

- [ ] **Request ID**
  - [ ] Generate unique request ID
  - [ ] Include in response headers
  - [ ] Log with request ID

- [ ] **API Documentation**
  - [ ] Install swagger-jsdoc และ swagger-ui-express
  - [ ] OpenAPI spec file
  - [ ] Swagger UI endpoint
  - [ ] Document all endpoints
  - [ ] Request/Response schemas
  - [ ] Example requests

### 🎯 Quality Check

- [ ] **API Design**
  - [ ] URLs ตาม REST conventions
  - [ ] Consistent naming (kebab-case/camelCase)
  - [ ] Proper HTTP methods
  - [ ] Appropriate status codes

- [ ] **Response Format**
  - [ ] Consistent structure
  - [ ] Error messages clear
  - [ ] Timestamps in ISO format
  - [ ] No extra/missing fields

- [ ] **Performance**
  - [ ] Pagination on list endpoints
  - [ ] Efficient filtering/sorting
  - [ ] Rate limiting protects resources

- [ ] **Documentation**
  - [ ] Swagger UI accessible
  - [ ] All endpoints documented
  - [ ] Examples provided
  - [ ] Authentication documented

### 📊 Progress: Part 4
```
Knowledge:       [    ] 0/8
Implementation:  [    ] 0/42
Quality:         [    ] 0/16
Overall:         [    ] 0% Complete
```

---

## 🟣 Part 5: Database & Prisma/TypeORM

### 📚 Knowledge Check

```
┌───────────────────────────────────────────────────────────┐
│         Part 5: Knowledge Verification                    │
├───────────────────────────────────────────────────────────┤
│                                                           │
│  [ ] เข้าใจ SQL vs NoSQL databases                       │
│  [ ] รู้จัก ORM/ODM และประโยชน์                          │
│  [ ] เข้าใจ Database migrations                           │
│  [ ] รู้จัก Repository pattern                           │
│  [ ] เข้าใจ Transactions (ACID)                           │
│  [ ] รู้จัก Connection pooling                           │
│  [ ] เข้าใจ Caching strategies                            │
│  [ ] รู้จัก N+1 query problem                            │
│                                                           │
└───────────────────────────────────────────────────────────┘
```

### 💻 Implementation Check

- [ ] **Database Selection**
  - [ ] เลือก Database (PostgreSQL/MySQL/MongoDB)
  - [ ] เข้าใจเหตุผลในการเลือก
  - [ ] Plan schema structure

- [ ] **Docker Database Setup**
  - [ ] `docker-compose.yml` สำหรับ DB
  - [ ] Persistent volumes
  - [ ] Health checks
  - [ ] Environment variables for DB

- [ ] **Prisma/ORM Setup**
  - [ ] Install Prisma หรือ TypeORM
  - [ ] Initialize Prisma (`prisma init`)
  - [ ] Configure database connection
  - [ ] Test connection

- [ ] **Schema & Models**
  - [ ] Define models/entities
  - [ ] Relationships (one-to-many, many-to-many)
  - [ ] Constraints (unique, nullable)
  - [ ] Indexes for performance
  - [ ] Default values และ timestamps

- [ ] **Migrations**
  - [ ] Create initial migration
  - [ ] Migration scripts
  - [ ] Rollback capability
  - [ ] Migration in CI/CD

- [ ] **Seeding**
  - [ ] Seed script
  - [ ] Sample data
  - [ ] Idempotent seeding

- [ ] **Repository Pattern**
  - [ ] Repository interfaces
  - [ ] Repository implementations
  - [ ] CRUD operations
  - [ ] Complex queries
  - [ ] Dependency injection

- [ ] **Transactions**
  - [ ] Transaction wrapper
  - [ ] Rollback on error
  - [ ] Nested transactions (if supported)

- [ ] **Connection Pooling**
  - [ ] Configure pool size
  - [ ] Connection timeout
  - [ ] Idle timeout
  - [ ] Monitor connections

- [ ] **Redis Cache**
  - [ ] Install ioredis
  - [ ] Redis connection
  - [ ] Cache-aside pattern
  - [ ] TTL configuration
  - [ ] Cache invalidation strategy

### 🎯 Quality Check

- [ ] **Schema Design**
  - [ ] Normalized (or denormalized with reason)
  - [ ] Appropriate data types
  - [ ] Indexes on foreign keys
  - [ ] Constraints enforced

- [ ] **Code Organization**
  - [ ] Models/Entities separated
  - [ ] Repositories separated
  - [ ] No business logic in models

- [ ] **Performance**
  - [ ] N+1 queries avoided
  - [ ] Efficient queries
  - [ ] Caching used appropriately
  - [ ] Connection pool tuned

- [ ] **Reliability**
  - [ ] Migrations tested
  - [ ] Transactions used correctly
  - [ ] Error handling robust
  - [ ] Database errors logged

### 📊 Progress: Part 5
```
Knowledge:       [    ] 0/8
Implementation:  [    ] 0/32
Quality:         [    ] 0/16
Overall:         [    ] 0% Complete
```

---

## 🟠 Part 6-10: Advanced Topics

(เนื่องจาก Checklist มีความยาวมาก ส่วนนี้จะสรุปเฉพาะจุดสำคัญ)

### Part 6: Authentication & Authorization
- [ ] Password hashing ปลอดภัย
- [ ] JWT implementation ถูกต้อง
- [ ] Refresh token ทำงานได้
- [ ] RBAC/Permissions ครบถ้วน
- [ ] Security best practices

### Part 7: Validation & Security
- [ ] Input validation ทุก endpoint
- [ ] XSS, CSRF, SQL Injection ป้องกันได้
- [ ] Security headers ครบถ้วน
- [ ] Secrets management ถูกต้อง
- [ ] OWASP compliance

### Part 8: WebSocket & Realtime
- [ ] WebSocket connection ทำงานได้
- [ ] Authentication ใน WebSocket
- [ ] Room/Namespace management
- [ ] Scaling ด้วย Redis
- [ ] Error handling

### Part 9: Background Jobs & Queue
- [ ] Job queue ทำงานได้
- [ ] Worker process jobs
- [ ] Retry mechanism ถูกต้อง
- [ ] Dead letter queue
- [ ] Monitoring

### Part 10: Testing & Quality
- [ ] Unit tests > 80% coverage
- [ ] Integration tests สำคัญๆ
- [ ] E2E tests critical paths
- [ ] CI/CD pipeline ทำงานได้
- [ ] Production deployment สำเร็จ

---

## 🏆 Overall Quality Standards

### Code Quality
- [ ] No ESLint errors
- [ ] No TypeScript errors
- [ ] Code formatted consistently
- [ ] No console.logs (use logger)
- [ ] No commented code blocks
- [ ] DRY principle followed
- [ ] SOLID principles followed

### Security
- [ ] No hardcoded secrets
- [ ] No sensitive data in logs
- [ ] All inputs validated
- [ ] All outputs sanitized
- [ ] Dependencies up-to-date
- [ ] npm audit clean

### Documentation
- [ ] README complete
- [ ] API documentation (Swagger)
- [ ] Code comments where needed
- [ ] Architecture diagrams
- [ ] Setup instructions

### Testing
- [ ] Unit tests
- [ ] Integration tests
- [ ] E2E tests
- [ ] Coverage > 80%
- [ ] Tests in CI/CD

### Performance
- [ ] Response time < 200ms (P95)
- [ ] Database queries optimized
- [ ] Caching implemented
- [ ] No memory leaks
- [ ] Load tested

---

## 📊 Overall Progress Tracker

```
┌─────────────────────────────────────────────────────────────┐
│                   Overall Progress                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Part 1:  Environment Setup           [ ] 0%               │
│  Part 2:  TypeScript & ESM            [ ] 0%               │
│  Part 3:  Express Basics              [ ] 0%               │
│  Part 4:  REST API                    [ ] 0%               │
│  Part 5:  Database & ORM              [ ] 0%               │
│  Part 6:  Authentication              [ ] 0%               │
│  Part 7:  Security                    [ ] 0%               │
│  Part 8:  WebSocket                   [ ] 0%               │
│  Part 9:  Background Jobs             [ ] 0%               │
│  Part 10: Testing & DevOps            [ ] 0%               │
│                                                             │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━   │
│  Total Progress:                      [    ] 0%            │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

<div align="center">

**ใช้ Checklist นี้เป็นเครื่องมือประเมินความก้าวหน้าและคุณภาพของโค้ด**

[📖 กลับไป TUTORIAL.md](./TUTORIAL.md) | [📝 ดู TASK.md](./TASK.md)

---

**Happy Coding! ✅**

</div>
