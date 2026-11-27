# 01 — Business process (As-Is / To-Be)

carbon-calculator-web คือสมุดบันทึกกิจกรรมแบบเดโมที่ประเมิน kg CO₂e คร่าวๆ จากกิจกรรม 3 หมวด (Travel, Home, Food) สำหรับผู้เยี่ยมชมหรือคนที่อยากเห็นว่ากิจกรรมประจำวันประกอบกันเป็นตัวเลขอย่างไร ทั้งหมดอยู่ในหน่วยความจำของหน้าเว็บ ไม่มี API ไม่มีฐานข้อมูล และไม่บันทึกข้ามการ reload

Last reviewed: 2026-11-28 · commit `ccf92a5`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart TD
  V["ผู้เยี่ยมชมเปิดหน้าแรก"] --> PAGE["app/page.tsx client component, ไม่มี API route"]
  PAGE --> INIT["state เริ่มต้น: 3 บรรทัดตัวอย่าง initialActivities จาก lib/carbon.ts"]
  INIT --> TOTALS["computeTotals: kg = amount x factor, ยอดรวม + แยก Travel/Home/Food + แถบสัดส่วน"]
  TOTALS --> FILTER["กรองตามหมวด All/Travel/Home/Food"]
  FILTER --> NEW["ปุ่ม New line เปิดฟอร์ม: ชื่อ หมวด จำนวน"]
  NEW --> VALID{"ชื่อไม่ว่างและจำนวนเป็นบวก?"}
  VALID -->|ไม่| BLOCK["ปุ่ม Add ถูกปิด + ข้อความ error ไม่เพิ่มบรรทัด"]
  VALID -->|ใช่| ADD["addActivity: หน่วยและ factor ตามค่าเริ่มต้นของหมวด, id ใหม่ไม่ซ้ำ id ที่ยัง Undo ได้"]
  ADD --> TOTALS
  FILTER --> RM["Remove บรรทัด: เอาออกจากรายการทันที"]
  RM --> UNDO["toast Undo 6 วินาที (ตั้งใหม่ทุกครั้งที่ลบ) ไม่ปิดขณะโฟกัสอยู่"]
  UNDO -->|กด Undo| RESTORE["คืนบรรทัดที่ตำแหน่งเดิม"]
  UNDO -->|หมดเวลา/ปิด| GONE["บรรทัดหายถาวรจนกว่าจะ reload"]
  RESTORE --> TOTALS
  PAGE -.-> RELOAD["reload = กลับเป็น 3 บรรทัดตัวอย่าง (ไม่มี storage)"]
  PAGE -.-> SENTRY["error เท่านั้นส่ง Sentry เมื่อมี NEXT_PUBLIC_SENTRY_DSN, scrubEvent ตัดข้อมูลส่วนบุคคล"]
  CI["push/PR เข้า main: CI กลาง + security scan"] --> DEPLOY["Vercel Git deploy ของ main [ต้องยืนยัน]"]
  DEPLOY --> PAGE
```

Sources: `app/page.tsx`, `lib/carbon.ts`, `lib/sentry.ts`, `lib/site.ts`, `app/robots.ts`, `app/sitemap.ts`, `instrumentation.ts`, `.github/workflows/ci.yml`, `PRODUCT.md`, `README.md`

## To-Be (ไม่มี To-Be ที่เขียนไว้)

ไม่มี To-Be ที่เขียนไว้

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | เดโมที่ factor เป็นค่าตัวอย่างและไม่บันทึกข้อมูล → ต้องการเป้าหมายที่เขียนไว้ (คงเป็นเดโม หรือใช้ชุด emission factor ที่อ้างอิงได้) | decide | owner | `PRODUCT.md` ระบุว่า factor ไม่ใช่ชุดข้อมูลที่อ้างอิงได้ และไม่มี roadmap |

## Open questions

- `PRODUCT.md` และ `README.md` ระบุ factor เริ่มต้นของ Travel เป็น 0.04 แต่บรรทัดตัวอย่าง "Motorbike commute" ใช้ 0.09 (`lib/carbon.ts`): ตั้งใจให้ต่างกันหรือไม่
- สถานะ deploy จริงของ Vercel ยืนยันจากโค้ดไม่ได้ [ต้องยืนยัน]
