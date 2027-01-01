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

## Updates — 2026-12-31: Catalog sheet cleanup

- Organized the Store Catalog sheet into product blocks with types and brands.
- Applied alternating block shading, thick borders, bold labels, faded repeats, frozen headers and a stock dropdown.
- Removed three duplicate conditional formatting rules. Four rules remain.
- Verified 900 rows (150 types and 750 brands), the requested column order and zero merged cells. Values matched the backup after accounting for numeric barcode notation.
- The local HTML supports the new headers and retains the published CSV URL. The live site displayed products, but direct CSV access was blocked during verification.

## Catalog navigation and sheet guide

The intended navigation is **Product → Type → Brands → Detail**. Check the live site after deploying the current `index.html`, as the live homepage still displayed brand rows.

Keep these columns in order, without merged cells.

| product | type | brand | price | unit | stock | name | category | barcode | image | keywords |
|---|---|---|---|---|---|---|---|---|---|---|
| Rice | Ponni Rice | | | | | Ponni Rice | Grains & Rice | | ponni-rice.jpg | rice |
| Rice | Ponni Rice | Brand A | 65 | 1 kg | Yes | Ponni Rice - Brand A | Grains & Rice | | brand-a.jpg | rice |

### Storekeeper guide

1. **Add a type:** Insert a row within the relevant product block. Fill `product`, `type`, `name` and `category`. Leave `brand` blank on this main row.
2. **Add a brand:** Insert a row directly below its type. Repeat `product` and `type`, then fill the brand, name, price, unit, stock, category, barcode and image as applicable.
3. **Out of stock:** Set `stock` to `No` to show **Not available**. To remove a brand permanently, delete only its brand row. Remove a type only when its associated brand rows are also removed.
4. **Photos:** Use the exact filename in `images/`. A type may use an AI illustration while each brand uses its own real photo.
5. **Check:** Keep product and type filled on every row. Refresh the website after the published CSV updates.
