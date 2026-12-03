# ขั้นที่ 1 เตรียมบัญชี

ต้องมีบัญชีสามแห่งพร้อมใช้ ได้แก่ Claude, GitHub และ Google เพราะขั้นต่อๆ ไปต้องล็อกอินทั้งสามแห่ง

## 1.1 บัญชี Claude

1. เปิด claude.ai/code แล้วลงชื่อเข้าใช้ด้วยบัญชี claude.ai
2. มองหารายการ Projects ในแถบด้านข้าง หากไม่พบให้เปิดเมนู More
3. หากยังไม่พบ ผู้ใช้แผน Pro, Max และ Ultra ให้ลงชื่อเข้าคิวที่ claude.com/form/projects ส่วนแผน Team และ Enterprise ให้แจ้ง Owner ขององค์กรเปิดใช้ Projects

ผลที่ควรเห็น: มีรายการ Projects และปุ่ม New project ที่ claude.ai/code

หมายเหตุ: Projects อยู่ในช่วง public beta องค์กรที่เปิด HIPAA หรือ Zero Data Retention ใช้ไม่ได้ ผู้ใช้ Enterprise ต้องมี seat ที่ไม่ใช่ Lite

## 1.2 บัญชี GitHub

1. สมัครที่ github.com/signup แล้วยืนยันอีเมล
2. เปิดการยืนยันตัวตนสองขั้นตอน (2FA) ในหน้า Settings ของ GitHub
3. กลับมาที่ claude.ai/code ระบบจะแจ้งให้เชื่อมต่อ GitHub กดตามข้อความแล้วอนุมัติในหน้าของ GitHub จากนั้นระบบจะพากลับมา
4. แผน Team และ Enterprise ต้องให้ Owner เปิด GitHub connector ที่ Organization settings > Connectors ก่อน มิฉะนั้นจะไม่พบปุ่มเชื่อมต่อ

การติดตั้ง Claude GitHub App บน repository ทำในขั้นที่ 4

## 1.3 บัญชี Google และ Apps Script API

1. ลงชื่อเข้าใช้ script.google.com ด้วยบัญชี Google ที่จะใช้พัฒนา บัญชี Google Workspace ขององค์กรจะได้ที่อยู่เว็บแอปที่มีชื่อโดเมนอยู่ด้วย เช่น script.google.com/a/macros/ชื่อโดเมน/
2. เปิดหน้า script.google.com/home/usersettings
3. เปิดสวิตช์ Google Apps Script API ให้เป็น On
4. หากเป็นบัญชีองค์กรและสวิตช์ถูกล็อก หรือการล็อกอิน clasp ถูกบล็อกในขั้นที่ 3 ให้ขอผู้ดูแลระบบ Google Workspace อนุญาต OAuth client ID ของ clasp คือ `1072944905499-vm2v2i5dvn0a0d2o4ca36i1vge8cvbn0.apps.googleusercontent.com` หรือสร้าง GCP project ภายในองค์กรสำหรับ clasp ตามหัวข้อ "Bring your own project/credentials" ใน README ของ google/clasp (ตรวจ client ID นี้กับ README ฉบับปัจจุบันก่อนส่งให้ผู้ดูแล)

ผลที่ควรเห็น: สวิตช์ Google Apps Script API แสดงสถานะ On
