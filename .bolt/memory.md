# Project memory

## Product intent & audience

- Curated product catalog/affiliate site showcasing home decor and lifestyle items (e.g., "Brass Finish Martini Table", "Ikebana Pebble Vase").
- Each product links to Amazon via affiliate links (usual tag `maisonpacem05-20`).
- Audience: shoppers browsing curated home/decor pieces.

## Brand personality & voice

## Visual design & UX direction

- Stack: Vite + React, JSX, Tailwind CSS, shadcn/ui, Lucide React icons.
- Product cards: image, description, "Amazon Link" button; Amazon links open in a new tab.
- Catalog supports sorting: "Most Recent" (default, newest first) and "Oldest".
- Catalog contains ~89–90 entries; products are numbered sequentially and new ones append to the end.
- Image display cells are roughly 200–450 px wide; the first ~8 products are above the fold on open.
- Strict visual-preservation expectation: image optimization must not alter design, layout, framing, or functionality.

## Decisions, constraints & rationale

- Image performance overhaul completed (diagnose-first, then fix):
  - All product images converted to WebP; catalog weight dropped from ~55 MB to ~5.3 MB (~10×) with no visible quality change.
  - Original PNG/JPG files kept in `public/` untouched as backups; visitors never download them (deletion offered to user, not confirmed).
  - First ~8 visible products are preloaded and prioritized (`fetchpriority`, page-level preloads); everything below the fold lazy-loads.
  - All images have declared dimensions to prevent layout shift.
  - Added caching policy so returning visitors load images from browser cache.
  - Previous 30-image preloads pointed at the *oldest* products while the page shows newest first — removed/replaced as mismatched.
- Images live in `public/` with descriptive kebab-case filenames.
- Preserve full Amazon URLs exactly as provided (tracking params intact).
- When adding a product, keep the change isolated; do not touch unrelated files.
- Product 89: "Brass Finish Martini Table" links to amazon.ca with tag `maisonpacem0e-20` (differs from usual tag; user was flagged to verify).
- Fixed during audit: `vintage-mirror.jpg` was a 0-byte broken file; restored from an existing duplicate ("vintage-mirror copy.jpg").
- Use existing packages only; typecheck errors exist in an unused demo file (pre-existing, unrelated).

## Open questions & assumptions

- Assuming all products share one data shape (description, image path, Amazon URL, position); canonical product list location should be confirmed before structural edits.
- Unknown whether products are added via admin tooling or source edits only.
- Unresolved: whether the `maisonpacem0e-20` tag / amazon.ca links are intentional or a typo; awaiting user confirmation.
- Unresolved: whether to delete the original PNG/JPG backups from `public/` now that WebP versions are served.
- New products added after the WebP conversion may need the same conversion/sizing treatment to stay consistent.