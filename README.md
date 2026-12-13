# AMASS HANDICRAFTS — Quotation & Inventory App

A browser-based quotation and inventory interface for managing product details and preparing customer quotations.

## Features visible in the current app

- Password prompt before opening the interface
- Product entry with item number, description, size, price, and photo
- Product lookup by item number
- Edit product details
- Add products and quantities to a quotation
- Calculate quotation totals
- Print or save the quotation as a PDF through the browser
- Export quotation data as a CSV file for spreadsheet use
- Local browser storage with a Google Apps Script endpoint for cloud data sync

## Run

This project is currently a single-page HTML application.

1. Download or clone the repository.
2. Open `index.html` in a modern browser.
3. Configure and test the cloud sync endpoint in a secure development environment before relying on cloud features.

## Important security notice

The current HTML includes client-side password checking and a cloud-sync endpoint. A password embedded in browser JavaScript is visible to anyone who can inspect the page and is not secure authentication. Do not use this as protection for sensitive business or customer data.

Before public deployment:

- Move authentication and authorization to a trusted server.
- Review access permissions on the connected Google Apps Script and spreadsheet.
- Keep private credentials out of HTML, JavaScript, and public Git history.
- Use HTTPS and validate data on the server.

## Project status

This README describes the current implementation visible in `index.html`. Cloud sync, access control, and data handling should be tested and secured before production use.
## Security setup (zaroor karo)

### 1. App password badlo
Purana password public code mein tha, isliye use badalna zaroori hai.
Ab code mein password nahi, sirf uska SHA-256 hash (`PASSWORD_HASH`) hai.

Naya password lagane ke steps:
1. Koi lamba, guess na hone wala password chuno.
2. Uska SHA-256 hash banao — phone/computer ke browser console mein ye chalao:
   ```js
   crypto.subtle.digest('SHA-256', new TextEncoder().encode('TUMHARA_NAYA_PASSWORD'))
     .then(b => console.log([...new Uint8Array(b)].map(x => x.toString(16).padStart(2,'0')).join('')))
   ```
3. `index.html` mein `PASSWORD_HASH = "..."` wali line mein purana hash hata kar naya hash paste karo.
4. Commit/push karo. Ab purana password kaam nahi karega.

Note: hash bhi public hai, isliye kamzor password guess ho sakta hai — lamba password rakho.
Asli suraksha ke liye repo private karna sabse behtar hai.

### 2. Google Sheet (Apps Script) par chaabi lagao
Abhi Sheet wala link jise mile, wo data dekh/badalsakta hai. Chaabi lagane se sirf app hi data le/de payegi.

Steps:
1. Google Sheet kholo → Extensions → Apps Script.
2. Apne `doGet` aur `doPost` ke shuru mein ye check lagao
   (chaabi apni marzi ki lambi rakho, kisi ko mat batao):
   ```js
   const APP_SECRET = 'YAHAN_APNI_LAMBI_CHAABI_LIKHO';

   function secretOk(e, body) {
     const fromGet = e && e.parameter && e.parameter.secret;
     const fromPost = body && body.secret;
     return fromGet === APP_SECRET || fromPost === APP_SECRET;
   }
   // doGet(e) ke shuru mein:
   //   if (!secretOk(e, null)) return ContentService.createTextOutput('unauthorized');
   // doPost(e) mein body parse karne ke baad:
   //   var body = JSON.parse(e.postData.contents);
   //   if (!secretOk(e, body)) return ContentService.createTextOutput('unauthorized');
   ```
3. Deploy → Manage deployments → Edit (pencil) → Version: New version → Deploy.
   (URL wahi purana rahega.)
4. `index.html` mein `const APP_SECRET = "";` mein wahi chaabi likho jo Apps Script mein lagayi hai.
5. Commit/push karo, phir app mein Sync karke test karo.

Jab tak `APP_SECRET` khali hai, app purane tareeke se chalti rahegi (koi chaabi nahi bheji jayegi).
