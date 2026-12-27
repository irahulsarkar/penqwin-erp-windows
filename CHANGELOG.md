# Changelog

All notable changes to Penqwin ERP for Windows are listed here, newest first.

## 6.21.0

- New default invoice design, the Penqwin Bill, for shops and distributors; it also prints quotations, credit and debit notes, purchase invoices, orders and challans, and makes the WhatsApp PDF and picture.
- Original, duplicate and triplicate copies in one print; pack sizes as on the strip; previous dues, declaration and jurisdiction on the bill.
- 14 older print templates removed, 13 remain. A profile that used a removed one prints with the Penqwin Bill.
- Purchase entry: totals exact to the paisa, a discount after GST, a free amount, the landed price corrected.
- Purchases, payments and returns dated today are accepted between midnight and 5:30 am.

## 6.20.0

- Read invoices with your own AI key, with no daily limit.
- Start screen: many new backgrounds in light and dark, Tide Current by default, and a swimming whale that follows the pointer.
- Line discounts show on the bill and the day sheet.

## 6.19.4

- Reloading the page after a Google sign-in shows a short page instead of error text.

## 6.19.3

- Review Imported Invoice closes after the import; the cloud backup folder is Penqwin Backup; another edition's data no longer stops the backup; the backup status shows no technical text.

## 6.19.2

- Fixed the blank Connected page after Google sign-in; the backup status says No internet only for network failures.

## 6.19.1

- Rebuilt with the new Google Drive sign-in client; otherwise as 6.19.0.

## 6.19.0

### Added

- Scan bills with your phone: a QR code, pages dragged into order, several photos become one bill.
- Phone scan works on any network (one-click firewall allowance; the installer adds the rule).
- Any pack of pieces can be sold loose on retail (a box of syringes); liquids, powders and pastes stay whole-pack.

### Changed

- Retail bills never give free units.
- The Google Drive sign-in page is simpler and opens the app.

## 6.18.0

### Added

- Batch Pricing screen for wholesale slabs; the owner decides every selling price.
- Edit, re-date, cancel and restore for sales, purchase and voucher entries.
- Ctrl+Z and Ctrl+Y on entry screens.
- Opening balances, cash and bank position, reconciliation and cheques.
- Reverse charge and TDS 194Q.
- Layouts for small screens.

### Fixed

- Bill totals, returns, stock reports, parties, import and restore fixes from a full audit.
- Dialogs, tabs, key hints and dark mode made consistent.

## 6.17.0

### Added

- Empty screens show small animated scenes that explain what to do next.

### Fixed

- Point of sale and invoice import fixes.

## 6.16.0

### Added

- Supplier statements, claims and batch recall.
- Opening stock mapping in purchase entry.
- Full print preview with rulers for registers and reports.
- Dot-matrix cut sheets, custom sizes and alignment.

### Fixed

- The printers page overflowed.
- Activate now opens the buy page.
## 6.15.0

### Added

- Dark mode, on by default, with a sun and moon switch on the status bar. The choice is kept per computer; printing is unaffected.

### Changed

- Screen headers are slim icon bars with Print at the top right.
- The invoice page is redesigned: items on the left; payment, profit and dispatch on the right.
- The dashboard header keeps only the search box and its tools.
- The app opens straight at full size: the small start-up window and the opening animation are gone.
- The bar over selected rows looks like the notification toast; selections are pale grey with no side bar.

### Fixed

- Row tick boxes forced equal column widths, squeezing names and overlapping invoice numbers with dates.
- The selected tab on some screens was unreadable.
- The Print Templates tab was drawn as a print button.
- Headers and filter rows stay on one line in smaller windows.

## 6.14.0

### Added

- macOS app (Apple Silicon and Intel in one .dmg) with a setup script that downloads, checks and installs it.
- Linux packages (GTK4 and GTK3, 64-bit Intel and AMD) with a setup script that downloads, checks and installs them.
- Notification Center: One screen for everything that needs you, with Inbox, Snoozed, Dismissed and History views, search and categories. Record a supplier payment or move its due date, deposit, clear or bounce a cheque, or take a backup from the notification itself. Each check can be switched on or off there.
- Reminders: Add your own reminders, once or repeating daily to yearly. They are saved with your data, so backups include them.
- New start screen: A choice of backgrounds, and a weekly or monthly calendar of supplier dues, cheques, expiry, refills, GST return dates and your reminders.
- New icons: A new colour icon set on the side bar, start screen and settings, with small animations when you point at them.
- File icons: PDF, CSV, Excel, JSON and picture buttons each have their own icon.

## 6.13.0

### Added

- Drawers on the right for picking items, accounts, customers, doctors and suppliers (or a dropdown, chosen in Settings, Theme).
- Settings panels on the billing counter and purchase entry: which columns show and where the cursor goes next.
- Backspace in an empty box goes back to the previous field; a number key picks a choice such as the packaging.
- Typed field hints in empty boxes (off, first 3 times, or always).
- Udyam number, MSME type and type of constitution on the business profile; Udyam number and MSME type print on bills, notes, receipts and PDFs.
- Marg distributor invoice files can be imported as purchases.
- Settings, Backup and Restore can reset all data after taking a backup.

### Changed

- Loose sale is switched off for liquids and ointments that are not in a strip (stock is not changed).
- The app window behaves as a Windows program: no browser right-click menu, reload, find or zoom.

### Fixed

- A bill that was refused can now be corrected and saved.
## 6.8.0

### Added

- Tabs: up to 10 screens open at once, keeping what was typed.
- A start screen with quick actions, quick reports, the day's figures and a choice of backgrounds. The app opens on it.
- Medicine-wise profit, and a medicine search in batch-wise profit.
- Downloadable import templates for Excel and Google Sheets.
- Opening stock from anywhere, with a tax-inclusive or exclusive purchase rate.
- Editable payroll rates and statutory charges.

### Changed

- A new app frame with a top or side bar layout, a new app icon, and more compact screens, forms and dialogs.
- Windows display scaling and text size no longer change the app's layout.
- Row actions in tables show on hover or in the row's menu.

### Fixed

- Batch numbers and MRPs typed while reviewing an imported purchase invoice were not taken.
- A repeated "Could not load this screen" notice at the sale counter when the saved default doctor no longer existed.
- Keyboard shortcuts on redrawn forms, dim text, and other problems found in a full check of the app.

## 6.7.1

### Changed

- The program opens in a small window in the middle of the screen with the logo, the welcome scene and a bar that checks for updates, then grows to full size; nothing zooms and the welcome scene no longer shows over the app.
- Tables fit the window on more screens, with the header and footer always in view, including lists with a hint line under them, lists beside another panel, and empty lists.

## 6.7.0

### Added

- Bills name what was sold: `7 TABS`, `5 CAPS`, `2 STRIPS`, `2 VIALS`, with the MRP, rate and PTR per strip for whole strips.
- IGST on sales to registered buyers in another state, and support for e-invoicing through a provider of your choice (off until set up).
- Every save opens the Windows "Save as" window, with the name filled in.

### Changed

- The Wholesaler Format is the default invoice for new print settings.
- Everything listed under 6.6.0 below, which was never published on its own, is part of 6.7.0.

### Fixed

- A bill's jurisdiction line printed twice.
- A delivery challan's signature boxes overlapped a long list of items.
- Several bills opened at once could freeze the program.

## 6.6.0 (not published on its own; part of 6.7.0)

### Added

- **Set your own column widths.** Drag the right edge of a column title to make a table column wider or narrower; double-click the edge to go back to automatic widths. The widths are remembered for that table. From the keyboard: Alt+Shift+Left or Right on a column title.
- **A settings bar on every settings screen**, with the categories and their screens across the top, and **Find a setting** to search them.
- **A warning before a customer is added twice.** While you type a phone number or email that is already saved, the customer form names who has it, with a link to open them. A new customer is then added only after you press **Add anyway**.
- **A selection bar** at the foot of the page when you tick invoices in Sales or products in Stock, with what you can do with them. Esc clears the selection.
- **Page numbers and Go to** under long lists. Page Up and Page Down turn pages while the keyboard is there.
- **A trail above the title** of an invoice, quotation, delivery challan and sales order page. Alt+Left goes back.
- The figures at the top of the dashboard now open the page behind them.

### Changed

- A new look for buttons, tables, entry boxes, the calendar, tabs, labels, messages and the settings screens. Paid and healthy items are no longer shown in green.
- On list screens such as Sales, Customers, Products and Suppliers, a line with several actions keeps them in one menu (the three dots).
- The small icon buttons at the end of a table line show only on the line under the pointer, the selected line or the line the keyboard is on. The Remind button on the dashboard does the same.
- PDF, CSV and Excel buttons have their own file icons.
- The Penqwin Barcode invoice has a **Rate** column, and prints the maker's short name on one line. The wide distributor invoice also prints the short name.

### Fixed

- In the calendar, the month and the year are now picked inside the calendar, so choosing one no longer closes it.
- A calendar opened inside another pop-up, such as the working date or a filter, no longer closes that pop-up before a date can be chosen.
- The % and rupee switch in a narrow discount column no longer breaks the column title.

## 6.5.1

### Changed
- When Penqwin opens and a newer version is out, the update installs by itself after a 5-second countdown, then opens the new version. Not now still skips it.

### Fixed
- The update window on an existing install never changed: it stayed the one first installed. Penqwin now replaces it with the newest one shortly after it starts.

## 6.5.0

### Added

- **WhatsApp inside Penqwin.** WhatsApp Web slides up from the foot of the window. After settling a bill for a customer with a mobile number, send it as a PDF or PNG: the file waits in a small tray and can be dragged into the chat, or put there automatically if you choose that. Refill reminders, dues, wishes, order updates and other messages open in the same place. You always press Send yourself. WhatsApp does not permit other software to control WhatsApp Web, so automatic attaching is off until you turn it on.
- **Barcode on the PDF invoice.** The invoice number is printed as a barcode at the top right.
- **Supplier payment due dates.** Enter a due date on a goods receipt and be reminded before it; the reminder days are set in Settings.
- **Widgets button** in the navigation, for the calculator, notepad and other tools.
- **New lock screen and welcome screen**, a cleaner window frame, and new update and installer screens.
- Reports show dates as dd/mm/yyyy, and expiry dates as mm/yyyy.

### Changed

- The top bar layout and the switch to it are removed.
- AI Medicine Search is removed. The Medicine Directory stays.

### Fixed

- A bill settled for a customer now shows the customer in the "Invoice saved" window.

## 6.4.0

### Added
- An Update button beside the search box when a newer version is out.
- A redesigned dashboard and billing screen.
- New report designs: Register, Statement, Ledger, Compact and Classic.
- A button on goods receipts to open bills that are awaiting entry.

### Fixed
- Typing in a goods receipt no longer loses the cursor when it saves itself.
- The pharmacist's name prints on the barcode bill, a customer added with Ctrl+Enter shows on the bill, and the medication sheet opens in front of the print preview.

## 6.3.3

### Fixed
- 6.3.2 was built without the illustrations, so the shutter-opening welcome animation, the page illustrations and the setup picture were missing. They are back.

## 6.3.2

### Added
- Three new black-and-white invoice designs: Clean Business, Clean Executive and Clean Studio. No filled areas and no lines between items; choose them in the print window or in Settings, Print Templates.

### Changed
- The demo copy now opens on a realistic pharmacy (Shree Sai Medicals & General Stores) with six months of busy sales, purchases and stock.

## 6.3.1

### Changed
- "Activate online" now connects to the Penqwin licence server at console.penqw.in. Type the activation key, the e-mail the licence was bought with and the drug licence number; the licence is bound to the computer and saved. The offline method stays as a fallback.

## 6.3.0

This includes everything since 6.0.10; the version numbers in between were not released.

### Added
- Editing a posted sales invoice or purchase bill: the corrected bill replaces the old one under the same number, the old version stays in history, and a reason is required. Refused when the bill has an e-invoice IRN, is in a closed year or filed GST period, or has returns; a purchase is also refused when its stock has been sold or moved, or it has payments.
- `PenqwinERPSetup.exe`, a small installer that fetches the newest version from the GitHub releases, installs without administrator rights, and asks before every update.
- A new first-run welcome screen.

### Changed
- New installs open in the top-bar layout and start with the penguin assistant off; an existing choice is kept.
- Menus, pickers and pop-ups stay inside the window.
- Ctrl+Enter in a search that finds nothing opens the form to add a customer, doctor, supplier or product.
- A refreshed app icon and a yellow glass style for notifications.

## 6.0.10

### Added
- Silent, all-users install for managed and Microsoft Store installs: `/VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SP- /ALLUSERS`.
- New invoice designs, dispatch and LR details, a declaration and jurisdiction line, and image, Excel and CSV export of a bill.
- A print preview for every report, with column choice, paper and orientation, and PDF, Excel and CSV output.
- Purchase orders and a stronger invoice import.

### Changed
- WhatsApp Business shows "Coming soon" until Meta's approval is complete; the WhatsApp buttons open WhatsApp with the message written.
- The Windows program is built on the Wails 3 window shell for this release.

## 6.0.9

### Fixed
- The dashboard's "Sales, last 30 days" chart could draw its curve, its markers and its "today" dot at the wrong position on the program's first open each day, only correcting itself on a refresh. It now waits for a real measurement of its own plotting area before drawing anything data-dependent in it.

## 6.0.8

This includes everything listed under 6.0.6 and 6.0.7 below (neither was released on its own).

### Added
- The gateway (every module and screen reachable by a letter or two) is now where the program opens and where setup finishes, instead of the dashboard.
- Before a single pharmacy-profile field, a still-unactivated install is asked whether it already has a license key, with a choice to activate first or continue free.
- A report catalogue of around 55 reports, GST statements, a TDS/TCS register, targets, budgets and assets.
- A medication sheet that can be printed or handed to a patient.
- One shared print engine across every report and document, with a remembered per-report page setup and Alt+P printing whatever screen is open.
- A keyboard-first interface throughout, with the first field of every screen focused on open.
- Online UPI collection on the bill through Razorpay or PhonePe, and WhatsApp Business messaging from the desktop program.
- A permanent free plan with a one-time guided tour, and no internal codes or ids shown anywhere in the UI.
- The running program's own version number, shown on the gateway.

### Fixed
- Several warning and error banners that rendered as unreadable, near-invisible text because of undefined color tokens.
- A page-setup menu that could open off the bottom edge of a dialog.
- A sales chart line that could vanish over a stretch of zero-sales days.
- A pharmacy name field on the offline activation form that was pre-filling from a not-yet-real placeholder.

## 6.0.5

This includes everything listed under 6.0.3 below (that version was not released on its own).

### Added
- Miscellaneous billing: a master of small charges (carry bag, delivery), added in the POS calculation line with Alt+M, booked to their own income ledger, shown on the bill, every printout and the PDF, reversed when a bill is cancelled. No tax is charged on them.
- Ctrl+A opens the settle window from anywhere on the counter and settles it the second time; Enter on an empty item line goes to the calculation line.
- A wide settle window: the payment mode on one key, a Cash received box with the change to return, Enter to settle.
- A tabbed customer card on the counter (dues, credit, points, history, profile); the selected item and the substitute finder in the left corner of the calculation line; a closable shortcuts panel; the arrow keys fill the item name into the search box.
- After a sale: save a copy of the bill as a PDF, a CSV or an Excel sheet.
- Text that is cut off slides into view on hover.
- A much stronger import engine (any file, printed-bill CSVs, packs against units, medicines created on the spot, import history on request) and an Import / Export menu.
- Supplier payments from the Suppliers page and the supplier profile, with the invoice numbers settled, a printable payment summary and an acknowledgement stamp.

### Changed
- The Settle Bill button is shown only on a phone-width window; on a computer the bill is settled from the keyboard.
- Notifications and menus sit above the page content, and the menu bar fits smaller windows.

## 6.0.3

### Added
- Penqwin ERP also runs on Linux.
- A free trial for a copy with no licence: 24 hours, 5 sales and 5 purchase entries, AI locked. It cannot be restarted by installing again, and an activation afterwards continues where the pharmacy left off. The activation screen opens on "Your free trial has ended" with the support phone, WhatsApp and e-mail.
- Pincode comes first in every address (pharmacy, customer, supplier); typing it fills the state and the city.
- Transactions: every movement of money (cash, bank, UPI, card) on one screen, printable.
- Interest on dues, by a shop rate or a rate of its own per customer, shown on statements, the ageing list and printouts (never posted to the books).
- Printable outstanding for each customer and supplier, and a Print button on every screen with a table.
- UPI collection through Razorpay and PhonePe, each linked to a bank account the counter picks automatically; WhatsApp Business messages.
- A catalogue of reports, GST statements, a TDS and TCS register, targets, budgets and assets.
- On a purchase entry: pick a medicine from the medicine directory to add it as a new product; continue a supplier bill that is already entered; add items to a posted bill.
- Full keyboard use: Tab to rows and headings, arrows between rows and fields, F6 between menu and screen, letter jumps in choices, lists that scroll with the arrows.
- Racks and shelves can be added from inside the product form.

### Security
- A web page can no longer read or change anything through the browser ("DNS rebinding"): the server answers only to addresses of this computer.
- Updates are installed only when signed by us; the update address is now penqw.in.
- The online UPI gateway secrets are sealed in the database, so a backup never carries them.
- Go 1.26.10 and newer libraries: 14 known vulnerabilities fixed.
- Online activation is switched off for now; activation is by request file and licence file.

### Changed
- A redesigned product form; windows no longer close when clicking outside them.
- Saved changes show on screen at once, with no refresh.
- Alt shortcuts work inside a field; choosing from a dropdown moves on to the next field.
- A new page engine for printing and report page setup.
- Screens fit smaller laptop windows; tables keep whole words together; header buttons wrap.
- Internal numbers and codes are no longer shown.

### Fixed
- Sales made before a supplier's bill is matched no longer distort margin until the bill is matched.
- The browser no longer offers saved addresses on number fields.

## 6.0.0

### Added
- Profit and margin on each invoice, with a line-by-line view on request. Shown on screen only; never printed.
- Spend, profit and margin per customer, filterable by all time, a financial year or a date range, in the customer list and on the customer page.
- Quick actions on the dashboard with live figures; compact two- and three-column lists on wide screens.
- Product search shows where stock is held (store or godown).
- Optional PTR column on invoices, off by default, on every print template.
- Short maker name on one line on the wholesaler bill.
- Redesigned sidebar and menu icons, and a welcome screen when the app opens.

### Changed
- Customer, supplier, doctor and bank account forms use the full window width.
- The top bar keeps its labels on narrower windows.
- The Y and N keys for on/off switches are hinted only inside forms.
- Suggestion lists close when focus moves to another field.

### Fixed
- Settling a bill no longer stops on stock held in a godown.
- Patient details for scheduled drugs are asked once per bill, not for each scheduled item.
- The customer list opens faster on shops with a long sales history.
