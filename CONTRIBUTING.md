# 🤝 CONTRIBUTING — Sports Borrowing System

> กฎและมาตรฐานการเขียนโค้ดสำหรับโปรเจกต์นี้  
> ทุกคนในทีมต้องปฏิบัติตามเพื่อให้โค้ดสะอาดและดูแลรักษาง่าย

---

## 1. การตั้งชื่อตัวแปร (Naming Conventions)

### PHP

| ประเภท | รูปแบบ | ตัวอย่าง |
|---|---|---|
| ตัวแปรทั่วไป | `camelCase` | `$userId`, `$totalQty`, `$borrowDate` |
| ฟังก์ชัน | `camelCase` | `getUserById()`, `updateAvailQty()` |
| Class | `PascalCase` | `Database`, `BorrowingModel`, `AuthHelper` |
| Constants | `UPPER_SNAKE_CASE` | `DB_HOST`, `MAX_BORROW_DAYS`, `UPLOAD_PATH` |
| Array key | `snake_case` | `$data['user_id']`, `$row['full_name']` |
| Private property | prefix `_` | `$this->_pdo`, `$this->_config` |

```php
// ✅ ถูกต้อง
$userId = 42;
$borrowDate = date('Y-m-d');
$equipmentList = [];

function getEquipmentById(int $eqId): array { ... }

// ❌ ผิด
$UserID = 42;
$borrow_date = date('Y-m-d');
$equipment_list = [];
```

### JavaScript / jQuery

| ประเภท | รูปแบบ | ตัวอย่าง |
|---|---|---|
| ตัวแปรทั่วไป | `camelCase` | `const userId`, `let formData` |
| ฟังก์ชัน | `camelCase` | `handleSubmit()`, `loadEquipmentList()` |
| jQuery object | prefix `$` | `const $table`, `const $form` |
| Constants | `UPPER_SNAKE_CASE` | `const API_URL`, `const MAX_QTY` |
| Event handler | `handle` + Action | `handleDeleteClick()`, `handleFormSubmit()` |

```javascript
// ✅ ถูกต้อง
const $borrowForm = $('#borrowForm');
const API_URL = '/modules/borrowing/api.php';

function handleDeleteClick(eqId) { ... }

// ❌ ผิด
const borrow_form = $('#borrowForm');
function delete_click(eq_id) { ... }
```

### CSS / Tailwind

- ใช้ Tailwind utility classes เป็นหลัก ห้ามเขียน custom CSS ถ้าไม่จำเป็น
- Custom class ใช้ `kebab-case`: `.btn-primary`, `.card-shadow`, `.table-hover`
- ID ใช้ `camelCase`: `#borrowForm`, `#equipmentTable`

### Database (SQL)

| ประเภท | รูปแบบ | ตัวอย่าง |
|---|---|---|
| ชื่อตาราง | `snake_case` (plural) | `users`, `borrowings`, `equipment_categories` |
| ชื่อคอลัมน์ | `snake_case` | `user_id`, `full_name`, `borrow_date` |
| Primary Key | `{table_singular}_id` | `user_id`, `eq_id`, `borrow_id` |
| Foreign Key | อ้างอิง PK ต้นทาง | `user_id`, `eq_id`, `cat_id` |
| ENUM values | `lowercase` | `'admin'`, `'user'`, `'borrowed'`, `'returned'` |

---

## 2. โครงสร้างไฟล์ PHP (File Conventions)

```php
<?php
// ทุกไฟล์ PHP เริ่มต้นด้วย block นี้
declare(strict_types=1);

require_once __DIR__ . '/../../config/app.php';
require_once __DIR__ . '/../../helpers/auth.php';

requireLogin(); // บังคับทุก page ที่ต้อง login

// --- ตรวจสอบ Method ---
if ($_SERVER['REQUEST_METHOD'] !== 'POST') {
    jsonError('Method Not Allowed', 405);
}

// --- Sanitize Input ---
$userId = (int) ($_POST['user_id'] ?? 0);
$eqId   = (int) ($_POST['eq_id'] ?? 0);

// --- Business Logic ---
// ...
```

### กฎการเขียน PHP
- ใช้ **PDO Prepared Statements เสมอ** — ห้าม string concat ใน SQL โดยเด็ดขาด
- ใช้ `htmlspecialchars()` ทุกครั้งที่แสดงผลข้อมูลจาก DB
- ใช้ `password_hash()` / `password_verify()` สำหรับรหัสผ่าน
- ทุก AJAX endpoint ต้องตรวจสอบ CSRF Token ก่อนประมวลผล
- ไม่ใส่ Logic ใน View (`.php` หน้า HTML) — ให้ query ข้อมูลไว้ก่อน แล้วค่อย render

```php
// ✅ ถูกต้อง — PDO Prepared Statement
$stmt = $pdo->prepare("SELECT * FROM users WHERE username = ?");
$stmt->execute([$username]);

// ❌ ผิด — SQL Injection risk
$result = $pdo->query("SELECT * FROM users WHERE username = '$username'");
```

---

## 3. รูปแบบ Git Commit

### Commit Message Format
```
<type>(<scope>): <subject>

[optional body]
[optional footer]
```

### Types
| Type | ใช้เมื่อ |
|---|---|
| `feat` | เพิ่ม feature ใหม่ |
| `fix` | แก้ bug |
| `style` | แก้ไข UI, CSS (ไม่กระทบ logic) |
| `refactor` | ปรับโค้ดโดยไม่เพิ่ม feature หรือแก้ bug |
| `docs` | แก้ไขเอกสาร (readme, comments) |
| `chore` | งาน config, dependencies, setup |
| `test` | เพิ่ม / แก้ test |
| `hotfix` | แก้ด่วน bug ใน production |

### Scope (ขอบเขต)
`auth`, `equipment`, `borrowing`, `user`, `report`, `dashboard`, `db`, `config`, `ui`

### ตัวอย่าง Commit Message

```bash
# ✅ ถูกต้อง
feat(auth): add AJAX login with CSRF protection
fix(borrowing): correct avail_qty not updating on return
style(dashboard): adjust card layout for mobile responsiveness
docs(readme): add Docker setup instructions
chore(db): add indexes on borrowings.status and due_date
refactor(equipment): extract validation logic to helper function

# ❌ ผิด
git commit -m "fix bug"
git commit -m "update"
git commit -m "แก้ไขหน้าจอ"
```

---

## 4. Git Branching Strategy

```
main          ← production-ready เท่านั้น
└── develop   ← รวม feature ทั้งหมด (ทดสอบแล้ว)
    ├── feature/login-system
    ├── feature/equipment-crud
    ├── feature/borrowing-flow
    └── hotfix/fix-qty-calculation
```

### ขั้นตอน
```bash
# สร้าง branch ใหม่จาก develop
git checkout develop
git pull origin develop
git checkout -b feature/equipment-crud

# ทำงาน... commit...

# Push และทำ Pull Request → develop
git push origin feature/equipment-crud
```

---

## 5. Code Review Checklist

ก่อน Merge ทุก PR ตรวจสอบ:

- [ ] ไม่มี SQL string concatenation (ใช้ Prepared Statement ทั้งหมด)
- [ ] ทุก input ผ่าน sanitization ก่อนใช้งาน
- [ ] CSRF Token ถูกตรวจสอบใน POST endpoint
- [ ] ไม่มี `var_dump()` หรือ `echo` debug ค้างอยู่
- [ ] Error message ที่แสดงผู้ใช้ไม่เปิดเผย technical details
- [ ] AJAX response ส่งกลับ JSON ที่ถูกต้องทุก case
- [ ] jQuery Confirm ใช้ก่อนทุก Action ที่ลบหรือแก้ไขข้อมูลสำคัญ
- [ ] Commit message ถูก format
- [ ] ไม่มีไฟล์ `.env` หรือข้อมูล sensitive ใน commit

---

## 6. AJAX Pattern มาตรฐาน

```javascript
// ✅ รูปแบบมาตรฐาน AJAX ของโปรเจกต์นี้
function saveEquipment(formData) {
    $.ajax({
        url: '/modules/equipment/api.php',
        method: 'POST',
        data: { ...formData, action: 'save', csrf_token: CSRF_TOKEN },
        dataType: 'json',
        beforeSend: () => setLoading(true),
        success: (res) => {
            if (res.status === 'success') {
                $.alert({ title: 'สำเร็จ', content: res.message, type: 'green' });
                loadEquipmentTable(); // refresh
            }
        },
        error: (xhr) => {
            const msg = xhr.responseJSON?.message || 'เกิดข้อผิดพลาด กรุณาลองใหม่';
            $.alert({ title: 'ผิดพลาด', content: msg, type: 'red' });
        },
        complete: () => setLoading(false),
    });
}

// ✅ jQuery Confirm ก่อนลบ
function confirmDelete(eqId, eqName) {
    $.confirm({
        title: 'ยืนยันการลบ',
        content: `ต้องการลบ <strong>${eqName}</strong> ใช่หรือไม่?`,
        type: 'red',
        buttons: {
            confirm: { text: 'ลบ', action: () => deleteEquipment(eqId) },
            cancel:  { text: 'ยกเลิก' },
        },
    });
}
```
