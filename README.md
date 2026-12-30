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
