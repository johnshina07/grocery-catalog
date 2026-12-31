# Store Catalog (QR Grocery Catalog)

A mobile-friendly, searchable grocery catalog for a local shop, powered by a published Google Sheet (CSV) and hosted on GitHub Pages. Customers scan a single static QR code at the counter to check live prices, units, categories, and stock availability without installing an app.

## Live Demo
- **Catalog:** https://johnshina07.github.io/grocery-catalog/
- **Backend:** Published Google Sheets CSV (`Store Catalog`)

## Architecture & Tech Stack
- **Frontend:** Single-file `index.html` (HTML, CSS, vanilla JavaScript) with sticky search, category filter chips, and out-of-stock styling.
- **Data Layer:** Decoupled Google Sheets CSV feed fetched client-side and parsed into item cards.
- **Hosting:** GitHub Pages with HTTPS enforcement.
- **Distribution:** Static QR code generated with QRCode Monkey for counter printing/lamination.

## How Store Updates Work
1. Update item names, categories, prices, units, `stock`, or `keywords` in the **Store Catalog** Google Sheet.
2. Keep the sheet published to web as CSV.
3. Refresh the catalog page on mobile to view the updated items.

## Key Engineering Lessons
- **Local `file://` vs. HTTP/HTTPS:** Opening `index.html` directly via `file://` triggers browser CORS restrictions (`origin: null`) on external CSV fetches; testing with VS Code Live Server and deploying to GitHub Pages resolved this.
- **Static QR hygiene:** Encoding a plain, unbracketed HTTPS URL in a static QR code avoids trial expiration or redirect failures.

## v1.1 (Images & Card Alignment)
- Added a local `images/` folder for compressed product thumbnails (under 40 KB) with lazy loading and `onerror` fallback hiding.
- Added an `image` column (`G1`) in the **Store Catalog** Google Sheet mapped to `./images/<filename>`.
- Updated `.card` to flex-column and `.price` to `margin-top: auto` for uniform card heights and bottom-aligned prices.

# Store Catalog

A lightweight grocery catalog web app backed by a Google Sheets CSV feed, hosted on GitHub Pages, with barcode and category QR scanning.

**Live Demo:** https://johnshina07.github.io/grocery-catalog/

## How It Works
- **Data layer:** A Google Sheet (`Store Catalog`) published as CSV (`CSV_URL`) and parsed in `index.html` into cards and category chips.
- **Scanning (`html5-qrcode`):**
  - 1D barcodes match against each item's `barcode` column and filter to that product.
  - Plain-text QR codes (`BEVERAGES`, `SPECIALS`) switch the active category filter.
- **Controls:** Search input, **Scan** (rear camera on mobile), **Clear** (resets search and category to `All`), and an automatic **Flashlight** toggle when the device supports torch.

## Current Limitations
- Basic CSV row splitting assumes no unquoted commas inside cells.
- Public read-only sheet data (suitable for catalogs, not private records).

# Store Catalog — Grocery & Essentials

A mobile-friendly storefront for a local grocery shop, deployed on GitHub Pages with a Google Sheets CSV backend, category filters, image assets, and camera barcode/QR scanning.

## Live Demo & Repository
- **Repository:** `johnshina07/grocery-catalog`
- **Branch:** `main` (GitHub Pages)
- **Local Workspace:** `C:\grocery-catalog`

## Features
- **CSV-Driven Catalog:** Loads product data from a published Google Sheets CSV (`CSV_URL` / `parseCSV`), keeping prices comma-free and currency-symbol-free for safe parsing.
- **Category & Search Filtering:** Browse items by category or search directly in the catalog.
- **Camera Barcode / QR Scanning:** Built with `html5-qrcode` (`handleScanMatch`), including lookup support for Ponni Rice (`8901765119964`).
- **Product Media:** Local images under `images/` with fallback handling when an image is missing.

## Project Structure
- `index.html` — Main storefront markup, styles, and client-side CSV/scanner logic.
- `images/` — Product photos referenced by the catalog sheet.
- `README.md` — Project overview and update notes.

## Updates — 2026-12-31
- Synced `main` with `origin/main` (`0 ↓ 0 ↑`) so GitHub Pages reflects the latest committed build.
- Audited `index.html` layout rules (`.card-media`, `.card-foot`, `.price`) and reviewed the `css(vendorPrefix)` lint warning on `-webkit-line-clamp: 2` (line 320).
- Removed the Kilo Code VS Code extension after free-model picker issues while keeping all local repository files and Git history intact.

## Workflow Notes
- Edit `index.html` and manage `images/` in VS Code, verify in the browser (`Ctrl+Shift+R`), then commit and push to `main`.
- Keep `CSV_URL`, `parseCSV`, `handleScanMatch`, barcode `8901765119964`, torch controls, and pinch-to-zoom working during CSS/UI tweaks.

## Clickable product groups

Tap a catalog card to open its detail view and see the related items in a list.
Existing rows keep their names as groups until a `product_group` is supplied.

To add brands in the Store Catalog sheet, keep the existing columns and add
two optional headers, `product_group` and `brand`. Use one row per brand
and pack size. Rows in the same category with the same product group appear
together. Example values below are illustrative.

| name | category | price | unit | stock | image | product_group | brand |
|---|---|---:|---|---|---|---|---|
| Colgate Toothpaste | Personal Care | 90 | 150 g | Yes | colgate-toothpaste.jpg | Toothpaste | Colgate |
| Pepsodent Toothpaste | Personal Care | 80 | 150 g | Yes | pepsodent-toothpaste.jpg | Toothpaste | Pepsodent |
| Closeup Toothpaste | Personal Care | 85 | 150 g | No | closeup-toothpaste.jpg | Toothpaste | Closeup |

Keep `keywords` and `barcode` if used. Give each pack its own barcode and
photo in `images/`. For Ponni Rice, use `Ponni Rice` as the group on each
brand row and on the existing row if its name differs. Refresh after the
published CSV updates.

Only items actually entered in the sheet appear in the detail view. Rows marked
out of stock show **Not available**.
