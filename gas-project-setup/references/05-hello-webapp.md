# ขั้นที่ 5 ฝึกปฏิบัติ Hello Web App และขั้นที่ 6 วงจรประจำวัน

ผลลัพธ์: หน้าเว็บที่มีปุ่มกดแล้วแสดงเวลาจากเซิร์ฟเวอร์ Apps Script

## 5.1 สั่งงานใน session Local

ให้ผู้ใช้ส่งข้อความนี้ใน session แบบ Local เดิม (โฟลเดอร์ hello-webapp) ต่อจากขั้นที่ 4

```text
สร้าง Hello Web App ในโฟลเดอร์ src ดังนี้
- Code.gs มีฟังก์ชัน doGet ที่แสดงหน้า index.html และฟังก์ชัน getServerTime ที่คืนเวลาปัจจุบันของเซิร์ฟเวอร์เป็นข้อความ ตามเขตเวลา Asia/Bangkok
- index.html แสดงหัวข้อ Hello Web App ปุ่ม "ขอเวลาจากเซิร์ฟเวอร์" เมื่อกดให้เรียก google.script.run แล้วแสดงผลบนหน้า
- appsscript.json ตั้ง timeZone เป็น Asia/Bangkok, runtimeVersion เป็น V8 และ webapp ให้ executeAs เป็น USER_DEPLOYING และ access เป็น MYSELF
เมื่อเสร็จ commit และ push เข้ากิ่ง main โดยตรง ไม่ต้องเปิด pull request
```

ผลที่ควรเห็น: Claude รายงานว่าสร้างไฟล์ใน src และ push เข้า main แล้ว (ถ้าใช้ Cloud ภายใต้ Project จะได้ thread ที่ย้ายไป Ready for review และ pull request ให้ตรวจ)

## 5.2 ตรวจงานของ Claude

ให้ผู้ใช้ตรวจไฟล์ใน src (หรือการ์ด Changes) แล้วเทียบกับโค้ดอ้างอิง ถ้อยคำอาจต่างได้ แต่หลักการต้องตรงกัน

src/Code.gs

```javascript
function doGet() {
  return HtmlService.createHtmlOutputFromFile('index')
    .setTitle('Hello Web App');
}

function getServerTime() {
  return Utilities.formatDate(new Date(), 'Asia/Bangkok', 'yyyy-MM-dd HH:mm:ss');
}
```

src/index.html

```html
<!DOCTYPE html>
<html>
  <head>
    <base target="_top">
    <meta name="viewport" content="width=device-width, initial-scale=1">
  </head>
  <body>
    <h1>Hello Web App</h1>
    <button id="btn">ขอเวลาจากเซิร์ฟเวอร์</button>
    <p id="result"></p>
    <footer style="margin-top:2rem;font-size:.8rem;color:#666">พัฒนามาจากสกิล GAS-Development โดย ดร.นภศูล ศิริจันทร์</footer>
    <script>
      document.getElementById('btn').addEventListener('click', function () {
        google.script.run
          .withSuccessHandler(function (text) {
            document.getElementById('result').textContent = text;
          })
          .getServerTime();
      });
    </script>
  </body>
</html>
```

src/appsscript.json

```json
{
  "timeZone": "Asia/Bangkok",
  "exceptionLogging": "STACKDRIVER",
  "runtimeVersion": "V8",
  "webapp": {
    "executeAs": "USER_DEPLOYING",
    "access": "MYSELF"
  }
}
```

หากมีสิ่งที่ไม่ตรง ให้พิมพ์สั่งแก้ใน thread เดิม

## 5.3 ตรวจว่างานอยู่ใน main

เปิดหน้า repository บน GitHub ตรวจว่ากิ่ง main มีไฟล์ใน src ถ้า Claude push ขึ้นกิ่งอื่นหรือเปิด pull request ให้เอง (มักเกิดกับ session แบบ Cloud) ให้สั่งรวมเข้า main หรือกด Merge pull request แล้ว Confirm merge

## 5.4 ส่งขึ้น Apps Script

ในวิธีหลักให้สั่ง Claude ใน session Local เดิมว่า "ตรวจรายการไฟล์ที่จะส่ง แล้วส่งโค้ดใน src ขึ้น Apps Script" (คำสั่งที่ Claude รันเทียบเท่าด้านล่าง) ถ้าทำเองหรือโค้ดมาจาก Cloud ให้ `git pull` ก่อน

```powershell
cd C:\dev\hello-webapp
git pull
clasp show-file-status
clasp push
```

ผลที่ควรเห็น: clasp push แจ้งว่าส่งไฟล์สำเร็จ (ถ้า git pull มีผล จะแสดงไฟล์ใน src ที่เพิ่มเข้ามา) หาก clasp ถามเรื่องการเขียนทับ appsscript.json ให้ตอบ y หรือใช้ `clasp push -f`

อธิบายเหตุผลให้ผู้ใช้: clasp push เขียนทับทั้งโปรเจกต์บน script.google.com ด้วยไฟล์ในเครื่อง จึงไม่ควรแก้โค้ดในหน้าเว็บ Apps Script คู่กัน

## 5.5 สร้าง deployment และเปิดใช้งาน

สั่ง Claude ใน session Local ให้สร้าง deployment ใหม่ แสดง Deployment ID และเปิดที่อยู่เว็บแอป หรือพิมพ์เองดังนี้

```powershell
clasp create-deployment --description "v1 first release"
clasp list-deployments
clasp open-web-app
```

คำสั่งที่สองแสดง Deployment ID ให้ผู้ใช้จดไว้ ที่อยู่เว็บแอปมีรูปแบบ script.google.com/macros/s/DEPLOYMENT_ID/exec (บัญชีองค์กรอาจมี /a/macros/ชื่อโดเมน/ )

## 5.6 ทดสอบ

1. หากเบราว์เซอร์ขอสิทธิ์ ให้กด Review permissions แล้วอนุญาตด้วยบัญชีที่ใช้พัฒนา
2. ต้องเห็นหัวข้อ Hello Web App และปุ่ม ขอเวลาจากเซิร์ฟเวอร์
3. กดปุ่ม ต้องเห็นวันที่และเวลาตามเขตเวลา Bangkok ใต้ปุ่ม

access เป็น MYSELF ทำให้เฉพาะเจ้าของเปิดได้ ก่อนเปลี่ยนเป็น DOMAIN หรือ ANYONE ต้องอธิบายผลและให้ผู้ใช้ยืนยัน

## ขั้นที่ 6 วงจรทำงานประจำวัน

1. สั่งงานหรือแก้โค้ดใน session Local ให้ Claude commit และ push เข้า main
2. สั่งให้ Claude ส่งขึ้น Apps Script (clasp push) และอัปเดต deployment เดิม (ที่อยู่เว็บแอปไม่เปลี่ยน) เทียบเท่า `clasp update-deployment DEPLOYMENT_ID --description "v2 add feature"`
3. เปิดที่อยู่เว็บแอปและทดสอบ

ถ้าใช้ Cloud แทน ให้เพิ่มขั้น merge pull request บน GitHub และ `git pull` บนเครื่องก่อนส่งขึ้น Apps Script

ย้อนกลับเมื่อเวอร์ชันใหม่มีปัญหา

```powershell
clasp list-versions
clasp update-deployment DEPLOYMENT_ID --versionNumber 1
```

ข้อควรปฏิบัติ

- แก้โค้ดผ่าน Claude และ Git เป็นหลัก หากจำเป็นต้องแก้ในหน้าเว็บ Apps Script ให้ `clasp pull` ก่อนแล้วจึง commit
- เมื่อแก้ข้อผิดพลาดซ้ำ ให้สั่ง Claude จดจำข้อแก้ไขลงไฟล์ CLAUDE.md (หรือ project memory ถ้าใช้ Project)
- ไฟล์ที่ห้ามอัปโหลดขึ้น GitHub: .clasprc.json, ไฟล์ client secret หรือ creds, .env และรหัสผ่านหรือคีย์ในโค้ด (เก็บใน Script Properties)
