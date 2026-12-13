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
## Security setup (important)

### 1. Change the app password
The old password was in the public code, so it must be changed.
The code now holds only its SHA-256 hash (`PASSWORD_HASH`), not the password.

Steps to set a new password:
1. Choose a long password that cannot be guessed.
2. Create its SHA-256 hash — run this in your phone/computer browser console:
   ```js
   crypto.subtle.digest('SHA-256', new TextEncoder().encode('YOUR_NEW_PASSWORD'))
     .then(b => console.log([...new Uint8Array(b)].map(x => x.toString(16).padStart(2,'0')).join('')))
   ```
3. In `index.html`, replace the old hash in the `PASSWORD_HASH = "..."` line with the new hash.
4. Commit/push. The old password will no longer work.

Note: the hash is also public, so a weak password could be guessed — use a long password.
For real security, making the repository private is best.

### 2. Add a secret key to the Google Sheet (Apps Script)
Right now, anyone who gets the Sheet link can view/change the data. Adding a secret key means only the app can read/write data.

Steps:
1. Open the Google Sheet → Extensions → Apps Script.
2. Add this check at the start of your `doGet` and `doPost`
   (choose a long key of your own; do not share it with anyone):
   ```js
   const APP_SECRET = 'YOUR_LONG_SECRET_KEY_HERE';

   function secretOk(e, body) {
     const fromGet = e && e.parameter && e.parameter.secret;
     const fromPost = body && body.secret;
     return fromGet === APP_SECRET || fromPost === APP_SECRET;
   }
   // At the start of doGet(e):
   //   if (!secretOk(e, null)) return ContentService.createTextOutput('unauthorized');
   // In doPost(e), after parsing the body:
   //   var body = JSON.parse(e.postData.contents);
   //   if (!secretOk(e, body)) return ContentService.createTextOutput('unauthorized');
   ```
3. Deploy → Manage deployments → Edit (pencil) → Version: New version → Deploy.
   (The URL stays the same.)
4. In `index.html`, set `const APP_SECRET = "";` to the same key you set in the Apps Script.
5. Commit/push, then test by pressing Sync in the app.

While `APP_SECRET` is empty, the app keeps working the old way (no key is sent).

## Buyers + Google Sheet sync (new Apps Script — install once)

The app now has a **Buyers** section (top-left ☰ menu → Buyers): add/edit/delete
buyers, search (name/phone/city/company), call/WhatsApp buttons, and when a buyer
is selected in a quotation, the buyer's name, address, phone and GST appear on
the print/PDF and Excel export.

Products are saved in the Google Sheet as before, and item number search ignores
capital/small letters (case), spaces and leading zeros (00022 = 22) — save from
your phone, search from a computer, and the product will be found.

**For buyers to appear on other phones/computers too, the Google Sheet's
Apps Script code must be replaced once** (the old code does not understand
buyers; until then buyers stay on that one device, and the app says so clearly):

### Steps (phone or computer, one time only)
1. Open your Google Sheet (the one where products are saved).
2. Top menu: **Extensions → Apps Script**.
3. Delete all the old code there and paste the full code below.
4. Press **Deploy → Manage deployments → Edit (pencil icon) →
   Version: New version → Deploy**. (The URL stays the same; nothing
   needs to change in the app.)
5. Open the app → ☰ → Buyers → press **Sync Cloud**. If you see
   "Buyers synced!", it worked. A new **Buyers** tab will be created
   in the Sheet automatically.

**Leading zeros fix (item numbers like 0001234):** Google Sheets used to
convert item numbers such as `0001234` into the number `1234`, losing the
zeros. The code below now stores item numbers (and buyer phone/PIN/GST) as
text, so zeros are preserved. **Replace the Apps Script code once more and
deploy a new version** for this fix to take effect. Products already saved
with lost zeros cannot be recovered automatically — open the product with
Edit, type the item number with its zeros again, and save. The item number
field is editable in Edit; changing it renames the product (the old number
is removed, no duplicate row is created). **This rename support also needs
the code below deployed as a new version.**

Note: the code below reads/writes the existing product tab as before
(itemNumber, photo, description, size, price) — old product data will not
be deleted. To add a secret key, put your long key in `APP_SECRET` in the
code and the same key in `APP_SECRET` in `index.html`; leave it empty to
keep working without a key, as it does now.

### Apps Script code (copy-paste the whole thing)

```js
// AMASS HANDICRAFTS — Products + Buyers sync
// Products: existing tab (first tab or "Products"), columns:
//   itemNumber | photo | description | size | price | updatedAt
// Buyers: "Buyers" tab (created automatically), columns:
//   id | name | company | phone | email | address | city | state |
//   pin | gst | notes | deleted | updatedAt
var APP_SECRET = ''; // put your long secret key here if you want one

var PRODUCT_FIELDS = ['itemNumber', 'photo', 'description', 'size', 'price', 'updatedAt'];
var BUYER_FIELDS = ['id', 'name', 'company', 'phone', 'email', 'address',
  'city', 'state', 'pin', 'gst', 'notes', 'deleted', 'updatedAt'];

// Fields that must stay TEXT in the Sheet. Without this, Sheets converts
// values like item number 0001234 (or a phone/PIN) into a number and the
// leading zeros are lost forever.
var TEXT_FIELDS = { itemNumber: true, id: true, phone: true, pin: true,
  gst: true, size: true, description: true };

function looksNumeric_(v) {
  return typeof v === 'string' && /^[+-]?(\d+\.?\d*|\.\d+)$/.test(v.trim());
}

// Write one cell, forcing text format first when needed so Sheets does
// not convert the value to a number.
function writeCell_(sheet, row, col, field, value) {
  var cell = sheet.getRange(row, col);
  if (value != null && value !== '' &&
      (TEXT_FIELDS[field] || looksNumeric_(value))) {
    cell.setNumberFormat('@');
    cell.setValue(String(value));
  } else {
    cell.setValue(value == null ? '' : value);
  }
}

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

// Is the first row a header or data? Detect the header, else all rows are data.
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
      // Text fields always come back as strings (itemNumber "0001234"
      // must not become the number 1234).
      obj[f] = v == null ? '' : (TEXT_FIELDS[f] ? String(v) : v);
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

// Find the existing row by keyField (product: normalized itemNumber,
// buyer: id); update it if found, otherwise add a new row.
// lookupValue (optional) is the OLD key to find the row by when the
// key itself is being renamed (e.g. item number 1234 -> 0001234):
// the old row is updated in place instead of a duplicate being added.
function upsert_(sheet, fields, keyField, normalizeKey, obj, lookupValue) {
  var values = sheet.getDataRange().getValues();
  var first = values.length ? values[0].map(function (v) { return String(v).trim().toLowerCase(); }) : [];
  var isHeader = fields.some(function (f) { return first.indexOf(f.toLowerCase()) > -1; });
  var start = isHeader ? 1 : 0;
  var colIndex = fields.map(function (f, i) {
    var idx = isHeader ? first.indexOf(f.toLowerCase()) : i;
    return idx > -1 ? idx : i;
  });
  var keyCol = colIndex[fields.indexOf(keyField)];
  var wanted = normalizeKey(lookupValue != null ? lookupValue : obj[keyField]);
  var newKey = normalizeKey(obj[keyField]);
  // Rename onto an existing different row: remove that row first
  // (the app already warned the user it would be replaced).
  if (lookupValue != null && wanted !== newKey) {
    for (var d = values.length - 1; d >= start; d--) {
      if (normalizeKey(values[d][keyCol]) === newKey) {
        sheet.deleteRow(d + 1);
      }
    }
    values = sheet.getDataRange().getValues();
  }
  for (var r = start; r < values.length; r++) {
    if (normalizeKey(values[r][keyCol]) === wanted) {
      fields.forEach(function (f, i) {
        writeCell_(sheet, r + 1, colIndex[i] + 1, f, obj[f]);
      });
      return;
    }
  }
  var row = [];
  fields.forEach(function (f, i) { row[colIndex[i]] = obj[f] == null ? '' : obj[f]; });
  sheet.appendRow(row);
  // appendRow may already have converted text like 0001234 to a number;
  // rewrite those cells with text format so the zeros survive.
  var newRow = sheet.getLastRow();
  fields.forEach(function (f, i) {
    if (TEXT_FIELDS[f] || looksNumeric_(obj[f])) {
      writeCell_(sheet, newRow, colIndex[i] + 1, f, obj[f]);
    }
  });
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
    // Deletions are also saved with deleted:true, so the buyer
    // is removed on other devices too.
    upsert_(buyerSheet_(), BUYER_FIELDS, 'id',
      function (v) { return String(v == null ? '' : v); }, body.buyer);
    return ContentService.createTextOutput('ok');
  }
  // Product (old format — no type field)
  if (body.itemNumber != null && String(body.itemNumber).trim() !== '') {
    // Item-number rename: oldItemNumber tells us which existing row
    // to update (exact-format changes like 1234 -> 0001234 included,
    // written back as text so the leading zeros survive).
    var lookup = (body.oldItemNumber != null &&
        String(body.oldItemNumber) !== String(body.itemNumber))
      ? body.oldItemNumber : null;
    upsert_(productSheet_(), PRODUCT_FIELDS, 'itemNumber', normalizeItemNo_, body, lookup);
    return ContentService.createTextOutput('ok');
  }
  return ContentService.createTextOutput('ignored');
}
```
