# Styleverse — online shop

## What this is

A single-file static storefront for a small Indian women's ethnic wear brand
(kurta sets, suits, kurtis, sarees, dresses, bottoms). Run by one person with
no coding background. Marketed through Instagram, so nearly all traffic is
mobile.

There is no backend, no database, and no payment gateway. Orders are placed
through WhatsApp: the customer fills a bag, taps "Order on WhatsApp", and the
site opens WhatsApp with the whole order pre-typed. The owner confirms stock
and collects payment by UPI or cash on delivery.

## Files

- `styleverse-shop.html` — the entire site, and the canonical source file.
  Edit this one.
- `index.html` — an exact copy of `styleverse-shop.html`, regenerated before
  every deploy. GitHub Pages serves whatever is at the repo root named
  `index.html`, so this copy exists purely for that; never edit it directly.
- `CLAUDE.md` — this file.
- `logo.png` — the owner's original logo photo, used to regenerate
  `BRAND_MONOGRAM`/`BRAND_WORDMARK` if the logo ever changes.

## Deployment

Live at **https://prjctscp.github.io/styleversebyvibha/** (GitHub Pages,
repo `prjctscp/styleversebyvibha`, served from the `main` branch root).

To publish an edit: `cp styleverse-shop.html index.html`, then
`git add -A && git commit -m "..." && git push`. GitHub Pages rebuilds
automatically within about a minute of a push — no separate deploy command.

There is also a frozen Netlify site at `styleversebyvibha.netlify.app`,
un-updated since 2026-08-02 — the `StyleVerseByVibha` Netlify team ran out
of its billing-cycle deploy credits (production deploys blocked, but the
site keeps serving its last successful deploy). Moved to GitHub Pages
rather than pay/wait, since GitHub Pages has no such deploy-credit
metering. Point a custom domain at GitHub Pages (not Netlify) once one is
bought, unless the Netlify billing situation changes and Chandan prefers
switching back.

## How it's organised

All editable content lives in a single `SHOP` object in the first `<script>`
tag, marked off by a comment banner. The owner edits only that block. Nothing
below it should need touching for routine content changes.

`SHOP` holds: brand name, WhatsApp number, phone, address, UPI ID, Instagram
URL, email, offer bar text, shipping rules, hero copy, size guide, the `products` array,
and the trust badges.

Each product: `sku, name, cat, price, mrp, fabric, includes, sizes[],
stock, image, desc`. Categories and filter pills are derived from the
products array, so adding a new `cat` value creates a new filter
automatically. Discount badges are calculated from `price` vs `mrp` — never
hardcode a percentage.

## Design

Do not restyle without being asked. The visual identity is deliberate — as of
2026-08, the palette is "Zari Noir" (one of four black-theme directions
designed and picked by the owner, who first tried "Maroon Ember" then asked
for true black instead; the old cream theme is retired), with the "Handloom
Weave" typography/ornament direction layered on top (one of ten such
directions compared — see the git history / session notes for the other
nine, e.g. Art Deco Sunburst, Bridal Velvet — before picking this one).
Colors did not change when Handloom Weave was applied — only the display
font, the signature divider, and card corners did:

- Background `#000000` (exact black, color-picked from `logo.png`), cards
  `#161410`, photo placeholders `#1E1B15`, ink `#F3ECDD`, muted `#9C9184`
- Gold `#E3B470` (hover `#B69050`) — color-picked from `logo.png`'s brighter
  highlight streak. An earlier pick, `#C89470` (the logo's mid-tone
  average), was technically also "from the photo" but read as muddy
  terracotta/mustard once used as a large flat button fill rather than thin
  gradient text — flat UI fills need the logo's lighter/more saturated
  highlight tone to read as gold, not its average. The header logo image
  itself stays a literal, unenhanced extraction of `logo.png` (see
  `BRAND_MONOGRAM`/`BRAND_WORDMARK` in the second `<script>` block) — only
  the UI accent token moved off the strict pixel-average.
  Gold is the one primary-action color: buttons, selected pills/sizes,
  kungri strip, eyebrow labels, footer headings. Text drawn on a gold fill
  uses `--paper` (the dark bg color) for contrast.
- Ember `#D65B3D` — discount badges (black text, not white — see below) and
  sale price text. Adjusted lighter from an earlier `#C1492E` after a
  `ui-ux-pro-max` skill audit found the darker shade failed WCAG AA
  (4.5:1) as text on the black/card backgrounds. Badge text was switched
  from white to `--paper` (black) at the same time, since white-on-ember
  only works at the darker shade — the two uses pull in opposite
  directions, so don't "fix" one without checking the other's contrast.
- WhatsApp green `#1A7A4C` — darkened from `#25A366` in the same audit
  (white button text was below AA at the lighter shade). Still fixed
  regardless of theme; customers recognize it as the order button, so it
  never follows the palette otherwise.
- Logo lockup (header) is split into two embedded PNGs with the black
  background removed — `BRAND_MONOGRAM` (the "SV" mark) and `BRAND_WORDMARK`
  ("Styleverse by Vibha") — baked in as base64 data URIs so the file stays
  self-contained. Regenerate from `logo.png` if the logo ever changes.
- Display face: Cormorant Garamond (weight 500) — replaced Marcellus when
  Handloom Weave was implemented. Body face: DM Sans, unchanged.
- Signature element: the `.strip` divider is now a woven crosshatch (two
  diagonal `repeating-linear-gradient`s in `--gold` at 75% opacity),
  standing in for the original kungri triangle-hem border (still described
  in commit history/CLAUDE.md history if it's ever reverted). It is the one
  decorative flourish. Don't add more.
- Product cards (`.card`) have `border-radius:8px` and `overflow:hidden` —
  the rounded-corner "handloom" card treatment. Keep `overflow:hidden` if
  this ever changes again, so badges/photos stay clipped to the shape.

## Rules

- Keep it a single self-contained file. No build step, no framework, no npm.
- Mobile first. Test at 380px before anything else.
- Never use HTML `<form>` tags — buttons and JS handlers only.
- Escape all user-facing strings through the existing `esc()` helper.
- Prices are plain integers in rupees. Format through `inr()`, never manually.
- Keep the `SHOP` block readable and heavily commented. A non-coder edits it.
- Preserve keyboard focus styles and the `prefers-reduced-motion` block.
- Keep interactive elements at 44×44px minimum (cart qty buttons, size
  selectors, modal close, filter pills, the cart Remove link) — sized up
  from smaller originals after a `ui-ux-pro-max` skill touch-target audit,
  given this site is nearly all mobile traffic. Don't shrink these back
  down for a tighter layout.
- The base `button{}` reset sets `color:inherit` deliberately. Browsers give
  `<button>` a default (usually black) text color that does NOT inherit
  from the page like normal text — without this, any button that doesn't
  set its own `color` renders invisible/unreadable text on the dark
  background (found on the header "Bag" button: the count number was gold
  via its own rule, but the word "BAG" itself was invisible black-on-black).
  If you add a new button, either rely on this inherited color or set an
  explicit one — don't remove `color:inherit` from the base reset.

## Known gaps

- The bag empties on page refresh. Needs `localStorage` persistence.
- No product image gallery — one photo per SKU.
- No search. Fine at ~20 SKUs, revisit past 50.
- No analytics.

## Likely next tasks

1. Replace the placeholder products with the real 20 SKUs and photos.
2. Add cart persistence via `localStorage`.
3. Compress and resize product images before they go in.
4. Point a custom domain at the GitHub Pages site (see Deployment above).
