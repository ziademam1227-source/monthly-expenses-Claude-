# Monthly Expenses Tracker

Personal finance web app (EGP) with real Google Sheets sync through Google Apps Script.
Works as an installable app (PWA) on Android, and offline: data is always saved on the device first.

## Files

| File | Purpose |
|---|---|
| `index.html`, `style.css` | Page and styles |
| `js/calc.js` | All formulas (pure functions) |
| `js/store.js` | Data, months, local storage, backup import/export |
| `js/sync.js` | Google Sheets sync (debounce, retry, conflict-safe pull) |
| `js/ui.js`, `js/app.js` | Rendering and events |
| `manifest.json`, `sw.js`, `icons/` | PWA / offline |
| `apps-script/Code.gs` | Google Apps Script backend |
| `tests/` | Automated tests (see bottom) |

## Formulas

- Available Spending Budget = Income − Savings
- Total Expenses = Fixed + Variable (Paid / Unpaid never changes totals)
- Remaining to Spend = Available Spending Budget − Total Expenses
- Expense % = Total Expenses / Income × 100, Savings % = Savings / Income × 100 (0% when income is 0)

## 1. Set up Google Sheets (about 5 minutes, once)

1. Go to <https://script.google.com> signed in to your own Google account, click **New project**.
2. Delete the sample code, paste the whole content of `apps-script/Code.gs`, click **Save**.
3. In the function dropdown choose **setup**, click **Run**. Approve the permission prompt
   (Review permissions → choose your account → Advanced → Go to project → Allow).
   This creates the spreadsheet **Monthly Expenses Tracker** in your Drive with the two worksheets
   *Monthly Summary* and *Expense Details*.
4. Open **Execution log**. Copy the line `ACCESS TOKEN (paste this into the app)`. Keep it private.
5. **Deploy → New deployment → type: Web app**
   - Execute as: **Me**
   - Who has access: **Anyone**  (see the security note below)
   - Click **Deploy**, copy the **Web app URL** (ends with `/exec`).
6. If you change `Code.gs` later: Deploy → Manage deployments → edit → Version: New version → Deploy.

### Security note (important)
Google does not let a web page call an Apps Script that is restricted to "Only myself" from another
website, so the deployment has to be set to "Anyone". Protection comes from two things instead:
the long random URL and the **access token**, which the script checks on every request
(requests without it are refused and nothing is read or written). The script runs as you and only
touches your own spreadsheet. No Google password is ever requested or stored, and the token is not
in the source code: you paste it into the app and it stays in that browser only.
If you ever think the token leaked: in Apps Script open Project Settings → Script properties,
change `TOKEN`, and paste the new value into the app.

## 2. Connect the app

1. Open the app, expand **Google Sheets connection** (bottom of the page).
2. Paste the Web app URL and the token, press **Save & test connection**.
3. The status pill shows **Saving...** then **Synced successfully** (or **Synchronization failed** with the reason).
   Existing months already in the Sheet are loaded; months that exist in both places but differ are never
   overwritten silently: you are asked which version to keep.

From then on every change (income, savings, add/rename/edit/delete, Paid status) is saved on the device
immediately and sent to Google about a second after you stop typing. **Save / Sync now** forces it.
If you are offline or Google is unreachable, data stays on the device, an error is shown, and it retries
automatically (every 30 s and when the connection returns).

Each month has exactly one row in *Monthly Summary*; re-syncing a month updates that row and replaces only
that month's rows in *Expense Details*.

## 3. Host the app

The app is plain static files. Any HTTPS static host works (GitHub Pages, Netlify, Cloudflare Pages, Firebase
Hosting). Upload the contents of this folder (everything except `apps-script/` and `tests/` is needed).
PWA install and offline mode require HTTPS (or localhost).

Quick local try: `python3 -m http.server 8080` in this folder, open <http://localhost:8080>.

## 4. Install on Android

1. Open the hosted HTTPS address in **Chrome** on the phone.
2. Tap **⋮ → Install app** (or "Add to Home screen"). An **Install app** button also appears in Save & Backup.
3. Open it from the home screen. Then do step 2 above (Connect the app) once on the phone.

## Backups

**Export JSON backup** downloads all months. **Import JSON backup** adds new months, and only replaces
differing months after you confirm. Backups never contain the access token.

## Tests

```
node tests/unit.test.js     # formulas, months, backup, Apps Script (real Code.gs on an emulated Sheet), sync
node tests/e2e.js           # real browser: all 8 scenarios, mobile layout, offline, sync against Code.gs
```
