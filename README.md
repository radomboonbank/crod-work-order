# CROD Work Order

ระบบขอทำงานกับศูนย์นนทบุรีบน GitHub Pages

## การเข้าสู่ระบบและสิทธิ์

- Firebase Project `build-work-order-crod-radombon` และฐานข้อมูล `(default)`
- ผู้ใช้เข้าสู่ระบบด้วยบัญชี Google ที่ยืนยันแล้ว สิทธิ์ผูกกับ Firebase Authentication UID ใน `workOrderMembers/{uid}`
- กฎใน `firestore.rules` ใช้บทบาท `admin`, `center`, และ `unit` กับใบรายการ ประวัติ และสิทธิ์สมาชิก
- ใบรายการและประวัติเดิมอยู่ใน `tickets` และ `logs` ตามเดิม กฎใหม่ปิดการเข้าถึง `users` ซึ่งใช้เก็บรหัสผ่านเดิม

## ย้ายเว็บจริงออกจาก Test Mode

1. ตรวจสอบรายชื่อและบทบาทของผู้ใช้เดิมกับผู้ดูแลระบบ และยืนยันบัญชี Google ที่เจ้าของแต่ละบัญชีจะใช้ เก็บรายชื่อนี้นอก repository
2. ใน Firebase Authentication เปิดผู้ให้บริการ Google และเพิ่มโดเมน GitHub Pages ของเว็บจริงใน Authorized domains
3. ก่อนเตรียมสิทธิ์ในฐานข้อมูลจริง ให้จำกัดกฎ Test Mode เดิมไว้เฉพาะคอลเลกชัน `tickets`, `logs` และ `users` พร้อมวันหมดอายุเดิม เพื่อกันไคลเอนต์เข้าถึงหรือเขียน `workOrderMembers` ระหว่างเตรียมการ
4. ให้สมาชิกเข้าสู่ Firebase Authentication ด้วย Google ผ่านหน้าเว็บรุ่นใหม่ในสภาพแวดล้อมเตรียมการ แล้วตรวจสอบอีเมลกับ UID ในหน้า Authentication ก่อนสร้างเอกสารใน `workOrderMembers` ผ่าน Firebase Console อย่างน้อยหนึ่งบัญชีต้องมีบทบาท `admin` เอกสารแต่ละรายการมี `username` (ชื่อเดิม), `name`, `role`, `createdMs` (เลขจำนวนเต็ม) และ `createdText` (ข้อความวันที่สร้าง)
5. เมื่อเว็บใหม่และบัญชีพร้อม ให้เผยแพร่หน้าเว็บและกฎใหม่ในช่วงเดียวกัน โดยรันจากโฟลเดอร์ที่มี `firebase.json` หรือใช้แท็บ Rules ของฐานข้อมูล `(default)`

   ```sh
   firebase deploy --only firestore:rules --project build-work-order-crod-radombon
   ```

6. ตรวจว่าผู้ไม่เข้าสู่ระบบและบัญชี Google ที่ยังไม่ได้รับสิทธิ์อ่านใบรายการไม่ได้ ตรวจการอ่านด้วยบัญชีทั้งสามบทบาท และตรวจการสร้าง แก้ไข อนุมัติ ปิดงาน และลบด้วยข้อมูลทดสอบของแต่ละบทบาท
7. ผู้ดูแลระบบเพิ่ม แก้ไข และถอนสิทธิ์สมาชิกได้จากแท็บสมาชิก โดยใช้ UID ที่ตรงกับบัญชีใน Firebase Authentication

## ตรวจในเครื่อง

```sh
node --check app.js
node --check firebase-config.js
python -m http.server 8091
```

## การตั้งค่าจากระบบเดิม

การแจ้งเตือน Telegram ยังปิดอยู่ หากเคยเผยแพร่ Bot Token ให้เพิกถอนผ่าน BotFather และหากเปิดใช้งานใหม่ ให้เก็บ Token ไว้ใน backend ที่ตรวจ Firebase identity

ผู้ขอทำงานกรอกรหัสและข้อมูลได้ด้วยตนเอง ทะเบียนพนักงานอยู่นอก repository และรูปหน้าเข้าสู่ระบบอยู่ใน `assets`
