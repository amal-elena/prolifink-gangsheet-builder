# Prolifink Gang Sheet Builder — Local Demo

Implements **§1–4** of [Gangsheet_Builder_BUILD_SPEC.md](../Gangsheet_Builder_BUILD_SPEC.md).
Single static HTML file. No build step.

## Run

Double-click `index.html`, or:

```bash
cd gangsheet_builder
python3 -m http.server 5173
# open http://localhost:5173
```

## What works (verified)

- **§1** Canvas at all 4 sheet sizes (Small/Medium/Large/XL). Drag, resize, rotate, snap-to-0.25" grid, duplicate, delete.
- **§1** Upload PNG / JPG / SVG (multi-file).
- **§2** Sizes hard-coded to roll-width 22": 22×12, 22×24, 22×36, 22×60.
- **§3** Pricing engine reading inline JSON. Volume breaks + **cost-floor clamp** (the guardrail that stops discounts from going below cost). JSON is editable live in the right panel — paste Sevan's real numbers and hit Apply.
- **§4** Auto-arrange: first-fit-decreasing shelf packer.
- **§4** 300 DPI PNG export at true sheet size. Transparent background. Verified on Small (6600×3600 px) — colors preserved, transparency clean.
- **§6** File validation: warns on under-300-DPI placement and items past sheet edge. Doesn't block — surfaces the prep-fee path.

## What is NOT in this demo (intentional, per spec §8)

- File upload to storage / signed-URL Cloudflare Worker (§5).
- Shopify `/cart/add.js` hand-off (§7) — the button is stubbed.
- Embed snippet for Shopify theme (§7).
- Real pricing — current numbers are placeholders. **Do not publish until Sevan delivers the pricing-model spreadsheet (§9).**

## Known risk to retest before going further

**XL export (22×60" = 6600×18000 px) is the memory ceiling.** Demo verified on Small. The XL export will either work, lag for ~30s, or OOM the tab depending on the browser/machine. Test it on Sevan's typical customer machine before committing to browser-side render. If it fails there, move export to a server-side Worker with `sharp` (~1 day).

## Where pricing lives

Look for `let PRICING = { ... }` near the top of the `<script>` block in `index.html`. Or edit live in the right-panel JSON box.

## Files

- `index.html` — the entire app.
- `.claude/launch.json` — preview dev-server config (only used by Claude Code).
