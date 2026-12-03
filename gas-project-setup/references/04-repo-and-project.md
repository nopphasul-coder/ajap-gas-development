# ขั้นที่ 4 สร้าง repository เชื่อม Apps Script และสร้าง Project

## 4.1 สร้าง repository บน GitHub

เอกสารทางการระบุว่า cloud session ทำงานกับ repository ที่มีอยู่แล้ว จึงต้องสร้างพร้อม README ก่อน

1. เปิด github.com/new
2. ช่อง Repository name ใส่ hello-webapp (ตัวพิมพ์เล็กและขีดกลาง)
3. เลือก Private
4. ติ๊ก Add a README file
5. กด Create repository

## 4.2 ติดตั้ง Claude GitHub App

1. เปิด github.com/apps/claude/installations/new
2. เลือกบัญชี GitHub ของผู้ใช้
3. เลือก Only select repositories แล้วเลือก hello-webapp
4. กด Install

หาก repository อยู่ใน GitHub organization เจ้าของ organization อาจต้องอนุมัติการติดตั้งก่อน ถ้า organization บังคับ SAML SSO ต้องเชื่อม GitHub ใหม่และอนุญาตแอปของ Claude สำหรับ organization นั้น

## 4.3 โคลน repository และผูกกับ Apps Script

ทำบนเครื่องของผู้ใช้ เพราะ clasp ต้องใช้การล็อกอิน Google จากขั้นที่ 3 แทน USERNAME ด้วยชื่อผู้ใช้ GitHub

```powershell
mkdir C:\dev
cd C:\dev
gh repo clone USERNAME/hello-webapp
cd hello-webapp
```

สร้างโฟลเดอร์ src และโปรเจกต์ Apps Script ที่ผูกกับโฟลเดอร์นี้

```powershell
mkdir src
clasp create-script --type standalone --title "Hello Web App" --rootDir ./src
```

ทางเลือก: ถ้าแอปต้องใช้ Google Sheet เป็นฐานข้อมูล (เช่น บทที่ 3 ของคู่มือ) ให้ผู้ใช้สร้าง Google Sheet แล้วเปิด Extensions > Apps Script เปลี่ยนชื่อโปรเจกต์ และคัดลอก Script ID จาก Project Settings จากนั้นใช้คำสั่งนี้แทน create-script (สคริปต์ที่ได้ผูกกับชีตนั้น)

```powershell
clasp clone SCRIPT_ID --rootDir ./src
```

ถ้า Claude สร้าง .clasp.json ใน repository ให้แล้ว (มี scriptId และ rootDir) ไม่ต้อง clone ให้ git pull แล้ว clasp push ได้เลย

ผลที่ควรเห็น: clasp แจ้งว่าสร้างสคริปต์สำเร็จพร้อมลิงก์ไป script.google.com และมีไฟล์ .clasp.json ในโฟลเดอร์โครงงาน ให้ตรวจโฟลเดอร์ src ด้วย `dir src` ซึ่งโดยปกติจะมี appsscript.json

สร้าง .gitignore กันไฟล์ที่ไม่ควรอัปโหลด (ใช้ -Encoding ascii เพื่อเลี่ยงอักขระซ่อนที่ PowerShell รุ่นเก่าเติมให้)

```powershell
Set-Content -Path .gitignore -Encoding ascii -Value ".clasprc.json","node_modules/",".env","*.log"
```

ตรวจรายการไฟล์ที่ clasp จะส่งขึ้น แล้วบันทึกและอัปโหลด

```powershell
clasp show-file-status
git add .
git commit -m "Link Apps Script project with clasp"
git push
```

ผลที่ควรเห็น: หน้า repository บน GitHub แสดงโฟลเดอร์ src และไฟล์ .clasp.json และ .gitignore ค่า scriptId ใน .clasp.json ไม่ใช่รหัสผ่าน แต่ควรเก็บ repository เป็น Private

หากต้องใช้ไฟล์ client secret หรือ creds จาก Google Cloud ให้เก็บนอกโฟลเดอร์โครงงาน หรือเพิ่มชื่อไฟล์ใน .gitignore

## 4.4 สร้าง Project ใน Claude Code

1. เปิด claude.ai/code หรือแท็บ Code ของแอปเดสก์ท็อป
2. เลือก Projects ในแถบซ้าย แล้วเลือก New project
3. ช่อง Name ใส่ Hello Web App
4. ช่อง What do you want to work on? ใส่ "สร้างและดูแล Google Apps Script web app ชื่อ Hello Web App"
5. ในช่อง Context กด + แล้วเลือก repository hello-webapp
6. เปิดตัวเลือก Project coordinator ทิ้งไว้ หากปิดจะได้โปรเจกต์แบบคลาสสิกที่ไม่มี thread
7. กด Create project

Claude อาจเริ่มทำงานเองหนึ่งรอบ เช่น เปิด thread สำรวจ repository และแสดง Setup recommendations ให้ปิดข้อที่ไม่ต้องการ แล้วกด Update setup หรือข้ามได้ รอบนี้ใช้โควตาของแผน

## 4.5 ใส่ project instructions

1. คลิกไอคอนฟันเฟืองที่ส่วนหัวของโปรเจกต์เพื่อเปิด Project settings
2. ไปที่ Memory > Project instructions
3. วางข้อความจากไฟล์ `assets/project-instructions-th.txt` (ยาวได้ไม่เกิน 16,000 ตัวอักษร) แล้วบันทึก

ถามผู้ใช้ก่อนว่าต้องการคำลงท้ายแบบใด (ครับ ค่ะ หรือไม่ใช้) แล้วแก้บรรทัดภาษาในข้อความให้ตรง

การเปลี่ยน project instructions มีผลกับ thread ใหม่เท่านั้น ไม่กระทบ thread ที่กำลังรัน
