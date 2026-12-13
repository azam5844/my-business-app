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

## Buyers + Google Sheet sync (naya Apps Script — ek baar lagana hai)

App mein ab **Buyers** section hai (upar-left ☰ menu → Buyers): buyer add/edit/delete,
search (naam/phone/city/company), call/WhatsApp button, aur quotation mein buyer
chunne par print/PDF aur Excel mein buyer ka naam, address, phone, GST aata hai.

Product pehle ki tarah Google Sheet mein save hote hain aur item number search
chhoti/badi ABC (case) aur aage wale zero (00022 = 22) ki parwah nahi karti —
phone se save karo, computer se search karo, product mil jayega.

**Buyers dusre phone/computer par bhi dikhen, iske liye ek baar Google Sheet ka
Apps Script code badalna hoga** (purana code buyers ko nahi samajhta; tab tak
buyers sirf usi device par rahenge, app ye baat saaf bolegi):

### Steps (phone ya computer, ek hi baar)
1. Apni Google Sheet kholo (jisme product save hote hain).
2. Upar menu: **Extensions → Apps Script**.
3. Wahan jo purana code hai, use poora mita kar neeche wala poora code paste karo.
4. Upar **Deploy → Manage deployments → Edit (pencil wala nishan) →
   Version: New version → Deploy** dabao. (URL wahi purana rahega, app mein
   kuch badalna nahi hai.)
5. App kholo → ☰ → Buyers → **Sync Cloud** dabao. "Buyers sync ho gaye" aaya
   matlab ho gaya. Sheet mein apne aap ek **Buyers** naam ki nayi tab ban jayegi.

Dhyan do: neeche wala code product wali purani tab ko waise hi padhta/likhta
hai (itemNumber, photo, description, size, price) — purana product data nahi
mitega. Chaabi (secret) lagani ho to code mein `APP_SECRET` mein apni lambi
chaabi likho aur wahi chaabi `index.html` ke `APP_SECRET` mein bhi likho;
khali chhoda to bina chaabi chalega jaise abhi chal raha hai.

### Apps Script code (poora copy-paste karo)

```js
// AMASS HANDICRAFTS — Products + Buyers sync
// Product: purani tab (pehli tab ya "Products"), columns:
//   itemNumber | photo | description | size | price | updatedAt
// Buyers: "Buyers" tab (apne aap ban jayegi), columns:
//   id | name | company | phone | email | address | city | state |
//   pin | gst | notes | deleted | updatedAt
var APP_SECRET = ''; // chaabi lagani ho to yahan lambi chaabi likho

var PRODUCT_FIELDS = ['itemNumber', 'photo', 'description', 'size', 'price', 'updatedAt'];
var BUYER_FIELDS = ['id', 'name', 'company', 'phone', 'email', 'address',
  'city', 'state', 'pin', 'gst', 'notes', 'deleted', 'updatedAt'];

function secretOk_(given) {
  return !APP_SECRET || given === APP_SECRET;
}

function productSheet_() {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  return ss.getSheetByName('Products') || ss.getSheets()[0];
}

function buyerSheet_() {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sh = ss.getSheetByName('Buyers');
  if (!sh) {
    sh = ss.insertSheet('Buyers');
    sh.appendRow(BUYER_FIELDS);
  }
  return sh;
}

// Pehli row header hai ya data? Header pehchano, warna saari rows data.
function readRows_(sheet, fields) {
  var values = sheet.getDataRange().getValues();
  if (!values.length) return [];
  var first = values[0].map(function (v) { return String(v).trim().toLowerCase(); });
  var isHeader = fields.some(function (f) { return first.indexOf(f.toLowerCase()) > -1; });
  var start = isHeader ? 1 : 0;
  var colIndex = fields.map(function (f, i) {
    var idx = isHeader ? first.indexOf(f.toLowerCase()) : i;
    return idx > -1 ? idx : i;
  });
  var out = [];
  for (var r = start; r < values.length; r++) {
    var obj = {};
    var empty = true;
    fields.forEach(function (f, i) {
      var v = values[r][colIndex[i]];
      if (v !== '' && v != null) empty = false;
      obj[f] = v == null ? '' : v;
    });
    if (!empty) out.push(obj);
  }
  return out;
}

function normalizeItemNo_(v) {
  return String(v == null ? '' : v).trim().toUpperCase().replace(/\s+/g, '')
    .replace(/\d+/g, function (d) {
      var s = d.replace(/^0+/, '');
      return s === '' ? '0' : s;
    });
}

// keyField se purani row dhundho (product: normalized itemNumber,
// buyer: id), mile to badlo, na mile to nayi row jodo.
function upsert_(sheet, fields, keyField, normalizeKey, obj) {
  var values = sheet.getDataRange().getValues();
  var first = values.length ? values[0].map(function (v) { return String(v).trim().toLowerCase(); }) : [];
  var isHeader = fields.some(function (f) { return first.indexOf(f.toLowerCase()) > -1; });
  var start = isHeader ? 1 : 0;
  var colIndex = fields.map(function (f, i) {
    var idx = isHeader ? first.indexOf(f.toLowerCase()) : i;
    return idx > -1 ? idx : i;
  });
  var keyCol = colIndex[fields.indexOf(keyField)];
  var wanted = normalizeKey(obj[keyField]);
  for (var r = start; r < values.length; r++) {
    if (normalizeKey(values[r][keyCol]) === wanted) {
      fields.forEach(function (f, i) {
        sheet.getRange(r + 1, colIndex[i] + 1).setValue(obj[f] == null ? '' : obj[f]);
      });
      return;
    }
  }
  var row = [];
  fields.forEach(function (f, i) { row[colIndex[i]] = obj[f] == null ? '' : obj[f]; });
  sheet.appendRow(row);
}

function jsonOut_(e, data) {
  var text = JSON.stringify(data);
  var cb = e && e.parameter && e.parameter.callback;
  if (cb) {
    return ContentService.createTextOutput(cb + '(' + text + ');')
      .setMimeType(ContentService.MimeType.JAVASCRIPT);
  }
  return ContentService.createTextOutput(text)
    .setMimeType(ContentService.MimeType.JSON);
}

function doGet(e) {
  if (!secretOk_(e && e.parameter && e.parameter.secret)) {
    return ContentService.createTextOutput('unauthorized');
  }
  if (e && e.parameter && e.parameter.type === 'buyers') {
    return jsonOut_(e, readRows_(buyerSheet_(), BUYER_FIELDS));
  }
  return jsonOut_(e, readRows_(productSheet_(), PRODUCT_FIELDS));
}

function doPost(e) {
  var body = {};
  try { body = JSON.parse(e.postData.contents); } catch (err) {}
  if (!secretOk_(body.secret)) {
    return ContentService.createTextOutput('unauthorized');
  }
  if (body.type === 'buyer' && body.buyer && body.buyer.id) {
    // Delete bhi deleted:true ke saath save hota hai, taaki dusre
    // device par bhi buyer hat jaye.
    upsert_(buyerSheet_(), BUYER_FIELDS, 'id',
      function (v) { return String(v == null ? '' : v); }, body.buyer);
    return ContentService.createTextOutput('ok');
  }
  // Product (purana format — type nahi hota)
  if (body.itemNumber != null && String(body.itemNumber).trim() !== '') {
    upsert_(productSheet_(), PRODUCT_FIELDS, 'itemNumber', normalizeItemNo_, body);
    return ContentService.createTextOutput('ok');
  }
  return ContentService.createTextOutput('ignored');
}
```
