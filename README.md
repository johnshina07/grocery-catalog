# Store Catalog — Grocery & Essentials

A mobile-first grocery catalog storefront for a local shop, powered by a published Google Sheets CSV feed and hosted on GitHub Pages. Customers can scan a single counter QR code to browse products, check live prices, units, and stock availability, search or scan barcodes, and preview the Store Rewards loyalty card without installing an app.

## Live Demo & Repository
- **Live Catalog:** https://johnshina07.github.io/grocery-catalog/
- **Repository:** `johnshina07/grocery-catalog` (`main` branch, GitHub Pages)
- **Local Workspace:** `C:\grocery-catalog`
- **Backend:** Published Google Sheets CSV (`Store Catalog`)

## Architecture & Features
- **Single-File Frontend:** `index.html` (HTML, CSS, vanilla JavaScript) with a sticky compact header, safe-area support, and responsive mobile-first grid.
- **4-Step Navigation:** Drills down cleanly through **Product → Type → Brands → Detail** with breadcrumb navigation and natural Back button history (including returning directly to search results when an item is opened from search).
- **Full CSV Parser (`parseCSV`):** Reads the published Google Sheets CSV (`CSV_URL`) with support for quoted fields, commas inside quotes, escaped quotes, and multiline values.
- **Search & Category Filters:** Instant category chips and word-prefix search across name, brand, product group, type, category, keywords, barcode, and unit.
- **Barcode & QR Scanning (`html5-qrcode`):**
  - 1D barcode lookup via `handleScanMatch` (including Ponni Rice `8901765119964`) with graceful loading/retry handling if the scanner CDN is slow.
  - Category QR codes (`BEVERAGES`, `SPECIALS`) jump directly to matching categories.
  - `STORE-REWARDS` QR opens the Store Rewards loyalty card modal.
  - Hardware flashlight toggle (when supported by the device camera) and two-finger pinch-to-zoom with a live zoom indicator.
- **Store Rewards (Demo):** Compact Rewards pill in the sticky header opening a customer loyalty card dialog with QR code, earning rule (`1 point per ₹10 spent`), progress bars, free product list, shopkeeper purchase entry, and in-dialog confirm/cancel controls for redeeming and resetting points. Demo points are stored locally in `localStorage` (`store-catalog-rewards-demo-v1`).
- **Product Media:** Local compressed thumbnails under `images/` with lazy loading, clean empty/loading placeholders, and `Image unavailable` fallback on error or missing files.
- **Stock & Out-of-Stock Handling:** Container cards (Products and Types) show name, image, and item counts without misleading stock dots. Brand and detail views show clear stock status, and Level 2/3 show subtle context banners when listed brand rows are marked out of stock while keeping all brands browseable.

## Project Structure
- `index.html` — Storefront markup, styles, CSV parser, 4-step catalog browser, Store Rewards dialog, and camera scanner logic.
- `images/` — Product and type photos referenced by exact filename in the catalog sheet.
- `README.md` — Project overview, storekeeper guide, and workflow notes.

## Storekeeper Google Sheet Guide

Keep the sheet formatted with **no merged cells** and these exact **11 columns in order**:

| product | type | brand | price | unit | stock | name | category | barcode | image | keywords |
|---|---|---|---|---|---|---|---|---|---|---|
| Rice | Ponni Rice | | | | | Ponni Rice | Grains & Rice | | ponni-rice.jpg | rice |
| Rice | Ponni Rice | Brand A | 65 | 1 kg | Yes | Ponni Rice - Brand A | Grains & Rice | 8901765119964 | brand-a.jpg | rice |

1. **Add a type:** Insert a row inside the matching product block. Fill `product`, `type`, `name`, and `category` (plus optional `image`, `price`, `unit`, `keywords` for type reference context). Leave `brand` blank on this main row.
2. **Add a brand:** Insert a row directly below its type row. Repeat `product` and `type`, then fill `brand`, `name`, `price`, `unit`, `stock`, `category`, `barcode`, and `image` as applicable.
3. **Out of stock:** Set `stock` to `No` to show **Not available**. To remove a brand permanently, delete only its brand row. Remove a type row only when its brand rows are also removed.
4. **Photos:** Enter the exact filename located in `images/` (for example `ponni-rice.jpg`). Keep images lightweight for fast mobile loading.
5. **Check before publishing:** Keep `product` and `type` filled on every row, avoid trailing/double spaces in names, avoid duplicate barcodes on both main and brand rows unless intentional, and refresh the website after the published CSV updates.

## Workflow Notes
- **Local testing:** Always open the app over HTTP/HTTPS (e.g. VS Code Live Server or a local dev server) rather than `file://`, which triggers browser CORS restrictions when fetching the published CSV.
- **Static QR hygiene:** Encode the plain HTTPS catalog URL (`https://johnshina07.github.io/grocery-catalog/`) in the printed counter QR code so it never depends on redirects or expiring trials.
- **Core hooks to preserve:** When updating styles or layout in `index.html`, keep `CSV_URL`, `parseCSV`, `handleScanMatch`, barcode `8901765119964`, `STORE-REWARDS` QR trigger, torch controls, pinch-to-zoom, and the 4-step `Product → Type → Brands → Detail` navigation working.
- **Deploying:** Edit files locally, test in the browser (`Ctrl+Shift+R`), verify `git status` and `git diff`, then commit and push to `main` so GitHub Pages updates the live site.
