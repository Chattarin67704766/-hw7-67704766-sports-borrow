# ✅ Task Checklist — Sports Borrowing System

> อัปเดตสถานะโดยเปลี่ยน `[ ]` → `[x]` เมื่อเสร็จ

---

## Phase 1: Database & Login 🔐
> เป้าหมาย: ระบบ Login ทำงานได้ มี Session Management

### 1.1 Setup โปรเจกต์
- [ ] สร้าง `docker-compose.yml` (php, mysql, phpmyadmin)
- [ ] สร้าง `Dockerfile` สำหรับ PHP 8.x + Apache
- [ ] สร้าง `.env.example` และ `.env`
- [ ] สร้าง `.gitignore` ที่ครอบคลุม (vendor, .env, uploads)
- [ ] ทดสอบ `docker compose up -d` สำเร็จ

### 1.2 Database
- [ ] เขียน `sql/001_schema.sql` (ตาม architecture.md)
- [ ] เขียน `sql/002_seed.sql` (ข้อมูลตัวอย่าง + Admin user)
- [ ] Import SQL เข้า MySQL ผ่าน phpMyAdmin หรือ CLI
- [ ] ตรวจสอบ Foreign Keys และ Index ถูกต้อง

### 1.3 Config & Helper
- [ ] เขียน `src/config/database.php` (PDO Singleton)
- [ ] เขียน `src/config/app.php` (constants, session_start)
- [ ] เขียน `src/helpers/auth.php` (`requireLogin()`, `requireAdmin()`, `isLoggedIn()`)
- [ ] เขียน `src/helpers/response.php` (`jsonSuccess()`, `jsonError()`)
- [ ] เขียน `src/helpers/sanitize.php` (`clean()`, `validateCsrf()`)

### 1.4 Login UI
- [ ] สร้าง `src/modules/auth/login.php` (หน้า Login ด้วย Tailwind CSS)
- [ ] เพิ่ม CSRF Token ใน Form
- [ ] ออกแบบ UI: Logo, Input username/password, ปุ่ม Login
- [ ] Responsive บน Mobile

### 1.5 Login Logic (AJAX)
- [ ] เขียน `src/modules/auth/login_process.php`
  - [ ] รับ POST ผ่าน AJAX (JSON)
  - [ ] ตรวจสอบ CSRF Token
  - [ ] Query ด้วย PDO Prepared Statement
  - [ ] `password_verify()` กับ bcrypt
  - [ ] บันทึก Session (`user_id`, `role`, `full_name`)
  - [ ] Return JSON success/error
- [ ] เขียน JS ใน `login.php` เรียก AJAX และ redirect
- [ ] เขียน `src/modules/auth/logout.php` (destroy session)

### 1.6 ทดสอบ Phase 1
- [ ] Login ด้วย admin สำเร็จ → redirect dashboard
- [ ] Login ด้วย user สำเร็จ → redirect dashboard
- [ ] Login ผิดรหัสผ่าน → แสดง error message
- [ ] เข้า URL โดยตรงโดยไม่ login → redirect login
- [ ] Logout แล้วกด Back ไม่สามารถเข้าได้

---

## Phase 2: Layout & Dashboard 🎨
> เป้าหมาย: โครงสร้างหน้าหลัก + Dashboard สรุปข้อมูล

### 2.1 Components
- [ ] เขียน `src/public/components/header.php` (nav + user info)
- [ ] เขียน `src/public/components/sidebar.php` (menu แยก role)
- [ ] เขียน `src/public/components/footer.php` (scripts)
- [ ] ทดสอบ Layout ไม่แตกทุก browser

### 2.2 Dashboard
- [ ] เขียน `src/modules/dashboard/index.php`
- [ ] แสดง Card สรุป: อุปกรณ์ทั้งหมด, กำลังยืม, คืนแล้ววันนี้, เกินกำหนด
- [ ] แสดงตารางรายการยืมล่าสุด 10 รายการ
- [ ] AJAX โหลดข้อมูล Dashboard แบบ real-time

---

## Phase 3: จัดการอุปกรณ์ (Equipment CRUD) 🏋️
> เป้าหมาย: Admin จัดการอุปกรณ์ได้ครบ CRUD

### 3.1 หมวดหมู่อุปกรณ์
- [ ] CRUD `equipment_categories` (Admin only)
- [ ] AJAX เพิ่ม/แก้ไข/ลบหมวดหมู่
- [ ] jQuery Confirm ก่อนลบ

### 3.2 รายการอุปกรณ์
- [ ] หน้าแสดงรายการ `src/modules/equipment/index.php`
  - [ ] DataTable (search, sort, pagination)
  - [ ] กรองตามหมวดหมู่และสถานะ
- [ ] Form เพิ่ม/แก้ไขอุปกรณ์ `src/modules/equipment/form.php`
  - [ ] Validation ฝั่ง PHP และ JS
  - [ ] Upload รูปภาพ (optional)
- [ ] AJAX endpoint `src/modules/equipment/api.php`
  - [ ] `action=list` — ดึงรายการ
  - [ ] `action=get` — ดึงข้อมูลเดี่ยว
  - [ ] `action=save` — เพิ่ม/แก้ไข (INSERT/UPDATE)
  - [ ] `action=delete` — ลบ (Soft delete: `is_active = 0`)
- [ ] jQuery Confirm ก่อนลบทุกครั้ง
- [ ] แสดง Toast notification หลัง Action สำเร็จ

---

## Phase 4: ระบบยืม-คืน (Borrowing) 📦
> เป้าหมาย: User ยืม-คืนอุปกรณ์ได้, Admin อนุมัติและตรวจสอบ

### 4.1 ยืมอุปกรณ์ (User)
- [ ] หน้ายืม `src/modules/borrowing/form.php`
  - [ ] เลือกอุปกรณ์ (dropdown + แสดง avail_qty)
  - [ ] ระบุจำนวน, วันที่ต้องการ, วันกำหนดคืน
  - [ ] AJAX ตรวจสอบ avail_qty ก่อน submit
- [ ] AJAX บันทึกการยืม
  - [ ] ลด `avail_qty` ใน equipment
  - [ ] สร้าง record ใน borrowings (status = 'pending')
- [ ] jQuery Confirm ยืนยันก่อนส่งคำขอ

### 4.2 อนุมัติและจัดการ (Admin)
- [ ] หน้ารายการยืม `src/modules/borrowing/index.php`
  - [ ] กรองตาม status, วันที่, ชื่อผู้ยืม
  - [ ] Badge สี: pending=เหลือง, borrowed=เขียว, returned=เทา, overdue=แดง
- [ ] AJAX เปลี่ยนสถานะ: อนุมัติ (borrowed), ปฏิเสธ (cancelled)
- [ ] บันทึก `approved_by` เมื่ออนุมัติ

### 4.3 คืนอุปกรณ์
- [ ] AJAX บันทึกการคืน
  - [ ] อัปเดต `return_date`, `status = 'returned'`
  - [ ] เพิ่ม `avail_qty` กลับใน equipment
  - [ ] บันทึก `return_note` (สภาพอุปกรณ์ตอนคืน)
- [ ] jQuery Confirm ยืนยันก่อนบันทึกคืน

### 4.4 แจ้งเตือนเกินกำหนด
- [ ] ระบุ Cron หรือตรวจสอบเมื่อโหลด Dashboard
  - [ ] อัปเดต status → 'overdue' ถ้า due_date < TODAY และยังไม่คืน
  - [ ] แสดง Badge แดงในหน้า Dashboard

---

## Phase 5: จัดการผู้ใช้ (User Management) 👤
> เป้าหมาย: Admin จัดการบัญชีผู้ใช้ได้

- [ ] หน้ารายการ users (Admin only)
- [ ] เพิ่ม/แก้ไขผู้ใช้ + กำหนด role
- [ ] Reset รหัสผ่าน (Admin)
- [ ] Disable/Enable บัญชี (`is_active`)
- [ ] AJAX CRUD + jQuery Confirm ก่อนลบ

---

## Phase 6: รายงาน (Report) 📊
> เป้าหมาย: ดูประวัติและ export ข้อมูล

- [ ] หน้ารายงานการยืม-คืน
  - [ ] กรองตามช่วงวันที่
  - [ ] กรองตามผู้ยืม / หมวดหมู่ / อุปกรณ์
- [ ] Export CSV
- [ ] Print-friendly view

---

## Phase 7: QA & Deploy 🚢
> เป้าหมาย: ระบบพร้อมใช้งานจริง

- [ ] ทดสอบ SQL Injection ทุก input field
- [ ] ทดสอบ XSS ด้วย `htmlspecialchars()`
- [ ] ทดสอบ CSRF Token ทุก form
- [ ] ทดสอบบน Mobile (responsive)
- [ ] ตรวจสอบ Error Handling ครบทุก API
- [ ] เขียน `readme.md` วิธีรัน Production
- [ ] สร้าง `.env.production` template
- [ ] Docker build production image

---

## 📊 Progress Summary

| Phase | ชื่อ | สถานะ |
|---|---|---|
| 1 | Database & Login | 🔲 Not Started |
| 2 | Layout & Dashboard | 🔲 Not Started |
| 3 | Equipment CRUD | 🔲 Not Started |
| 4 | Borrowing System | 🔲 Not Started |
| 5 | User Management | 🔲 Not Started |
| 6 | Report | 🔲 Not Started |
| 7 | QA & Deploy | 🔲 Not Started |
