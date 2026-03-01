# 🏀 Sports Borrowing System
> ระบบยืม-คืนอุปกรณ์กีฬา สำหรับบุคลากรและนักศึกษา

## 📋 ภาพรวมโปรเจกต์

ระบบนี้พัฒนาเพื่อให้บุคลากรและนักศึกษาสามารถยืม-คืนอุปกรณ์กีฬาได้อย่างสะดวก รวดเร็ว และโปร่งใส ผ่านหน้าเว็บที่เรียบง่ายและใช้งานง่าย

### ✨ Features หลัก
- **ระบบ Login** — แยกสิทธิ์ Admin และ User
- **จัดการอุปกรณ์** — เพิ่ม / แก้ไข / ลบ / ดูรายการอุปกรณ์กีฬา (CRUD)
- **ยืม-คืน** — บันทึกการยืม คืนอุปกรณ์ พร้อมตรวจสอบสถานะ
- **รายงาน** — ดูประวัติการยืม-คืน กรองตามวันที่และผู้ยืม
- **แจ้งเตือน** — ใช้ jQuery Confirm ทุก Action สำคัญ

### 🛠 Tech Stack
| Layer | Technology |
|---|---|
| Backend | PHP 8.x + PDO (MySQL) |
| Frontend | Tailwind CSS + jQuery |
| Dialog/Alert | jQuery Confirm |
| AJAX | jQuery AJAX |
| Database | MySQL 8.x |
| Container | Docker + Docker Compose |

---

## 🚀 วิธีรันด้วย Docker

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (v24+)
- Git

### 1. Clone โปรเจกต์
```bash
git clone https://github.com/yourname/sports-borrowing-system.git
cd sports-borrowing-system
```

### 2. ตั้งค่า Environment
```bash
cp .env.example .env
# แก้ไข .env ตามต้องการ (default ใช้งานได้เลย)
```

### 3. รัน Docker Compose
```bash
docker compose up -d
```

### 4. เข้าใช้งาน
| Service | URL |
|---|---|
| Web App | http://localhost:8080 |
| phpMyAdmin | http://localhost:8081 |

### Default Login
| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin1234` |
| User | `user01` | `user1234` |

---

## 🐳 Docker Services

```yaml
# docker-compose.yml overview
services:
  app:      # PHP 8.x + Apache
  db:       # MySQL 8.x
  phpmyadmin:  # phpMyAdmin (dev only)
```

### หยุด / รีสตาร์ท
```bash
docker compose stop       # หยุด
docker compose start      # เริ่มใหม่
docker compose down -v    # ลบทุกอย่างรวม volume
```

### ดู Log
```bash
docker compose logs -f app   # log PHP
docker compose logs -f db    # log MySQL
```

---

## 📁 โครงสร้างโปรเจกต์ (สรุป)
```
sports-borrowing-system/
├── docker/             # Dockerfile, config files
├── src/                # Source code PHP
│   ├── config/         # Database connection
│   ├── modules/        # แต่ละ feature
│   └── public/         # Entry point, assets
├── sql/                # SQL scripts
├── .env.example
├── docker-compose.yml
└── readme.md
```

> ดูรายละเอียดโครงสร้างทั้งหมดใน [architecture.md](./architecture.md)

---

## 📄 License
MIT License — สำหรับการศึกษาและใช้งานภายในองค์กร
