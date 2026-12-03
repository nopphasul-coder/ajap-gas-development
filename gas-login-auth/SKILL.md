---
name: "gas-login-auth"
description: "Login layer for Google Apps Script web apps. Before writing any auth code, ALWAYS ask (1) which method: username+password (hashed, with change-password), email OTP (magic link + 6-digit code, mail-quota warning), or Google account check with roles set in an admin console; and (2) which user/email is the super admin (lock-out protection). Use at the start of any GAS project that needs login."
---

# การเข้าสู่ระบบของเว็บแอป Google Apps Script: ถามวิธีเข้าระบบและแอดมินหลักก่อนเสมอ

ใช้กับทุกโปรเจกต์ GAS + Google Sheets ที่มีผู้ใช้ต้องเข้าสู่ระบบ (ระบบกรอกข้อมูล แดชบอร์ดภายใน หน้าผู้ดูแล ฯลฯ) ต้นแบบ Email OTP ที่ใช้งานจริงแล้ว: FLAS-RIS (Auth.gs, AuthClient.html, Login.html)

## ขั้นที่ 0 — ถามสองเรื่องก่อนเสมอ (ห้ามข้าม)

ก่อนออกแบบหรือเขียนโค้ดส่วนเข้าสู่ระบบ ให้ถามผู้ใช้ด้วย AskUserQuestion ทุกครั้ง แม้คำขอจะดูชัดเจน

**คำถามที่ 1: วิธีเข้าสู่ระบบ**

1. **Username + Password (เข้ารหัส)** — ผู้ดูแลออกบัญชีในระบบ รหัสผ่านเก็บเป็นค่าแฮชพร้อม salt มีฟังก์ชันเปลี่ยนรหัสผ่านเองและผู้ดูแลรีเซ็ตให้ ไม่ใช้โควตาอีเมล เหมาะกับผู้ใช้ที่ไม่มีอีเมลองค์กรหรือใช้เครื่องร่วม
2. **อีเมล + OTP** — กรอกอีเมล ระบบส่งลิงก์และรหัส 6 หลัก ไม่ต้องจำรหัสผ่าน **ต้องเตือนผู้ใช้เรื่องโควตาการส่งอีเมล** (ดูหัวข้อตัวเลือก 2) เหมาะกับอีเมลองค์กร (Google Workspace)
3. **ตรวจบัญชี Google** — ทุกคนที่มีบัญชี Google เปิดแอปได้ ระบบอ่านอีเมลจากบัญชีที่ล็อกอินอยู่ แล้วกำหนดสิทธิ์ผ่านหน้า admin console ไม่มีรหัสผ่านและไม่ใช้โควตาอีเมล แต่ต้องทดสอบว่าอ่านอีเมลผู้ใช้ได้จริง (ดูหัวข้อตัวเลือก 3)

**คำถามที่ 2: แอดมินหลัก (ถามทุกตัวเลือก)** "ต้องการกำหนดแอดมินหลักไว้ที่ username หรืออีเมลใด" ใช้ป้องกันระบบล่มหรือเข้าไม่ได้ (ดูหัวข้อ "แอดมินหลัก") ตัวเลือก 1 ถาม username และชื่อ ตัวเลือก 2 และ 3 ถามอีเมลจริงที่ใช้เข้าได้ ห้ามเดาจากอีเมลเจ้าของสคริปต์

ถ้าผู้ใช้ไม่ได้อยู่ตอบ (งานตั้งเวลา/ไม่มีคนเฝ้า) ให้เลือกตัวเลือก 1 ตั้งแอดมินหลักเป็น username `admin` และเขียนบอกไว้ด้านบนของงานว่าเลือกแบบนี้ พร้อมให้ผู้ใช้เปลี่ยนภายหลัง

ตัวเลือก 1 และ 2 ใช้โครงสร้างแบบ session token ในหัวข้อถัดไป ตัวเลือก 3 ใช้โครงสร้างแบบตรวจอีเมลทุกการเรียก (ไม่มี token)

## สถาปัตยกรรมแบบ session token (ตัวเลือก 1 และ 2)

- Deploy: **Execute as: Me** + **Who has access: Anyone** (`appsscript.json` → `webapp.executeAs: USER_DEPLOYING`, `access: ANYONE_ANONYMOUS`) ระบบตรวจตัวตนเอง ไม่พึ่งบัญชี Google ของผู้ใช้ ระหว่างพัฒนาให้ตั้ง `MYSELF` ก่อน แล้วเปลี่ยนเมื่อพร้อมใช้งานจริงและผู้ใช้ยืนยัน
- **ทุก API ฝั่งเซิร์ฟเวอร์รับ session token เป็นพารามิเตอร์แรก** และเรียก `requireSession_(sess, roles)` บรรทัดแรก ห้ามพึ่งการซ่อนปุ่มบนหน้าจอ
- session token สุ่ม 64 hex (UUID สองตัวต่อกัน) ส่งให้เบราว์เซอร์ครั้งเดียว ชีตเก็บเฉพาะ **SHA-256 ของ token**
- เบราว์เซอร์เก็บ token ใน `localStorage` (ห่อ try/catch มี fallback ในหน่วยความจำ) แล้วแนบกับทุกการเรียกผ่าน wrapper
- ข้อผิดพลาดสิทธิ์ใช้คำนำหน้าคงที่: `AUTH_REQUIRED: ...` (ต้องเข้าสู่ระบบใหม่) และ `FORBIDDEN: ...` (เข้าแล้วแต่ไม่มีสิทธิ์) ฝั่งเบราว์เซอร์ดักจากข้อความนี้
- อ่านบทบาทล่าสุดจากชีตผู้ใช้ทุกครั้งที่ตรวจ session → ปิดบัญชี/ลดสิทธิ์มีผลทันที
- อายุ session ตามบทบาท (ค่าใน config): ผู้ใช้ทั่วไป 168 ชม., ผู้บริหาร/ผู้ดูแล 12 ชม.
- แคช session ใน `CacheService` 600 วินาที (key `sess:<hash>`) ลบแคชเมื่อออกจากระบบ/บังคับออก
- บันทึกทุกเหตุการณ์ลงชีต `log` (login_success, login_code_wrong, rate_limited, logout ฯลฯ)
- ฟังก์ชันผู้ดูแล: บังคับออกทุกอุปกรณ์ (revoke sessions ของอีเมลนั้น) ; ปิดใช้งานหรือเปลี่ยนอีเมลผู้ใช้ → revoke อัตโนมัติ ; ผู้ดูแลลดสิทธิ์/ปิดบัญชีตัวเองไม่ได้ และต้องเหลือผู้ดูแลที่ใช้งานอย่างน้อย 1 คน

### ชีต (ทุกคอลัมน์รูปแบบข้อความ '@' ยกเว้นตัวเลข)

```
users (หรือ faculty): id, username, email, name..., role, active, [password_hash, password_salt, must_change — เฉพาะตัวเลือก 1]
login_requests: request_id, email, token_hash, code_hash, created_ms, expires_ms, used_at, attempts, next_page   (เฉพาะ OTP)
sessions:       session_hash, email, user_id, role_at_login, created_ms, expires_ms, revoked_at, method
log:            timestamp, email, role, action, entity, entity_id, before, after
config:         key, value, note   (web_app_url, session_ttl_user_hours, session_ttl_exec_hours, mail_quota_warn)
```

`created_ms / expires_ms / attempts` ใส่ในรายการคอลัมน์ตัวเลข ส่วนเวลาที่คนอ่านเก็บเป็น ISO string (ไม่ใช้ Date object — google.script.run คืน Date ไม่ได้ จะได้ null ทั้งก้อน)

## ตัวเลือก 2: Email OTP (ลิงก์ + รหัส 6 หลัก)

**คำเตือนเรื่องโควตาที่ต้องบอกผู้ใช้ก่อนเลือก:** การส่งอีเมลจากสคริปต์มีโควตาต่อวัน (ตามที่เคยใช้งาน บัญชี Gmail ทั่วไปประมาณ 100 ฉบับ/วัน, Google Workspace ประมาณ 1,500 ฉบับ/วัน ตัวเลขอาจเปลี่ยน ให้ตรวจที่เอกสาร Quotas ของ Apps Script) ทุกครั้งที่ผู้ใช้ขอเข้าสู่ระบบใช้ไป 1 ฉบับ ระบบที่มีผู้ใช้จำนวนมากหรือเข้าบ่อยจึงอาจเต็มโควตา และบัญชีผู้ส่งคือบัญชีเจ้าของสคริปต์ จึงเหมาะกับบัญชีองค์กรมากกว่าบัญชีส่วนตัว ถ้าผู้ใช้เลือกบัญชีส่วนตัวหรือผู้ใช้จำนวนมาก ให้เสนอตัวเลือก 1 หรือ 3 เทียบ



### ลำดับการทำงาน
1. `authRequestLogin(email, nextPage)` — **ตอบข้อความเดียวกันเสมอ** ("ถ้าอีเมลนี้ลงทะเบียน เราได้ส่งลิงก์และรหัสแล้ว…") ไม่บอกว่าอีเมลมีในระบบหรือไม่
   - ตรวจรูปแบบอีเมล → หาผู้ใช้ active → rate limit (5 ครั้ง/ชม./อีเมล, 200 ครั้ง/ชม. ทั้งระบบ — เกินก็ตอบข้อความเดิม)
   - ตรวจโควตา `MailApp.getRemainingDailyQuota()` (หมด → แจ้งให้ลองพรุ่งนี้ ; ต่ำกว่า `mail_quota_warn` → log เตือน)
   - สร้าง token 64 hex + รหัส 6 หลัก + request_id ; เก็บ `token_hash = sha256(token)`, `code_hash = sha256(request_id + ':' + code)` อายุ 15 นาที
   - ส่งอีเมล (text + htmlBody) มีปุ่มลิงก์ `<web_app_url>?page=verify&t=<token>` และรหัสตัวใหญ่
2a. **เปิดลิงก์ → หน้า "ยืนยันการเข้าสู่ระบบ"** ที่มีปุ่มให้กดเอง แล้วจึงเรียก `authConsumeLink(token)` — ห้ามใช้ token อัตโนมัติตอนโหลดหน้า (ระบบสแกนลิงก์ของอีเมลองค์กรจะกดแทนจนลิงก์ใช้ไม่ได้)
2b. หรือกรอกรหัส 6 หลักในหน้าเดิม → `authVerifyCode(email, code)` ใช้คำขอล่าสุดที่ยังไม่หมดอายุ ผิดได้ 5 ครั้งต่อคำขอ
3. `finishLogin_` — ทำเครื่องหมาย used_at (ใช้ครั้งเดียว) ตรวจผู้ใช้ active อีกครั้ง สร้าง session คืน `{session, user, next, expires_ms}`
4. ลบแถวเก่าใน login_requests/sessions เมื่อเกิน ~300 แถว (purge)

### โค้ดหลัก (ย่อจากต้นแบบ)

```javascript
var AUTH = { LINK_TTL_MIN: 15, MAX_REQ_PER_EMAIL_PER_HOUR: 5, MAX_REQ_GLOBAL_PER_HOUR: 200, MAX_CODE_ATTEMPTS: 5, CACHE_SEC: 600 };
function randomToken_() { return (Utilities.getUuid() + Utilities.getUuid()).replace(/-/g, ''); } // 64 hex
function randomCode6_() { var n = parseInt(Utilities.getUuid().replace(/-/g, '').slice(0, 12), 16) % 1000000; return ('00000' + n).slice(-6); }
function sha256Hex_(s) {
  return Utilities.computeDigest(Utilities.DigestAlgorithm.SHA_256, String(s), Utilities.Charset.UTF_8)
    .map(function (b) { return ('0' + (b & 255).toString(16)).slice(-2); }).join('');
}
function webAppUrl_() { // ลิงก์ในอีเมลต้องเป็น /exec เสมอ (ไม่ใช่ /dev)
  var u = DB.config('web_app_url', '');
  if (u) return String(u).replace(/\?.*$/, '');
  try { return ScriptApp.getService().getUrl(); } catch (e) { return ''; }
}
function authError_(kind, msg) { return new Error(kind + ': ' + msg); }
function requireSession_(sess, roles) {
  sess = String(sess || '');
  if (!/^[0-9a-f]{64}$/.test(sess)) throw authError_('AUTH_REQUIRED', 'กรุณาเข้าสู่ระบบ');
  var h = sha256Hex_(sess), now = Date.now(), cache = CacheService.getScriptCache(), s = null, hit = cache.get('sess:' + h);
  if (hit) { try { s = JSON.parse(hit); } catch (e) {} }
  if (!s) { s = DB.read('sessions').filter(function (x) { return x.session_hash === h; })[0] || null; if (s && !s.revoked_at) cache.put('sess:' + h, JSON.stringify(s), AUTH.CACHE_SEC); }
  if (!s || s.revoked_at || Number(s.expires_ms) < now) throw authError_('AUTH_REQUIRED', 'หมดเวลาการเข้าสู่ระบบ กรุณาเข้าสู่ระบบใหม่');
  var u = findActiveUserByEmail_(s.email);                    // บทบาทล่าสุดจากชีต
  if (!u) throw authError_('AUTH_REQUIRED', 'บัญชีนี้ถูกปิดใช้งาน');
  if (Number(s.created_ms) + ttlHours_(u.role) * 3600e3 < now) throw authError_('AUTH_REQUIRED', 'หมดเวลาการเข้าสู่ระบบ'); // ลดสิทธิ์แล้วอายุสั้นลง
  if (roles && roles.indexOf(u.role) === -1) throw authError_('FORBIDDEN', 'บัญชี ' + u.email + ' ไม่มีสิทธิ์ใช้ส่วนนี้');
  return u;
}
// ทุก API: function xxxList(sess, ...) { var u = requireSession_(sess, ['admin']); ... }
// ใช้ LockService (withLock_) ครอบการเขียน login_requests/sessions ; อย่าซ้อน withLock_ ในฟังก์ชันที่ถูกเรียกจากภายใน lock อื่น
```

### ฝั่งเบราว์เซอร์ (include ทุกหน้า)

```javascript
var APP = (function () {
  var KEY = '<app>.session.v1', mem = '';
  function get() { try { return localStorage.getItem(KEY) || mem; } catch (e) { return mem; } }
  function set(t) { mem = t; try { localStorage.setItem(KEY, t); } catch (e) {} }
  function clear() { mem = ''; try { localStorage.removeItem(KEY); } catch (e) {} }
  function call(name, args, withToken) {
    return new Promise(function (res, rej) {
      var r = google.script.run.withSuccessHandler(res).withFailureHandler(function (e) { rej(new Error(e && e.message ? e.message : String(e))); });
      r[name].apply(r, withToken ? [get()].concat(args) : args);
    });
  }
  function run(name) {                                   // เรียก API ที่ต้องเข้าสู่ระบบ
    return call(name, [].slice.call(arguments, 1), true).catch(function (e) {
      if (/AUTH_REQUIRED/.test(e.message)) { clear(); showLogin(); }   // overlay + ลิงก์ ?page=login&next=<หน้าปัจจุบัน>
      else if (/FORBIDDEN/.test(e.message)) showForbidden(e.message);
      throw e;
    });
  }
  return { get: get, set: set, clear: clear, run: run, runPublic: function (n) { return call(n, [].slice.call(arguments, 1), false); } };
})();
```

- doGet สร้างหน้าแบบ template ส่ง `PAGE = {page, baseUrl, mode, linkToken, nextPage}` เป็น JSON (escape `<` เป็น `<`) ; หน้า `verify` รับ `t` เฉพาะที่ตรง `/^[0-9a-f]{64}$/`
- หน้า login: ขั้นกรอกอีเมล → ขั้นกรอกรหัส (บอกว่าดูอีเมลที่ส่งไป, ปุ่มขอรหัสใหม่) → สำเร็จแล้ว `APP.set(session)` และไปหน้า next
- เปลี่ยนหน้าใช้ `window.top.location.href` จากการคลิก (เว็บแอปอยู่ใน iframe ของ Google) และมีลิงก์สำรองให้กดเอง
- ออกจากระบบ: เรียก `authLogout(token)` (ตั้ง revoked_at + ลบแคช) แล้วล้าง localStorage

## ตัวเลือก 1: Username + Password (เข้ารหัส)

ใช้โครง session/requireSession_/wrapper ฝั่งเบราว์เซอร์ของหัวข้อสถาปัตยกรรม และใช้ขั้นยืนยันตัวตนดังนี้

- ชีต users เก็บ `password_salt` (UUID) และ `password_hash` ห้ามมีคอลัมน์รหัสผ่านตรง ๆ ในทุกกรณี
- แฮช = SHA-256 วนซ้ำของ `salt + ':' + password` ด้วย `Utilities.computeDigest` จำนวนรอบเก็บใน config (`hash_rounds`) ให้เริ่มจาก 10,000 แล้ว **วัดเวลาจริง** ในตัวแก้ไขสคริปต์ ปรับให้การล็อกอินใช้เวลาไม่เกินราว 2 วินาที ข้อจำกัดที่ต้องบอกผู้ใช้ตรง ๆ: Apps Script ไม่มี bcrypt/argon2 วิธีนี้ดีกว่าเก็บรหัสตรง ๆ มาก แต่ไม่แข็งเท่าอัลกอริทึมเฉพาะทาง จึงต้องบังคับความยาวรหัสผ่านและจำกัดจำนวนครั้งที่ผิด
- `authLoginPassword(username, password)`: ข้อความผิดเหมือนกันทุกกรณี ("ชื่อผู้ใช้หรือรหัสผ่านไม่ถูกต้อง") ผิด 5 ครั้งใน 15 นาทีล็อกบัญชีชั่วคราว สำเร็จ → สร้าง session แบบเดียวกับ OTP (method = 'password') ถ้า `must_change = TRUE` ให้บังคับไปหน้าเปลี่ยนรหัสผ่านก่อนใช้งาน
- **ฟังก์ชันเปลี่ยนรหัสผ่าน (ต้องมีเสมอ)** `authChangePassword(token, oldPassword, newPassword)`: ตรวจรหัสเดิม, รหัสใหม่ยาวอย่างน้อย 8 ตัวและไม่ซ้ำรหัสเดิม, สร้าง salt ใหม่, ตั้ง `must_change = FALSE`, revoke session อื่นของผู้ใช้, บันทึกลง log และมีปุ่ม "เปลี่ยนรหัสผ่าน" ในหน้าเว็บของผู้ใช้ทุกคน
- ผู้ดูแลรีเซ็ต: `adminResetPassword(token, username)` สร้างรหัสชั่วคราวสุ่ม แสดงให้ผู้ดูแลเห็นครั้งเดียว ตั้ง `must_change = TRUE` และไม่เก็บรหัสชั่วคราวไว้ในชีตหรือ log
- ไม่ส่งรหัสผ่านทางอีเมล ถ้ามีอีเมลผู้ใช้ เพิ่ม "ลืมรหัสผ่าน" ด้วยลิงก์ OTP ของตัวเลือก 2 ได้ (ต้องเตือนเรื่องโควตาอีเมลด้วย)

## ตัวเลือก 3: ตรวจบัญชี Google (สิทธิ์กำหนดผ่าน admin console)

หลักการ: ผู้ใช้ล็อกอิน Google ที่เบราว์เซอร์อยู่แล้ว เซิร์ฟเวอร์อ่านอีเมลด้วย `Session.getActiveUser().getEmail()` แล้วหาบทบาทในชีต users ทุกครั้งที่มีการเรียกฟังก์ชัน ไม่ต้องมี session token หรือรหัสผ่าน

- Deploy: `executeAs: USER_DEPLOYING` และ `access` เป็น `DOMAIN` (เฉพาะบัญชีในองค์กรเดียวกัน) หรือ `ANYONE` (ทุกบัญชี Google) ตามที่ผู้ใช้ต้องการ ห้ามใช้ `USER_ACCESSING` เพราะผู้ใช้ทุกคนจะต้องมีสิทธิ์เข้าถึงชีตข้อมูลโดยตรง
- ชีต users: `email, name, role, active, created_at, last_login` และ config `default_role` ถามผู้ใช้ว่าอีเมลที่ยังไม่อยู่ในชีตจะได้สิทธิ์อะไร (`user` = สิทธิ์พื้นฐานแบบอ่านอย่างเดียว หรือ `none` = เข้าได้แต่เห็นหน้า "รอผู้ดูแลอนุมัติ") แล้วบันทึกอีเมลที่เข้าใหม่ลง log เพื่อให้ผู้ดูแลเพิ่มสิทธิ์ได้
- ทุก API ฝั่งเซิร์ฟเวอร์เรียก `requireRole_(roles)` บรรทัดแรก ซึ่งอ่านอีเมลและบทบาทใหม่ทุกครั้ง ปิดบัญชีหรือลดสิทธิ์มีผลทันที
- **ข้อควรระวัง:** `Session.getActiveUser().getEmail()` อาจคืนค่าว่างเมื่อผู้ใช้อยู่นอกโดเมนของเจ้าของสคริปต์หรือยังไม่ได้อนุญาตสิทธิ์ ให้ทดสอบกับบัญชีจริงอย่างน้อยสามแบบก่อนส่งมอบ: บัญชีในองค์กรเดียวกัน บัญชีองค์กรอื่น และ Gmail ส่วนตัว ถ้าอีเมลว่างให้แสดงหน้าอธิบายแทนการให้เข้า (ห้ามถือว่าเป็นผู้ใช้ทั่วไป) และเสนอตัวเลือก 1 หรือ 2 แทน บอกผลการทดสอบกับผู้ใช้ตามจริง
- admin console: เพิ่ม/แก้บทบาท/ปิดใช้งานผู้ใช้ตามอีเมล, ดูอีเมลที่เข้าใหม่ที่ยังไม่มีสิทธิ์, ดู log

## แอดมินหลัก (ทุกตัวเลือก ป้องกันระบบล่มและเข้าไม่ได้)

แอดมินหลักคือบัญชีที่ผู้ใช้ระบุในคำถามที่ 2 ของขั้นที่ 0

- เก็บค่าใน Script Properties คีย์ `SUPER_ADMIN` (ตัวเลือก 1 = username, ตัวเลือก 2 และ 3 = อีเมล) ไม่ฝังอีเมลจริงในโค้ดเพื่อไม่ให้หลุดเมื่อโค้ดขึ้น GitHub ในโค้ดอ่านผ่าน `getSuperAdmin_()` ถ้ายังไม่ได้ตั้งค่า ให้แสดงหน้า "ยังไม่ได้ตั้งค่าแอดมินหลัก" และห้ามเปิดระบบแบบไม่ตรวจสิทธิ์
- ฟังก์ชัน `setSuperAdmin_(value)` ให้เจ้าของสคริปต์รันครั้งเดียวจากตัวแก้ไข Apps Script ก่อนใช้งาน
- แอดมินหลักเป็น admin เสมอไม่ว่าชีตจะถูกแก้หรือลบแถวไป: ตรวจก่อนอ่านชีต admin console แก้ ปิดใช้งาน ลดสิทธิ์ หรือลบไม่ได้ และ `setupSheets()` สร้างแถวของแอดมินหลักคืนทุกครั้งที่รัน
- ต้องเหลือผู้ดูแลที่ใช้งานอยู่อย่างน้อย 1 คนเสมอ
- ฟังก์ชันกู้ระบบ `emergencyRecoverSuperAdmin()` ให้เจ้าของสคริปต์รันจากตัวแก้ไขเท่านั้น (ไม่เรียกจากหน้าเว็บ) ตัวเลือก 1: ออกรหัสชั่วคราวใหม่ให้แอดมินหลัก (แสดงใน Logger ครั้งเดียว ตั้ง `must_change`) ตัวเลือก 2 และ 3: สร้างแถวแอดมินหลักที่ active และ revoke session ที่ค้างอยู่
- ก่อนส่งมอบ ให้ผู้ใช้ทดสอบเข้าด้วยบัญชีแอดมินหลักจริงหนึ่งครั้ง (ตัวเลือก 3 ต้องยืนยันว่าอีเมลนั้นอ่านได้จริง)

## ตั้งค่าและส่งมอบ

1. ตั้งค่า `SUPER_ADMIN` ใน Script Properties แล้วรัน `setupSheets()` สร้างชีตและแถวแอดมินหลัก (บทบาท admin)
2. Deploy เว็บแอป (Execute as Me, ตั้ง access ตามตัวเลือกที่เลือก) แล้วใส่ลิงก์ **/exec** ใน `config.web_app_url` — ลิงก์ในอีเมลต้องเป็น /exec ; แก้โค้ดแล้วต้อง Manage deployments → New version
3. ทดสอบจริง: อีเมลถึงกล่องจดหมาย (ไม่ตกจดหมายขยะ), เปิดลิงก์บนมือถือ/กรอกรหัสบนคอม, ปิดเบราว์เซอร์แล้วยังอยู่ในระบบ, ผู้ใช้ทั่วไปเปิดหน้าผู้ดูแลแล้วได้ FORBIDDEN
4. ชุดทดสอบ Node (mock SpreadsheetApp/MailApp/CacheService) ควรครอบคลุม: ข้อความตอบเหมือนกันทุกกรณี, ลิงก์/รหัสใช้ครั้งเดียว, หมดอายุ, ผิดเกิน 5 ครั้ง, rate limit, โควตาหมด, ปิดบัญชีแล้วถูกตัดทันที, ลดบทบาทแล้วสิทธิ์หายทันที, logout/revoke

## กับดักที่เจอมาแล้ว

- ลิงก์อีเมลเป็น /dev หรือ deployment เก่า → ผู้ใช้เปิดไม่ได้ : ใช้ `web_app_url` (/exec) เสมอ
- เปิดลิงก์แล้วใช้ token อัตโนมัติ → ระบบสแกนอีเมลกดก่อน ลิงก์ "ถูกใช้ไปแล้ว" : ต้องมีปุ่มยืนยัน
- ชื่อไฟล์ .gs และ .html ซ้ำ basename (Login.gs + Login.html) → clasp push ล้ม : ตั้งชื่อหน้า เช่น LoginPage.html หรือ Auth.gs
- คืนค่า Date หรือค่าที่ serialize ไม่ได้จาก google.script.run → ได้ null : แปลงเป็น ISO string/ตัวเลขก่อนคืน
- บัญชี Gmail ส่งได้ราว 100 ฉบับ/วัน : เตือนผู้ดูแลเมื่อโควตาต่ำ และถ้ามีอีเมลแจ้งเตือนอื่น ให้เว้นโควตาไว้สำหรับอีเมลเข้าสู่ระบบ
- localStorage อาจใช้ไม่ได้ (โหมดส่วนตัว/บล็อกคุกกี้) : ห่อ try/catch และ fallback เป็นตัวแปรในหน้า
## เครดิตในแอปที่สร้าง (บังคับ)

ทุกหน้าของแอปที่ใช้สกิลนี้ (รวมหน้าล็อกอินและหน้ายืนยัน) ต้องมี footer ข้อความ "พัฒนามาจากสกิล GAS-Development โดย ดร.นภศูล ศิริจันทร์" ขนาดเล็ก ไม่บังเนื้อหา และเก็บข้อความไว้ที่ CONFIG.CREDIT_TEXT
