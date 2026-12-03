# ขั้นที่ 3 ตั้งค่าครั้งแรก

ทำครั้งเดียวต่อเครื่อง ใช้ PowerShell (หรือ Terminal) ที่เปิดใหม่จากขั้นที่ 2

## 3.1 ตั้งชื่อและอีเมลของ Git

Git ใช้ข้อมูลนี้ระบุว่าใครเป็นผู้แก้ไขโค้ด ให้ใช้ชื่อของผู้ใช้และอีเมลเดียวกับที่สมัคร GitHub

```powershell
git config --global user.name "ชื่อ นามสกุล"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
```

ตรวจผล ควรเห็นชื่อและอีเมลที่ตั้งไว้

```powershell
git config --global --list
```

## 3.2 ล็อกอิน GitHub ด้วย GitHub CLI

1. พิมพ์ gh auth login แล้วกด Enter
2. เลือก GitHub.com
3. เลือก HTTPS และตอบ Yes เมื่อถามว่าให้ Git ใช้ข้อมูลล็อกอินของ GitHub CLI
4. เลือก Login with a web browser แล้วคัดลอกรหัสแปดตัวที่แสดง
5. กด Enter เบราว์เซอร์จะเปิด วางรหัสแล้วกดอนุมัติ

```powershell
gh auth login
gh auth status
```

ผลที่ควรเห็น: gh auth status แสดงว่าล็อกอินเข้า github.com ด้วยชื่อผู้ใช้ของผู้ใช้

## 3.3 ล็อกอิน clasp ด้วยบัญชี Google

1. พิมพ์ clasp login แล้วกด Enter
2. เบราว์เซอร์จะเปิดหน้าล็อกอินของ Google ให้เลือกบัญชีเดียวกับที่เปิด Apps Script API ในขั้นที่ 1.3
3. กดอนุญาตสิทธิ์ที่ clasp ขอ
4. เมื่อเห็นข้อความว่าอนุญาตสำเร็จ ให้กลับมาที่ PowerShell

```powershell
clasp login
clasp show-authorized-user
```

ผลที่ควรเห็น: คำสั่งที่สองแสดงอีเมลของบัญชี Google ที่ล็อกอินอยู่

หากเบราว์เซอร์ไม่เปิดอัตโนมัติ ใช้ `clasp login --no-localhost` แล้วทำตามข้อความที่แสดง

คำเตือนที่ต้องบอกผู้ใช้ทุกครั้ง: clasp เก็บข้อมูลล็อกอินไว้ในไฟล์ `.clasprc.json` ในโฟลเดอร์ผู้ใช้ของเครื่อง ไฟล์นี้เทียบเท่ารหัสผ่านบัญชี Google ห้ามส่งให้ผู้อื่น ห้ามอัปโหลดขึ้น GitHub และห้ามวางในแชตหรือ project instructions
