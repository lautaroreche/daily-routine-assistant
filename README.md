# Daily routine assistant

![Daily routine assistant](preview.png)

A password-protected, mobile-first web app I built to speed up my daily routine as Assistant Lead at a food production site. It replaces paper notes, mental math and retyped WhatsApp messages with a few taps on the phone.

**Live:** https://lautaroreche.github.io/daily-routine-assistant/ (password required)

**Version:** 2.31.1

## Sections
Everything is reached from the **☰ menu** at the top left of each screen, grouped by Team, Shift, Packing, Pallet prepare, Settings and Your data. The header always shows where you are, e.g. *Shift > To Do* or *Settings > Products*.

### 🗓️ Roster
The weekly work roster as a short preview (tap to read and zoom it full size). A base roster ships with the app; uploading a newer PDF or photo on the phone takes priority. Shows how old the current roster is. Below it, **Who is where**: day by day, who works in each area (read from the roster when it is added to the base), with each person's start time and a **Copy report** button that copies the day, ready to paste in WhatsApp.

### To Do
Opens by default.
- **Daily tasks** that come back unticked every day, and **weekly tasks** that join the same list on their day, highlighted in violet with a *Weekly* badge.
- **Extra tasks** added on the fly; they stay on top until ticked, then the fixed tasks in their Manage order (delegating never moves a task).
- Two buttons on the right of each task: the orange one delegates, the green tick marks it done; ticked tasks move to a collapsed **Done** section instead of being deleted.
- **Delegate**: one tap on the orange button marks a task as delegated (another tap takes it back). Delegated tasks stay open in orange until ticked; some fixed tasks are delegated by default every day.
- *Manage*: add, edit, reorder or remove fixed tasks, set each one as Daily or Weekly (with its day), and mark the ones that are always delegated.

### Traceability
Morning picking of ingredients for the production team.
- One compact line per item (name, + batch, batch, code, note, done) so most of the sheet fits on one screen.
- Same filters as Stock: place (with the items still to do in each), suppliers checklist and A–Z / Sheet order; supplier and place shared with Stock.
- Batch codes in Julian date format (`DDD-SS`), where `SS` is the supplier's traceability code from Settings; adjust with `+` / `−` or type the day.
- Base batches come from the latest paper sheet: a new one replaces the one on the phone (newer or older) and then works as a minimum.
- Several batches per item when needed: the stack button with + left of the batch adds one, the one with − on the last batch removes it; each new day starts with only the newest one.
- **Note** box for anything (quantity given, missing…), which marks the item amber until it's done, and done tick; every item starts the day open.
- kg → boxes calculator for items requested by weight.
- Items come from **Settings › Products** (the ones ticked for Traceability); nothing is added or edited here.

### Handover
Shift handover report for the WhatsApp group.
- Guided form with dropdowns, chips and checkboxes; required fields are checked before copying.
- Business rules built in (rice steps in order, lines merged by round, identical statuses grouped).
- The header switches automatically from the *estimated* report to the final one once the report time has passed (14:00, or 14:30 on Saturdays).
- A Reset button (two taps) brings the form back to its defaults once something has changed.
- Rice: *Mixed* includes "waiting the 20 minutes".
- Everything returns to its defaults every day.

### Stock
- **Start interactive stock**: an assistant to count faster, Fridge → Goods in → Warehouse in the order of the paper sheet, one product at a time. Each card shows the last count (with its conversion, e.g. kg) and the reorder point; today's count starts at *–* (nothing entered yet, unlike 0) and is typed on a one-hand keypad of whole numbers, with **Rows** for products on pallets. Close to the reorder point the screen turns yellow and below it red, with an *order* alert. ✓ (or a swipe) saves and goes straight on, into the next place without stopping; the places on top jump to another one (what's left stays to do) and it only ends when everything is counted: a short congrats and back to the normal Stock screen. The header and the menu stay usable, and it resumes where you left it the same day.
Daily stock count of every product on the paper stock sheet.
- Starts from the previous day's count; `+` / `−` or type the number.
- Place selector (All, Fridge, Goods in, Warehouse) with the number of products in each, to count one area at a time.
- Suppliers button that opens a checklist (main suppliers ticked by default), combinable with the place.
- A–Z by default, with a Sheet option that follows the paper stock sheet to copy the numbers easily.
- Unit per product and automatic equivalences (e.g. `3 BOX = 13.5 kg`).
- **Rows** (the calculator button left of the `−`) on products stacked on pallets: count the rows with big +/− buttons and *Use* puts rows × units per row in the count. Units per row are set in *Manage*, next to the reorder point.
- Reorder points: products turn yellow when close and red when below.
- Products come from **Settings › Products** (the ones ticked for Stock).
- *Manage*: reorder point per product (the only thing edited here).

### Packing
- **Picklist**: one card per group, each in its own tone of red (M, L, XL and Dragon tray, Snack and Poke bowl tray & lid, Boxes, Condiments); each option shows only what tells it apart (code, maker, material) and its photo, with carton photos, flat and assembled photos of the boxes (with a size reference) and an overview photo of all trays.
- **Sushi**: every sushi tray with its photo and contents (pieces in bold); missing photos are flagged.
- **Packing**: the packings of each client, with the cardboard box they go in, the name on the case when it differs from the dispatch sheet, and the sushi trays they carry (quantity and tray size).
- *Manage* in every tab: rename, edit contents or details, change the type and colour, add or remove items, and take or replace photos.

### Pallet prepare
- **Goods in** and **Warehouse**: two pallet lists, each with its own items. The Warehouse one is what goes on the pallet outside. One list: product, `−` quantity `+`, and its unit (box, pack, bottle or unit); the message groups them by unit. Only products from **Settings › Products** can be added. A preview shows the message and **Copy list** puts it on the clipboard to paste in WhatsApp; products at 0 are left out. Quantities stay until changed, and a Reset button (two taps) brings back the defaults.
- *Manage*: add products from **Settings › Products** or type items that aren't there (gloves, labels…), with their unit; change the unit or order, or remove them.

### ⚙️ Settings
- **Suppliers**: the single list of suppliers for the whole app, with traceability code (required; no two suppliers share one), colour and ★ main ones (ticked by *Main ones* in the filters), always in code order. Add one with its name, code and ★ (if it's a main one); rename, change the code or remove (blocked while a product uses it); Traceability codes, Stock and both supplier filters update straight away.
- **Products**: the single product catalogue, A–Z, with the same filters as Traceability (place and suppliers). A grid with each product (supplier · place · unit) and ticks for **Traceability** and **Stock**; add a product with its supplier and place, both required and only from the lists (Fridge, Goods in or Warehouse; its batch code follows) and tick where it belongs, tap one to rename it, change supplier, place or unit, or delete it.

## How it works
- A single self-contained HTML file: plain HTML, CSS and vanilla JavaScript. No backend, no build step for the user, no dependencies other than pdf.js, loaded only when a PDF roster is uploaded and checked with an integrity hash (SRI). The Inter font is embedded.
- Each section is an isolated module (scoped CSS, independent state); an error in one section can't break the others; the small helpers they all need (building elements, two-tap confirm, copy to clipboard, the date in the header) are shared once.
- **Base data and app logic are separate.** Everything fixed (daily tasks, items with minimum batch codes, stock settings, packing catalogue and photos, roster) lives in a base data file that is embedded into the app when it is built. A new base version updates every phone while keeping what was added on the phone itself. The base file is kept private and is not part of this repository.
- Day-to-day data is stored on the device (`localStorage`, and IndexedDB for photos). It never leaves the phone.
- The published page is encrypted with [StatiCrypt](https://github.com/robinmoisson/staticrypt) (AES-256): the repository only contains ciphertext. Once logged in, the session never expires; *Log out* in the menu forgets the password on that phone without touching the data.
- A strict Content Security Policy only lets the page run its own scripts (listed by hash), blocks every outgoing connection and refuses to run inside another site's frame.
- Open Graph tags and `preview.png` give the link a proper preview when shared.

## Day report
**Download day report** (in the menu, under Your data) puts everything the app knows about today on one page: who is where, every task and whether it was done, each batch code used with its note, the handover, the stock count item by item and the pallet lists. The phone's print dialog saves it as a PDF (*Daily report YYYY-MM-DD*), a simple record to look back on.

## Your data between devices
**Export backup** (in the menu) packs everything entered on the device (ticks, counts, batches, tasks, edits, uploaded roster and photos) into a `.json` file encrypted with a password chosen at export (AES-256-GCM, key derived with PBKDF2-SHA256), so the file is unreadable if it ends up in the wrong place. **Import backup** on another phone or computer asks for that password, only accepts this app's own data, checks every value and restores it after confirmation, without touching the login.

## Usage
Open the link on the phone, log in, and add it to the home screen (Chrome: ⋮ menu → *Add to Home screen*).

When clearing the browser history, untick *Cookies and site data* to keep the app's data.

## Repository
- `index.html` — the encrypted app
- `about.html` — public presentation page used for sharing (LinkedIn, etc.)
- `preview.png` — image for shared-link previews
- `screens/` — screenshots used on the about page (names, suppliers and codes replaced)
- `README.md`

To update, replace `index.html` with the new encrypted version and commit; GitHub Pages redeploys in a minute or two.
