# Plan — Pilot W1 (R2) ปิด findings รอบ audit

Date: 1 ธ.ค. 2569 (2026-12-01)
Base: `d20746d`
Brief: `docs/agent-ops/briefs/2026-12-01-pilot-w1-audit.md`
Reviews: `docs/agent-ops/reviews/2026-12-01-pilot-w1-audit.md` (2 โมเดล, FAIL ทั้งคู่)

## Findings ที่ต้องปิด (fix)

| ID | เรื่อง | ไฟล์ | แนวทาง |
|---|---|---|---|
| W1-F1 | ไม่มี safe-integer guard ในเส้นทางเงิน | `lib/calc/money.ts`, `lib/calc/compute.ts` | เพิ่ม `assertSafeSatang` + ตรวจ input/output ของ `toSatang`/`sumSatang`/`proportionSat`/`pctOf`/`mulQty`; ตรวจ `directCost`, `afterFactor`, ฐาน `swc`, `total`; ใช้ `CalcError("OVERFLOW"/"INVALID_INPUT")` |
| W1-F2 | fallback noVat/rain ไม่ขึ้น `warnings` | `lib/calc/compute.ts` | push ข้อความ fallback ลง `warnings` ทุกกรณี (คง `steps[].notes` ไว้) |
| W1-F3 | ข้อความ “ทั้งสองเงื่อนไข” ไม่ตรงคอลัมน์ที่ใช้จริง | `lib/calc/compute.ts` | สร้างข้อความจาก `appliedCol` จริง; push `bothMsg` เฉพาะเมื่อใช้คอลัมน์ฝนชุก; ระบุคอลัมน์ที่ใช้แทนในข้อความ fallback |

## เสริมคุณภาพเทสต์ (note → ลดความเสี่ยง)

- `compute.test.ts` เปลี่ยน expected ของ Factor F เป็น literal `1_837_500_000`
- `factorf.test.ts` เปลี่ยน expected interpolate เป็น literal `1.28`
- เพิ่ม unit test `proportionSat` (half-up, เศษ, denom 0) และ overflow ของ `money`
- เพิ่ม engine test: overflow ตอนรวมยอด / overflow ตอนคูณ F / fallback noVat+rain (มีคอลัมน์ฝนชุก และไม่มีทั้งสองคอลัมน์)

## Acceptance

- `npx vitest run` ผ่านทั้งหมด และจำนวนเทสต์ไม่ต่ำกว่า 315
- `npx tsc --noEmit` EXIT=0, `npm run build` EXIT=0, `npm run verify:agents` PASS
- reviewer (session ใหม่) คืน PASS block=0/fix=0
- ไม่แตะไฟล์ GENERATED, ไม่แตะสูตร/ตัวเลขกฎหมาย, U1–U5 + FND-008 คง unverified

## Out of scope

- `factorFAt` ซ้ำกับ `lookupFactorF` (note) — ต้องมี brief แยก
- mixed funding, ค่าติดตั้งครุภัณฑ์จาก `installPrice`, ปร.3/VAT (U1/U4)
- เปลี่ยน `pctOf` ให้ error เมื่อ pct ≤ 0 (note — พฤติกรรมเดิมมีเทสต์ตรึง)

## Stop conditions

- ต้องเดาตัวเลขกฎหมาย → หยุด
- ต้องแก้ไฟล์ GENERATED → หยุด
- เทสต์เดิมลดลงหรือพฤติกรรมเงินเปลี่ยนโดยไม่มีเทสต์รองรับ → หยุด
