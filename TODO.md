# 📌 รายการงานที่ต้องทำ (TODO List)

<div align="center">

**Node.js & Express.js Tutorial**
**รายการงานปัจจุบันและแผนการทำงาน**

</div>

---

## 🎯 สถานะปัจจุบัน

```
┌─────────────────────────────────────────────────────────────┐
│                  Project Status Dashboard                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  📅 เริ่มโปรเจค:        2025-11-07                         │
│  🎯 เป้าหมาย:           เรียนรู้ Node.js/Express ครบถ้วน   │
│  ⏱️  เวลาที่ใช้ไป:       0 ชั่วโมง                          │
│  📊 ความคืบหน้า:        0% Complete                        │
│  🚀 Part ปัจจุบัน:      Part 1 - Environment Setup         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📋 วิธีใช้ TODO List นี้

### สัญลักษณ์สถานะ

- 🔲 **TO DO**: ยังไม่เริ่มทำ
- 🔄 **IN PROGRESS**: กำลังทำอยู่
- ✅ **DONE**: เสร็จสมบูรณ์
- ⏸️ **ON HOLD**: หยุดชั่วคราว
- ❌ **CANCELLED**: ยกเลิก
- 🔁 **RECURRING**: ทำซ้ำเป็นระยะ

### ลำดับความสำคัญ

- 🔴 **P0 - Critical**: สำคัญมาก ต้องทำทันที
- 🟠 **P1 - High**: สำคัญ ควรทำเร็ว
- 🟡 **P2 - Medium**: ปานกลาง ทำตามลำดับ
- 🟢 **P3 - Low**: ไม่เร่งด่วน ทำเมื่อมีเวลา
- ⚪ **P4 - Optional**: ไม่บังคับ

---

## 🚀 งานปัจจุบัน (Current Sprint)

### สัปดาห์ที่ 1: Foundation (Week 1)

```
┌─────────────────────────────────────────────────────────────┐
│             Week 1: Setup & TypeScript                      │
│             Target: Part 1-2 Complete                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  เป้าหมาย:                                                  │
│  • ติดตั้งสภาพแวดล้อมการพัฒนา                              │
│  • ตั้งค่า TypeScript และ ESM                               │
│  • สร้างโปรเจคแรก                                           │
│                                                             │
│  เวลาโดยประมาณ: 12-15 ชั่วโมง                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

#### 📅 Day 1-2: Environment Setup

- 🔲 **[P0]** ติดตั้ง Node.js 20+ ด้วย NVM
  - ⏱️ เวลา: 30 นาที
  - 📌 หมายเหตุ: ติดตั้ง LTS version
  - ✅ เกณฑ์ผ่าน: `node --version` แสดง v20.x.x

- 🔲 **[P0]** เลือกและติดตั้ง Package Manager
  - ⏱️ เวลา: 20 นาที
  - 📌 หมายเหตุ: แนะนำ pnpm สำหรับความเร็ว
  - ✅ เกณฑ์ผ่าน: สามารถ install packages ได้

- 🔲 **[P0]** ตั้งค่า Git และ GitHub
  - ⏱️ เวลา: 30 นาที
  - 📌 หมายเหตุ: config user.name และ user.email
  - ✅ เกณฑ์ผ่าน: commit และ push ได้

- 🔲 **[P1]** ติดตั้ง VS Code และ Extensions
  - ⏱️ เวลา: 45 นาที
  - 📌 Extensions จำเป็น: ESLint, Prettier, TypeScript
  - ✅ เกณฑ์ผ่าน: Extensions ทำงานได้

- 🔲 **[P0]** สร้างโปรเจคด้วย npm init
  - ⏱️ เวลา: 30 นาที
  - 📌 หมายเหตุ: ตั้งชื่อโปรเจค และกรอกข้อมูล
  - ✅ เกณฑ์ผ่าน: มี package.json สมบูรณ์

- 🔲 **[P2]** ติดตั้ง Docker (Optional)
  - ⏱️ เวลา: 1 ชั่วโมง
  - 📌 หมายเหตุ: จำเป็นสำหรับ Database
  - ✅ เกณฑ์ผ่าน: `docker --version` ทำงานได้

- 🔲 **[P1]** ตั้งค่า .gitignore และ .editorconfig
  - ⏱️ เวลา: 20 นาที
  - 📌 หมายเหตุ: ใช้ template จาก GitHub
  - ✅ เกณฑ์ผ่าน: node_modules ไม่ถูก commit

- 🔲 **[P0]** สร้างและทดสอบ Hello World
  - ⏱️ เวลา: 30 นาที
  - 📌 หมายเหตุ: ทดสอบ Node.js ทำงานได้
  - ✅ เกณฑ์ผ่าน: แสดง "Hello World" ได้

#### 📅 Day 3-4: TypeScript Configuration

- 🔲 **[P0]** ติดตั้งและตั้งค่า TypeScript
  - ⏱️ เวลา: 45 นาที
  - 📌 หมายเหตุ: สร้าง tsconfig.json
  - ✅ เกณฑ์ผ่าน: TypeScript compile ได้

- 🔲 **[P1]** เข้าใจ tsconfig.json
  - ⏱️ เวลา: 1 ชั่วโมง
  - 📌 หมายเหตุ: อ่าน documentation
  - ✅ เกณฑ์ผ่าน: เข้าใจ options สำคัญๆ

- 🔲 **[P1]** ตั้งค่า Path Aliases
  - ⏱️ เวลา: 30 นาที
  - 📌 หมายเหตุ: @/* และ ~/*
  - ✅ เกณฑ์ผ่าน: import ด้วย @ ได้

- 🔲 **[P0]** แปลงโปรเจคเป็น ES Modules
  - ⏱️ เวลา: 45 นาที
  - 📌 หมายเหตุ: ใช้ import/export
  - ✅ เกณฑ์ผ่าน: ESM ทำงานได้

- 🔲 **[P0]** ติดตั้ง ESLint สำหรับ TypeScript
  - ⏱️ เวลา: 45 นาที
  - 📌 หมายเหตุ: ใช้ recommended rules
  - ✅ เกณฑ์ผ่าน: ESLint check ผ่าน

- 🔲 **[P0]** ติดตั้งและตั้งค่า Prettier
  - ⏱️ เวลา: 30 นาที
  - 📌 หมายเหตุ: ไม่ขัดแย้งกับ ESLint
  - ✅ เกณฑ์ผ่าน: Format code อัตโนมัติได้

- 🔲 **[P1]** ตั้งค่า Husky และ Lint-staged
  - ⏱️ เวลา: 45 นาที
  - 📌 หมายเหตุ: Pre-commit hooks
  - ✅ เกณฑ์ผ่าน: Auto-format ก่อน commit

- 🔲 **[P2]** ตั้งค่า Commitlint
  - ⏱️ เวลา: 30 นาที
  - 📌 หมายเหตุ: Conventional Commits
  - ✅ เกณฑ์ผ่าน: Validate commit messages

---

## 📅 งานสัปดาห์หน้า (Next Sprint)

### สัปดาห์ที่ 2: Express Basics (Week 2)

```
┌─────────────────────────────────────────────────────────────┐
│          Week 2: Express & REST API Basics                  │
│          Target: Part 3-4 Complete                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  เป้าหมาย:                                                  │
│  • ตั้งค่า Express.js และ Middleware                        │
│  • สร้าง REST API พื้นฐาน                                  │
│  • API Documentation                                        │
│                                                             │
│  เวลาโดยประมาณ: 18-20 ชั่วโมง                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

#### Part 3 Tasks (Planned)
- 🔲 สร้าง Express App แรก
- 🔲 เข้าใจ Middleware pipeline
- 🔲 ตั้งค่า Logger (Pino/Winston)
- 🔲 Error Handler Middleware
- 🔲 CORS และ Security Headers
- 🔲 Health Check Endpoints
- 🔲 Graceful Shutdown

#### Part 4 Tasks (Planned)
- 🔲 สร้าง REST API endpoints
- 🔲 Router และ Controller
- 🔲 DTOs และ Validation
- 🔲 Pagination/Filtering/Sorting
- 🔲 API Versioning
- 🔲 Rate Limiting
- 🔲 Swagger Documentation

---

## 🔮 งานในอนาคต (Future Backlog)

### Part 5: Database & ORM (Week 3-4)
- 🔲 ติดตั้ง PostgreSQL ด้วย Docker
- 🔲 ตั้งค่า Prisma หรือ TypeORM
- 🔲 สร้าง Models และ Migrations
- 🔲 Repository Pattern
- 🔲 Transactions
- 🔲 Redis Caching

### Part 6: Authentication (Week 5)
- 🔲 Password Hashing
- 🔲 JWT Implementation
- 🔲 Access & Refresh Tokens
- 🔲 OAuth2/OIDC
- 🔲 RBAC System

### Part 7: Security (Week 6)
- 🔲 Input Validation (Zod)
- 🔲 XSS/CSRF Protection
- 🔲 Security Headers
- 🔲 Rate Limiting Advanced
- 🔲 Secrets Management

### Part 8: WebSocket (Week 7)
- 🔲 Socket.IO Setup
- 🔲 Real-time Messaging
- 🔲 Rooms และ Namespaces
- 🔲 Authentication สำหรับ WebSocket
- 🔲 Scaling ด้วย Redis

### Part 9: Background Jobs (Week 8)
- 🔲 BullMQ Setup
- 🔲 Job Queues
- 🔲 Workers
- 🔲 Retry Mechanism
- 🔲 Cron Jobs

### Part 10: Testing & DevOps (Week 9-10)
- 🔲 Unit Testing
- 🔲 Integration Testing
- 🔲 E2E Testing
- 🔲 CI/CD Pipeline
- 🔲 Docker & Kubernetes
- 🔲 Production Deployment

---

## 🔄 งานประจำ (Recurring Tasks)

### รายวัน (Daily)
- 🔁 **[P2]** ทบทวนสิ่งที่เรียนไปวันนี้
  - ⏱️ เวลา: 15 นาที
  - 📌 สรุปสิ่งที่เรียนรู้

- 🔁 **[P2]** อัพเดท TODO list
  - ⏱️ เวลา: 10 นาที
  - 📌 เช็คงานที่เสร็จและเพิ่มงานใหม่

- 🔁 **[P3]** Commit โค้ดประจำวัน
  - ⏱️ เวลา: 5 นาที
  - 📌 Commit messages ชัดเจน

### รายสัปดาห์ (Weekly)
- 🔁 **[P1]** ทบทวน Part ที่เรียนจบ
  - ⏱️ เวลา: 1 ชั่วโมง
  - 📌 ทำแบบฝึกหัดท้าย Part

- 🔁 **[P2]** วางแผนสัปดาห์หน้า
  - ⏱️ เวลา: 30 นาที
  - 📌 เลือก tasks และกำหนดเวลา

- 🔁 **[P2]** อัพเดท Dependencies
  - ⏱️ เวลา: 20 นาที
  - 📌 `npm update` และ check breaking changes

---

## 📊 สถิติและความคืบหน้า

### ความคืบหน้ารายสัปดาห์

```
Week 1:  [          ] 0% (0/16 tasks)
Week 2:  [          ] 0% (0/14 tasks)
Week 3:  [          ] 0% (0/12 tasks)
Week 4:  [          ] 0% (0/12 tasks)
Week 5:  [          ] 0% (0/10 tasks)
Week 6:  [          ] 0% (0/10 tasks)
Week 7:  [          ] 0% (0/10 tasks)
Week 8:  [          ] 0% (0/10 tasks)
Week 9:  [          ] 0% (0/10 tasks)
Week 10: [          ] 0% (0/10 tasks)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Overall: [          ] 0% (0/104 tasks)
```

### เวลาที่ใช้ไป

```
┌─────────────────────────────────────────────────────────────┐
│                      Time Tracking                          │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Part 1:  [          ] 0 / 6 hours                         │
│  Part 2:  [          ] 0 / 7 hours                         │
│  Part 3:  [          ] 0 / 8 hours                         │
│  Part 4:  [          ] 0 / 11 hours                        │
│  Part 5:  [          ] 0 / 12 hours                        │
│  Part 6:  [          ] 0 / 16 hours                        │
│  Part 7:  [          ] 0 / 13 hours                        │
│  Part 8:  [          ] 0 / 15 hours                        │
│  Part 9:  [          ] 0 / 13 hours                        │
│  Part 10: [          ] 0 / 21 hours                        │
│                                                             │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━   │
│  Total:   [          ] 0 / 122 hours                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🎯 Milestones

### ✨ Milestone 1: Foundation Complete (Week 1-2)
- [ ] Part 1: Environment Setup ✅
- [ ] Part 2: TypeScript Configuration ✅
- [ ] Part 3: Express Basics ✅
- [ ] Part 4: REST API ✅
- **เป้าหมาย**: สร้าง REST API พื้นฐานได้

### 🚀 Milestone 2: Database Integration (Week 3-4)
- [ ] Part 5: Database & ORM ✅
- [ ] เชื่อมต่อ PostgreSQL สำเร็จ
- [ ] CRUD operations ทำงานได้
- **เป้าหมาย**: API มี Database backing

### 🔐 Milestone 3: Security & Auth (Week 5-6)
- [ ] Part 6: Authentication ✅
- [ ] Part 7: Security ✅
- [ ] Login/Register ทำงานได้
- [ ] API ป้องกันด้วย JWT
- **เป้าหมาย**: API ปลอดภัยและมี Auth

### ⚡ Milestone 4: Advanced Features (Week 7-8)
- [ ] Part 8: WebSocket ✅
- [ ] Part 9: Background Jobs ✅
- [ ] Real-time features ทำงานได้
- [ ] Job queue process งานได้
- **เป้าหมาย**: Features ครบถ้วน

### 🏆 Milestone 5: Production Ready (Week 9-10)
- [ ] Part 10: Testing & DevOps ✅
- [ ] Test coverage > 80%
- [ ] CI/CD pipeline ทำงานได้
- [ ] Deploy สำเร็จ
- **เป้าหมาย**: Production deployment

---

## 💡 Tips & Notes

### 📝 บันทึกสำคัญ
```
Date: 2025-11-07
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
เริ่มโปรเจควันนี้ เป้าหมายคือเรียนรู้ Node.js/Express
แบบครบวงจร ตั้งเป้าเสร็จภายใน 10 สัปดาห์
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

(พื้นที่สำหรับบันทึกเพิ่มเติม...)
```

### 🤔 คำถามที่ต้องหาคำตอบ
- [ ] TypeScript vs JavaScript - เมื่อไหร่ควรใช้อะไร?
- [ ] Prisma vs TypeORM - ควรเลือกอันไหน?
- [ ] Session vs JWT - ข้อดีข้อเสียแต่ละแบบ?

### 🐛 ปัญหาที่พบและแก้ไข
```
ยังไม่มีปัญหา (โปรเจคเพิ่งเริ่ม)
```

### 💎 สิ่งที่เรียนรู้ได้
```
(บันทึก lessons learned ที่นี่)
```

---

## 🔗 ทรัพยากรเพิ่มเติม

### 📚 Documentation
- [Node.js Docs](https://nodejs.org/docs)
- [Express.js Guide](https://expressjs.com/en/guide)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)

### 🎥 วิดีโอแนะนำ
- (เพิ่ม links ที่เป็นประโยชน์)

### 📖 บทความที่น่าอ่าน
- (บันทึกบทความที่อ่านแล้วเป็นประโยชน์)

---

## ⚙️ Settings & Preferences

### การแจ้งเตือน (Reminders)
- 📅 ทบทวนสัปดาห์ละครั้ง: วันอาทิตย์
- 📅 Check dependencies: ทุกสัปดาห์
- 📅 Backup code: ทุกวัน (auto via Git)

### เป้าหมายรายวัน
- ⏰ เวลาเรียนรู้: 2-3 ชั่วโมง/วัน
- 📝 Commit: อย่างน้อย 1 commit/วัน
- 📖 อ่าน docs: 30 นาที/วัน

---

<div align="center">

**อัพเดท TODO list นี้เป็นประจำทุกวัน!**

[📖 กลับไป TUTORIAL.md](./TUTORIAL.md) | [✅ ดู CHECKLIST.md](./CHECKLIST.md)

---

**Let's Get Started! 🚀**

</div>
