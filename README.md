# Store Catalog — Grocery & Essentials

A mobile-first grocery catalog storefront for a local shop, powered by a published Google Sheets CSV feed and Supabase Store Rewards, hosted on GitHub Pages. Customers can scan a counter QR code to browse products, check live prices, units, and stock status, search or scan barcodes, and view their live loyalty card without installing an app.

## Live Demo & Repository
- **Live Catalog:** https://johnshina07.github.io/grocery-catalog/
- **Repository:** `johnshina07/grocery-catalog` (`main` branch, GitHub Pages)
- **Local Workspace:** `C:\grocery-catalog`
- **Catalog Backend:** Published Google Sheets CSV (`Store Catalog`)
- **Rewards Backend:** Supabase JS v2 (Postgres RPCs + Supabase Auth for staff)

## Architecture & Features
- **Single-File Frontend:** `index.html` (HTML, CSS, vanilla JavaScript) with a compact sticky header, safe-area support, and responsive mobile-first grid.
- **4-Step Navigation:** **Product → Type → Brands → Detail** with clickable breadcrumbs and natural Back history (including returning directly to search results when an item is opened from search).
- **Full CSV Parser (`parseCSV`):** Reads the published Google Sheets CSV (`CSV_URL`) with support for quoted fields, commas inside quotes, escaped quotes, and multiline values.
- **Search & Category Filters:** Instant category chips and word-prefix search across name, brand, product group, type, category, keywords, barcode, and unit.
- **Barcode & QR Scanning (`html5-qrcode`):**
  - 1D barcode lookup via `handleScanMatch` (including Ponni Rice `8901765119964`) with graceful loading/retry handling if the scanner CDN is slow.
  - Category QR codes (`BEVERAGES`, `SPECIALS`) jump directly to matching categories.
  - `SC-REWARD:<qr_code>` QR codes open the customer card (or the shopkeeper console when scanned as staff / signed in); legacy `STORE-REWARDS` QR remains supported.
  - Hardware flashlight toggle (when supported by the device camera) and two-finger pinch-to-zoom with a live zoom indicator.
- **Live Store Rewards (Supabase):**
  - **Customer view:** Enter/save a card token (`localStorage` key `store-catalog-reward-card-v1`) or open `?card=SC-...`. Displays a real generated SVG QR encoding `SC-REWARD:<qr_code>`, live points balance, reward progress bar, free products list, and transaction history via RPC `get_rewards_by_qr(p_qr_code)`.
  - **Shopkeeper view:** Accessible via `?staff=1` or the `"Shopkeeper Login"` link in the Rewards modal. Uses Supabase Auth email/password sign-in, then lets staff scan any `SC-REWARD:<qr_code>` QR (or look up manually) to call `earn_points(p_qr_code, p_amount_inr)` or `redeem_reward(p_qr_code, p_reward_id)` with inline confirmation controls.
  - **Database access note:** `public.rewards` requires `GRANT SELECT` plus an RLS policy allowing reads so the free products list populates and displays `READY` states when customers have enough points.
- **Product Media & Stock:** Local thumbnails under `images/` with lazy loading, loading/empty placeholders, and `Image unavailable` fallback on error or missing files. Container cards (Products and Types) show name, image, and category-filtered counts without misleading stock dots; Level 2/3 display subtle context banners when listed brand rows are marked out of stock.

## Project Structure
- `index.html` — Storefront markup, styles, CSV parser, 4-step catalog browser, Supabase Store Rewards modal, and camera scanner logic.
- `images/` — Product and type photos referenced by exact filename in the catalog sheet.
- `README.md` — Project overview, storekeeper guide, and workflow notes.

## Storekeeper Google Sheet Guide

Keep the sheet formatted with **no merged cells** and these exact **11 columns in order**:

| product | type | brand | price | unit | stock | name | category | barcode | image | keywords |
|---|---|---|---|---|---|---|---|---|---|---|
| Rice | Ponni Rice | | | | | Ponni Rice | Grains & Rice | | ponni-rice.jpg | rice |
| Rice | Ponni Rice | Brand A | 65 | 1 kg | Yes | Ponni Rice - Brand A | Grains & Rice | 8901765119964 | brand-a.jpg | rice |

**Current sheet cleanup status:** All 900 rows (150 types, 750 brands) are populated with search keywords; Row 3 (`Ponni Rice - Brand A`) and Row 13 (`Idli Rice - Brand E`) spacing typos are fixed; duplicate barcode `8901765119964` was removed from the main Ponni Rice row; and sample image cells were cleared from Ponni Rice - Brand A, Idli Rice - Brand E, and Toor Dal - Brand E.

1. **Add a type:** Insert a row inside the matching product block. Fill `product`, `type`, `name`, `category`, and `keywords` (plus optional `image`, `price`, `unit`). Leave `brand` blank on this main row.
2. **Add a brand:** Insert a row directly below its type row. Repeat `product` and `type`, then fill `brand`, `name`, `price`, `unit`, `stock`, `category`, `barcode`, `image`, and `keywords` as applicable.
3. **Out of stock:** Set `stock` to `No` to show **Not available**. To remove a brand permanently, delete only its brand row. Remove a type row only when its brand rows are also removed.
4. **Photos:** Enter the exact filename located in `images/` (for example `ponni-rice.jpg`). Keep images lightweight for fast mobile loading.
5. **Check before publishing:** Keep `product` and `type` filled on every row, avoid trailing/double spaces in names, avoid duplicate barcodes across main and brand rows, and refresh the site after the published CSV updates.

## Workflow Notes
- **Local testing:** Serve over HTTP/HTTPS (e.g. VS Code Live Server) rather than `file://`, which triggers CORS restrictions when fetching the published CSV.
- **Static QR hygiene:** Encode the plain HTTPS catalog URL (`https://johnshina07.github.io/grocery-catalog/`) on printed counter signage so it never depends on redirects or expiring trials.
- **Core hooks to preserve:** Keep `CSV_URL`, `parseCSV`, `handleScanMatch`, barcode `8901765119964`, torch controls, pinch-to-zoom, 4-step `Product → Type → Brands → Detail` navigation, and the Supabase Rewards RPC/Auth wiring intact during UI tweaks.
- **Deploying:** Verify locally (`Ctrl+Shift+R`), check `git status` and `git diff --stat`, then commit and push to `main` so GitHub Pages updates the live site.
