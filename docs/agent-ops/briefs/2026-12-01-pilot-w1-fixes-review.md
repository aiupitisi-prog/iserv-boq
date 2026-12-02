# Delta review brief — Pilot W1 fixes (W1-F1..F3)

Date: 1 ธ.ค. 2569 (2026-12-01)
Base: `d20746d`
Plan: `docs/agent-ops/plans/2026-12-01-pilot-w1-fixes.md`
Pre-fix audit: `docs/agent-ops/reviews/2026-12-01-pilot-w1-audit.md`
Scope: R2 — เงิน/Factor F/เทสต์ (read-only review)

## ไฟล์ที่แก้

| ไฟล์ | การเปลี่ยน |
|---|---|
| `lib/calc/money.ts` | เพิ่ม `assertSafeSatang` + `assertIntegerSatang`; ตรวจ input/output ของ `toSatang`, `sumSatang`, `proportionSat`, `pctOf`, `mulQty`; ยังคงพฤติกรรมเดิม `NaN/Infinity → 0` และ `pct ≤ 0 → 0` |
| `lib/calc/factorf.ts` | `CalcError.code` เพิ่ม `OVERFLOW`, `INVALID_INPUT` |
| `lib/calc/compute.ts` | ตรวจ safe integer ที่ `material`/`labor`/`directCost`/`afterFactor`/ฐาน `swc`/`total`; fallback noVat/rain push ลง `warnings`; ข้อความ fallback ระบุคอลัมน์ที่ใช้จริง + ป้าย unverified; `bothMsg` push เฉพาะเมื่อใช้คอลัมน์ฝนชุก และอ้าง “ตารางที่เลือก” |
| `lib/calc/money.test.ts` | เพิ่ม unit test `proportionSat` + overflow 6 เคส (assert `code` ของ `CalcError`) |
| `lib/calc/compute.test.ts` | literal `afterFactor = 1_837_500_000`; เพิ่มเทสต์ fallback warnings 3 เคส + overflow 3 เคส (assert `code`) |
| `lib/calc/factorf.test.ts` | เปลี่ยน expected interpolate เป็น literal `1.28` |

ไฟล์นอก scope ที่เปลี่ยนเฉพาะเอกสาร: `docs/PRD-AGENT-TEAM.md`, `docs/agent-ops/README.md` (อัปเดตสถานะ pilot)

## พฤติกรรมที่ต้องได้

1. `toSatang(1e15)`, `mulQty(1e18, 1e9)`, `sumSatang([MAX_SAFE, 1])`, `proportionSat(MAX_SAFE, MAX_SAFE, 1)` → throw `CalcError` ไม่คืนยอด
2. `pctOf` ตรวจทั้งฐาน (ต้องเป็น safe integer) และผลลัพธ์
3. `NaN`/`Infinity` ของ `toSatang`/`mulQty` ยังคืน 0 (ไม่ throw) — พฤติกรรมเดิม
4. `cond.noVat` แต่ไม่มีคอลัมน์ F/G → ข้อความ fallback อยู่ในทั้ง `warnings` และ `steps[].notes`
5. `cond.rain` แต่ไม่มี D2/D3 → เช่นเดียวกัน
6. ถ้าไม่มีคอลัมน์ฝนชุก ต้องไม่มีข้อความกล่าวอ้างว่าใช้คอลัมน์ฝนชุก
7. ถ้า noVat ไม่มีคอลัมน์แต่ฝนชุกมี → ใช้ฝนชุก + ข้อความ fallback ระบุ “คอลัมน์ Factor F ฝนชุก N” + `bothMsg` unverified
8. ไม่แตะสูตร/ตัวเลขกฎหมาย/ไฟล์ GENERATED

## หลักฐานรัน (lead)

- `npx vitest run` → 19 ไฟล์ / **323 เทสต์** ผ่าน · EXIT=0 (baseline 315 + 8)
- `npx tsc --noEmit` → EXIT=0
- `npm run build` → EXIT=0 (Next.js 15.5.29)
- `npm run verify:agents` → PASS agents=6 skills=8 references=8 · EXIT=0
- `git diff --check` → EXIT=0

## Acceptance

- ปิด W1-F1/F2/F3 ได้จริง ไม่มี regression ต่อ INV-1..INV-12 ใน scope
- ไม่มี fix ค้าง; note ที่เหลือต้องระบุ owner/เหตุผล
- Verdict PASS/FAIL + block/fix/note + file:line
