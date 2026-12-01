# Compliance review — follow-up notes N-01..N-06

Date: 1 ธ.ค. 2569 (2026-12-01)
Reviewer: `boq-compliance-reviewer` (session แยก, read-only, model `seaglass-alpha-free`)
Scope: working tree หลังแก้ note จาก `docs/agent-ops/reviews/2026-11-26-pilot-w2-rereview.md`
Brief: `docs/agent-ops/briefs/2026-12-01-followup-notes-review.md`
Base: HEAD `5876513`

Verdict: **PASS** — block 0 / fix 0 / note 0
G2 ยังผ่านเมื่อรวมรีวิว 26 พ.ย. 2569 (FND-001..FND-007 PASS)

## ผลการปิด note

| Note | File:line | ผล |
|---|---|---|
| N-01 | `reg2569-client.tsx:203-204,283` | `printedOn = useState(() => new Date())`; `today = thDate(printedOn)`; hooks ก่อน conditional return; ไม่มี `new Date()` ใหม่ใน render (ที่เหลืออยู่ใน event handler) |
| N-02 | `reg2569-client.tsx:358` | print-header แสดง “ไม่ทราบปี พ.ศ. — unverified” เมื่อ `rulesetBeYear()` เป็น null; ไม่ hardcode 2569 |
| N-03 | `reg2569-client.tsx:149-175` | บล็อกชุดกฎพิมพ์ `sourceDoc`, checksum เต็ม, effectiveFrom, provenance, notices; footer ยังตัดสั้น |
| N-04 | `lib/export-contract.test.ts:176-181` | `winningSat = 3,288,472`; literal “สามหมื่นสองพันแปดร้อยแปดสิบสี่บาทเจ็ดสิบสองสตางค์”; ไม่ใช้ `bahtText()` สร้าง expected |
| N-05 | `lib/ruleset-w481-meta.ts:13-29` | เติม mirror notice เฉพาะ provenance `mirror-unverified`; official ไม่ถูกติดป้าย; idempotent; ไม่แตะ checksum/ตาราง |
| N-06 | `lib/calc/reduce.ts:170-175` | ข้อความบล็อก ปร.3 แนะนำลบแถวว่าง/ยอด 0; guard ยังบล็อกทุกแถว |

## Regression

- FND-001..FND-007 ไม่ regress; guard ปร.3 ยังใช้ `specialExpenses.length > 0` ไม่กรอง amount
- Money invariants ไม่เปลี่ยน: N-01..N-03 display-only, N-04 test-only, N-05 metadata-only, N-06 message-only
- ไม่แตะ `lib/calc/money.ts`, `lib/calc/compute.ts`, `lib/report2569.ts`, `lib/export-contract.ts`, `lib/export-reg2569.ts`
- ไม่มีไฟล์ GENERATED ถูกแก้; helper W481 ไม่แตะตัวเลข/checksum/effectiveFrom
- disclaimer/provenance บนเอกสารพิมพ์ไม่ถูกลบ

## หลักฐานการรัน (lead)

- `npx vitest run` → 19 ไฟล์ / **315 เทสต์** ผ่าน · EXIT=0
- `npx tsc --noEmit` → EXIT=0
- `npm run build` → EXIT=0
- `npm run verify:agents` → PASS · EXIT=0
- `git diff --check` → EXIT=0

## Unverified (คงไว้)

U1 ปร.3+VAT/เงินเผื่อ · U2 ตัวเลข ว 475/477/480/481 · U3 `ROUNDDOWN` · U4 แนวทาง ปร.3 กับสัญญา · U5 พิมพ์จริง A4 หลายหน้า (รวม layout หลัง N-03) · FND-008
— รีวิวนี้ไม่ปิด U1–U5, FND-008, G5 หรือ G4
