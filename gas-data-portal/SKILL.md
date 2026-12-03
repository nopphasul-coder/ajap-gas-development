---
name: "gas-data-portal"
description: "Build a Google Apps Script + Google Sheets data-entry, dashboard, and admin-console webapp (the recurring \"ระบบกรอกข้อมูล + แดชบอร์ด\" project pattern — entry form, public dashboard embeddable on Google Sites, Looker Studio-ready storage, role-based admin console, login activity log). Use this skill whenever the user asks to build, extend, or fix this kind of system — phrases like \"ทำระบบกรอกข้อมูล\", \"ทำแดชบอร์ดจาก Google Sheet\", \"ฝังแดชบอร์ดบน Google Site\", \"อยากได้ระบบแบบ waste report / AQI ที่เคยทำ\", \"Apps Script + Sheet dashboard\", or any request for periodic institutional data collection with public reporting — even if Apps Script isn't mentioned by name. Always consult this skill before writing any code for such a request."
---

# Google Apps Script + Sheets Data Portal

A repeatable architecture for: Google Sheet (database) + Google Apps Script (backend + multiple HtmlService pages) → data-entry form, internal dashboard, public dashboard embedded via Google Sites, role-gated admin console, and a Looker Studio-ready data layer. Built from real iterations of this exact project pattern — follow it end to end rather than re-deriving the architecture each time.

## Scope: full pattern or general rules only

Use the FULL pattern below (long-format schema §2, EntryForm/Dashboard pages, bilingual public dashboard, green header band) only for periodic data collection with a dashboard. For any other Apps Script + Sheets web app (a booking system, a register, a workflow tool), apply only the GENERAL rules: §1 intake questions (login method + super admin via `gas-login-auth`, where the code lives), `CONFIG` at the top and an idempotent `setupSheets()` (§4), the `settings` and `log` sheets and the branding tab (§3, §5), responsive layout, quality gates (§7), README (§8), delivery mode (§9), GitHub backup (§10) and the credit footer. Tell the user which mode you are using. If the user's own instructions or a manual they follow specify the app's structure, follow those for structure and keep the general rules.

## 0. Intake: read the reference material first

If the user attaches a reference Excel export and/or a screenshot of an existing dashboard, inspect the actual file (openpyxl/pandas — read real sheet names, headers, sample rows, formulas) before proposing anything. Never infer the schema from the screenshot alone; the screenshot shows the *visualization*, the spreadsheet shows the *real* column names, units, and quirks (typos, trailing spaces, legacy wide-format duplication) that the new schema must reconcile.

## 1. Ask 3–5 clarifying questions before writing any code

This is mandatory, not optional, even when the request feels detailed. Pick whichever of these forks are actually ambiguous for the request at hand (use the question tool available in the session, e.g. AskUserQuestion, with short option labels where possible):

- **Time window semantics** — rolling N months from today, fixed calendar year, or fixed fiscal year (Thai government fiscal year = Oct–Sep)? Does the dashboard need a toggle between calendar/fiscal, or just one fixed mode?
- **Organization/unit hierarchy** — single entity today, or will it split into sub-units (buildings, departments) later with a rollup total? If sub-units are coming later, should the original whole-entity name stay selectable forever as a "central/unattributed" bucket, or will it eventually be retired?
- **Historical data migration** — does legacy data exist that needs migrating into the new schema, or starting fresh?
- **Year numbering convention** — ค.ศ. (Gregorian) or พ.ศ. (Buddhist) for entry forms and for display? (Don't assume — some users want ค.ศ. in entry forms even while other parts of a system use พ.ศ.)
- **Login method and super admin — ALWAYS ask both, every project that has login** (even if nothing else is ambiguous). Do not write auth code here; load the `gas-login-auth` skill and follow its step 0: (1) username + password (hashed, with change-password), (2) email OTP (warn about mail quota; suits organization mail), (3) Google-account check with roles set in an admin console; then ask which username/email is the **main (super) admin**, always. Keep everything else in this skill. If nobody is there to answer, follow the default stated in `gas-login-auth` and say so at the top of the work.
- **Where the code lives** — does the project already have a Git repository / `.clasp.json` / `src` folder? If not, offer to set one up (see §9 and the `gas-project-setup` skill) because code backup on GitHub is the default for this skill.
- **Who needs accounts** — does every viewer need to log in (closed system), or only the people entering/administering data, with the dashboard staying open to the public? (Default assumption below is: dashboard always public/no-login; entry + admin require login.)

Confirm understanding back to the user in a few sentences before touching code, then proceed — don't ask a second round unless something they answer opens a genuinely new fork.

## 2. Schema design: always long/tidy format, denormalize the rollup grouping

Design one flat fact table per data domain: one row per *(period, organization, category)*. Never ship a "wide entry sheet" plus a separate "long BI sheet" — that duplicates work and drifts. Instead:

- The **entry form** can still feel wide (one form per period, multiple category fields at once — this is what users expect and what matches any legacy wide sheet they're used to).
- The **backend explodes that one submission into multiple long-format rows** on save. This gives convenient data entry *and* a Looker Studio-ready table with zero extra transformation, in one write.
- If the dashboard's KPI cards roll categories up into groups (e.g. "inorganic non-toxic" = paper + hard plastic + soft plastic + etc.), store that grouping as its own denormalized column (`category_group`) rather than a calculated-field formula repeated in every chart.
- Standard column skeleton (adapt names to the domain):
  `timestamp, period_date, calendar_year, fiscal_year, organization, status_or_dimension_fields..., category, category_group, value, note`
- Saving a period+organization should **overwrite** (delete old rows for that exact key, then insert fresh) rather than append duplicates — this is what makes the same form usable for both first entry and later back-filled corrections.
- Keep category labels identical to whatever legacy/Looker Studio filters already reference them (fix obvious typos like a stray trailing space, but flag it to the user since it can silently break an existing filter).

## 3. Standard set of sheets

- **The data sheet(s)** — long format per §2.
- **An options sheet per dropdown that should be editable without touching code** (e.g. `organizations`) — single column, read by the form/admin console at runtime. Mark one entry as the protected default (see §5) in `CONFIG`, not by convention/spelling alone.
- **`users`, `sessions`, `login_requests`, `config`** — the exact columns depend on the login method chosen in §1 and are defined in the `gas-login-auth` skill (passwords are always stored as salted hashes, never plaintext; the super admin is read from Script Properties). Use `role (admin/user)` plus any extra roles the project needs.
- **`settings`** — `key, value, updated_at, updated_by` (keys: `app_name`, `logo_file_id`, `logo_updated_at`). Read at runtime so the app name and logo can change without editing code. `setupSheets()` seeds `app_name` with the name chosen at intake.
- **`log`** — `timestamp, username, role, action, detail`. Write a row on every login attempt (success and failure) and on meaningful admin actions (user/org added, edited, deleted).

## 4. Code.gs skeleton — this exact shape every time

```
/* ===================== CONFIG ===================== */
// sheet names, default/protected organization, category list + groups,
// roles, session cache duration — ALL of it here, top of file, nothing
// configurable buried further down.

/* ===================== ROUTING ===================== */
function doGet(e) {
  const page = (e && e.parameter && e.parameter.page) || 'entry';
  // 'entry' -> combined entry+dashboard (+admin tab if logged in as admin)
  // 'dashboard' -> public, dashboard-only, NO entry/admin links, NO login
  ...
}

/* ===================== SHEET SETUP ===================== */
function setupSheets() { /* getOrCreate every sheet above with headers; run once manually */ }

/* ===================== AUTH ===================== */
// Implemented per the `gas-login-auth` skill for the method chosen in §1:
//   authLoginPassword / authChangePassword (method 1), authRequestLogin / authVerify (method 2),
//   requireRole_() on every call (method 3). Every server function that reads or writes
//   non-public data calls the auth check on its FIRST line — never trust a role sent by the browser.
// getSuperAdmin_() reads Script Properties; the super admin is always admin and cannot be edited or deleted.

/* ===================== ENTRY DATA READ/WRITE ===================== */
function getPeriodEntry(...) { ... }
function savePeriodEntry(payload) { /* delete-then-insert per §2 */ }

/* ===================== DASHBOARD AGGREGATION ===================== */
function getDashboardData(params) { /* resolve calendar/fiscal window, sum by category+group, KPI totals, ranking, pivoted table, cumulative series */ }

/* ===================== BRANDING (app name + logo) ===================== */
function getBranding() { /* PUBLIC, no login: {appName, logoDataUri|null}; falls back to CONFIG.DEFAULT_APP_NAME and the bundled default logo; cache in CacheService when the payload is small enough */ }
function saveAppName(name) { /* ADMIN only, first line = auth check; trim, 1-80 chars, strip control chars; write settings + log; clear cache */ }
function saveLogo(payload) { /* ADMIN only; see §5 "Logo upload"; write settings + log; clear cache */ }
function resetLogo() { /* ADMIN only; remove logo_file_id so the bundled default shows again */ }

/* ===================== ADMIN: ORGANIZATIONS ===================== */
function addOrganization(name) / editOrganization(...) / deleteOrganization(name) {
  // ALWAYS refuse to delete CONFIG.PROTECTED_ORG
}

/* ===================== ADMIN: USERS ===================== */
function addUser(...) / editUser(...) / deleteUser(...) / adminResetPassword(...) // refuse any change to the super admin

/* ===================== ONE-TIME MIGRATION ===================== */
function migrateOldData() { /* only if legacy data exists; idempotent warning in the doc comment: run once */ }
```

## 5. HTML pages

- **Every page must be fully responsive** — mobile-first; KPI cards, charts, and tables reflow cleanly on phones/tablets, never a fixed-width desktop-only layout. Test the dashboard mentally at ~380px width before delivery.
- **The public dashboard is ALWAYS bilingual — Thai *and* English shown together, every time** (not a language toggle): KPI captions, chart titles/legends, axis & series labels, table headers, and section headings all carry both languages, e.g. `การใช้ไฟฟ้า / Electricity Usage`. Bake the bilingual pairs into the schema's category/group definitions (`label_th` + `label_en`) so the backend hands both strings to every page rather than translations being hard-coded per chart. The entry form and admin console may stay Thai-only, but the public dashboard never ships single-language.
- **Standard dashboard top layout — use this exact header pattern every time.** A full-width solid brand-green band across the very top, containing left-to-right: (1) the institution **logo** at the far left; (2) a stacked title block beside it — top line = the system's **English** name in small, letter-spaced UPPERCASE (lighter weight), bottom line = the **Thai** dashboard title in a larger bold weight. This header by itself already satisfies the bilingual requirement (English system name + Thai title together). Directly beneath the header, on a light background, sits the **controls bar** in one row: organization dropdown on the left, the `ปีปฏิทิน / ปีงบประมาณ` segmented toggle next to it (active segment filled green), and a period-range navigator with `‹ ›` prev/next arrows on the right showing the current window (e.g. `มกราคม 2026 – ธันวาคม 2026`). The controls bar must wrap onto multiple lines on narrow screens — never overflow.
- **Always ship a default logo, and let admins replace it later.** Bundle a default logo (in Mode A of §9 as a base64 data URI inside an HTML include; in Mode B as a file) so the header is never a text placeholder or a broken hotlink, and ask the user for a clean logo file at intake. After deployment the logo and the app name are changed from the admin console (see "Branding settings" below) — never by editing code.
- **Branding settings (admin console tab "ตั้งค่าแอป") — build this into every project:**
  - *App name:* a text field bound to `settings.app_name`. `doGet` reads it through `getBranding()` and uses it for the page `<title>` (`setTitle`), the header, and any email subject the login layer sends. Always render it with `textContent` or an escaping helper (never raw `innerHTML`), limit to 80 characters, and log who changed it. Only `admin` (including the super admin) may change it; `mod` and below may not.
  - *Logo upload:* a file input (PNG, JPG or WebP only; refuse SVG because it can carry scripts) with a live preview, a "restore default logo" button, and a size hint. In the browser, read the file, scale it down on a `<canvas>` to at most about 400 px wide and re-encode to keep it small (target under about 70 KB), then send the base64 string to `saveLogo`. On the server: check the caller is admin on the first line, check the declared type AND the file's leading bytes (PNG/JPEG/WebP signatures), enforce a hard size cap, save it as a file in a Drive folder the script creates once (keep only the newest file, trash the previous one), store the file id in `settings.logo_file_id`, and write a log row. `getBranding()` returns the logo as a data URI built from that file, so pages never depend on Drive sharing or hotlinks; cache it in `CacheService` only when it fits (items are limited to about 100 KB) and clear the cache on every save.
  - *Permissions caveat to tell the user:* `DriveApp` makes the app request a Drive permission. After adding it to `appsscript.json` or code, the owner must re-authorize by running any function once from the editor and then publish a new deployment version.
  - *The credit footer is not editable here:* `CONFIG.CREDIT_TEXT` stays in code and is not part of the branding form.
  - *Test:* upload a PNG, a JPG and a wrong type (rename a .txt to .png); change the name to something containing `<b>x</b>` and check it displays as plain text; reload the public dashboard and confirm both changes appear without a redeploy.
- **EntryForm.html** — combined SPA with tabs: "กรอกข้อมูล" (entry) / "แดชบอร์ด" (dashboard) / "จัดการระบบ" (admin, tab only rendered if `currentUser.role==='admin'`). This is the internal/staff-facing page — full feature set, requires login.
- **Dashboard.html** — dashboard content only. No login, no entry link, no admin link. This is the file that gets embedded publicly — keep it deliberately minimal so there's nothing to accidentally expose.
- **Admin console sections** (always include the "ตั้งค่าแอป" branding tab described above): (inside EntryForm.html's third tab, not a separate page, unless the user wants it separate): a simple table+form CRUD for `organizations` (add/edit/delete, delete button disabled/hidden for the protected default) and for `users` (add/edit/delete, role dropdown; reset password for method 1; a "change my password" button for every user under method 1; a list of unapproved first-time emails under method 3).
- Visual/token system: reuse green/white/blue palette + Mitr (display) / Sarabun (body — official Thai government typeface, always a deliberate fit for these institutional tools) / IBM Plex Mono (figures) + Chart.js via `cdnjs.cloudflare.com`, unless the user specifies different colors. Consistency across this user's projects is itself a feature — don't reinvent the palette per request.
- When merging multiple "pages" worth of JS into one SPA file, watch for duplicate top-level function names (e.g. two unrelated `loadOrganizations()` — rename one) — this is an easy, easy-to-miss bug.

## 6. Google Sites embedding — state this proactively, don't wait to be asked

Embedding an Apps Script web app dashboard into Google Sites must be done via **Insert → Embed → By URL**, pointing at `<WEB_APP_URL>?page=dashboard`. **Never** instruct the user to copy/paste the page's HTML source into Sites' "Embed code" widget — `google.script.run` only exists when the page is genuinely served live from `script.google.com`; pasted-elsewhere HTML loses that entirely and silently shows zero data with no error. Say this explicitly when handing off the dashboard, before the user has a chance to do it the wrong way.

## 7. Quality gates before delivery — every time, no exceptions

- Re-read every file and cut anything not actually requested; prefer the simplest correct version.
- Syntax-check every file: copy `Code.gs` to a `.js` file and run `node --check`; for each `.html`, extract the `<script>...</script>` body to a `.js` file and `node --check` that too. Fix anything that fails before showing the user.
- Grep for duplicate `function NAME` declarations across any file you just merged multiple views into.
- Confirm `CONFIG` sits at the very top of `Code.gs`, `setupSheets()` exists, and every data table is long-format (§2) — these three are the most common things to forget under time pressure.

## 8. Always deliver a README.md before considering the task done

Cover, in this order: schema tables for every sheet, first-time install steps (`setupSheets()`, `migrateOldData()` if applicable), deploy steps (Execute as Me; Who has access set according to the login method, and the resulting `?page=` URLs), how the super admin is set and recovered, GitHub backup and restore steps, the Google Sites embedding method from §6, a one-line Looker Studio connection note (point the Sheets connector straight at the long-format data sheet), how to add new organizations/users and how to change the app name and logo from the admin console, without touching code, the "redeploy = new deployment version, not just save" reminder, and a short running "problems hit + fixes" section so a future maintainer doesn't rediscover the same bugs.

## 9. Delivery and version control: Git repository first, timestamped folders only as a fallback

Decide the delivery mode at the start of the work (§1 asks whether a repository exists):

**Mode A — the project has `.clasp.json` or a `src` folder (preferred; the default for new projects):**
- Edit the files inside `src` directly (`Code.gs`, `*.html`, `appsscript.json` only). Do NOT create timestamped folders — Git history is the version history.
- Put `README.md` and other documents at the repository root (or `docs/`), never in `src` (clasp would try to push them).
- clasp does not push images. Embed the logo as a base64 data URI inside an HTML include file (e.g. `LogoData.html`) and reference it from the header; ask the user for a clean logo file first.
- In a Local session (the default; the user's clasp and GitHub logins are available): after committing, run `clasp push` and update the existing deployment (`clasp update-deployment DEPLOYMENT_ID`) so the `/exec` URL does not change, after saying what you are about to do; never print `.clasprc.json`. In a Cloud session (no Google login), do not try to run clasp; finish by telling the user to merge the pull request, then run on their machine `git pull`, `clasp push`, `clasp update-deployment DEPLOYMENT_ID`, and open the `/exec` URL to test. Either way, state which `appsscript.json` changes (access, scopes) need a new deployment version.
- Never edit the same project in the Apps Script web editor at the same time (clasp push overwrites it). If the user did, tell them to run `clasp pull` first.

**Mode B — no repository yet:** offer to set one up now (point to the `gas-project-setup` skill). Only if the user declines or cannot use Git, fall back to a new sub-folder `<ProjectName>_<YYYY-MM-DD>_<HHMM>` (real current date/time, stable project-name segment) holding the COMPLETE file set for every build, and tell the user the folder path on hand-off. Remind them once that this fallback gives no off-site backup.

## 10. Backup on GitHub — every project, every build

- Before the first build, check that a Git repository with a GitHub remote exists. If not, ask for a repository name and guide the user to create a **Private** repository (steps in `gas-project-setup`, `references/04-repo-and-project.md`). Say plainly when this session cannot reach GitHub.
- After each build: in a Local session commit with a clear Thai or English message and push directly to `main` (no pull request); in a Cloud session commit on a working branch and open a draft pull request; never force-push. After the user deploys a working version, suggest a Git tag such as `v1.0` so they can roll back.
- Never commit: `.clasprc.json`, `.env`, passwords or real emails of users, Script Properties values (including `SUPER_ADMIN`), exported spreadsheet data, or API keys. Document the sheet schema (headers and meaning) in `docs/schema.md` instead of real rows.
- GitHub backs up the CODE only. The live data lives in Google Sheets: tell the user to keep a periodic copy (File > Make a copy, or an optional scheduled `backupSpreadsheet()` function that copies the file to a Drive folder — offer it, do not add it unasked).

## Known pitfalls worth restating to the user unprompted

- Firing a dashboard's data fetch before its filter dropdowns finish populating sends an empty-string filter value instead of "all" — looks like "no data" with no error. Always chain: populate dropdowns → *then* fetch.
- A bound Apps Script project only sees sheets inside its own spreadsheet file (`SpreadsheetApp.getActiveSpreadsheet()`). If the user deploys into a brand-new blank sheet, `migrateOldData()` will fail unless the legacy tab was copied into that same file first.
- Editing `Code.gs`/`.html` in the Apps Script editor and clicking save does **not** update the live `/exec` URL — a new deployment version is required every time.
## เครดิตในแอปที่สร้าง (บังคับ)

ทุกหน้าเว็บของแอปที่สร้างจากสกิลนี้ต้องมีแถบท้ายหน้า (footer) แสดงข้อความ "พัฒนามาจากสกิล GAS-Development โดย ดร.นภศูล ศิริจันทร์" ด้วยตัวอักษรขนาดเล็ก อ่านได้ชัด และไม่บังเนื้อหา ใส่ไว้ในเทมเพลตกลางหรือค่า CONFIG.CREDIT_TEXT เพื่อให้แก้ที่เดียว หากผู้ใช้ไม่ต้องการแสดงเครดิต ให้ผู้ใช้เป็นผู้ตัดสินใจเอง
