# Our Gear

Purchases, receipts and warranties for everything we own, at home and at the rentals.
Offline Android web app. Records live on the phone and sync through Dropbox.

**Version 1.06** · App: https://sskehan.github.io/ourgear/

## Files to upload to the repo

- `index.html`, `app.js`, `styles.css`, `sw.js`, `manifest.webmanifest`, `README.md`
- Icons: `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`
- Receipt reader (v1.01): `tesseract.min.js`, `worker.min.js`, `tesseract-core-simd-lstm.wasm.js`, `eng.traineddata.gz`
- PDF viewer (v1.02): `pdf.min.mjs`, `pdf.worker.min.mjs`, `openjpeg.wasm`, `jbig2.wasm`
- PDF maker (v1.03): `pdf-lib.min.js`

All files go in the main folder of the repo. No subfolders needed.

## Dropbox app settings

- Access type: App folder
- Redirect URI: `https://sskehan.github.io/ourgear/`
- Allow public clients (Implicit Grant & PKCE): Allow
- Permissions: files.metadata.read, files.metadata.write, files.content.read, files.content.write

## Dropbox folder layout

- `data/ourgear-data.json`: all records
- `Inbox/`: files not yet filed to an item
- `Files/<Property>/<Item>/`: filed receipts, invoices, manuals and photos
- `Archive/<year>/<Property>/<Item>/`: archived items' files
- `.thumbs/`: small previews

## Version history

- 1.26: Evernote review has Model and Serial number boxes, each with the barcode scan button (Accept saves them to the item; Merge fills them in if the item has none, different ones go in its notes), plus Take a photo and Add photos or PDFs to add your own pictures to a note before you accept it
- 1.25: barcode scanner: Zoom button (hold the phone further back so it can focus), Switch camera (back cameras only; your choice is remembered) and continuous autofocus where the phone supports it
- 1.24: Evernote review has a Later button: the note goes to the back of its pile with its pictures and anything you've typed, and comes round again after the others
- 1.23: an item already marked In Our Tax has "Not showing in Our Tax? Send again" (Our Tax opens the existing expense if it has it, so nothing is doubled)
- 1.22: Send to Our Tax lists the item's files with tick boxes: receipts and tax invoices are ticked (or, if there are none, emails and other documents), and you can tick or untick any of them; Open Our Tax waits until the ticked files are ready
- 1.21: barcode scanner for Serial and Model (scan button beside each box on the item form): reads barcodes and QR codes with the camera inside Our Gear, with a torch button; "Read text instead" for labels without a barcode. New files: zxing.min.js (backup barcode reader, MIT licence in zxing-LICENSE.txt)
- 1.20: after adding several items from one receipt, each warranty you save takes you back to the list of those items (ticked off as you go); store boxes have a drop-down of stores used before (most used first), which also filters as you type
- 1.19: fixed photos sometimes being lost after taking them (a sync finishing while the camera was open redrew the screen); if the phone closes Our Gear while the camera is open, it now explains and offers the gallery; Items search shows results straight under the search box (filters behind a Filters button, menu bar hidden while typing, the keyboard's search key closes the keyboard)
- 1.18: warranty Covers is a full-width box that grows to show everything typed, and shows in full on the Warranty tab; warranty type "Maker" renamed "Manufacturer" (existing warranties are renamed automatically)
- 1.17: "Add photos or PDFs" inside a claim update (an email saved as a PDF goes straight in; on an Email update it's labelled Email); new file type Email
- 1.16: add several photos at once: "Add photos of the fault" on a claim, item photos from the gallery, and "Add new photos" inside a claim update (picked photos are saved without cropping; use Edit picture on any of them)
- 1.15: Evernote review: Options on each picture to crop, rotate or black-and-white it, mark what it is (receipt, photo, serial plate…) or remove it; "Accept, then add more items on this receipt"; an item page now has "Another item on this receipt"
- 1.14: Evernote review: tap a picture or PDF to view it full size (with zoom); "Still have it?" lets you archive an item as disposed of, sold or replaced; Read receipt now shows what it found and updates the store, date and price (works on scanned PDFs too)
- 1.13: app lock (Settings → App lock): a PIN for each phone, with fingerprint or face unlock where the phone has it; locks when opened and again after the time you choose; the app shows nothing in the recent-apps view; Forgot PIN and "Remove everything from this phone" clear this phone only (Dropbox keeps everything). Security note: the Dropbox app key in the code is public by design and can't open anyone's Dropbox; turn on two-step verification on the Dropbox account
- 1.12: choices and typing in a file's details (What is it?, date, store, total) are kept when you tap File to item, New item from this, Several items, Add to / Move to another item, Back to inbox or Edit picture. The ✕ still closes without saving
- 1.11: viewing a receipt or photo from its details no longer loses what you'd typed (date, store, total, kind); the details come back when you close the picture
- 1.10: several items on one receipt (one screen, one row per item, running total against the receipt; the receipt is stored once and shows on every item); add a receipt to another item, remove it from one item, and archiving or deleting one item keeps the receipt for the others; forms are no longer cleared when a sync finishes while you're typing
- 1.09: Send to Our Tax hands the details and receipt straight to Our Tax (needs Our Tax 1.05, both apps installed from the same browser), sends it to the person the item belongs to, and shows the item as In Our Tax once saved there
- 1.08: faster with thousands of items (Items list shows 100 at a time with Show more), sync skips the download when nothing changed, data file stored compressed. Update both phones on the same day
- 1.07: full app name in the header (sync status moved underneath), easier-to-read text in a few colour schemes, clearer sync error
- 1.06: item count on Home; five more colour schemes including a dark one; Edit picture for saved photos (crop, rotate, straighten, switch to black and white), replacing the file in Dropbox and refreshing the other phone
- 1.05: Snap asks what you're adding (receipt, item photo, other document); item photos saved in colour with no form; boxes shown depend on the kind of file; "Belongs to" uses an editable people list (Settings > Lists) with a filter on Items
- 1.04: fault report PDF (when and how it was reported, every follow-up, gaps with no contact), follow-up dates shown on Home, who-contacted-whom on updates, claim summary panel, new icons, Home tiles open matching lists, warranty filter on Items, service jobs screen, clearer forms
- 1.03: claims and fault log (Claims tab, timeline with tickets, contacts and attachments), one-tap claim pack PDF, insurance inventory (PDF and spreadsheet), service jobs with due dates, Send to Our Tax for work items
- 1.02: view PDFs and photos inside the app (pages, zoom), PDF previews in lists, read store/date/total from PDF invoices, crop a receipt out of any PDF page (kept together with the PDF), share any file type to the app
- 1.01: receipt reading on the phone (store, date, total), share notes and several files at once with details picked up from the note text, Evernote .enex import with review queue (Lifetime / Last 5 years / Older piles, duplicate check, merge, archive older in one go)
- 1.0: first release
