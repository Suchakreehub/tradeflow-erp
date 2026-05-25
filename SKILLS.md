# Skills — TradeFlow ERP Mockup

ทักษะที่ใช้และทักษะที่ต้องมีสำหรับการ mockup ระบบ ERP ในบริบทธุรกิจไทย

---

## 1. UI / Layout

| ทักษะ | ที่ใช้ในโปรเจกต์นี้ |
|---|---|
| CSS Grid & Flexbox | layout หลัก, zone cards, KPI rows |
| CSS Custom Transitions | drawer slide-in, subtab switch |
| Responsive-aware design | sidebar + main content split |
| Visual hierarchy | typography scale, color system, badge variants |
| Overflow / scroll handling | table-wrap, drawer-body scroll |

**สิ่งที่ต้องระวัง:**
- `z-index` stacking สำหรับ drawer + overlay + modal อย่าชนกัน
- `flex-shrink: 0` กับ icon/badge ใน flex container
- `overflow: hidden` บน parent ทำให้ sticky child ไม่ทำงาน

---

## 2. JavaScript Patterns

| Pattern | ที่ใช้ |
|---|---|
| Data-driven rendering | `renderFifo()`, `renderLocations()` — data แยกออกจาก HTML |
| Event delegation | `onclick` บน `<tr>` + `stopPropagation()` บน button ลูก |
| State ใน closure | `_currentDrawerKey` สำหรับส่งค่าข้าม function |
| DOM query + classList | เปิด/ปิด drawer, active tab switching |
| Template string HTML | สร้าง row/card แบบ dynamic โดยไม่ใช้ framework |

**สิ่งที่ต้องระวัง:**
- อย่า `innerHTML +=` ใน loop ใหญ่ (reflow ทุก iteration) → สร้าง string ก่อน assign ครั้งเดียว
- `querySelector` หา element ที่ยังไม่ render → ต้อง render ก่อน query

---

## 3. UX Patterns ที่ควรรู้

| Pattern | เมื่อใช้ |
|---|---|
| **Drawer (Side Panel)** | detail view โดยไม่ปิด context เดิม |
| **Modal** | action ที่ต้องการ confirmation หรือ form กลาง |
| **Kanban Board** | visualize pipeline/workflow |
| **Subtab** | แบ่ง content ใน screen เดียวกันที่ relate กัน |
| **Progressive Disclosure** | แสดง detail เมื่อ user ขอ (click) ไม่โชว์ทุกอย่างตั้งแต่แรก |
| **Empty State** | ช่อง bin ว่าง, ตารางไม่มีข้อมูล — อย่าเว้นว่างเฉย ๆ |
| **Status Badge** | สื่อ state ด้วยสีและ label พร้อมกัน ไม่ใช้สีอย่างเดียว (accessibility) |

---

## 4. Domain Knowledge — ERP / คลังสินค้า

เข้าใจ concept เหล่านี้ก่อน mockup ระบบ ERP ได้จริง:

**Inventory**
- **FIFO (First In First Out)** — จ่ายล็อตเก่าออกก่อน, สำคัญสำหรับสินค้ามีวันหมดอายุ
- **Lot / Serial tracking** — ติดตามสินค้าระดับ batch, ดู traceability
- **Stock Valuation** — มูลค่าสต็อก = จำนวน × ต้นทุน FIFO ไม่ใช่ราคาขาย
- **On-hand vs Available vs Reserved** — คงเหลือ vs พร้อมขาย vs จองไว้แล้ว

**Warehouse Locations**
- **Location Hierarchy**: WH → Zone → Bin — ใช้ path เช่น `WH/Zone-A/A-01`
- **Virtual Locations**: Vendor, Customer, Adjustment — ไม่ใช่สถานที่จริง ใช้ balance double-entry
- **Putaway Rule** — เมื่อรับสินค้าเข้า Input → ระบบโอนไป Bin อัตโนมัติตาม rule

**Transaction Flow**
```
Vendor → WH/Input → [Putaway] → WH/Zone/Bin → [Pick] → WH/Output → Customer
```
ทุก movement มี from_location + to_location + lot + qty + reference document

**CRM / Sales**
- **Pipeline Stage**: Lead → Qualified → Proposal → Won/Lost
- **เทอมเครดิต (Payment Terms)**: Net 30/60 — ส่งผลต่อ AR aging
- **ภาษีมูลค่าเพิ่ม (VAT 7%)**: แยก base price กับ VAT ในทุก transaction

---

## 5. Thai Business Context

สิ่งที่ต้องปรับจาก ERP ทั่วไปเมื่อ mockup ระบบสำหรับธุรกิจไทย:

| เรื่อง | มาตรฐานสากล | บริบทไทย |
|---|---|---|
| ปีปฏิทิน | ค.ศ. (2026) | พ.ศ. (2569) |
| รูปแบบวันที่ | ISO 8601 | `24 พ.ค. 2569` |
| สกุลเงิน | $ / € | ฿ (บาท) |
| ชื่อนิติบุคคล | Ltd / Corp | บจก. / หจก. / ร้าน |
| ภาษี | VAT varies | VAT 7% คงที่ |
| เทอมเครดิต | Net 30 | Net 30 / 45 / 60 นิยมกว่า |

---

## 6. สิ่งที่ต้องเพิ่มเมื่อ implement จริง (Next.js Phase)

```
Mockup ครอบคลุม → ต้องเพิ่ม
──────────────────────────────────────────────────────
Static HTML data  → Database schema (Prisma + PostgreSQL)
ไม่มี auth        → Auth.js v5 (session, role: admin/staff/viewer)
ไม่มี validation  → Zod schema validation (form + API)
ไม่มี real-time   → Server Actions + revalidatePath / TanStack Query
Single file CSS   → Tailwind CSS + shadcn/ui component library
Hard-coded Thai   → i18n-ready (th/en) ถ้า scope ต้องการ
```

---

## 7. Git Workflow

### Conventional Commits

```
<type>(<scope>): <description>
```

| Type | ใช้เมื่อ |
|---|---|
| `feat` | เพิ่ม feature ใหม่ |
| `fix` | แก้ bug |
| `refactor` | restructure โค้ดโดยไม่เปลี่ยน behavior |
| `style` | แก้ formatting, spacing (ไม่ใช่ CSS) |
| `chore` | งานสนับสนุน เช่น อัพ dependency, config |
| `docs` | เพิ่ม/แก้ documentation |

ตัวอย่างที่ใช้ในโปรเจกต์นี้:
```
feat(inventory): add FIFO lot tracking with expiry warnings
fix(drawer): stop propagation on action button click
refactor(crm): extract kanban card into component
docs(readme): add screenshot and feature list
```

---

### Branch Strategy ตาม Phase

```
master            ← stable / deployable เสมอ
└── dev           ← integration branch
    ├── feature/mockup-crm
    ├── feature/mockup-inventory
    └── feature/nextjs-auth-setup    (phase 2)
```

- ทำบน `feature/xxx` → PR → `dev` → ทดสอบ → PR → `master`
- ห้าม commit ตรงบน `master`
- ก่อนแตก branch ใหม่ทุกครั้ง `git pull origin dev` ก่อนเสมอ

---

### 1 Commit = 1 ความคิด

| ❌ ไม่ดี | ✅ ดี |
|---|---|
| `update stuff` | `feat(purchase): add PO creation form with vendor select` |
| commit ทุกครั้งที่บันทึกไฟล์ | commit เมื่อ feature/fix นั้นสมบูรณ์ |
| commit ยักษ์ 5 feature รวมกัน | แยก commit ต่อ feature |

---

## Checklist ก่อน mockup หน้าใหม่

- [ ] รู้ว่า user ต้องการ "ทำอะไร" ในหน้านี้ (jobs-to-be-done)
- [ ] วาง information hierarchy ก่อน — อะไรสำคัญที่สุดต้องเห็นก่อน
- [ ] คิด empty state / error state / loading state ด้วย ไม่ใช่แค่ happy path
- [ ] ตรวจว่า pattern ซ้ำกับหน้าอื่นไหม — ถ้าซ้ำควรใช้ component เดียวกัน
- [ ] สีและ badge สื่อความหมายตรงกับ status จริงหรือเปล่า
