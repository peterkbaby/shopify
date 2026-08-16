# Purelane Shopify Build Notes

## Scope Completed

- Converted the required prototype areas into five Dawn-compatible OS 2.0 sections:
  - `sections/purelane-hero.liquid`
  - `sections/purelane-reviews.liquid`
  - `sections/purelane-combos.liquid`
  - `sections/purelane-bundles.liquid`
  - `sections/purelane-shop.liquid`
- Preserved the prototype CSS/JS in `assets/purelane-homepage.css` and `assets/purelane-homepage.js`.
- Added reusable snippets for assets, icons, product artwork, and product cards.
- Added `templates/index.json` to assemble the homepage in the assignment order.

## Production Changes Made

- Repeated product cards are rendered through `snippets/purelane-product-card.liquid`.
- The shop grid uses a selected Shopify collection and real product prices/availability.
- Product cards handle missing images with the prototype CSS artwork fallback.
- Sold-out products render a disabled `Sold out` button instead of a live add-to-cart form.
- Reviews, combo cards, bundle tiers, hero copy, CTA labels, and pricing labels are merchant-editable in the theme editor.
- The marquee and hero/product animations retain reduced-motion handling from the prototype.
- Asset loading is guarded so the shared JavaScript is only injected once even when all five sections are present.

## Store Setup

- Start from a clean Dawn theme.
- Add at least eight Purelane-style products to the selected collection.
- Include one sold-out product, one product with no image, and one product with a long title to verify the edge cases requested in the assignment.
- Set INR as the store currency for the prototype prices to match the source design.

## Metafields

No metafields are required for this implementation. Review counts, badges, and fallback art are editable per section block. If this were extended, I would move review rating/count and product art class to product metafields so the same data can follow products across templates.

## With More Time

- Scope the extracted prototype CSS more aggressively to avoid class-name collisions with Dawn internals.
- Replace the CSS-only product art with uploaded Shopify media if the brand has final packshots.
- Build a bundle picker that creates the exact multi-product cart state promised by the combo CTAs.
- Add Shopify Theme Check and visual regression screenshots at 375px, 768px, 1024px, and desktop widths.
