# BTG Retail PoS — Feature List

A complete overview of every feature built into **BTG Retail PoS v1.0.0** by **Bearded Technical Group**.

---

## Back Office (Web UI on Office PC)

* **First-Run Store Setup & Industry Presets**
  * Guided initial setup for Administrator (Employee `01`) PIN and store profile.
  * Five ready-to-use tax and category presets: **Liquor Store**, **Vape Store**, **Bar / Pub**, **Restaurant**, and **General Retail**.
* **Real-Time Reporting & Analytics**
  * Summary cards for total takings, net revenue, GST/tax collected, container deposits, discounts given, voided sales, and gross profit.
  * Breakdowns by time period (hour, day, month), employee, payment type (cash, debit, credit, other), product category, and top-selling items.
* **Product & Catalogue Management**
  * Create, edit, search, and bulk-organize products with barcode (optional — auto-assigns `NL-...` for non-barcoded items), price, cost, category, tax rule, container deposit, reorder threshold, and 128 px product icons.
  * Multi-select products and batch-move them into Touch Menu groups.
  * Train visual product labels via camera capture or image upload directly from the product editor.
* **Visual Touch Menu Builder**
  * Unlimited nested folder/group hierarchy (e.g., *60ml Nic Salts* → *Brand* → *Product*).
  * One-click *"Start from my product categories"* generator.
  * Custom 128 px PNG icons per group or product, with automatic color-coded initials tiles when no image is set.
  * Unfiled products automatically appear under *Other* on tills.
* **Inventory & Audit Trail**
  * Receive stock shipments, record damages/write-offs, and perform stock count adjustments.
  * Complete timestamped inventory log recording every change (sale, receive, damage, count, void) along with who performed it.
* **Sales History & Voids**
  * Inspect individual receipts with line items, discounts, taxes, deposits, payment method, and staff member.
  * Void completed sales (Administrator & Manager only), automatically restoring stock and recording who voided the sale and when.
* **Employees & Granular Roles**
  * Built-in roles: **Administrator** (Employee `01`, full access), **Manager** (Back Office + Till management, voids, stock, low stock, label training, no-sale), **Key Holder** (Till + Daily Report cash-out), and **Regular Employee** (Till sales only), plus support for custom staff roles.
  * 2–8 digit hashed login PINs with brute-force lockout protection.
* **Store Settings, Branding & Security**
  * Upload custom store logo (auto-scaled to ≤1200 px PNG, optional white-background transparency removal), corner placement, full-screen watermark with configurable opacity (2–40%), and light-silhouette mode for dark till screens.
  * Configurable SMTP email settings (STARTTLS / SSL/TLS) stored securely on the backend only, with *Send test* button and per-till rate limiting (30 emails/hour).
  * Configurable till idle auto-logout (separate timers for staff and admin), business day rollover hour (default 4:00 AM), low-stock threshold (default 3), and local-only vs. remote back-office access (`allow_remote_admin`).
  * One-time 15-minute Till/Kitchen/Tablet pairing codes and instant till revocation.

---

## Windows Till (Front-End Register)

* **Offline-First Local Engine**
  * Maintains a complete local SQLite copy of products, prices, tax rules, touch menu, icons, branding, and staff logins.
  * Saves every sale locally with a unique UUID first, then syncs to the Office PC automatically with zero double-counting on retries.
  * Refreshes catalogue, prices, stock, and branding every 15 seconds while online, plus after each sale and login.
* **Fast Sale Entry**
  * Supports USB, Bluetooth, and 2.4 GHz HID barcode scanners alongside instant text search.
  * Nested Touch Menu browser that stays in the active group for rapid multi-item entry and returns to home after checkout (with a quick *Home* button).
* **Quick Sale (One-Off Items)**
  * Add unlisted items with an optional note and GST-inclusive price; automatically backs out 5% GST, tracks under *Quick Sale* in reports, and supports voids and discounts.
* **Flexible Discounts & Loyalty Cards**
  * **Item Discount:** Applies to a single unit (automatically splitting multi-unit lines), with quick loyalty-card buttons (1 card = 25%, 2 = 50%, 3 = 75%, 4 = 100%) or custom percentage, calculated pre-tax without discounting container deposits.
  * **Order (Total) Discount:** Percentage off the entire sale before tax; non-stackable with item discounts (enforced in both UI and server engine).
* **Payments, Age Verification & Hardware**
  * Cash (with change calculation), Debit, Credit, and Other payment tenders.
  * Category-driven age verification prompts and automatic container deposit lines.
  * ESC/POS thermal receipt printing on any Windows printer and automatic cash drawer kick on cash sales or manager *No Sale*.
  * One-tap **Email Receipt** sends plain-text + formatted HTML receipts through the Office PC without storing customer email addresses.
  * Configurable auto-advance (*Next customer*) countdown after sale completion.
* **Manager & Key Holder Tools on the Till**
  * **Daily Report (Cash-Out):** Available on the login screen for Key Holders, Managers, and Administrators; prints and displays takings, discounts, voids, and per-employee sales for the business day window (works whole-store online, or till-only offline).
  * **Low Stock Monitor:** Manager/Admin top-bar button listing out-of-stock and low-stock items offline or online.
* **Hospitality Mode (Bars & Restaurants)**
  * Open and manage customer/table tabs, attach kitchen modifiers and custom notes to items, send tickets to the Kitchen Display, and record optional tips at checkout.

---

## Kitchen Display System (KDS)

* **Standalone Windows App & Browser/Tablet View**
  * Dedicated `BTG-Retail-PoS-Kitchen.exe` Windows desktop app and Android/tablet web view (`kitchen.html`).
  * Pairs cleanly to the Office PC backend using standard pairing codes.
* **Live Ticket Board**
  * Real-time incoming kitchen tickets routed automatically by category/kitchen station.
  * Color-coded ticket age timers (green → amber → red) so staff spot delays immediately.
  * Displays item quantities, kitchen modifiers (e.g., *Loaded*, *Extra cheese*, *Sauce on side*), and custom notes.
  * Audible chime notifications for new orders.
  * One-tap/click bump-to-complete with a **Recent / Completed** tab for recall and review.

---

## Tablet & Android / iPad PWA

* **Full JavaScript Parity Engine**
  * Runs the same touch UI and an offline-first JavaScript till engine verified by automated parity tests against the Python till.
  * Works as an installable PWA in Safari (iPad) or Chrome, plus bundled native Android APKs (`BTG-Retail-PoS-Till.apk` and `BTG-Retail-PoS-Kitchen.apk`).
* **Camera Barcode & Visual Label Scanning**
  * Built-in **Camera Scan** button right next to the barcode box.
  * Detects standard barcodes via `BarcodeDetector` and simultaneously matches non-barcoded products offline using 256-hex lighting-normalized visual label signatures (`label_sig`).
  * Managers and Administrators can tap **Train label** directly on a tablet to train an existing product or create a brand-new product with its captured label photo and icon.
* **Network Receipt Printing**
  * Routes tablet receipts and daily reports through the Office PC to a shop network ESC/POS receipt printer.

---

## Offline Resilience, Backup & Recovery

* **Automatic Daily Backups:** Office PC automatically saves a daily SQLite backup (14 days retained) in `C:\ProgramData\BTG Retail PoS\Backend\backups`.
* **Selectable JSON Export & Import:** Export or restore specific sections (*Categories & tax*, *Products*, *Stock & log*, *Till menu*, *Icons & logo*, *Staff*, *Settings*, *Sales history*) with one-click presets (*Everything*, *Catalogue & stock only*, *Staff only*).
* **Double-Secured Factory Reset:** Wipe and reset to first-run setup requires both the Administrator PIN and typing `WIPE DATABASE`.
* **In-Place Database Migrations:** Schema upgrades run automatically on startup; store data survives uninstall and reinstall.

---

## Licensing (`btg-pos`)

* **Cryptographic Ed25519 + Hardware ID (HWID) Licensing**
  * Offline-verifiable Ed25519 signed license payloads bound to the Office PC hardware fingerprint.
  * One-time permanent license model with self-service activation and deactivation in **Back Office → Settings → License** (and `/activate` on first run).
  * Background license refresh with graceful offline tolerance so internet outages never halt store operations.

---

## Automatic Software Updates

* **BTG IIS Generic `latest.yml` Auto-Updater**
  * Pure Python standard library updater polling `https://beardedtechnicalgroup.ca/downloads/POS/latest.yml`.
  * Checks 8 seconds after startup (in packaged builds or when `BTG_POS_FORCE_AUTO_UPDATE=1`) and every 4 hours thereafter.
  * Downloads newer releases in the background with live progress percentage and verifies **SHA-512** (base64) integrity before staging in `%ProgramData%\BTG Retail PoS\Backend\updates`.
  * **Back Office UI Controls:** Displays installed version, live update status banner, download progress bar, **Check for Updates**, and one-click **Install & Restart** (via a hidden PowerShell helper running the silent Inno Setup installer and relaunching the backend while tills keep selling offline).
  * **Release Tooling:** Includes `installers/generate_update_manifest.py`, `installers/iis-updates.web.config`, and `installers/deploy_update.ps1` for atomic IIS deployment.
