# BTG Retail PoS (v1.0.0)

**BTG Retail PoS** by **Bearded Technical Group** is an offline-first retail and hospitality Point of Sale suite built around a pure Python standard-library backend (with Ed25519 `cryptography` licensing), Windows desktop Till & Kitchen Display apps, and Android/iPad tablet PWAs & APKs.

> See [FEATURES.md](FEATURES.md) for the complete categorized feature list and [promo/SALES_PITCH.md](promo/SALES_PITCH.md) for the product overview.

---

## Architecture

| Component | Runs on | Purpose |
|---|---|---|
| `backend/server.py` | Office PC | SQLite database, Back Office web UI (reports, products, stock, employees, settings, licensing, auto-updates), Till & Kitchen sync API |
| `till/till.py` | Each Windows Till | Touch sale screen, offline-first SQLite engine, ESC/POS receipt printer + cash drawer |
| `till/kitchen.py` | Kitchen PC | Live Kitchen Display System (KDS) ticket board with age timers, modifiers, chimes, and bump-to-complete |
| `tablet/www/` & APKs | Android / iPad | Offline-first JS till engine (parity-tested with Python till), camera barcode + visual label scanning, and tablet KDS |

---

## Screenshots

| Back Office Reports | Back Office Products | Back Office Settings |
| :---: | :---: | :---: |
| ![Back Office Reports](promo/03_backoffice_reports.png) | ![Back Office Products](promo/04_backoffice_products.png) | ![Back Office Settings](promo/10_backoffice_settings.png) |

| Windows Till Sale Screen | Nested Touch Menu | Kitchen Modifiers |
| :---: | :---: | :---: |
| ![Till Sale Screen](promo/13_till_main_sale.png) | ![Touch Menu](promo/14_till_touch_menu_nested.png) | ![Kitchen Modifiers](promo/20_till_kitchen_modifiers.png) |

| Tablet Camera & Label Training | Kitchen Display (Active) | Kitchen Display (Recent) |
| :---: | :---: | :---: |
| ![Tablet Camera Scan](promo/21_tablet_pos_camera_train.png) | ![Kitchen Active](promo/22_kitchen_display_active.png) | ![Kitchen Recent](promo/23_kitchen_display_recent.png) |

Additional screenshots in `promo/`:
`01_backoffice_setup.png`, `02_backoffice_login.png`, `05_backoffice_product_edit.png`, `06_backoffice_till_menu.png`, `07_backoffice_stock.png`, `08_backoffice_sales.png`, `09_backoffice_employees.png`, `11_till_pairing.png`, `12_till_login.png`, `15_till_quick_sale.png`, `16_till_discount_loyalty.png`, `17_till_cash_payment.png`, `18_till_daily_report.png`, `19_till_low_stock.png`.

---

## Try It Without Installing (Python 3.10+)

```bash
python backend/server.py          # then open http://127.0.0.1:8080 (license activation + first-run setup)
python till/till.py               # opens the Windows till window
python till/kitchen.py            # opens the Kitchen Display window
python tests/run_all.py           # runs all automated Python + Node.js tests
```

---

## Installing for Production (Windows)

1. **Build the installers:** On Windows with Python 3.10+, PyInstaller, `cryptography`, and Inno Setup 6 installed, run `installers\build.bat`.
   It produces the single-file master installer **`installers\Output\BTG-POS-Setup.exe`** (which bundles the Office PC Backend, Windows Till installer, Kitchen Display installer, Android APKs, and `HOW-TO-INSTALL-DEVICES.txt`) plus `latest.yml` and `web.config` for auto-updates.
2. **Office PC:** Run **`BTG-POS-Setup.exe`**. It installs **BTG Retail PoS Backend** (configured to start automatically at boot via Task Scheduler, with Windows Firewall rule for port `8080`), places all device installers & APKs in `Device Installers` (with a Desktop shortcut), and opens `http://127.0.0.1:8080` to activate your `btg-pos` license key and run first-time store setup.
   Give the Office PC a static IP address or DHCP reservation on your shop router.
3. **Pair devices:** In **Back Office → Settings → Tills → New pairing code** (valid 15 minutes, single use).
4. **Each Till / Kitchen / Tablet:** Run the bundled installer or APK from `Device Installers`, enter the Office PC's address (e.g. `192.168.1.10:8080`), the pairing code, and a device name. The device downloads logins, products, prices, touch menu, icons, branding, and tax rules automatically.

---

## Licensing (`btg-pos`)

* BTG Retail PoS uses cryptographic **Ed25519 + Hardware ID (HWID)** licensing (`backend/licensing.py`).
* On first launch, visit `http://127.0.0.1:8080/activate` (or **Back Office → Settings → License**) to enter your `btg-pos` license key.
* Licenses are verified offline using the embedded Ed25519 public key and refreshed periodically in the background; internet outages do not interrupt store operations.
* Administrators can view license status, machine slot count, or deactivate a PC directly from **Settings → License**.

---

## Automatic Software Updates

* **Feed URL:** `https://beardedtechnicalgroup.ca/downloads/POS/latest.yml`
* **How it works (`backend/auto_updater.py`):**
  * Pure Python standard library updater — checks **8 seconds after startup** (in packaged builds or when `BTG_POS_FORCE_AUTO_UPDATE=1`) and **every 4 hours** thereafter.
  * Automatically downloads newer releases in the background, verifies the **SHA-512** (base64) digest against `latest.yml`, and stages the verified installer in `%ProgramData%\BTG Retail PoS\Backend\updates`.
  * In **Back Office → Settings → Software Updates** (and via the top notification banner), administrators see the current version, live download progress, **Check for Updates**, and **Install & Restart**.
  * Clicking **Install & Restart** launches a hidden PowerShell helper that waits for `BTG-Retail-PoS-Backend.exe` to exit, runs the silent Inno Setup installer (`/SILENT /SUPPRESSMSGBOXES /CLOSEAPPLICATIONS /NORESTART /SP-`), and relaunches the backend automatically while tills continue selling offline.
* **Publishing an update to IIS:**
  1. Build `installers\Output\BTG-POS-Setup.exe`.
  2. Run `python installers\generate_update_manifest.py` to generate `BTG-POS-Setup-v<version>.exe`, `latest.yml`, and `web.config`.
  3. Run `powershell -ExecutionPolicy Bypass -File installers\deploy_update.ps1` to publish atomically to `\\192.168.1.65\inetpub\wwwroot\BTG\downloads\POS`.

---

## How It Behaves

* **Logins:** Codes are 2–8 digits, stored salted and hashed. Employee `01` is the Administrator. Admin adds employees as Manager (back office + till), Key Holder (till + daily report), Regular (till only), or custom roles. Admin/Manager can change products, prices, stock, and void sales; only Admin manages employees, tax categories, settings, licensing, updates, and tills.
* **Back office only on the Office PC** by default (`allow_remote_admin` in `config.json` is `false`). Tills and Kitchen displays connect over the shop LAN using their own device tokens.
* **Till idle logout:** Default 5 minutes, configurable separately for staff and for the admin account (`0` = never). Enforced by the till's local server as well as the screen.
* **Offline-first:** Every till keeps a full local copy. Sales are saved locally first with a unique ID and uploaded when the backend is reachable. Retries never double-count. Stock and prices refresh every 15 seconds when online.
* **Inventory:** Every change (sale, receive, damage, count, void) is logged with who and when.
* **Backups:** The backend creates a daily database copy (14 kept) in `C:\ProgramData\BTG Retail PoS\Backend\backups`.
* **In-place database upgrades:** Schema changes are applied via `MIGRATIONS` in `backend/server.py`; installing a newer version upgrades the existing database in place and data survives uninstall/reinstall.

---

## Core Operational Features

### Till Touch Menu
The bottom half of the till's left side is a touch browser: tap a group (e.g. *60ml Nic Salts*), then a sub-group (e.g. *Flavor Beast*), then the product (*Bomb Blue Razz*). Search / barcode scanning at the top works simultaneously.
* Set up nested groups in **Back Office → Till Menu** (or click *"Start from my product categories"*).
* Upload custom 128 px PNG icons per group or product; unpictured items get a coloured initials tile. Icons sync to every till for full offline display.
* After picking a product the touch menu stays in the current group for fast multi-item entry, and returns to home after checkout (with a **Home** button at top-right).

### Quick Sale
The **Quick sale** button adds a one-off unlisted line with an optional note and a **5% GST-inclusive** price. GST is backed out automatically (`price × 5/105`, rounded), tracked under *Quick Sale* in reports, and supports voids and discounts.

### Discounts & Loyalty Cards
Both discount modes reduce the price **before tax** (container deposits are never discounted):
* **Discount item (loyalty cards):** Applies to **one unit only** (splitting multi-unit lines automatically), with quick buttons for 1–4 cards (25% / 50% / 75% / 100%) or custom percentage. Scanning the same item again joins the undiscounted line.
* **Total discount:** Applies a percentage off the entire sale (does not stack with item discounts; enforced on both UI and server).

### Emailed Receipts
Press **Email receipt** on the till to email the last completed sale's receipt (plain text + fixed-width HTML) via the Office PC's configured SMTP account (**Back Office → Settings → Email**). SMTP credentials stay on the Office PC only, customer email addresses are never stored or logged, and each till is rate-limited to 30 emails/hour.

### Logo & Branding
In **Back Office → Settings → Logo & branding** (admin only), upload a custom logo (auto-shrunk to ≤1200 px PNG, optional white-background transparency), display it in the till's bottom-right panel and/or as a subtle full-screen watermark (2–40% strength), and toggle light-silhouette mode for dark till themes. Changes sync to tills within ~15 seconds and persist offline.

### Tablets (Android) & Camera Label Scanning
The till and kitchen display also run on Android and iPad tablets using an offline-first JavaScript engine (see `tablet/README.md`).
* **Camera Scan (📷):** Supports standard barcode scanning (`BarcodeDetector`) and offline visual label recognition (`label_sig`) for products without barcodes.
* **Train Label:** Administrators and Managers can train labels for existing products or create new products with captured labels directly from a tablet.
* **Network Receipt Printing:** Tablet receipts and daily reports print through the Office PC to a shop network ESC/POS printer (**Settings → Tablet tills**).

### Kitchen Display System (KDS) & Hospitality
* Food/kitchen items route automatically to the **Kitchen Display** (`BTG-Retail-PoS-Kitchen.exe` or tablet `kitchen.html`) with live age timers (green → amber → red), item modifiers, custom kitchen notes, audible chimes, and tap-to-bump completion.
* Hospitality mode adds open customer/table tabs and optional tip entry at checkout.

### Daily Report & Key Holder Role
Press **Daily report** on the till login screen (requires **Key Holder**, **Manager**, or **Administrator** PIN) to print and display the shift cash-out summary: total takings, discounts given, voided sales, and per-employee sales breakdown from the most recent business day rollover (default 4:00 AM, configurable in **Settings → Daily report**). Works whole-store online or till-only offline.

### Low Stock Monitor & Removed Tills
* **Low stock** (Managers & Administrators only) appears in the till top bar and lists out-of-stock and low-stock items (threshold set in **Settings → Low stock**, default 3), working offline as well as online.
* Removing a till in **Settings → Tills** immediately revokes its token while preserving past sales in reports.

### Database Export / Import & Factory Reset
In **Back Office → Settings → Database backup & restore** (admin only):
* Export or import selectable JSON sections (*Categories & tax*, *Products*, *Stock & log*, *Till menu*, *Icons & logo*, *Staff*, *Settings*, *Sales history*) with quick presets (*Everything*, *Catalogue & stock only*, *Staff only*).
* **Factory reset (Wipe database)** requires both the Administrator PIN and typing `WIPE DATABASE` to reset the store to first-run setup.

---

## Hardware

* **Barcode Scanner:** Any USB, Bluetooth, or 2.4 GHz HID keyboard-mode scanner.
* **Receipt Printer:** Any ESC/POS thermal printer installed in Windows (leave printer name blank for default) or network ESC/POS printer for tablets.
* **Cash Drawer:** Connected to the receipt printer's RJ11/RJ12 drawer kick port; opens automatically on cash sales and manager *No Sale*.
* **Note: As time goes on we will be looking to implement Ipad Connectivity as well. We just are not setup for Apple Development as of yet, but we will update as we go in the future.
