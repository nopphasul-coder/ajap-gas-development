# ขั้นที่ 5 ฝึกปฏิบัติ Hello Web App และขั้นที่ 6 วงจรประจำวัน

ผลลัพธ์: หน้าเว็บที่มีปุ่มกดแล้วแสดงเวลาจากเซิร์ฟเวอร์ Apps Script

## 5.1 สั่งงานใน Project

ให้ผู้ใช้พิมพ์ข้อความนี้ที่หน้าต่างหลักของ Project

```text
สร้าง Hello Web App ในโฟลเดอร์ src ดังนี้
- Code.gs มีฟังก์ชัน doGet ที่แสดงหน้า index.html และฟังก์ชัน getServerTime ที่คืนเวลาปัจจุบันของเซิร์ฟเวอร์เป็นข้อความ ตามเขตเวลา Asia/Bangkok
- index.html แสดงหัวข้อ Hello Web App ปุ่ม "ขอเวลาจากเซิร์ฟเวอร์" เมื่อกดให้เรียก google.script.run แล้วแสดงผลบนหน้า
- appsscript.json ตั้ง timeZone เป็น Asia/Bangkok, runtimeVersion เป็น V8 และ webapp ให้ executeAs เป็น USER_DEPLOYING และ access เป็น MYSELF
เมื่อเสร็จให้เปิด draft pull request
```

ผลที่ควรเห็น: thread ใหม่อยู่ในแผง Overview กลุ่ม Working และเมื่อเสร็จย้ายไป Ready for review

## 5.2 ตรวจงานของ thread

ให้ผู้ใช้ดูการ์ด Changes แล้วเทียบกับโค้ดอ้างอิง ถ้อยคำอาจต่างได้ แต่หลักการต้องตรงกัน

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

หากมีสิ่งที่ไม่ตรง ให้พิมพ์แก้ในช่อง Steer this thread ของ thread นั้นโดยตรง

## 5.3 รวมงานเข้า main

1. ในหน้า thread คลิกลิงก์ pull request เพื่อเปิดบน GitHub
2. หากเป็น draft ให้กด Ready for review
3. กด Merge pull request แล้วกด Confirm merge

## 5.4 ดึงโค้ดลงเครื่องและส่งขึ้น Apps Script

```powershell
cd C:\dev\hello-webapp
git pull
clasp show-file-status
clasp push
```

ผลที่ควรเห็น: git pull แสดงไฟล์ใน src ที่เพิ่มเข้ามา และ clasp push แจ้งว่าส่งไฟล์สำเร็จ หาก clasp ถามเรื่องการเขียนทับ appsscript.json ให้ตอบ y หรือใช้ `clasp push -f`

อธิบายเหตุผลให้ผู้ใช้: clasp push เขียนทับทั้งโปรเจกต์บน script.google.com ด้วยไฟล์ในเครื่อง จึงไม่ควรแก้โค้ดในหน้าเว็บ Apps Script คู่กัน

## 5.5 สร้าง deployment และเปิดใช้งาน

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

1. สั่งงานใหม่ที่หน้าต่างหลัก หรือแก้ทิศทางงานที่ thread ทำอยู่ในช่อง Steer this thread
2. เมื่อ thread อยู่ในกลุ่ม Ready for review ให้ตรวจ แล้ว merge pull request บน GitHub
3. บนเครื่อง `cd C:\dev\hello-webapp` แล้ว `git pull`
4. `clasp push`
5. อัปเดต deployment เดิม (ที่อยู่เว็บแอปไม่เปลี่ยน): `clasp update-deployment DEPLOYMENT_ID --description "v2 add feature"`
6. เปิดที่อยู่เว็บแอปและทดสอบ

ย้อนกลับเมื่อเวอร์ชันใหม่มีปัญหา

```powershell
clasp list-versions
clasp update-deployment DEPLOYMENT_ID --versionNumber 1
```

ข้อควรปฏิบัติ

- แก้โค้ดผ่าน Project และ Git เป็นหลัก หากจำเป็นต้องแก้ในหน้าเว็บ Apps Script ให้ `clasp pull` ก่อนแล้วจึง commit
- เมื่อแก้ข้อผิดพลาดซ้ำ ให้สั่ง Claude ที่หน้าต่างหลักให้จดจำข้อแก้ไขลง project memory
- ไฟล์ที่ห้ามอัปโหลดขึ้น GitHub: .clasprc.json, ไฟล์ client secret หรือ creds, .env และรหัสผ่านหรือคีย์ในโค้ด (เก็บใน Script Properties)
