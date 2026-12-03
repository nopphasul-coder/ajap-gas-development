# ขั้นที่ 2 ติดตั้งโปรแกรมบน Windows

ติดตั้ง Node.js, Git, GitHub CLI, Visual Studio Code และ clasp วิธีที่ง่ายที่สุดคือ winget ซึ่งมากับ Windows 10 และ 11 ส่วนใหญ่ หากไม่มี winget ให้ใช้หัวข้อ 2.3

ก่อนสอน ให้ตรวจรุ่น LTS ล่าสุดของ Node.js ที่ nodejs.org หากมีเครื่องมือค้นเว็บ (ตอนเขียนสกิล Node.js 24 เป็น LTS และ clasp ต้องใช้ 22.0.0 ขึ้นไป)

## 2.1 เปิด PowerShell

1. กดปุ่ม Windows แล้วพิมพ์ PowerShell
2. เลือก Windows PowerShell แบบปกติ ไม่ต้องเลือก Run as administrator
3. ตรวจว่ามี winget ควรเห็นเลขเวอร์ชัน

```powershell
winget --version
```

## 2.2 ติดตั้งด้วย winget

พิมพ์ทีละบรรทัด รอให้แต่ละบรรทัดติดตั้งเสร็จ หากมีหน้าต่างขออนุญาตให้กดอนุญาต

```powershell
winget install OpenJS.NodeJS.LTS
winget install Git.Git
winget install GitHub.cli
winget install Microsoft.VisualStudioCode
```

OpenJS.NodeJS.LTS คือ Node.js รุ่น LTS ซึ่งเป็นรุ่นที่ควรใช้ เมื่อติดตั้งครบ ให้ปิดและเปิด PowerShell ใหม่ เพื่อให้ Windows รู้จักคำสั่งที่เพิ่งติดตั้ง

## 2.3 ติดตั้งด้วยตัวติดตั้งโดยตรง (หากไม่มี winget)

- Node.js: ดาวน์โหลดรุ่น LTS จาก nodejs.org/download
- Git: git-scm.com/download/win กด Next ตามค่าเริ่มต้นได้ทุกหน้า
- GitHub CLI: cli.github.com
- Visual Studio Code: code.visualstudio.com

## 2.4 ติดตั้ง clasp

```powershell
npm install -g @google/clasp
```

## 2.5 ตรวจสอบเวอร์ชัน

```powershell
node -v
npm -v
git --version
gh --version
clasp --version
```

ผลที่ควรเห็น: ทุกคำสั่งแสดงเลขเวอร์ชัน และ node -v ขึ้นต้นด้วย v22 หรือสูงกว่า หากคำสั่งใดไม่รู้จัก ให้ปิดและเปิด PowerShell ใหม่ แล้วดู `troubleshooting.md`

## 2.6 แอป Claude บนเดสก์ท็อป (ไม่บังคับ)

ดาวน์โหลดที่ claude.com/download แล้วใช้แท็บ Code ทำงานกับ Projects ได้เหมือนที่ claude.ai/code
