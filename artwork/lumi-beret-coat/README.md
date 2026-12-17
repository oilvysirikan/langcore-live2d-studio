# Lumi · Beret & Coat Outfit — Live2D Source Pack

**Status: transparent A-pose master created; four-pass extraction pending; not a runtime character pack.**

This is a separate outfit variant from the earlier straw-hat / floral-dress Lumi. The current design is a fluffy white cat with blue eyes, a plush lavender beret with jeweled bow and chain, a lavender double-breasted coat with gold buttons and pockets, an oversized chest bow and jewel, a cream lace underskirt, a lavender crossbody bag with gold trim, a fluffy tail, purple ankle cuffs and brown shoes.

## Source references

- **User design reference:** the latest uploaded image `image.webp`, showing Lumi in the lavender beret, coat and crossbody bag.
- **Canonical front master:** a new neutral front A-pose with arms slightly away from the coat and bag strap/bag visible, transparent PNG, **1086 × 1448 px (3:4)**.
- **Master entry:** [Open transparent Lumi master](https://www.magnific.com/app/creation/EbdkBANuuO?utm_source=mcp&utm_medium=ai_connector). The delivered PNG is available from the creation's delivery panel; signed CDN links are temporary and are not embedded here.
- **Previous straw-hat variant:** retained separately at `artwork/lumi-strawhat/`. Do not reuse its turnaround, layer renders or rig references for this outfit.

## Current production status

| Stage | Status |
|---|---|
| Beret/coat front neutral master | Created; transparent cutout |
| Matching beret/coat 8-view turnaround | Not yet created |
| 73-part layer plan | Defined in `layer-manifest.json` |
| P1 Body | Pending |
| P2 Face | Pending |
| P3 Head Fur | Pending |
| P4 Eyes | Pending |
| Individual native-alpha PNG layers | Not yet extracted / validated |
| Hidden overlap repaint | Not yet done |
| Registered pivots / measured bounds | Not yet measured |
| Layered PSD / Texture Atlas | Not yet assembled |
| Schema-2 `rig.json` / runtime pack | Not yet created |
| Cubism `.moc3` | Not yet created |

## Files

- `layer-manifest.json`: 73 planned part IDs, suggested mesh density and draw order.
- `rig-plan.md`: four-pass extraction, outfit-specific split, rig and integration sequence.
- `QA-CHECKLIST.md`: asset gates and outfit-specific overlap tests.

## Important distinction

The transparent master is one complete character silhouette, not separated anatomy. The visual sheets previously generated for face, eyes, mouth, ears, hat, body and tail are reference sheets, not individual layer PNGs. The 73 entries in the manifest are planned parts only. Do not register this folder as a runnable Studio character.

## Production sequence

1. Archive the transparent master unchanged under source art and verify true native alpha.
2. Run P1 Body, P2 Face, P3 Head Fur and P4 Eyes using the repository's NB3 batch-split workflow.
3. Inspect SIFT registration, `compare.jpg`, `contact.jpg` and hidden-surface coverage.
4. Complete separate outfit parts: beret crown/band/bow/jewel/chain, coat front/back/collar, sleeves and cuffs, lace underskirt, crossbody bag front/back/strap/applique, tail segments and shoes.
5. Use `scripts/rigkit/index.mjs` to create cropped part PNGs and schema-2 `rig.json` only after all real source sheets, pivots and bounds are measured.
6. Add pack-specific license and `pack.json` only after rights and all runtime assets are confirmed.
7. Run `npm run check:packs`, `npm test`, `npm run build`, then desktop/mobile visual QA.

Read `.agents/skills/nb3-live2d-studio/SKILL.md` and its references before production.
