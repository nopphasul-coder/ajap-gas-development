# แก้ปัญหาที่พบบ่อย

จับคู่อาการกับแถว แล้วขอข้อความผิดพลาดแบบครบถ้วนจากผู้ใช้ก่อนแนะนำ หากอาการไม่อยู่ในตาราง ให้ตรวจเอกสารทางการของเครื่องมือนั้น อย่าเดา

| อาการ | สาเหตุที่พบบ่อย | วิธีแก้ |
| --- | --- | --- |
| ไม่รู้จักคำสั่ง node, git, gh หรือ clasp | ระบบยังไม่โหลดตำแหน่งโปรแกรมที่เพิ่งติดตั้ง | ปิดและเปิด PowerShell ใหม่ หากยังไม่หายให้รีสตาร์ทเครื่อง |
| PowerShell แจ้งว่าการรันสคริปต์ถูกปิดเมื่อเรียก clasp หรือ npm | นโยบายการรันสคริปต์ของ Windows | รันคำสั่งเดียวกันใน Command Prompt หรือพิมพ์ `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` ซึ่งมีผลเฉพาะผู้ใช้ของเครื่อง (อธิบายผลก่อนให้ทำ) |
| ติดตั้งหรือรัน clasp ไม่ได้ และ node -v ต่ำกว่า v22 | clasp ต้องใช้ Node.js 22.0.0 ขึ้นไป | ติดตั้ง Node.js รุ่น LTS ใหม่ตามขั้นที่ 2 |
| clasp แจ้งว่ายังไม่ได้เปิด Apps Script API | สวิตช์ยังเป็น Off | เปิดที่ script.google.com/home/usersettings รอสักครู่แล้วลองใหม่ |
| clasp login ถูกบล็อกหรือขึ้นว่าแอปไม่ได้รับอนุญาต | บัญชีองค์กรจำกัดแอปภายนอก | ขอผู้ดูแลระบบอนุญาต client ID ของ clasp ตามขั้นที่ 1.3 หรือใช้ OAuth client ขององค์กรกับ `clasp login --creds ไฟล์.json` |
| clasp login เปิดเบราว์เซอร์ไม่ได้ | ไม่มีเบราว์เซอร์เริ่มต้น หรือพอร์ตถูกใช้อยู่ | ใช้ `clasp login --no-localhost` แล้วทำตามข้อความ |
| session แบบ Local ถามสิทธิ์โฟลเดอร์ที่ไม่ตรงกับที่ตั้งใจ หรือแจ้งว่าเพิ่มโฟลเดอร์ไม่ได้อีก | ส่ง prompt ในหน้า Project หรือเลือกโฟลเดอร์กว้างเกินไป หรือเครื่องมีโฟลเดอร์ที่อนุญาตไว้เต็ม | กด Deny แล้วเปิด session ใหม่จากแท็บ Code โดยเลือกเฉพาะโฟลเดอร์ของโปรเจกต์ ลบโฟลเดอร์ที่ไม่ใช้ใน Manage folders อ่านชื่อโฟลเดอร์ก่อนกด Allow once |
| Claude push ขึ้นกิ่งอื่นหรือเปิด pull request ทั้งที่สั่งให้เข้า main โดยตรง | session แบบ Cloud หรือสิทธิ์ของ GitHub App จำกัดการ push เข้า main | พิมพ์ "รวมกิ่งนั้นเข้า main" หรือกด Merge pull request บน GitHub แล้วทำงานต่อใน session Local |
| ไม่พบ repository ในหน้าสร้างโปรเจกต์ | ยังไม่ได้ติดตั้ง Claude GitHub App หรือการติดตั้งไม่รวม repository นี้ | ติดตั้งที่ github.com/apps/claude/installations/new แล้วตรวจที่ github.com/settings/installations ว่า Repository access มี repository นี้ |
| thread แจ้งว่าไม่มีสิทธิ์เข้าถึง repository | Claude GitHub App ไม่ได้ติดตั้ง ถูกระงับ หรือบัญชี GitHub ที่เชื่อมไม่มีสิทธิ์ push | แก้ตามปุ่มที่ข้อความแสดง แล้วสั่งให้ Claude เปิด thread ใหม่สำหรับงานเดิม |
| thread ดูเหมือนค้าง ไม่มีข้อความใหม่ | โดยปกติยังทำงานอยู่ เพราะ Claude ไม่รายงานทุกขั้นตอน หรือ thread รอคำตอบเรื่องสิทธิ์ | เปิด thread ดูสถานะ และตอบคำขออนุมัติในตัว thread เอง |
| git push ถูกปฏิเสธหรือถามรหัสผ่าน | ยังไม่ได้ล็อกอิน GitHub บนเครื่อง | รัน gh auth login แล้วตรวจด้วย gh auth status |
| เปิดเว็บแอปแล้วขึ้น Script function not found: doGet | ยังไม่ได้ push หรือ Code.gs ไม่มี doGet | รัน clasp show-file-status และ clasp push ตรวจโค้ด แล้วอัปเดต deployment |
| เปิดเว็บแอปแล้วเห็นโค้ดเก่า | deployment ยังชี้ไปเวอร์ชันเดิม | รัน clasp update-deployment DEPLOYMENT_ID |
| โควตาของแผนหมดเร็ว | แต่ละ thread คือเซสชันเต็มรูปแบบ และหลาย thread ทำงานพร้อมกัน | ขอให้ Claude รันทีละไม่กี่ thread และดู Project settings > Usage |
