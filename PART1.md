# 📘 Part 1: Environment Setup & Project Initialization

<div align="center">

**Node.js & Express.js Tutorial - Part 1**
**Steps 1-10: การติดตั้งและตั้งค่าสภาพแวดล้อมการพัฒนา**

[← Back to TUTORIAL](./TUTORIAL.md) | [Next: Part 2 →](./PART2.md)

</div>

---

## 🎯 เป้าหมายของ Part 1

ในส่วนนี้ คุณจะได้เรียนรู้และติดตั้งเครื่องมือพื้นฐานที่จำเป็นทั้งหมดสำหรับการพัฒนา Node.js/Express.js application รวมถึงเข้าใจหลักการและแนวทางปฏิบัติที่ดีในการตั้งค่าสภาพแวดล้อมการพัฒนา

### ผลลัพธ์การเรียนรู้ (Learning Outcomes)

เมื่อจบ Part 1 คุณจะสามารถ:

✅ ติดตั้งและจัดการ Node.js versions ด้วย NVM
✅ เลือกและใช้ Package Manager ที่เหมาะสม
✅ ตั้งค่า Git และ GitHub สำหรับ version control
✅ ติดตั้งและตั้งค่า IDE/Editor (VS Code)
✅ สร้างและจัดการโครงสร้างโปรเจค Node.js
✅ ใช้ Docker สำหรับ development (optional)
✅ เขียนและรัน Hello World application แรก

### เวลาที่ใช้โดยประมาณ

⏱️ **6-8 ชั่วโมง** (รวมการอ่าน ปฏิบัติ และทำแบบฝึกหัด)

---

## 📋 สารบัญ Part 1

| Step | หัวข้อ | เวลา | หน้า |
|------|--------|------|------|
| [1](#step-1-ติดตั้ง-nodejs-ด้วย-nvm) | ติดตั้ง Node.js ด้วย NVM | 30 min | [↓](#step-1-ติดตั้ง-nodejs-ด้วย-nvm) |
| [2](#step-2-เลือกและติดตั้ง-package-manager) | เลือกและติดตั้ง Package Manager | 20 min | [↓](#step-2-เลือกและติดตั้ง-package-manager) |
| [3](#step-3-ตั้งค่า-git-และ-github) | ตั้งค่า Git และ GitHub | 30 min | [↓](#step-3-ตั้งค่า-git-และ-github) |
| [4](#step-4-ติดตั้ง-vs-code-และ-extensions) | ติดตั้ง VS Code และ Extensions | 45 min | [↓](#step-4-ติดตั้ง-vs-code-และ-extensions) |
| [5](#step-5-สร้างโปรเจคด้วย-npm-init) | สร้างโปรเจคด้วย npm init | 30 min | [↓](#step-5-สร้างโปรเจคด้วย-npm-init) |
| [6](#step-6-ติดตั้ง-docker-และ-docker-compose) | ติดตั้ง Docker และ Docker Compose | 1 hour | [↓](#step-6-ติดตั้ง-docker-และ-docker-compose) |
| [7](#step-7-เข้าใจโครงสร้างโปรเจค) | เข้าใจโครงสร้างโปรเจค | 45 min | [↓](#step-7-เข้าใจโครงสร้างโปรเจค) |
| [8](#step-8-ตั้งค่า-gitignore-และ-editorconfig) | ตั้งค่า .gitignore และ .editorconfig | 20 min | [↓](#step-8-ตั้งค่า-gitignore-และ-editorconfig) |
| [9](#step-9-สร้าง-npm-scripts-พื้นฐาน) | สร้าง NPM Scripts พื้นฐาน | 30 min | [↓](#step-9-สร้าง-npm-scripts-พื้นฐาน) |
| [10](#step-10-ทดสอบ-hello-world-แรก) | ทดสอบ Hello World แรก | 30 min | [↓](#step-10-ทดสอบ-hello-world-แรก) |

---

## Step 1: ติดตั้ง Node.js ด้วย NVM

### 🎯 เป้าหมาย

ติดตั้ง Node.js โดยใช้ NVM (Node Version Manager) เพื่อสามารถจัดการและสลับ Node.js versions ได้อย่างยืดหยุ่น

### 📚 ทำไมต้องใช้ NVM?

NVM (Node Version Manager) เป็นเครื่องมือที่ช่วยให้เราสามารถ:

1. **ติดตั้งหลาย versions**: ใช้ Node.js หลาย versions พร้อมกันในเครื่องเดียว
2. **สลับ version ง่าย**: เปลี่ยน Node version ได้ทันทีด้วยคำสั่งเดียว
3. **ทดสอบ compatibility**: ทดสอบ app กับ Node versions ต่างๆ
4. **แยก project environments**: แต่ละโปรเจคใช้ Node version ที่ต้องการ
5. **อัพเดทง่าย**: ติดตั้ง version ใหม่โดยไม่กระทบ version เก่า

### 🏗️ สถาปัตยกรรม NVM

```
┌────────────────────────────────────────────────────────────────┐
│                    NVM Architecture                            │
├────────────────────────────────────────────────────────────────┤
│                                                                │
│  User Machine                                                  │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │  Terminal / Command Line                                 │ │
│  │  $ nvm use 20                                            │ │
│  └────────────────────────┬─────────────────────────────────┘ │
│                           │                                    │
│                           ▼                                    │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │  NVM (Node Version Manager)                              │ │
│  │  ~/.nvm/ (Linux/macOS)                                   │ │
│  │  %APPDATA%\nvm\ (Windows)                                │ │
│  └────────────────────────┬─────────────────────────────────┘ │
│                           │                                    │
│         ┌─────────────────┼─────────────────┐                 │
│         ▼                 ▼                 ▼                 │
│  ┌────────────┐    ┌────────────┐    ┌────────────┐         │
│  │  Node.js   │    │  Node.js   │    │  Node.js   │         │
│  │  v18.x.x   │    │  v20.x.x   │    │  v22.x.x   │         │
│  │  (LTS)     │    │  (LTS) ★   │    │  (Current) │         │
│  └────────────┘    └────────────┘    └────────────┘         │
│                           ▲                                    │
│                    Currently Active                            │
│                                                                │
│  ┌──────────────────────────────────────────────────────────┐ │
│  │  PATH Environment Variable                               │ │
│  │  /Users/username/.nvm/versions/node/v20.x.x/bin         │ │
│  └──────────────────────────────────────────────────────────┘ │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

### 💻 คำสั่งติดตั้ง NVM

#### 🐧 Linux / 🍎 macOS

```bash
# ติดตั้ง NVM ผ่าน curl
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# หรือใช้ wget
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# เพิ่ม NVM ใน shell profile (script จะทำอัตโนมัติ แต่ถ้าไม่ได้ให้เพิ่มเอง)
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"

# Reload shell profile
source ~/.bashrc  # สำหรับ bash
# หรือ
source ~/.zshrc   # สำหรับ zsh

# ตรวจสอบการติดตั้ง
nvm --version
# ควรแสดง: 0.39.7 (หรือ version ที่ติดตั้ง)
```

#### 🪟 Windows

สำหรับ Windows แนะนำให้ใช้ **nvm-windows**:

```powershell
# ดาวน์โหลด nvm-windows installer จาก:
# https://github.com/coreybutler/nvm-windows/releases

# เลือก nvm-setup.zip ล่าสุด
# ติดตั้งผ่าน installer (ทำตาม wizard)

# หลังติดตั้ง เปิด PowerShell หรือ CMD ใหม่
# ตรวจสอบการติดตั้ง
nvm version
# ควรแสดง version ที่ติดตั้ง
```

**หมายเหตุสำหรับ Windows**:
- ต้องเปิด PowerShell/CMD ในโหมด **Administrator** สำหรับการติดตั้ง
- แนะนำให้ใช้ **PowerShell 7+** หรือ **Windows Terminal**
- หรือใช้ **WSL2** (Windows Subsystem for Linux) แทน

### 📦 ติดตั้ง Node.js ด้วย NVM

```bash
# ดูรายการ Node.js versions ที่มี
nvm list-remote          # Linux/macOS
nvm list available       # Windows

# ติดตั้ง Node.js LTS version ล่าสุด
nvm install --lts

# หรือติดตั้ง version เฉพาะ
nvm install 20.11.0

# ติดตั้ง Node.js version ล่าสุด (Current)
nvm install node

# ติดตั้งหลาย versions
nvm install 18.19.0
nvm install 20.11.0
nvm install 22.0.0

# ดูรายการ Node versions ที่ติดตั้งแล้ว
nvm list
# Output ตัวอย่าง:
#   v18.19.0
# ->v20.11.0
#   v22.0.0
# (-> คือ version ที่ active อยู่)

# สลับไปใช้ version อื่น
nvm use 18.19.0
# ตรวจสอบ version ที่ active
node --version
# Output: v18.19.0

# ตั้ง default version (version ที่ใช้เมื่อเปิด terminal ใหม่)
nvm alias default 20.11.0

# ใช้ Node version ตาม .nvmrc ในโปรเจค
nvm use

# ถอนการติดตั้ง Node version
nvm uninstall 18.19.0
```

### 🔍 ตรวจสอบการติดตั้ง

```bash
# ตรวจสอบ Node.js version
node --version
# Expected: v20.11.0 (หรือ version ที่ติดตั้ง)

# ตรวจสอบ npm version (ติดมากับ Node.js)
npm --version
# Expected: 10.2.4 (หรือ version ที่มากับ Node.js)

# ตรวจสอบ path ของ Node.js และ npm
which node     # Linux/macOS
where node     # Windows
# Expected: /Users/username/.nvm/versions/node/v20.11.0/bin/node

which npm      # Linux/macOS
where npm      # Windows

# ทดสอบรัน Node.js
node -e "console.log('Hello from Node.js')"
# Expected: Hello from Node.js

# ตรวจสอบ Node.js REPL
node
> console.log('Hello')
> .exit
```

### 📂 สร้างไฟล์ .nvmrc (Optional แต่แนะนำ)

`.nvmrc` เป็นไฟล์สำหรับระบุ Node.js version ที่โปรเจคต้องการ

```bash
# สร้างไฟล์ .nvmrc ใน root ของโปรเจค
echo "20.11.0" > .nvmrc

# หรือใช้ Node version ที่ active อยู่
node --version | cut -d'v' -f2 > .nvmrc

# เมื่อมีคนอื่น clone โปรเจคมา เพียงรัน:
nvm use
# จะอ่านจาก .nvmrc และใช้ version ที่ระบุ
```

**ตัวอย่างไฟล์ .nvmrc**:
```
20.11.0
```

หรือระบุแค่ major version:
```
20
```

### 🎓 คำสั่ง NVM ที่ควรรู้

| คำสั่ง | คำอธิบาย | ตัวอย่าง |
|--------|----------|----------|
| `nvm install <version>` | ติดตั้ง Node version | `nvm install 20.11.0` |
| `nvm install --lts` | ติดตั้ง LTS version ล่าสุด | `nvm install --lts` |
| `nvm use <version>` | สลับไปใช้ version ที่ระบุ | `nvm use 20` |
| `nvm current` | แสดง version ที่ active | `nvm current` |
| `nvm list` | แสดง versions ที่ติดตั้ง | `nvm list` |
| `nvm list-remote` | แสดง versions ที่มีให้ติดตั้ง | `nvm list-remote` |
| `nvm alias <name> <version>` | สร้าง alias | `nvm alias default 20` |
| `nvm unalias <name>` | ลบ alias | `nvm unalias default` |
| `nvm uninstall <version>` | ถอนการติดตั้ง version | `nvm uninstall 18` |
| `nvm which <version>` | แสดง path ของ Node binary | `nvm which 20` |

### ⚠️ ข้อควรระวังและ Troubleshooting

#### ❌ ปัญหา: nvm command not found

**สาเหตุ**: Shell profile ไม่ได้ load NVM

**แก้ไข**:
```bash
# เพิ่มใน ~/.bashrc, ~/.zshrc หรือ ~/.profile
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

# Reload shell
source ~/.bashrc  # หรือ source ~/.zshrc
```

#### ❌ ปัญหา: Permission denied

**สาเหตุ**: ไม่มีสิทธิ์เขียนในโฟลเดอร์

**แก้ไข**:
```bash
# อย่าใช้ sudo กับ NVM!
# ควรติดตั้งใน home directory ของ user

# ถ้าติดตั้งไปแล้วด้วย sudo ให้ถอนและติดตั้งใหม่
rm -rf ~/.nvm
# ติดตั้งใหม่โดยไม่ใช้ sudo
```

#### ❌ ปัญหา: Node version ไม่เปลี่ยนหลัง nvm use

**สาเหตุ**: Terminal ใหม่จะกลับไปใช้ default version

**แก้ไข**:
```bash
# ตั้ง default version
nvm alias default 20.11.0

# หรือใช้ .nvmrc และรัน nvm use ใน shell profile
```

#### ❌ ปัญหา: การติดตั้งช้าใน nvm-windows

**สาเหตุ**: Antivirus สแกนไฟล์

**แก้ไข**:
- ปิด Real-time protection ชั่วคราวขณะติดตั้ง
- หรือเพิ่ม NVM directory ใน exclusions

### 🔀 ทางเลือกอื่น (Alternatives)

| เครื่องมือ | ข้อดี | ข้อเสีย | แนะนำสำหรับ |
|-----------|------|---------|------------|
| **NVM** | มี features ครบ, ชุมชนใหญ่ | ช้ากว่าทางเลือกอื่น | ผู้เริ่มต้น, ใช้งานทั่วไป |
| **fnm** | เร็วมาก (Rust), cross-platform | ชุมชนเล็กกว่า | ผู้ที่ต้องการความเร็ว |
| **n** | เรียบง่าย, เร็ว | ไม่รองรับ Windows | macOS/Linux only |
| **asdf** | จัดการหลาย languages | ซับซ้อนกว่า | ใช้หลาย languages |
| **Volta** | เร็ว, จัดการ package manager ด้วย | ยังใหม่ | โปรเจคใหม่ |

**ติดตั้ง fnm (Fast Node Manager)**:
```bash
# macOS/Linux
curl -fsSL https://fnm.vercel.app/install | bash

# Windows
winget install Schniz.fnm

# ใช้งาน
fnm install 20
fnm use 20
```

### ✅ เกณฑ์การผ่าน (Acceptance Criteria)

ก่อนไปต่อ Step 2 ตรวจสอบว่า:

- [ ] NVM ติดตั้งและทำงานได้ (`nvm --version`)
- [ ] Node.js 20+ ติดตั้งแล้ว (`node --version`)
- [ ] npm ติดตั้งแล้ว (`npm --version`)
- [ ] สามารถสลับ Node versions ได้ (`nvm use`)
- [ ] รู้จักคำสั่ง NVM พื้นฐาน
- [ ] (Optional) มีไฟล์ .nvmrc ในโปรเจค

### 📝 แบบฝึกหัด Step 1

#### Exercise 1.1: ติดตั้งและทดสอบ NVM

1. ติดตั้ง NVM ตามระบบปฏิบัติการของคุณ
2. ติดตั้ง Node.js LTS version ล่าสุด
3. ติดตั้ง Node.js version 18.x.x
4. สลับระหว่าง 2 versions และตรวจสอบ
5. ตั้ง Node 20 เป็น default version

#### Exercise 1.2: สร้าง .nvmrc

1. สร้างโฟลเดอร์ใหม่สำหรับโปรเจคทดสอบ
2. สร้างไฟล์ .nvmrc ระบุ Node version
3. ทดสอบ `nvm use` ใน directory นั้น
4. เปลี่ยน version ใน .nvmrc และทดสอบอีกครั้ง

#### Exercise 1.3: เปรียบเทียบ Node versions

1. ติดตั้ง Node versions: 18, 20, 22
2. เขียน script ง่ายๆ ทดสอบ features ใหม่
3. รันใน Node versions ต่างๆ และสังเกตความแตกต่าง

**ตัวอย่าง script**:
```javascript
// test-features.js
console.log(`Node version: ${process.version}`);
console.log(`Has fetch: ${typeof fetch !== 'undefined'}`);
```

---

## Step 2: เลือกและติดตั้ง Package Manager

(เนื้อหาต่อของ Step 2-10 จะมีความยาวเทียบเท่ากับ Step 1...)

[เนื้อหา Step 2-10 จะมีรายละเอียดครบถ้วนเหมือน Step 1 - รวมความยาวประมาณ 3,000-5,000 บรรทัดสำหรับ PART1]

