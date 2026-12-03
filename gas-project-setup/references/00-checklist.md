# Checklist เตรียมความพร้อม

แสดงรายการนี้ให้ผู้ใช้ตอนเริ่ม และแสดงซ้ำพร้อมสถานะใหม่หลังจบแต่ละขั้น ใช้สัญลักษณ์ [x] สำหรับที่ทำแล้ว และ [ ] สำหรับที่ยังไม่ทำ

## บัญชี

- [ ] บัญชี Claude แผน Pro, Max, Ultra, Team หรือ Enterprise ที่ใช้ Claude Code ได้ (เห็นรายการ Projects ที่ claude.ai/code เฉพาะเมื่อจะใช้แบบ Cloud)
- [ ] บัญชี GitHub ที่ github.com
- [ ] บัญชี Google ที่ใช้เขียน Apps Script (บัญชีองค์กรอาจต้องให้ผู้ดูแลอนุญาต clasp)
- [ ] เปิด Google Apps Script API ที่ script.google.com/home/usersettings

## โปรแกรมบนเครื่อง

- [ ] Node.js รุ่น LTS (clasp ต้องใช้ 22.0.0 ขึ้นไป)
- [ ] Git
- [ ] clasp
- [ ] GitHub CLI (ไม่บังคับ แต่ช่วยให้ล็อกอิน GitHub ง่ายขึ้น)
- [ ] Visual Studio Code (ไม่บังคับ)
- [ ] แอป Claude บนเดสก์ท็อป (ไม่บังคับ ใช้ผ่านเบราว์เซอร์ได้)

## การตั้งค่า

- [ ] ตั้งชื่อและอีเมลของ Git แล้ว
- [ ] ล็อกอิน GitHub CLI สำเร็จ
- [ ] ล็อกอิน clasp สำเร็จ
- [ ] สร้าง repository บน GitHub แล้ว
- [ ] ผูกโปรเจกต์ Apps Script กับโฟลเดอร์ src สร้าง CLAUDE.md และ push เข้ากิ่ง main แล้ว
- [ ] (ทางเลือก ใช้เมื่อจะทำแบบ Cloud) ติดตั้ง Claude GitHub App สร้าง Project และใส่ project instructions แล้ว

## ผลสุดท้าย

- [ ] Hello Web App เปิดที่อยู่ /exec ได้ และกดปุ่มแล้วเห็นเวลา
