# Compliance review — Pilot W1 audit (pre-fix)

Date: 1 ธ.ค. 2569 (2026-12-01)
Brief: `docs/agent-ops/briefs/2026-12-01-pilot-w1-audit.md`
Base: `d20746d`
Scope: `lib/calc/{compute,factorf,money,reduce}.ts` + เทสต์ (R2, read-only)

รอบนี้ตรวจสองโมเดลแยก session เพื่อลด RSK-2 (reviewer ใช้บริบทเดียวกับผู้เขียน)

| รอบ | Model | Verdict | block | fix | note |
|---|---|---|---|---|---|
| 1 | `opencode/seaglass-alpha-free` | FAIL | 0 | 2 | หลายข้อ |
| 2 | `opencode/deepseek-v4.1-flash-free` | FAIL | 0 | 3 | 9 |

## Findings ที่ตรงกัน (fix)

| ID | เรื่อง | ไฟล์ |
|---|---|---|
| W1-F1 | ไม่มี safe-integer guard ในเส้นทางเงิน — คืนยอด unsafe ได้ | `lib/calc/money.ts`, `lib/calc/compute.ts` |
| W1-F2 | fallback noVat/rain ใส่แค่ `steps[].notes` ไม่ขึ้น `warnings` | `lib/calc/compute.ts` |

## Findings เพิ่มจากรอบ 2 (fix)

| ID | เรื่อง | ไฟล์ |
|---|---|---|
| W1-F3 | ข้อความ “ทั้งสองเงื่อนไข” ถูก push ไม่มีเงื่อนไข ทำให้กล่าวอ้างคอลัมน์ฝนชุกผิดเมื่อตารางไม่มี D2/D3 | `lib/calc/compute.ts` |

## ข้อสังเกตเรื่องตัวอย่างเลขในรีวิวรอบ 2

รีวิวรอบ 2 ยกตัวอย่าง `pctOf(9e15, 5)` ว่าได้ `4.5e17` ซึ่งไม่ถูกต้อง — ผลจริงคือ `4.5e14` (safe)
แต่ข้อสรุปเชิงโครงสร้างยังถูก: `pctOf` ไม่ตรวจ input `s` และไม่ตรวจ output จึงรับ `s` ที่ไม่ใช่ safe integer ได้
แผนแก้จึงใช้ตัวอย่างที่ถูกต้อง: `pctOf(1e16, 5)` (input unsafe) และ `pctOf(9e15, 200)` (output unsafe)

## Note ที่ยังไม่แก้ในรอบนี้

- `factorFAt` (ruleset) มี interpolate ซ้ำกับ `lookupFactorF` — ต้องมี brief แยก
- `reduce.ts` ตรวจ `Σ reduced ≠ winItems` เป็น warning ไม่ใช่ error (โครงสร้างปัจจุบันกันไว้แล้ว)
- `contract-client.tsx` preview ยอมให้ `base` เป็น null — เข้า review R3
- `pctOf` คืน 0 เมื่อ pct ≤ 0 (พฤติกรรมเดิม มีเทสต์ตรึง) — note
- `mulQty` ใช้ float qty ไม่ผ่าน `scaledQuantity` 4dp — note
- tautology เดิมถูกแก้บางจุด (compute/factorf literal) แต่ยังมี note อื่น

## Unverified คงไว้

U1 ปร.3+VAT/เงินเผื่อ · U2 ตัวเลข ว 475/477/480/481 · U3 `ROUNDDOWN` · U4 ปร.3 กับสัญญา · U5 พิมพ์จริง A4
U-06 ตรวจ git/จำนวนเทสต์จาก reviewer ไม่ได้ (read-only) · U-07–U-10 ตามรีวิวรอบ 2

## Next

- แก้ตาม `docs/agent-ops/plans/2026-12-01-pilot-w1-fixes.md`
- reviewer ตรวจซ้ำ (delta review) ก่อน commit/push

## Post-fix delta review (1 ธ.ค. 2569)

- แก้ W1-F1/F2/F3 ตาม plan + เก็บ note เรื่องถ้อยความ/เทสต์ 5 ข้อ
- Reviewer (DeepSeek, session เดิม) ตรวจ delta 2 รอบ:
  - รอบ 1: **PASS** block 0 / fix 0 / note 8
  - รอบ 2 (หลังเก็บ note): **PASS** block 0 / fix 0 / note 2 (ไม่บล็อก)
- หลักฐาน: vitest 19 ไฟล์ / **323 เทสต์** · tsc EXIT=0
- Note คงเหลือ: helper `calcErrorCode` ซ้ำ 2 ไฟล์; assertion “ไม่มี fallback noVat” ผูกกับถ้อยคำ; guard ใน UI caller ที่ไม่มี try (ค่าสุดโต่ง); `pctOf` float ใกล้ `MAX_SAFE`; สถานะ docs ล้าสมัย (แก้แล้ว)

