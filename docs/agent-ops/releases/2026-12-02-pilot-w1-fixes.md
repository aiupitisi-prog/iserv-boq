# Release evidence — Pilot W1 (R2) audit + fixes

Date: 2 ธ.ค. 2569 (2026-12-02)
Commit: `ee4333a56ccc9346c0df9e716b42a062265dc021`
Branch: `main`
Scope: ปิด findings จาก pilot W1 audit (`lib/calc` เงิน/Factor F/เทสต์) — ไม่แตะสูตรหรือตัวเลขกฎหมาย

## Gate status

| Gate | ผล | หลักฐาน |
|---|---|---|
| G0 brief/risk | ผ่าน | `docs/agent-ops/briefs/2026-12-01-pilot-w1-audit.md` + `...-fixes-review.md` |
| G1 tests/tsc/build | ผ่าน | vitest 19 ไฟล์ / **323 เทสต์** · tsc EXIT=0 · build EXIT=0 |
| G2 compliance | ผ่าน | audit 2 โมเดล FAIL (fix 2+3) → แก้ → delta review **PASS** block 0/fix 0 → ยืนยันซ้ำ PASS |
| G3 docs/skills | ผ่าน | review/plan/brief + verify:agents PASS |
| G4 release | ผ่าน | CI `46897696294` success · Vercel success · prod 200 · tree clean |
| G5 human sign-off | **ยังไม่ผ่าน** | U1–U5 / FND-008 / พิมพ์จริง A4 |

## Findings ที่ปิด

| ID | เรื่อง | การแก้ |
|---|---|---|
| W1-F1 | ไม่มี safe-integer guard ในเส้นทางเงิน | `assertSafeSatang` + `assertIntegerSatang` ตรวจ input/output ของ `toSatang`/`sumSatang`/`proportionSat`/`pctOf`/`mulQty`; engine ตรวจ `material`/`labor`/`directCost`/`afterFactor`/ฐาน `swc`/`total` |
| W1-F2 | fallback noVat/rain ไม่ขึ้น `warnings` | push ลง `warnings` ทุกกรณี พร้อมคง `steps[].notes` และป้าย unverified |
| W1-F3 | ข้อความ “ทั้งสองเงื่อนไข” ไม่ตรงคอลัมน์ที่ใช้ | ข้อความ fallback ระบุคอลัมน์ที่ใช้จริง; `bothMsg` ขึ้นเฉพาะเมื่อใช้คอลัมน์ฝนชุก |

## Commands (รันหลัง rebase บน `origin/main`)

- `npx vitest run` → **19 ไฟล์ / 323 เทสต์ ผ่าน** · EXIT=0 (baseline 315 + 8)
- `npx tsc --noEmit` → EXIT=0
- `npm run build` → EXIT=0 (Next.js 15.5.29, 16 หน้า)
- `npm run verify:agents` → PASS agents=6 skills=8 references=8 · EXIT=0
- `git diff --check` → EXIT=0

## CI / Vercel / production

- CI run: `46897696294` (workflow `ci`) → success
- Vercel commit status: success — https://vercel.com/aiupitisi-7393/iserv-boq/F9S1fmXiGeAyAiLxuF6mXbrkgFbt
- Production smoke:
  - https://iserv-boq.vercel.app/ → 200
  - https://iserv-boq.vercel.app/rulesets → 200
  - https://iserv-boq.vercel.app/prices → 200
  - https://iserv-boq.vercel.app/projects → 200
- `git status` หลัง push: clean, `main` ตรงกับ `origin/main`

## Reviewer

- รอบ audit: `boq-compliance-reviewer` สองโมเดลแยก session
  - `opencode/seaglass-alpha-free` → FAIL, fix 2
  - `opencode/deepseek-v4.1-flash-free` → FAIL, fix 3
- รอบ delta: DeepSeek (session ใหม่) → **PASS** block 0 / fix 0 / note 8
- หลังเก็บ note 5 ข้อ → ยืนยันซ้ำ **PASS** block 0 / fix 0 / note 2 (ไม่บล็อก)

## Note คงเหลือ (ไม่บล็อก)

- helper `calcErrorCode` ซ้ำ 2 ไฟล์เทสต์
- assertion “ไม่มี fallback noVat” ผูกกับถ้อยคำ
- guard ใน UI caller ที่ไม่มี try (ค่าสุดโต่ง > 9.0e13 บาท)
- `pctOf` คูณ float ก่อนหารที่ยอดใกล้ `MAX_SAFE` (นอก delta)
- `factorFAt` interpolate ซ้ำกับ `lookupFactorF` (ต้องมี brief แยก)

## Unverified (คงไว้)

U1 ปร.3+VAT/เงินเผื่อ · U2 ตัวเลข ว 475/477/480/481 · U3 `ROUNDDOWN` · U4 ปร.3 กับสัญญา · U5 พิมพ์จริง A4 หลายหน้า · FND-008
U-06/U-11 reviewer ไม่ได้รันซ้ำ/ไม่เห็น diff — อ้างหลักฐาน lead; U-12 คอลัมน์ noVat แยกฝนชุกต้องเปิดต้นฉบับ
