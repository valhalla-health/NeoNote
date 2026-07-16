# Security Checklist: Frontend Logic Leak Audit

Checklist สำหรับตรวจก่อน deploy ทุกครั้ง เพื่อป้องกัน business logic, credential,
หรือข้อมูลผู้ป่วยรั่วไหลไปอยู่ใน frontend / browser

> **หลักการสำคัญ:** อะไรที่เป็นความลับจริง (algorithm ทางคลินิก, credential, ข้อมูลผู้ป่วย)
> ต้องไม่เคยถูกส่งไปที่ browser ตั้งแต่แรก — ไม่ใช่แค่ซ่อนหรือ obfuscate หลังจากส่งไปแล้ว
> การแก้ที่ถูกต้องคือย้าย logic/ข้อมูลนั้นไปคำนวณ/กรองที่ backend ก่อนตอบกลับ ไม่ใช่การลบ
> ออกจาก UI เฉยๆ

**สถานะ ณ ตอนนี้:** repo `valhalla-health/NeoNote` ยังไม่มี frontend/backend application
code (มีแค่ `.claude/` skill folder) เอกสารนี้จึงเป็น template ที่พร้อมใช้ทันทีที่เริ่มมี
โค้ดจริง — รันทั้ง 3 รอบซ้ำทุกครั้งก่อน deploy

---

## รอบที่ 1 — Source Code Audit

สแกนโฟลเดอร์ frontend (`src`, `components`, `pages`, `app`, ฯลฯ) หา:

### Credentials / secrets ที่ hardcode
- [ ] API key / token รูปแบบทั่วไป: `sk-`, `pk_live_`, `AKIA`, `ghp_`, `Bearer `, JWT (`eyJ...`)
- [ ] ตัวแปรชื่อ `API_KEY`, `SECRET`, `TOKEN`, `PASSWORD`, `PRIVATE_KEY` ที่ถูก assign ค่าตรงๆ
      แทนที่จะอ่านจาก env/secret manager
- [ ] connection string ของ database (`postgres://`, `mongodb://`, ฯลฯ) ในโค้ด frontend
- [ ] third-party service key (Firebase, Sentry DSN ที่มีสิทธิ์เขียน, S3 credentials, LINE/Facebook
      app secret — ไม่ใช่ public client id)
- [ ] `.env` หรือไฟล์ config ที่มี secret ถูก commit เข้า git และถูก bundle เข้า build
      (เช่น import ตรงจาก `.env.local` แทนที่จะผ่าน build-time public var)

### Business logic / algorithm ที่ควรอยู่ backend
- [ ] สูตรคำนวณ scoring ทางคลินิก (เช่น APGAR, NICU risk score, early warning score, dosing
      calculation) ที่ implement เป็น JS/TS ฝั่ง client
- [ ] logic ตัดสินใจที่มีผลทางคลินิก (เช่น "ถ้า SpO2 < X และ HR > Y ให้ขึ้น emergency alert")
      ที่ทำใน frontend แทนที่จะให้ backend ตัดสินและส่งผลลัพธ์มา
- [ ] validation/threshold ที่เป็น clinical judgement (ค่าปกติ/ผิดปกติของ vital signs, cutoff
      สำหรับ drug dosage) ฝังอยู่ใน component แทนที่จะดึงจาก backend/config กลาง
- [ ] pricing, billing, หรือ business-rule calculation อื่นที่กระทบรายได้/สิทธิ์การเข้าถึง

### Comment ที่รั่วไหล internal logic
- [ ] comment ที่อธิบายสูตรคำนวณ, threshold, หรือเหตุผลเชิง business ที่ไม่ควรเปิดเผยต่อ
      สาธารณะ (เช่น `// ถ้า risk score > 7.5 คือ critical ตาม protocol ภายในของ รพ. X`)
- [ ] `TODO` / `FIXME` ที่พูดถึงช่องโหว่ ("ยังไม่ validate", "bypass ชั่วคราว") ที่ยังไม่ปิด
- [ ] ชื่อ internal system, endpoint, หรือ infra ที่ไม่จำเป็นต้องรู้ฝั่ง client

**เครื่องมือช่วยสแกน (ตัวอย่าง):** `grep -rEn "sk-[a-zA-Z0-9]{20,}|AKIA[0-9A-Z]{16}|-----BEGIN (RSA |EC )?PRIVATE KEY-----|password\s*=\s*['\"]" src/`
หรือใช้ secret scanner เช่น `gitleaks`/`trufflehog` รันกับ diff ก่อน merge ทุกครั้ง

---

## รอบที่ 2 — Build Output Audit

เป้าหมาย: ยืนยันว่าสิ่งที่ browser โหลดจริงหลัง build ไม่มี string จากรอบที่ 1 หลงเหลือ
(source ลบแล้วแต่ build cache หรือ third-party bundle อาจยังมี)

- [ ] รัน `npm run build` (หรือคำสั่ง build ของ project) แบบ clean build (ลบ `dist`/`build`/
      `.next` cache เก่าก่อน เพื่อไม่ให้เจอ false negative จาก cache ค้าง)
- [ ] ค้นหา string เดียวกับรอบที่ 1 ในไฟล์ output แม้จะ minify แล้ว:
      `grep -rEn "<pattern เดิม>" dist/` หรือ `build/`
- [ ] เช็ค source maps (`*.map`) ที่อาจถูก deploy ขึ้น production โดยไม่ตั้งใจ — เผยโค้ดต้นฉบับ
      รวมถึง comment ทั้งหมดที่ minify ซ่อนไว้
- [ ] เช็ค bundle ของ third-party/vendor chunk ด้วย ไม่ใช่แค่ chunk ของโค้ดตัวเอง (secret อาจ
      หลุดผ่าน dependency ที่ inline config ผิดที่)
- [ ] ยืนยันว่า environment variable ที่ inject เข้า build (`NEXT_PUBLIC_*`, `VITE_*`,
      `REACT_APP_*`) มีเฉพาะค่าที่ตั้งใจให้ public จริงๆ — prefix พวกนี้แปลว่าค่าจะถูก bundle
      เข้า client เสมอ

---

## รอบที่ 3 — API Response Audit

เป้าหมาย: เช็คว่า backend ส่งข้อมูลเกินความจำเป็นให้ frontend หรือไม่ (over-fetching /
over-exposing fields)

วิธีทำ: เปิด DevTools → Network tab → ดู response JSON จริงของแต่ละ endpoint แล้วเทียบกับ
สิ่งที่หน้าเว็บแสดงผลจริง

- [ ] field ที่ backend ส่งมาแต่ frontend ไม่เคยใช้แสดงผล → ถือเป็นความเสี่ยง เพราะ user เปิด
      devtools เห็นได้ทันที (เช่น ข้อมูลผู้ป่วยรายอื่นที่ติดมาจาก join, internal id ของ รพ./แพทย์
      ที่ไม่จำเป็น, raw score/threshold ที่ใช้ตัดสินใจภายใน)
- [ ] response มี field ที่เป็นข้อมูลผู้ป่วยจากคนอื่นที่ user ปัจจุบันไม่มีสิทธิ์เห็นหรือไม่
      (broken object level authorization / IDOR ผ่านการ over-fetch)
- [ ] endpoint ที่ list ข้อมูล (เช่น patient list, note list) ส่ง full record มาแล้วค่อย filter
      ที่ frontend หรือไม่ — ควรให้ backend filter/project field ตั้งแต่ query
- [ ] error response หลุด stack trace, query string, หรือ internal path ของ server หรือไม่
- [ ] response header เผย internal infra (เวอร์ชัน framework, internal hostname) เกินจำเป็น

**บันทึกผล:** ทุก field ที่พบว่าเกินความจำเป็น ให้เปิด ticket แก้ที่ backend (เพิ่ม field
selection/DTO เฉพาะที่ frontend ใช้จริง) — ห้ามแก้แค่ฝั่ง frontend ไม่ให้แสดงผล เพราะข้อมูล
ยังอยู่ใน response ที่ inspect ได้อยู่ดี

---

## Sign-off ก่อน deploy

- [ ] รอบที่ 1-3 ผ่านหมด ไม่มี finding ที่ severity สูงค้างอยู่
- [ ] finding ที่พบถูกแก้ที่ backend/source-of-truth จริง ไม่ใช่แค่ซ่อนใน UI
- [ ] เพิ่ม pattern ใหม่ที่เจอ (ถ้ามี) เข้า checklist นี้เพื่อใช้ตรวจซ้ำรอบถัดไป
