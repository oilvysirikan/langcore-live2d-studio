# Lumi · Straw-hat Floral Dress — Live2D Source Pack

**Status: master reference created; anatomical layers not yet extracted; not a runtime character pack.**

This source pack follows Lumi's current design: fluffy white cat, large blue eyes, wide woven straw hat with lace trim, lavender band, purple bow, gold-framed lavender jewel and sprigs, lavender puff-sleeve floral dress, embroidered cream apron, layered skirt, fluffy tail and brown shoes.

## Current source references

- **Canonical front master:** a standalone full-body neutral A-pose, transparent PNG, **1086 × 1448 px (3:4)**. It has the complete hat, ears, face, sleeves, bodice, apron, skirt, legs, shoes and tail. The basket is intentionally omitted from the neutral master so it does not occlude the arm/paw joints.
- **Magnific source entry:** [Open Lumi transparent master](https://www.magnific.com/app/creation/Syq9ngXUb8?utm_source=mcp&utm_medium=ai_connector). The downloadable PNG is available from the creation's delivery panel; its signed CDN URL is temporary and is not embedded here.
- **Canva working copy:** [Open the Lumi front-master design](https://www.canva.com/d/DD6te3IJR-06Ml8). The image-to-design conversion exists, but it has not yet been verified as independent anatomical PNG layers.
- **Turnaround:** a new straw-hat / floral-dress 8-view reference sheet was generated. It is a visual reference sheet, not eight individually registered images. Do not reuse the older beret/coat turnaround.
- **Original inspiration artwork:** `a_high_quality_cute_3d_cgi_style_illustration_on.png` (1199 × 1312 RGB, supplied in chat). This contains the flower basket and a raised paw; retain it as a costume/prop reference, not as the rigging master.

## Current production status

| Stage | Status |
|---|---|
| Front neutral master | Created; transparent cutout |
| 8-view turnaround | Created as a single reference sheet |
| 73-part layer plan | Defined in `layer-manifest.json` |
| Native-alpha individual PNGs | Not yet extracted / validated |
| Hidden overlap repaint | Not yet done |
| Registered pivots / measured bounds | Not yet measured |
| Layered PSD / Texture Atlas | Not yet assembled |
| Schema-2 `rig.json` / runtime pack | Not yet created |
| Cubism `.moc3` | Not yet created |

## What's in this folder

- `layer-manifest.json`: 73 planned part IDs, semantic groups, suggested mesh density and intended draw order.
- `rig-plan.md`: extraction, alignment, rig and integration sequence.
- `QA-CHECKLIST.md`: acceptance gates before promoting this plan into a runtime pack.

## Important distinction

The generated Face/Eyes/Mouth/Ears/Hat/Body/Tail sheets and the 8-view turnaround are visual reference sheets. They are not individual cutout PNGs. The transparent front master is one complete character silhouette, **not** separated anatomical parts. Do not register this plan as a runnable Studio character yet.

## Next production steps

1. Download the transparent 1086 × 1448 master from the Magnific creation entry and preserve it unchanged under the source-art folder.
2. Run the repository's 4-pass NB3 split on this master; validate true alpha, canvas registration and restacking.
3. Complete parts that the 4-pass split groups together: separate left/right arms, sleeves, ears, hat components, skirt/apron/lace, mouth kit, closed eyes, tail segments and optional basket/flowers.
4. Repaint hidden overlap surfaces (face under hat/ears, rear head fur, neck under jaw, shoulders under sleeves, legs under skirt, tail root) and inspect each occluder.
5. Use `scripts/rigkit/index.mjs` to atomically write cropped part PNGs and schema-2 `rig.json` after all pivots and bounds are measured.
6. Add a pack-specific license and `src/characters/lumi-strawhat/pack.json` only after source rights and every runtime asset are confirmed.
7. Run `npm run check:packs`, `npm test`, `npm run build`, then desktop/mobile visual QA.

See `.agents/skills/nb3-live2d-studio/SKILL.md` and its references for the required production pipeline.
