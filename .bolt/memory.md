# Project memory

## Product intent & audience

- Curated product catalog/affiliate site showcasing home decor and lifestyle items (e.g., "Brass Finish Martini Table", "Ikebana Pebble Vase", "Damask-embossed Dinnerware Set").
- Each product links to Amazon via affiliate links (usual tag `maisonpacem05-20`).
- Audience: shoppers browsing curated home/decor pieces.

## Brand personality & voice

## Visual design & UX direction

- Stack: Vite + React, JSX, Tailwind CSS, shadcn/ui, Lucide React icons.
- Product cards: image, description, "Amazon Link" button; Amazon links open in a new tab.
- Catalog supports sorting: "Most Recent" (default, newest first) and "Oldest".
- Catalog now has 90 entries; products are numbered sequentially and new ones append to the end.
- Image display cells are roughly 200–450 px wide; the first ~8 products are above the fold on open.
- Strict visual-preservation expectation: image optimization must not alter design, layout, framing, or functionality.

## Decisions, constraints & rationale

- Image performance overhaul completed:
  - All product images converted to WebP; catalog weight dropped from ~55 MB to ~5.3 MB (~10×) with no visible quality change.
  - Original PNG/JPG files kept in `public/` untouched as backups; visitors never download them (deletion offered to user, not confirmed).
  - First ~8 visible products preloaded and prioritized (`fetchpriority`, page-level preloads); below-the-fold lazy-loads.
  - All images have declared dimensions to prevent layout shift; caching policy added for returning visitors.
  - Previous 30-image preloads pointed at oldest products (mismatch with newest-first display) — removed/replaced.
- New products should use the optimized WebP format in `public/` with descriptive kebab-case filenames, matching the rest of the catalog.
- Product 90 ("Damask-embossed Dinnerware Set, 16 pcs") added with image `dainty-dinnerware` and the user-supplied Amazon URL (tag `maisonpacem05-20`); change kept isolated per convention.
- Preserve full Amazon URLs exactly as provided (tracking params intact).
- When adding a product, keep the change isolated; do not touch unrelated files.
- Product 89 links to amazon.ca with tag `maisonpacem0e-20` (differs from usual tag; user was flagged to verify).
- Fixed during audit: `vintage-mirror.jpg` was a 0-byte broken file; restored from an existing duplicate.
- Use existing packages only; typecheck errors exist in an unused demo file (pre-existing, unrelated).

## Open questions & assumptions

- Assuming all products share one data shape (description, image path, Amazon URL, position); canonical product list location should be confirmed before structural edits.
- Unknown whether products are added via admin tooling or source edits only.
- Unresolved: whether the `maisonpacem0e-20` tag / amazon.ca links (product 89) are intentional or a typo.
- Unresolved: whether to delete the original PNG/JPG backups from `public/` now that WebP versions are served.
- New products added after the WebP conversion may need the same conversion/sizing treatment to stay consistent (product 90 appears to already follow it, worth verifying dimensions/preload list covers the new first-item ordering).