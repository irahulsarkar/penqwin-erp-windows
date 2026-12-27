## Penqwin ERP 6.21.0

For Windows 10 and 11, 64-bit. An existing Penqwin ERP is upgraded in place and keeps its data. No administrator rights needed.

**Download `Penqwin-ERP-Windows-6.21.0.exe`** (the full installer, 40 MB). `PenqwinERPSetup.exe` is a small downloader that fetches the newest version. You do not need the other two files.

### Bills and printing

- **A new invoice design, the Penqwin Bill**, is the default for shops and distributors. A distributor's bill has a Free column; a shop's bill names the pharmacist.
- The same design prints quotations, credit and debit notes, purchase invoices, purchase orders, sales orders and challans, and makes the WhatsApp PDF and picture.
- **Original, duplicate and triplicate** copies in one print.
- Pack sizes read as on the strip: 10Tabs, 15Caps, 100ml. Previous dues, the declaration and the jurisdiction print on the bill.
- 14 older templates are removed and 13 remain. If you used a removed one, your bills now print with the Penqwin Bill. You can choose another in Settings, Print Templates.

### Purchase entry

- Totals agree with the supplier's bill to the paisa.
- A discount can be taken after GST, and a free scheme can be entered as an amount instead of a quantity.
- The landed price is corrected.

### Also fixed

- Purchases, payments and returns dated today are accepted between midnight and 5:30 am.

The installers are not code-signed yet, so Windows SmartScreen may ask you to confirm. macOS and Linux stay on [6.14.0](https://github.com/irahulsarkar/penqwin-erp-windows/releases/tag/v6.14.0).

| File | Size | SHA-256 |
|---|---|---|
| `Penqwin-ERP-Windows-6.21.0.exe` | 40250797 | `7ca08c9a1104601c3317ed89bb316cffbf27025b61f79b1b8ea5a3e05214b590` |
| `PenqwinERPSetup.exe` | 1138176 | `d411c86a03ce8dc604a4c16fb478aadc8e866d7253f6760b4758b7da4abc5a08` |

## Penqwin ERP 6.19.4

Pharmacy management software for India. An existing Penqwin ERP or SARK ERP install is upgraded in place and keeps its data.

### Windows

Works on Windows 10 and 11, 64-bit. No administrator rights needed; just run the installer.

| File | Size | SHA-256 |
|---|---|---|
| `Penqwin-ERP-Windows-6.19.4.exe` (the full installer) | 40054794 | `b62abd666eca55f53f7e228ea57b2d2481195e18c9ffd86a13cc3542fc5a687f` |
| `PenqwinERPSetup.exe` (a small downloader that fetches the newest version from this page) | 1137664 | `c3a344524040b1877dd685cc07593f10891fa71cc178b12e74153a007ded392e` |

`Penqwin-ERP-6.19.4-windows-x64.zip` and `latest-windows.json` are what the downloader reads. You do not need them. Neither installer is code-signed yet, so Windows SmartScreen may ask you to confirm before it runs.

This release is for Windows only. macOS and Linux stay on [6.14.0](https://github.com/irahulsarkar/penqwin-erp-windows/releases/tag/v6.14.0).

### New in 6.19.4

- **Reloading the page after a Google sign-in** shows a short page (the sign-in link was already used) instead of error text.
- Includes everything in 6.19.3: the Review Imported Invoice tab closes after the import, the cloud backup folder is called Penqwin Backup, another edition's data no longer stops the cloud backup, and the backup status shows no technical text.

## Penqwin ERP 6.19.3

Pharmacy management software for India. An existing Penqwin ERP or SARK ERP install is upgraded in place and keeps its data.

### Windows

Works on Windows 10 and 11, 64-bit. No administrator rights needed; just run the installer.

| File | Size | SHA-256 |
|---|---|---|
| `Penqwin-ERP-Windows-6.19.3.exe` (the full installer) | 40051202 | `a6a31b2b82a4fe76fdfe23cb9535f3061d19076442753011c8b55846beb5a203` |
| `PenqwinERPSetup.exe` (a small downloader that fetches the newest version from this page) | 1137664 | `13845dc0f709d758886b2ac82b5b7832bc947d2f7d9c18979bb35369a743ac64` |

`Penqwin-ERP-6.19.3-windows-x64.zip` and `latest-windows.json` are what the downloader reads. You do not need them. Neither installer is code-signed yet, so Windows SmartScreen may ask you to confirm before it runs.

This release is for Windows only. macOS and Linux stay on [6.14.0](https://github.com/irahulsarkar/penqwin-erp-windows/releases/tag/v6.14.0).

### New in 6.19.3

- **The Review Imported Invoice tab closes** once the import is added to Purchase Entry, and Purchase Entry opens in its place.
- **The cloud backup folder is now called Penqwin Backup.** An existing SARK ERP Backup folder is renamed, its backup kept.
- **A data folder last used by another edition** no longer stops the cloud backup.
- **The backup status never shows technical text.** The Connected page after Google sign-in always shows.

## Penqwin ERP 6.19.2

Pharmacy management software for India. An existing Penqwin ERP or SARK ERP install is upgraded in place and keeps its data.

### Windows

Works on Windows 10 and 11, 64-bit. No administrator rights needed; just run the installer.

| File | Size | SHA-256 |
|---|---|---|
| `Penqwin-ERP-Windows-6.19.2.exe` (the full installer) | 40051823 | `7cae12059ae2f799d8ebe8b7ec66ef60e08138bcbb2d484d5e6cac03b3f7c90f` |
| `PenqwinERPSetup.exe` (a small downloader that fetches the newest version from this page) | 1137664 | `0a222865f619cb5902ce3d2ad19bea71933fa1fbd78dff5a31ee7c26c80c0ec3` |

`Penqwin-ERP-6.19.2-windows-x64.zip` and `latest-windows.json` are what the downloader reads. You do not need them. Neither installer is code-signed yet, so Windows SmartScreen may ask you to confirm before it runs.

This release is for Windows only. macOS and Linux stay on [6.14.0](https://github.com/irahulsarkar/penqwin-erp-windows/releases/tag/v6.14.0).

### New in 6.19.2

- **The "Connected" page after Google sign-in no longer stays blank.**
- **Backup status** says No internet connection only when the network is down; other problems show their reason.
- Includes the new Google Drive sign-in client from 6.19.1, and everything in 6.19.0.


- **Scan bills with your phone.** Scan a QR code on the Purchase import screen and send photos from your phone over your own Wi-Fi. Drag the pages into order; several photos become one bill, and a queue handles many bills at once.
- **Phone scan works on any network.** One click allows it on a Public network, and the installer adds the Windows firewall rule for this program only.
- **Any pack of pieces can be sold loose on retail.** A box of 400 syringes can be sold by the piece. Liquids, powders and pastes, and bottles, vials and tubes, stay whole-pack.
- **Retail bills never give free units.** Free goods stay a wholesale feature.
- **A simpler Google Drive sign-in page** that opens the app when you are connected.

## Penqwin ERP 6.19.1

Pharmacy management software for India. An existing Penqwin ERP or SARK ERP install is upgraded in place and keeps its data.

### Windows

Works on Windows 10 and 11, 64-bit. No administrator rights needed; just run the installer.

| File | Size | SHA-256 |
|---|---|---|
| `Penqwin-ERP-Windows-6.19.1.exe` (the full installer) | 40055314 | `46bdf325fea6daa79353b36372d70d5a29ccaeecd566b1c9e441ed0f73e5eafa` |
| `PenqwinERPSetup.exe` (a small downloader that fetches the newest version from this page) | 1137664 | `fe01a449d6b137aef8429e52742514c16a2156ece7d27a1f121729b0f28b952c` |

`Penqwin-ERP-6.19.1-windows-x64.zip` and `latest-windows.json` are what the downloader reads. You do not need them. Neither installer is code-signed yet, so Windows SmartScreen may ask you to confirm before it runs.

This release is for Windows only. macOS and Linux stay on [6.14.0](https://github.com/irahulsarkar/penqwin-erp-windows/releases/tag/v6.14.0).

### New in 6.19.1

- **Rebuilt with the new Google Drive sign-in client.** Everything else is as in 6.19.0.


- **Scan bills with your phone.** Scan a QR code on the Purchase import screen and send photos from your phone over your own Wi-Fi. Drag the pages into order; several photos become one bill, and a queue handles many bills at once.
- **Phone scan works on any network.** One click allows it on a Public network, and the installer adds the Windows firewall rule for this program only.
- **Any pack of pieces can be sold loose on retail.** A box of 400 syringes can be sold by the piece. Liquids, powders and pastes, and bottles, vials and tubes, stay whole-pack.
- **Retail bills never give free units.** Free goods stay a wholesale feature.
- **A simpler Google Drive sign-in page** that opens the app when you are connected.

## Penqwin ERP 6.19.0

Pharmacy management software for India. An existing Penqwin ERP or SARK ERP install is upgraded in place and keeps its data.

### Windows

Works on Windows 10 and 11, 64-bit. No administrator rights needed; just run the installer.

| File | Size | SHA-256 |
|---|---|---|
| `Penqwin-ERP-Windows-6.19.0.exe` (the full installer) | 40048265 | `269cb8277eae7be888f8e0d2bf656ddc3f7119a930e3e8293877d36a876933b9` |
| `PenqwinERPSetup.exe` (a small downloader that fetches the newest version from this page) | 1137664 | `82e748aeb81110c9a9dfb3b389263c925c4acf6729104a399765438f090a1e6f` |

`Penqwin-ERP-6.19.0-windows-x64.zip` and `latest-windows.json` are what the downloader reads. You do not need them. Neither installer is code-signed yet, so Windows SmartScreen may ask you to confirm before it runs.

This release is for Windows only. macOS and Linux stay on [6.14.0](https://github.com/irahulsarkar/penqwin-erp-windows/releases/tag/v6.14.0).

### New in 6.19.0

- **Scan bills with your phone.** Scan a QR code on the Purchase import screen and send photos from your phone over your own Wi-Fi. Drag the pages into order; several photos become one bill, and a queue handles many bills at once.
- **Phone scan works on any network.** One click allows it on a Public network, and the installer adds the Windows firewall rule for this program only.
- **Any pack of pieces can be sold loose on retail.** A box of 400 syringes can be sold by the piece. Liquids, powders and pastes, and bottles, vials and tubes, stay whole-pack.
- **Retail bills never give free units.** Free goods stay a wholesale feature.
- **A simpler Google Drive sign-in page** that opens the app when you are connected.

## Penqwin ERP 6.18.0

Pharmacy management software for India. An existing Penqwin ERP or SARK ERP install is upgraded in place and keeps its data.

### Windows

Works on Windows 10 and 11, 64-bit. No administrator rights needed; just run the installer.

| File | Size | SHA-256 |
|---|---|---|
| `Penqwin-ERP-Windows-6.18.0.exe` (the full installer) | 39837171 | `53bd5f9a3c930d523d455f89099f0926ea640d4d0effeefc16f4b3d35b783b34` |
| `PenqwinERPSetup.exe` (a small downloader that fetches the newest version from this page) | 1137664 | `744e402ee9226c1605d11ebaa6b8d753e55b28bed73fb661205a49c9a43b6092` |

`Penqwin-ERP-6.18.0-windows-x64.zip` and `latest-windows.json` are what the downloader reads. You do not need them. Neither installer is code-signed yet, so Windows SmartScreen may ask you to confirm before it runs.

This release is for Windows only. macOS and Linux stay on [6.14.0](https://github.com/irahulsarkar/penqwin-erp-windows/releases/tag/v6.14.0).

### New in 6.18.0

- **Wholesale selling prices you decide.** A Batch Pricing screen sets quantity slabs per batch, product, supplier or party group, as a margin, a flat amount, a discount off PTR or MRP, or a fixed rate. The app only warns about below-cost or above-PTR rates; it never changes your price. A discount typed on a wholesale line adds to the line's discount.
- **Every entry can be corrected.** Sales, purchase and voucher entries can be edited, re-dated, cancelled and restored, with a history and a reason. Bills that are locked say why.
- **Ctrl+Z and Ctrl+Y on entry screens.** Typing, lines and fields undo and redo; a posted entry is never undone.
- **Opening balances and banking.** Opening balances for parties, stock, bank and cash; cash and bank position; reconciliation and cheques; change dates on a goods receipt.
- **Reverse charge and TDS 194Q** in the GST and tax reports.
- **Small screens.** Screens fit down to 1024 x 640 without breaking.
- **No free quantities on retail bills.** Free goods stay a wholesale feature.
- **Calmer look.** Smaller item lines, quiet key hints, one focus colour, a printer on the status bar.

### Fixed

- Many fixes to bill totals, returns, stock reports, parties, import and restore found in a full audit.
- Dialogs, tabs and dark mode look the same everywhere.


## Penqwin ERP 6.17.0

Pharmacy management software for India. An existing Penqwin ERP or SARK ERP install is upgraded in place and keeps its data.

### Windows

Works on Windows 10 and 11, 64-bit. No administrator rights needed; just run the installer.

| File | Size | SHA-256 |
|---|---|---|
| `Penqwin-ERP-Windows-6.17.0.exe` (the full installer) | 3,61,66,105 | `849e8bbda6dd54438c472ae8c6c24277c9698da4ff9090186af7488f07d06351` |
| `PenqwinERPSetup.exe` (a small downloader that fetches the newest version from this page) | 11,37,664 | `1e2fc72ff42482a129eae51497c3cc02ba1213ad94c21f038f9f48594f9d281d` |

`Penqwin-ERP-6.17.0-windows-x64.zip` and `latest-windows.json` are what the downloader reads. You do not need them. Neither installer is code-signed yet, so Windows SmartScreen may ask you to confirm before it runs.

This release is for Windows only. macOS and Linux stay on [6.14.0](https://github.com/irahulsarkar/penqwin-erp-windows/releases/tag/v6.14.0).

### New in 6.17.0

- **Animated empty screens.** Small scenes that explain what to do next.

### Fixed

- Point of sale and invoice import fixes.
## Penqwin ERP 6.15.0

Pharmacy management software for India. An existing Penqwin ERP or SARK ERP install is upgraded in place and keeps its data.

### Windows

Works on Windows 10 and 11, 64-bit. No administrator rights needed; just run the installer.

| File | Size | SHA-256 |
|---|---|---|
| `Penqwin-ERP-Windows-6.15.0.exe` (the full installer) | 36,125,586 | `a791d6453662480ba05626f385ab7fadfef876e8a09c4ccbd13af0a646ec8466` |
| `PenqwinERPSetup.exe` (a small downloader that fetches the newest version from this page) | 1,137,664 | `64d0d8820248e808ff029848463ac12587894604e59e480a7cb221af5ac9f1c5` |

`Penqwin-ERP-6.15.0-windows-x64.zip` and `latest-windows.json` are what the downloader reads. You do not need them. Neither installer is code-signed yet, so Windows SmartScreen may ask you to confirm before it runs.

This release is for Windows only. macOS and Linux stay on [6.14.0](https://github.com/irahulsarkar/penqwin-erp-windows/releases/tag/v6.14.0).

### New in 6.15.0

- **Dark mode, on by default.** The sun and moon button on the status bar switches back to light, and your choice is remembered on that computer. Printing stays black on white.
- **Slimmer top bar.** Actions on each screen are compact icons, with Print at the top right.
- **New invoice page.** Items on the left, payment, profit and dispatch on the right.
- **Simpler dashboard.** The greeting block is gone; the search box stays at the top.
- **Opens straight away.** The small start-up window and the shop shutter animation are gone.

### Fixed

- Tick boxes on list rows no longer force every column to the same width, so long names and invoice numbers stay on one line.
- The selected tab on some screens had no background, so its name could not be read.
- The Print Templates tab was drawn as a print button.
- Headers and filter rows stay on one line in smaller windows.

## Penqwin ERP 6.14.0

Pharmacy management software for India. An existing Penqwin ERP or SARK ERP install is upgraded in place and keeps its data.

### Windows

Works on Windows 10 and 11, 64-bit. No administrator rights needed; just run the installer.

| File | Size | SHA-256 |
|---|---|---|
| `Penqwin-ERP-Windows-6.14.0.exe` (the full installer) | 34.4 MB | `5d2652dfd434c5749efd9cc794a59ceb402b2b87d395087af194a93b08366e0b` |
| `PenqwinERPSetup.exe` (a small downloader that fetches the newest version from this page) | 1.1 MB | `6c2425389375cad687d5d07b11ad29a2b723a6cae477a7f2e541dbec528f0ed2` |

`Penqwin-ERP-6.14.0-windows-x64.zip` and `latest-windows.json` are what the downloader reads. You do not need them. Neither installer is code-signed yet, so Windows SmartScreen may ask you to confirm before it runs. This release is for Windows only.

### New in 6.14.0

- **Notification Center.** One screen for everything that needs you, with Inbox, Snoozed, Dismissed and History views, search and categories. Record a supplier payment or move its due date, deposit, clear or bounce a cheque, or take a backup from the notification itself. Each check can be switched on or off there.
- **Reminders.** Add your own reminders, once or repeating daily to yearly. They are saved with your data, so backups include them.
- **New start screen.** A choice of backgrounds, and a weekly or monthly calendar of supplier dues, cheques, expiry, refills, GST return dates and your reminders.
- **New icons.** A new colour icon set on the side bar, start screen and settings, with small animations when you point at them.
- **File icons.** PDF, CSV, Excel, JSON and picture buttons each have their own icon.

### Linux (64-bit Intel and AMD)

The first Linux build of this version. It has been tried only in a virtual Ubuntu, so please tell us how it runs on your computer. Run this in a terminal; run it again to update:

```sh
curl -fsSL https://github.com/irahulsarkar/penqwin-erp-windows/releases/download/v6.14.0/PenqwinERPSetup.sh | bash
```

The installer picks the right package: GTK4 for Ubuntu 24.04, Debian 13, Fedora 40 and newer; GTK3 for Ubuntu 22.04 and Debian 12.

### macOS (12 Monterey or later, Apple Silicon and Intel)

The first macOS build of this version. It has not yet been tried on a Mac, so please tell us how it runs. Run this in Terminal; run it again to update:

```sh
curl -fsSL https://github.com/irahulsarkar/penqwin-erp-windows/releases/download/v6.14.0/PenqwinERPSetup.command | bash
```

Or download `Penqwin-ERP-macOS-6.14.0.dmg` and drag Penqwin ERP to Applications. The app is not signed with an Apple Developer ID, so macOS will warn about an unidentified developer when you first open the downloaded app.

## Penqwin ERP 6.13.0

Pharmacy management software for India. An existing Penqwin ERP or SARK ERP install is upgraded in place and keeps its data.

### Windows

Works on Windows 10 and 11, 64-bit. No administrator rights needed; just run the installer.

| File | Size | SHA-256 |
|---|---|---|
| `Penqwin-ERP-Windows-6.13.0.exe` (the full installer) | 34.5 MB | `cc9902bf17e3016c436711317b99d404c8f129abbd8f943f8b8ec2583a8b50b4` |
| `PenqwinERPSetup.exe` (a small downloader that fetches the newest version from this page) | 1.1 MB | `1129c0ed2c15390867c819f01de1f15b78f5ec57a1e01fe1e410c09206b6fcd4` |

`Penqwin-ERP-6.13.0-windows-x64.zip` and `latest-windows.json` are what the downloader reads. You do not need them. Neither installer is code-signed yet, so Windows SmartScreen may ask you to confirm before it runs. This release is for Windows only.

### New in 6.13.0

- **Faster picking.** Items, accounts, customers, doctors and suppliers can be picked from a drawer down the right side of the screen (or a dropdown, your choice in Settings, Theme).
- **Your own billing and purchase screens.** A Settings panel on each lets you choose which columns show and where the cursor goes next.
- **Keyboard entry.** Backspace in an empty box goes back to the field before, and a number key picks a choice such as the packaging.
- **Typing help.** An empty box can show what to type in it. Turn it off or keep it always on in Settings, Theme.
- **MSME details.** Add your Udyam number, MSME type and type of constitution to the business profile; the Udyam number and MSME type print on bills and PDFs.
- **Marg distributor invoices.** The invoice files distributors send from Marg can be imported as purchases.
- **Loose sale changed.** It is now switched off for liquids and ointments that are not in a strip, so they are counted and sold as full packs. Stock is not changed. Please check any item you do sell loose.
- **Reset all data.** Settings, Backup and Restore can erase every record and start again, after taking a backup first.
- Feels more like a Windows program: no browser right-click menu, reload or zoom in the app window.

### Fixed

- A bill that was refused can now be corrected and saved.
### New in 6.8.0

- **Tabs.** Keep up to 10 screens open at once; what you typed stays as you switch between them. Ctrl+Tab and Ctrl+1 to 0 move between them, Ctrl+W closes one, Ctrl+Shift+T brings it back.
- **A start screen** with quick actions, quick reports and the day's figures. The app opens on it. Choose from five backgrounds or use your own picture.
- **A new app frame.** Menus along the top, quick actions in the side bar, and the date, financial year and Undo in the status bar. A top bar or side bar layout, your choice.
- **A new app icon**, and screens, forms and dialogs redrawn to be more compact and easier to read.
- **The app keeps its own size.** Windows display scaling and text size no longer stretch or rearrange the screens.
- **Medicine-wise profit**, and a medicine search in batch-wise profit.
- **Opening stock from anywhere**, with a choice of whether the purchase rate includes tax.
- **Import templates** you can download, fill in Excel or Google Sheets and import.
- **Payroll rates and statutory charges can be edited** when the rules change.
- **Row actions in tables** now appear when you point at a row, or from its menu.

### Fixed

- Batch numbers and MRPs typed while reviewing an imported purchase invoice are now taken.
- "Could not load this screen" kept appearing at the sale counter when the saved default doctor no longer existed.
- Keyboard shortcuts on the redrawn forms, dim text on several screens, and other problems found in a full check of the app.

### New in 6.7.1

- **A calmer start-up.** The program opens in a small window in the middle of the screen: the logo comes up, the welcome scene plays with a bar under it while the program checks for updates, then the window grows and your dashboard is there. Nothing zooms, and the welcome scene no longer shows over the app.
- **Tables fit the window on more screens.** A list's header stays at the top and its footer at the bottom, with the rows scrolling between them, including lists with a hint line under them, lists beside another panel, and empty lists.

### New in 6.7.0

- **Bills say what was sold.** Loose tablets and capsules print as `7 TABS` or `5 CAPS`; whole strips print as `2 STRIPS`, with the MRP, rate and PTR per strip so rate x quantity equals the amount; other single packs print as `2 VIALS` or `1 BOTTLE`. Every bill layout and the thermal receipts follow.
- **IGST on sales to registered buyers in another state**, shown on bills, returns, credit notes, accounts and GST returns, and support for e-invoicing through a provider of your choice (off until you set it up). Check your own advisor's view before using it on real bills.
- **The Wholesaler Format is the default invoice** for new print settings, and a bill's jurisdiction line no longer prints twice.
- **A delivery challan's signature boxes no longer overlap** a long list of items.
- **Every save opens the Windows "Save as" window**, with the name filled in.
- A safer way of creating bills when several are opened at once.

#### What was new in 6.6.0 (this version was never published on its own; its changes are part of 6.7.0)

- **Set your own column widths.** Drag the right edge of a column title to make a table column wider or narrower; double-click the edge to go back to automatic widths. The widths are remembered for that table. From the keyboard: Alt+Shift+Left or Right on a column title.
- **A settings bar on every settings screen**, with the categories and their screens across the top, and **Find a setting** to search them.
- **A warning before a customer is added twice.** While you type a phone number or email that is already saved, the customer form names who has it, with a link to open them. A new customer is then added only after you press **Add anyway**.
- **A selection bar** at the foot of the page when you tick invoices in Sales or products in Stock, with what you can do with them. Esc clears the selection.
- **Page numbers and Go to** under long lists. Page Up and Page Down turn pages while the keyboard is there.
- **A trail above the title** of an invoice, quotation, delivery challan and sales order page. Alt+Left goes back.
- The figures at the top of the dashboard now open the page behind them.

##### Changed

- A new look for buttons, tables, entry boxes, the calendar, tabs, labels, messages and the settings screens. Paid and healthy items are no longer shown in green.
- On list screens such as Sales, Customers, Products and Suppliers, a line with several actions keeps them in one menu (the three dots).
- The small icon buttons at the end of a table line show only on the line under the pointer, the selected line or the line the keyboard is on. The Remind button on the dashboard does the same.
- PDF, CSV and Excel buttons have their own file icons.
- The Penqwin Barcode invoice has a **Rate** column, and prints the maker's short name on one line. The wide distributor invoice also prints the short name.

##### Fixed

- In the calendar, the month and the year are now picked inside the calendar, so choosing one no longer closes it.
- A calendar opened inside another pop-up, such as the working date or a filter, no longer closes that pop-up before a date can be chosen.
- The % and rupee switch in a narrow discount column no longer breaks the column title.

## Penqwin ERP 6.5.1

Pharmacy management software for India. An existing Penqwin ERP or SARK ERP install is upgraded in place and keeps its data.

### Windows

Works on Windows 10 and 11, 64-bit. No administrator rights needed; just run the installer.

| File | Size | SHA-256 |
|---|---|---|
| `Penqwin-ERP-Windows-6.5.1.exe` (the full installer) | 29.3 MB | `5dd678f00ad902c494c91e1a3860df50b2fca4c62aa4918e5dbf957f52e7e486` |
| `PenqwinERPSetup.exe` (a small downloader that fetches the newest version from this page) | 1.0 MB | `873412b46170254ebf2379096617598d816697dd5d0a102618bf170b61a08e4c` |

`Penqwin-ERP-6.5.1-windows-x64.zip` and `latest-windows.json` are what the downloader reads. You do not need them. Neither installer is code-signed yet, so Windows SmartScreen may ask you to confirm before it runs. This release is for Windows only.

### New in 6.5.1

- **Updates install by themselves.** When Penqwin opens and a newer version is out, the update window shows what is new and installs it after a 5-second countdown, then opens the new version. **Not now** still skips it.
- **The update window itself now updates.** Earlier installs kept the update window they were first installed with. From this version, Penqwin replaces it with the newest one shortly after it starts.

### Also in 6.5 (from 6.5.0)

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

## Penqwin ERP 6.5.0

Pharmacy management software for India. An existing Penqwin ERP or SARK ERP install is upgraded in place and keeps its data.

### Windows

Works on Windows 10 and 11, 64-bit. No administrator rights needed; just run the installer.

| File | Size | SHA-256 |
|---|---|---|
| `Penqwin-ERP-Windows-6.5.0.exe` (the full installer) | 29.3 MB | `943945dd854945bef62b66d6d89984c0e3fd39e1fc7e2cea5a7ebf9c0eae5407` |
| `PenqwinERPSetup.exe` (a small downloader that fetches the newest version from this page) | 1.0 MB | `e76233fc3c0a48e611349c8154cc3eb86595e9c30a3ae9e6fdd6d3f9d5a50fd6` |

`Penqwin-ERP-6.5.0-windows-x64.zip` and `latest-windows.json` are what the downloader reads. You do not need them. Neither installer is code-signed yet, so Windows SmartScreen may ask you to confirm before it runs. This release is for Windows only.

### New in 6.5.0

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

Every file's checksum is in `release-assets/SHA256SUMS.txt`.

## Penqwin ERP 6.3.3

Pharmacy management software for India. An existing Penqwin ERP or SARK ERP install is upgraded in place and keeps its data.

### Windows

Works on Windows 10 and 11, 64-bit. No administrator rights needed; just run the installer.

| File | Size | SHA-256 |
|---|---|---|
| `Penqwin-ERP-Windows-6.3.3.exe` (the full installer) | 28.3 MB | `726181dc88f741daeb78869226e78129bb85af85c0a441fb0a0e056f3b78f853` |
| `PenqwinERPSetup.exe` (a small downloader that fetches the newest version from this page) | 0.1 MB | `b23f69bee0fab724c897af8ac3f50b6a7d600c7d70b835e264eefc887b60b5ba` |

Neither installer is code-signed yet, so Windows SmartScreen may ask you to confirm before it runs. This release is for Windows only.

### New in 6.3.3

- **The illustrations and the shutter-opening welcome animation are back.** 6.3.2 shipped without them by mistake.

Everything in [6.3.2](../../releases/tag/v6.3.2) is included. Every file's checksum is in `release-assets/SHA256SUMS.txt`.

## Penqwin ERP 6.3.2

Pharmacy management software for India. An existing Penqwin ERP or SARK ERP install is upgraded in place and keeps its data.

### Windows

Works on Windows 10 and 11, 64-bit. No administrator rights needed; just run the installer.

| File | Size | SHA-256 |
|---|---|---|
| `Penqwin-ERP-Windows-6.3.2.exe` (the full installer) | 27.2 MB | `4daa69aa51f375325bf3a826f5b91092f912222800718de74e00cc9f017f9163` |
| `PenqwinERPSetup.exe` (a small downloader that fetches the newest version from this page) | 0.1 MB | `b23f69bee0fab724c897af8ac3f50b6a7d600c7d70b835e264eefc887b60b5ba` |

Neither installer is code-signed yet, so Windows SmartScreen may ask you to confirm before it runs. This release is for Windows only.

### New in 6.3.2

- **Three new invoice designs**: Clean Business, Clean Executive and Clean Studio, in black and white with no lines between items.

Everything in [6.3.1](../../releases/tag/v6.3.1) is included. Every file's checksum is in `release-assets/SHA256SUMS.txt`.

## Penqwin ERP 6.3.1

Pharmacy management software for India. An existing Penqwin ERP or SARK ERP install is upgraded in place and keeps its data.

### Windows

Works on Windows 10 and 11, 64-bit. No administrator rights needed; just run the installer.

| File | Size | SHA-256 |
|---|---|---|
| `Penqwin-ERP-Windows-6.3.1.exe` (the full installer) | 28.3 MB | `01ca493f40e3808d9da966b5bdbfc927d1f7464f2bff5046f0e03be9a960aedb` |
| `PenqwinERPSetup.exe` (a small downloader that fetches the newest version from this page) | 0.1 MB | `133072f5c3e8078678bdbbe0a73beaebb0c6bfedc4c083d004f4fcd640b3edb7` |

Neither installer is code-signed yet, so Windows SmartScreen may ask you to confirm before it runs. This release is for Windows only.

### New in 6.3.1

- **Activate online now works.** The activation screen connects to the Penqwin licence server (console.penqw.in): enter the activation key, the e-mail the licence was bought with and the drug licence number. Offline activation is still available.

Everything in [6.3.0](../../releases/tag/v6.3.0) is included. Every file's checksum is in `release-assets/SHA256SUMS.txt`.

## Penqwin ERP 6.3.0

Pharmacy management software for India. An existing Penqwin ERP or SARK ERP install is upgraded in place and keeps its data.

### Windows

Works on Windows 10 and 11, 64-bit. No administrator rights needed; just run the installer.

| File | Size | SHA-256 |
|---|---|---|
| `Penqwin-ERP-Windows-6.3.0.exe` (the full installer) | 28.3 MB | `f62d2edc84da47b7252df78d96a7a28ba2450cf61d6cb8b0ebe7157073ed7f56` |
| `PenqwinERPSetup.exe` (a small downloader that fetches the newest version from this page) | 0.1 MB | `133072f5c3e8078678bdbbe0a73beaebb0c6bfedc4c083d004f4fcd640b3edb7` |

Either one installs the same program. The full installer needs no internet while it runs. The downloader is tiny, installs without administrator rights, asks before every update, and opens the program in 5 seconds without updating if you do not answer. If Penqwin ERP was installed with the full installer, the downloader removes that older install after the new files are in place; your pharmacy data and licence are not touched.

`Penqwin-ERP-6.3.0-windows-x64.zip` and `latest-windows.json` are what the downloader reads. You do not need them. This release is for Windows only. The macOS and Linux files stay at [6.0.9](../../releases/tag/v6.0.9). Neither installer is code-signed yet, so Windows SmartScreen may ask you to confirm before it runs.

### New in 6.3.0

This release includes everything since 6.0.10. The version numbers in between were not released.

- **Edit a bill after it is posted.** Open a completed sales invoice or a posted purchase bill and choose Edit bill. The corrected bill replaces the old one under the same number, in one step; the old version stays in history and every edit needs a reason. A bill cannot be edited once it has an e-invoice IRN, falls in a closed year or a filed GST period, or has returns against it. A purchase also cannot be edited once its stock has been sold or moved, or if it has payments.
- A new first-run welcome screen, and the installer described above.
- New installs open in the top-bar layout, and the penguin assistant is off until you turn it on in Settings. Voice entry is a separate setting and is not affected. A computer that already chose a layout or turned the assistant on keeps its choice.
- Menus, pickers and pop-ups now stay inside the window instead of being cut off at the edge.
- Pressing Ctrl+Enter in a customer, doctor, supplier or product search that finds nothing opens the form to add a new one.
- A refreshed app icon, and a yellow glass style for notifications.

Every file's checksum is in `release-assets/SHA256SUMS.txt`.

## Penqwin ERP 6.0.10

Pharmacy management software for India. An existing Penqwin ERP or SARK ERP install is upgraded in place and keeps its data.

### Windows

Works on Windows 10 and 11, 64-bit. No administrator rights needed; just run the installer.

- `Penqwin-ERP-Windows-6.0.10.exe` (29.4 MB)
- SHA-256: `478c2ef0b96b7848d179bc007cd9a77c2fc79224581256b9be47f1532b257ae5`

This release is for Windows only. The macOS and Linux files stay at [6.0.9](../../releases/tag/v6.0.9). The Windows program in this release is built on the newer Wails 3 window shell: if printing to a receipt or label printer misbehaves, please tell hello@penqw.in.

### New in 6.0.10

- Penqwin ERP can now be installed silently for all users: `Penqwin-ERP-Windows-6.0.10.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SP- /ALLUSERS` (Program Files, listed in Windows' Installed apps for every account). Without `/ALLUSERS` it installs for the current user only, as before.
- The WhatsApp Business connection is shown as "Coming soon" until Meta's approval is complete. The WhatsApp buttons keep working as before: they open WhatsApp with the message written for you to send.
- New invoice designs, dispatch and LR details, a declaration and jurisdiction line, and image, Excel and CSV export of a bill.
- A print preview for every report: choose columns, paper and orientation, then print or save as PDF, Excel or CSV.
- Purchase orders, a stronger invoice import, and fewer buttons on busy screens.
- The dashboard sales chart has a legend and a 3-day average line.

Every file's checksum is in `release-assets/SHA256SUMS.txt`.

### New in 6.0.9

- Fixed a real, previously hard-to-notice bug: the "Sales, last 30 days" chart on the dashboard could draw its curve, its markers and its "today" dot at the wrong position the first time the program opened each day, correcting itself only once the screen was refreshed. The chart now waits for a real measurement of its own box before drawing anything in it.

### New in 6.0.8 (6.0.6 and 6.0.7 were not released on their own)

**The gateway, now the app's main screen**
- Opening the program (and finishing setup) now lands on the gateway: every module and screen reachable by a letter or two, no sidebar or menu bar in the way.
- A still-unactivated install is asked, before a single pharmacy-profile field, whether it already has a license key: activate first, or carry on free and activate later from Settings.
- The gateway shows the pharmacy's figures for the day, what needs attention, screens opened recently, and now the running program's own version number.

**Reports, tax and planning**
- A catalogue of around 55 reports, GST statements, a TDS/TCS register, and targets, budgets and assets.
- A medication sheet (dosage schedule) that can be handed to a patient or printed.

**Printing and the keyboard**
- One shared print engine behind every report and document: pages fill and continue properly, a report's own page setup (paper, margin, orientation) is remembered, and Alt+P prints whatever screen is open.
- Every screen can be worked without a mouse; a save always refreshes what is on screen.
- The first field of a screen is focused the moment it opens.

**Online UPI and WhatsApp**
- Collect UPI payments with a QR code on the bill through Razorpay or PhonePe, using your own gateway account.
- Send WhatsApp Business messages from the desktop program.

**Safer and clearer**
- No internal codes, ids or system keys are ever shown on a screen or a printout.
- A free, permanent plan (3 sales invoices, 3 purchase entries and 5 products a day) with no trial countdown; a one-time guided tour the first time the program is used.
- A number of real, previously hard-to-notice bugs fixed: warning and error banners that were rendering as invisible text in several places, a page-setup menu that could open off the bottom of a dialog, and a chart line that could vanish over a stretch of zero-sales days.

### New in 6.0.5

**Miscellaneous billing**
- Carry bags, delivery and other small charges come from a new master (Masters, Miscellaneous billing), each with its usual price and the income ledger its money is booked to.
- At the counter, add them in the calculation line (click Misc, or Alt+M): type, arrow to one, Enter. Change the quantity or the price for that bill. An item that is not in the master yet is created on the spot.
- They are added after tax and discount, carry no tax, and show on the bill, every printout and the PDF. A cancelled bill reverses them.

**A faster counter**
- Ctrl+A opens the settle window from anywhere on the counter, and Ctrl+A again settles the bill. Enter on an empty item line moves to the calculation line.
- A wider settle window with the mode on one key (C, U, D, K), a Cash received box that shows the change to return, and Enter to settle.
- A tabbed customer card (dues, credit, points, history, profile), the selected item and the substitute finder at the left of the calculation line, a closable shortcuts panel, and the arrow keys show the item name in the search box.
- After a sale you can save a copy of the bill as a PDF, a CSV or an Excel sheet.
- Long text that is cut off slides into view when you hover it.

**Import and suppliers**
- A much stronger import engine: any file, printed-bill CSVs, medicines created on the spot with the usual product form, and an import history that opens on request.
- Pay suppliers from the Suppliers page and the supplier profile, with the invoice numbers a payment settled, a payment summary to print and a supplier acknowledgement stamp.

### Also new since 6.0.0 (6.0.3 was not released on its own)

**Free trial, and activation**
- A copy with no licence runs free for 24 hours, with 5 sales and 5 purchase entries; the AI features are locked. Installing again does not give another trial. When it ends the program says so and shows how to reach us for an activation key; after activating you carry on where you left off, with your pharmacy details kept.
- Activation is by request file and licence file (online activation is switched off for now).

**Safer**
- A web page can no longer reach the program through the browser, updates are installed only if we signed them, the online UPI gateway secrets are stored sealed, and known weaknesses in the Go runtime and two libraries are fixed.

**Money in and out**
- A Transactions screen lists every movement of money (cash, bank, UPI and card) with who it was with, the bill, the bank account and the payment gateway. It can be printed.
- Interest on dues: a yearly rate and grace period for the shop, or a rate of its own (or none) for each customer. It is worked out on each unpaid bill and shown on statements, the ageing list and printouts. It is shown only; nothing is posted to your books.
- Outstanding bills can be printed for each customer and each supplier, and every screen with a table has a Print button.
- Collect UPI payments with a QR on the bill through Razorpay or PhonePe (with your own gateway account); each gateway can be linked to a bank account that the counter picks for you. Send messages with WhatsApp Business.

**Purchasing**
- Type a medicine on a purchase entry and pick it from the medicine directory to add it as a new product.
- A supplier bill number that is already entered offers to continue that bill. Items can be added to a bill that is already posted; the items already on it stay locked.
- Sales made before the supplier's bill is matched no longer distort margin until the bill is matched.

**Reports and accounts**
- A catalogue of reports, GST statements, a TDS and TCS register, targets, budgets and assets.
- A new page engine for printing: pages fill before they continue, and report page setup is remembered.

**Working faster**
- Every screen can be used from the keyboard. Rows and column headings can be reached with Tab, the arrow keys move between rows and between fields, F6 moves between the menu and the screen, typing a letter in a choice jumps to it, and lists scroll as you arrow through them.
- Alt shortcuts work while the cursor is in a field. Choosing from a dropdown moves on to the next field.
- A redesigned product form, with racks and shelves added right there. Windows no longer close when you click outside them.
- Whatever you save shows on screen at once: counts, lists, totals and recently added items.
- Screens fit smaller laptop windows better. Internal numbers and codes are no longer shown on screens or printouts.

### About Penqwin ERP

Point of sale, quotations, delivery challans and invoices; purchase orders, goods receipt and supplier payments; batch and expiry control; GST filing, GSTR-2B reconciliation and e-invoice; bank reconciliation, vouchers and financial reports; Schedule H1 and X registers. Records are stored on your own computer, with optional backup to Google Drive. The full list is in `docs/FEATURES.md` in this repository.

### Installing

Run `Penqwin-ERP-Windows-6.0.5.exe`; no administrator rights are needed. Verify the download with `certutil -hashfile Penqwin-ERP-Windows-6.0.5.exe SHA256`. More in `docs/INSTALL.md`.

The installer is not code-signed yet, so Windows SmartScreen may warn: choose More info, then Run anyway.

A licence is per computer: see [penqw.in](https://penqw.in) or write to hello@penqw.in.

