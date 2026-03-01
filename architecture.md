# 🏗️ Architecture — Sports Borrowing System

## 1. Database Design

### ERD Overview
```
users ──< borrowings >── equipment
  │                         │
  │                    equipment_categories
  └── (role: admin/user)
```

---

### SQL — สร้างตาราง

```sql
-- ============================================================
-- Sports Borrowing System — Database Schema
-- Engine: MySQL 8.x | Charset: utf8mb4
-- ============================================================

CREATE DATABASE IF NOT EXISTS sports_borrow_db
  CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

USE sports_borrow_db;

-- --------------------------------------------------------
-- 1. users — ผู้ใช้งานระบบ
-- --------------------------------------------------------
CREATE TABLE users (
    user_id     INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    username    VARCHAR(50)  NOT NULL UNIQUE,
    password    VARCHAR(255) NOT NULL COMMENT 'bcrypt hashed',
    full_name   VARCHAR(100) NOT NULL,
    role        ENUM('admin', 'user') NOT NULL DEFAULT 'user',
    is_active   TINYINT(1) NOT NULL DEFAULT 1,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB;

-- --------------------------------------------------------
-- 2. equipment_categories — หมวดหมู่อุปกรณ์
-- --------------------------------------------------------
CREATE TABLE equipment_categories (
    cat_id      INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    cat_name    VARCHAR(100) NOT NULL UNIQUE,
    description TEXT,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB;

-- --------------------------------------------------------
-- 3. equipment — อุปกรณ์กีฬา
-- --------------------------------------------------------
CREATE TABLE equipment (
    eq_id       INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    cat_id      INT UNSIGNED NOT NULL,
    eq_code     VARCHAR(30)  NOT NULL UNIQUE COMMENT 'รหัสอุปกรณ์ เช่น BKB-001',
    eq_name     VARCHAR(150) NOT NULL,
    total_qty   INT UNSIGNED NOT NULL DEFAULT 1 COMMENT 'จำนวนทั้งหมด',
    avail_qty   INT UNSIGNED NOT NULL DEFAULT 1 COMMENT 'จำนวนคงเหลือ',
    condition_status ENUM('good','fair','damaged') NOT NULL DEFAULT 'good',
    image_path  VARCHAR(255),
    note        TEXT,
    is_active   TINYINT(1) NOT NULL DEFAULT 1,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (cat_id) REFERENCES equipment_categories(cat_id)
) ENGINE=InnoDB;

-- --------------------------------------------------------
-- 4. borrowings — รายการยืม-คืน
-- --------------------------------------------------------
CREATE TABLE borrowings (
    borrow_id       INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    user_id         INT UNSIGNED NOT NULL,
    eq_id           INT UNSIGNED NOT NULL,
    qty_borrowed    INT UNSIGNED NOT NULL DEFAULT 1,
    borrow_date     DATE NOT NULL,
    due_date        DATE NOT NULL,
    return_date     DATE,
    status          ENUM('pending','borrowed','returned','overdue') NOT NULL DEFAULT 'pending',
    approved_by     INT UNSIGNED COMMENT 'user_id ของ admin ที่อนุมัติ',
    borrow_note     TEXT,
    return_note     TEXT,
    created_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at      TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id)     REFERENCES users(user_id),
    FOREIGN KEY (eq_id)       REFERENCES equipment(eq_id),
    FOREIGN KEY (approved_by) REFERENCES users(user_id)
) ENGINE=InnoDB;

-- --------------------------------------------------------
-- Seed Data — ข้อมูลตั้งต้น
-- --------------------------------------------------------
INSERT INTO users (username, password, full_name, role) VALUES
  ('admin', '$2y$12$PLACEHOLDER_HASH_ADMIN', 'ผู้ดูแลระบบ', 'admin'),
  ('user01', '$2y$12$PLACEHOLDER_HASH_USER1', 'นักศึกษา ทดสอบ', 'user');

INSERT INTO equipment_categories (cat_name) VALUES
  ('บาสเกตบอล'), ('ฟุตบอล'), ('แบดมินตัน'), ('วอลเลย์บอล'), ('อุปกรณ์กีฬาทั่วไป');

INSERT INTO equipment (cat_id, eq_code, eq_name, total_qty, avail_qty) VALUES
  (1, 'BKB-001', 'ลูกบาสเกตบอล Molten', 5, 5),
  (2, 'FTB-001', 'ลูกฟุตบอล Nike', 10, 10),
  (3, 'BDM-001', 'ไม้แบดมินตัน Yonex', 8, 8),
  (3, 'BDM-002', 'ลูกแบดมินตัน (กระป๋อง)', 20, 20),
  (4, 'VBL-001', 'ลูกวอลเลย์บอล Mikasa', 6, 6);
```

---

## 2. โครงสร้างไฟล์ (File Structure)

```
sports-borrowing-system/
│
├── docker/
│   ├── Dockerfile              # PHP 8.x + Apache image
│   ├── apache.conf             # VirtualHost config
│   └── php.ini                 # PHP settings
│
├── sql/
│   ├── 001_schema.sql          # สร้างตารางทั้งหมด
│   └── 002_seed.sql            # ข้อมูลตัวอย่าง
│
├── src/
│   ├── config/
│   │   ├── database.php        # PDO connection (singleton)
│   │   └── app.php             # constants, session config
│   │
│   ├── helpers/
│   │   ├── auth.php            # ตรวจสอบ login, role
│   │   ├── response.php        # JSON response helper สำหรับ AJAX
│   │   └── sanitize.php        # Input sanitization
│   │
│   ├── modules/
│   │   ├── auth/
│   │   │   ├── login.php       # หน้า Login (GET)
│   │   │   ├── login_process.php  # AJAX endpoint (POST)
│   │   │   └── logout.php
│   │   │
│   │   ├── dashboard/
│   │   │   └── index.php       # หน้า Dashboard
│   │   │
│   │   ├── equipment/
│   │   │   ├── index.php       # แสดงรายการอุปกรณ์
│   │   │   ├── form.php        # Form เพิ่ม/แก้ไข
│   │   │   └── api.php         # AJAX CRUD endpoint
│   │   │
│   │   ├── borrowing/
│   │   │   ├── index.php       # รายการยืม-คืน
│   │   │   ├── form.php        # Form ยืมอุปกรณ์
│   │   │   └── api.php         # AJAX endpoint
│   │   │
│   │   ├── users/
│   │   │   ├── index.php       # จัดการผู้ใช้ (Admin only)
│   │   │   └── api.php
│   │   │
│   │   └── report/
│   │       └── index.php       # หน้ารายงาน
│   │
│   └── public/
│       ├── index.php           # Entry point → redirect to login/dashboard
│       ├── assets/
│       │   ├── css/            # Tailwind output CSS
│       │   ├── js/
│       │   │   ├── app.js      # Global JS, AJAX helpers
│       │   │   └── jquery-confirm.min.js
│       │   └── img/
│       └── components/
│           ├── header.php      # <head> + nav bar
│           ├── sidebar.php     # Sidebar menu
│           └── footer.php      # Scripts, footer
│
├── .env.example
├── .gitignore
├── docker-compose.yml
├── readme.md
├── architecture.md
├── task.md
└── CONTRIBUTING.md
```

---

## 3. Config — PDO Connection Pattern

```php
// src/config/database.php
class Database {
    private static ?PDO $instance = null;

    public static function getInstance(): PDO {
        if (self::$instance === null) {
            $dsn = sprintf(
                'mysql:host=%s;dbname=%s;charset=utf8mb4',
                $_ENV['DB_HOST'],
                $_ENV['DB_NAME']
            );
            self::$instance = new PDO($dsn, $_ENV['DB_USER'], $_ENV['DB_PASS'], [
                PDO::ATTR_ERRMODE            => PDO::ERRMODE_EXCEPTION,
                PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
                PDO::ATTR_EMULATE_PREPARES   => false,
            ]);
        }
        return self::$instance;
    }
}
```

---

## 4. AJAX Response Pattern

```php
// src/helpers/response.php
function jsonSuccess(string $message, array $data = []): never {
    header('Content-Type: application/json');
    echo json_encode(['status' => 'success', 'message' => $message, 'data' => $data]);
    exit;
}

function jsonError(string $message, int $code = 400): never {
    http_response_code($code);
    header('Content-Type: application/json');
    echo json_encode(['status' => 'error', 'message' => $message]);
    exit;
}
```
