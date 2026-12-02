# Pilot W1 — audit เครื่องยนต์คำนวณ/เงิน (R2)

Date: 1 ธ.ค. 2569 (2026-12-01)
Owner: `boq-lead` (route) · reviewer: `boq-compliance-reviewer` (read-only)
Base: `d20746d` (HEAD หลัง release follow-up notes)
Goal: ใช้ workflow W1 กับงานจริงรอบแรก — ตรวจ invariant เงินของ `computeGovBOQ`/Factor F และช่องว่างเทสต์ก่อนตัดสินใจแก้

## In scope

- `lib/calc/compute.ts` — ลำดับ ก./ข. → A → Factor F → เงินเผื่อ/ค่าดำเนินงาน → ครุภัณฑ์ → total
- `lib/calc/factorf.ts` — lookup/interpolation, OUT_OF_TABLE, เงื่อนไขตาราง, VAT/ฝนชุก
- `lib/calc/money.ts` — satang integer, sum, formatting
- `lib/calc/reduce.ts` — ส่วนที่กระทบยอดรวม/สัญญา (เฉพาะ regression)
- เทสต์ `lib/calc/*.test.ts` ที่เกี่ยวข้อง

## Out of scope

- ไม่ตรวจ/แก้ `lib/ruleset-w*-2569.ts` (GENERATED)
- ไม่ยืนยันตัวเลขกฎหมายกับราชกิจจานุเบกษา (U2)
- ไม่แก้สูตร ปร.3/สัญญา (U1/U4)
- ไม่รวมค่าขนส่ง/ค่าแรง/เครื่องจักรเข้า `computeGovBOQ` ในรอบนี้ (ยังไม่มีฟิลด์ใน `BoqItem` — ต้องมี brief แยก)

## Checks ที่ขอ

1. INV-1..INV-12 ตาม `boq-money-invariants` — ระบุข้อที่ยังไม่มีเทสต์หรือเทสต์อ่อน
2. `Σ material + Σ labor = directCost`; การปัดเศษรายหน่วยเป็นสตางค์ครั้งเดียว
3. `afterFactor = round(directCost × F)`; F จากตารางเท่านั้น; นอกตาราง throw; ไม่ extrapolate
4. ครุภัณฑ์ไม่เข้า base Factor F; ค่าติดตั้ง/ดำเนินงานครุภัณฑ์ใช้ rate จาก ruleset เท่านั้น
5. เงินเผื่อ/ค่าดำเนินงาน: ไม่มี default, ไม่เดา, warning ครบเมื่อไม่มีอัตรา
6. `total` = afterFactor + contingency + swc + equipment + install (ตามที่มีจริง)
7. เทสต์: golden/independent expected ไม่ tautology; boundary/interpolation; overflow/safe integer; deterministic
8. unverified flags ต้องไม่หาย

## Acceptance

- Reviewer คืน Verdict + findings `block/fix/note` พร้อม file:line
- ถ้ามี `block`/`fix`: lead สร้าง plan แก้ + reviewer ตรวจซ้ำก่อน release
- ถ้า PASS ไม่มี finding: บันทึกเป็น baseline audit + ระบุเทสต์ที่ยังขาดเป็น note
- หลักฐานรันปัจจุบัน: vitest 19 ไฟล์ / 315 เทสต์ · tsc EXIT=0 · build EXIT=0 (lead รันที่ `d20746d`)

## Stop conditions

- Reviewer ต้องเดาตัวเลขกฎหมาย → หยุด
- ต้องแก้ไฟล์ GENERATED → หยุด
- พบว่า invariant หลักขัดกันเองโดยไม่มีแหล่งยืนยัน → บันทึก U ไม่เดา
