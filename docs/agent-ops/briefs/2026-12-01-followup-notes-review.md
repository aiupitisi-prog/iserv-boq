# Review brief — follow-up notes N-01..N-06

Date: 1 ธ.ค. 2569 (2026-12-01)
Reviewer: `boq-compliance-reviewer` (session แยก, read-only)
Base: HEAD `5876513` + working tree (ยังไม่ commit)
ที่มา: note 6 ข้อจาก `docs/agent-ops/reviews/2026-11-26-pilot-w2-rereview.md`

## ขอบเขต

ตรวจเฉพาะการแก้ note N-01..N-06 และ regression ที่อาจเกิดกับเอกสารพิมพ์/เทสต์/เงิน
ไม่เปิด U1–U5 หรือ FND-008; FND-001..FND-007 ผ่านแล้วในรีวิวก่อนหน้า

## Diff

| ไฟล์ | Note | สาระ |
|---|---|---|
| `app/projects/[id]/docs/reg2569/reg2569-client.tsx` | N-01 | วันที่พิมพ์ใช้ `useState(() => new Date())` แทน `new Date()` ใน render |
| `reg2569-client.tsx` | N-02 | หัวพิมพ์แสดง “ไม่ทราบปี พ.ศ. — unverified” เมื่อ `rulesetBeYear()` เป็น null |
| `reg2569-client.tsx` | N-03 | บล็อกชุดกฎพิมพ์ `sourceDoc` และ checksum เต็ม (footer ยังตัดสั้น) |
| `lib/export-contract.test.ts` | N-04 | เพิ่ม `winningSat = 3,288,472` และ bahtText literal “สามหมื่นสองพันแปดร้อยแปดสิบสี่บาทเจ็ดสิบสองสตางค์” |
| `lib/ruleset-w481-meta.ts` | N-05 | เติม mirror notice เฉพาะ provenance `mirror-unverified` — ไม่ติดป้ายขัดกับ official |
| `lib/ruleset-w481-meta.test.ts` | N-05 | เพิ่มเทสต์ provenance official ไม่ถูกเติม mirror notice |
| `lib/calc/reduce.ts` | N-06 | ข้อความบล็อก ปร.3 แนะนำให้ลบแถวว่าง/ยอด 0 |

## หลักฐานการรัน

- `npx vitest run` → **19 ไฟล์ / 315 เทสต์ ผ่าน** · EXIT=0
- `npx tsc --noEmit` → EXIT=0
- `npm run build` → EXIT=0
- `npm run verify:agents` → PASS · EXIT=0
- `git diff --check` → EXIT=0
- ไม่มีไฟล์ GENERATED ถูกแก้

## จุดที่ขอตรวจ

1. N-01/02/03 — hook อยู่ก่อน conditional return ทั้งหมด; ไม่มี `new Date()` ใหม่ใน render; ข้อความปี/checksum/sourceDoc ถูกต้องและไม่ทำให้ layout เกิน A4 (ประเมินจากโค้ด)
2. N-04 — literal ตรงกับยอดจริง สะกดถูก และไม่ผูกกับสูตร implementation
3. N-05 — idempotent, ไม่ทับ provenance เดิม, official ไม่ได้ mirror notice, เส้นทาง `prepareImport` ยังผ่าน
4. N-06 — ข้อความยังระบุจำนวนรายการและไม่ทำให้เทสต์/ผู้ใช้เข้าใจผิด
5. Regression: guard ปร.3 ยังบล็อกทุกแถวรวมยอด 0; invariant เงินไม่เปลี่ยน

## ผลลัพธ์ที่ต้องการ

- Verdict `PASS` / `FAIL`
- จำนวน `block` / `fix` / `note` คงเหลือ + file:line
- ถ้า PASS: ระบุว่า N-01..N-06 ปิดได้ และ G2 ยังคงผ่านเมื่อรวมกับรีวิว 26 พ.ย. 2569
