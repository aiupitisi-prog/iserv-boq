# Release evidence — follow-up notes N-01..N-06

Date: 1 ธ.ค. 2569 (2026-12-01)
Commit: `63f0988f629b725a61554bc93bca22e09489df6b`
Branch: `main`
Scope: ปิด note 6 ข้อจาก re-review 26 พ.ย. 2569 (display/test/metadata — ไม่แตะเงิน)

## Gate status

| Gate | ผล | หลักฐาน |
|---|---|---|
| G0 brief/risk | ผ่าน | `docs/agent-ops/briefs/2026-12-01-followup-notes-review.md` (R1/R2/R3 ตามไฟล์) |
| G1 tests/tsc/build | ผ่าน | vitest 19 ไฟล์ / 315 เทสต์ · tsc EXIT=0 · build EXIT=0 |
| G2 compliance | ผ่าน | `docs/agent-ops/reviews/2026-12-01-followup-notes.md` — block 0 / fix 0 / note 0; G2 ยังผ่านรวมรีวิว 26 พ.ย. 2569 |
| G3 docs/skills | ผ่าน | review + open questions + verify:agents PASS |
| G4 release | ผ่าน | CI `46635707680` success · Vercel success · prod 200 · tree clean |
| G5 human sign-off | **ยังไม่ผ่าน** | U1–U5 / FND-008 / พิมพ์จริง A4 (U5) ตามเดิม |

## Commands (รันหลัง rebase บน `origin/main`)

- `npx vitest run` → **19 ไฟล์ / 315 เทสต์ ผ่าน** · EXIT=0
- `npx tsc --noEmit` → EXIT=0
- `npm run build` → EXIT=0 (Next.js 15.5.29, 16 หน้า)
- `npm run verify:agents` → PASS agents=6 skills=8 references=8 · EXIT=0
- `git diff --check` → EXIT=0

## CI / Vercel / production

- CI run: `46635707680` (workflow `ci`) → success
- Vercel commit status: success — https://vercel.com/aiupitisi-7393/iserv-boq/6kK7Ljn4kvVy2n8q2jcsaXzWP3Ct
- Production smoke:
  - https://iserv-boq.vercel.app/ → 200
  - https://iserv-boq.vercel.app/rulesets → 200
  - https://iserv-boq.vercel.app/prices → 200
  - https://iserv-boq.vercel.app/projects → 200
- `git status` หลัง push: clean, `main` ตรงกับ `origin/main`

## สิ่งที่แก้

- **N-01** — วันที่พิมพ์ reg2569 ใช้ state ครั้งเดียว (`useState(() => new Date())`) ไม่เรียกใน render
- **N-02** — หัวพิมพ์แสดง “ไม่ทราบปี พ.ศ. — unverified” เมื่อ `rulesetBeYear()` เป็น null
- **N-03** — บล็อกชุดกฎพิมพ์ `sourceDoc` และ checksum เต็ม (footer ยังตัดสั้น)
- **N-04** — contract test ใช้ `winningSat = 3,288,472` และ bahtText literal (ไม่ tautology)
- **N-05** — helper W481 เติม mirror notice เฉพาะ provenance `mirror-unverified`; official ไม่ถูกติดป้ายขัด
- **N-06** — ข้อความบล็อก ปร.3 แนะนำลบแถวว่าง/ยอด 0; guard ยังบล็อกทุกแถว

## Reviewer

- `boq-compliance-reviewer` แบบ read-only/context ใหม่
- รอบนี้ใช้ free model `seaglass-alpha-free` เนื่องจาก quota ของโมเดลก่อนหน้าหมด (permissions/agent เดิม ไม่เปลี่ยน)
- Verdict PASS — block 0 / fix 0 / note 0

## Unverified (คงไว้)

U1 ปร.3+VAT/เงินเผื่อ · U2 ตัวเลข ว 475/477/480/481 · U3 `ROUNDDOWN` · U4 แนวทาง ปร.3 กับสัญญา · U5 พิมพ์จริง A4 หลายหน้า (รวม layout หลัง N-03) · FND-008
