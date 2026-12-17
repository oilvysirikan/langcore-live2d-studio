# Lumi Rig Plan

## Rig intent

Lumi is a small stylized cat mascot presented upright. Treat the face/ears/hat as the head rig, the torso and dress as the body rig, the two arms as independent shoulder/elbow chains, the legs/shoes as lower-body pivots, and the tail as a separate multi-segment spring chain. The basket is an optional held prop and is not part of the current neutral master.

## Canonical master status

A new front full-body transparent master has been created and is available from the [Magnific creation entry](https://www.magnific.com/app/creation/Syq9ngXUb8?utm_source=mcp&utm_medium=ai_connector). It measures **1086 × 1448 px (3:4)** and depicts Lumi with a straw hat, lace brim, purple bow/jewel/lavender sprigs, puff-sleeve floral dress, embroidered cream apron, layered skirt, fluffy tail and brown shoes. A Canva working copy is also available [here](https://www.canva.com/d/DD6te3IJR-06Ml8).

The master has a transparent cutout background, but must still pass native-alpha and edge QA before the batch split. Use its native 1086 × 1448 dimensions as the logical canvas; do not resample it to 864 × 1152 simply to match the repository's example size. The 8-view straw-hat turnaround is a composite visual reference sheet, not a set of registered angle images. Use it only to guide consistency during pose checks.

The arms are held slightly away from the bodice in a relaxed A-pose; confirm the shoulder and wrist coverage by hiding sleeves/arms in the split output. The flower basket is absent from the master so it will not obscure the joints. Keep it as an optional accessory group sourced from the original inspiration artwork if it is needed later.

## Master acceptance before extraction

- confirm the PNG is truly RGBA with alpha (not a checkerboard, white matte or pre-composited JPEG);
- inspect the hat brim, lace, ears, lavender sprigs, tail and shoes for clipped edges or background halos;
- verify the eye line, headroom, complete tail silhouette and two separated shoes;
- preserve the same pixel canvas for P1–P4 and every replacement;
- maintain the exact straw-hat/floral-dress version; do not reintroduce the older beret/coat design.

## Four-pass split

Follow the repository template:
1. **P1 Body:** background, rear fur/tail, torso + dress/skirt, arms/hands, head and headwear.
2. **P2 Face:** clean face base, brows, complete eyes, nose/mouth.
3. **P3 Head fur / rear coverage:** face framing and opaque underlay where required. Adapt the hair terminology to head/rear fur; never paint a bright duplicate face disk behind the muzzle.
4. **P4 Eyes:** per-eye sclera, full round iris, highlights, lashes and eyelid details.

Then complete all costume-specific pieces that were grouped together in P1: hat crown/brim/inner/band/lace, bow/jewel/sprigs, bodice, puff sleeves, arms/hands, apron and lace, skirt/ruffles, legs/shoes and tail segments. Generate the optional basket/flowers/bow as separate prop layers only if requested for the final character. Use per-part prompts from `nb3-part-decomposition.md` when the batch does not return a required independent part.

## Layer & draw-order rules

- The JSON plan orders from rear to front; all z-order must be reviewed against the actual master and rebuilt from real registered results.
- Keep rear tail/head-fur parts behind the torso and dress; split tail from rear head fur and animate it from a waist/tail-root pivot, not the head.
- Keep each arm, sleeve and hand owned by a single motion chain. Do not leave duplicate arm pixels in the torso or rear body.
- Keep the bodice, apron, skirt panels and ruffle/lace layers separate where their motion requires it; embroidery can stay attached to the cloth unless a decorative piece needs independent motion.
- Use the standard eye/mouth IDs already recognized by `src/engine/partRole.ts`.
- Use `head_fin_L` / `head_fin_R` for organic articulated cat ears rather than `cat_ear_*`, following the project skill's warning about LED tint on white fur.
- Use `headdress_*` and `bow_head_*` IDs for hat/headwear parts; use `tail` / `tail_*` for tail segments.
- Keep the straw brim, lavender bow tails and sprigs as separate parts only where independent motion is needed; avoid splitting tiny lace pixels into excessive rigid islands.

## Pivots and mesh

No pixel pivot or bounds are included here: those must be measured from the registered, native-alpha layer files. Suggested mesh density is only a starting point and appears in `layer-manifest.json`.

Important pivots to measure:
- head pivot at the neck join;
- neck pivot under the jaw;
- eye centers and mouth center from the master;
- shoulders, elbows and wrists for both arms;
- waist/tail root, intermediate tail pivots and tail tip;
- hip/knee/ankle and shoe pivots;
- hat pivot near crown center, with bow tails and lavender sprigs separately articulated;
- optional prop grip point only if basket/held flowers are added.

Tail motion should use a 3-stage coupled S-wave along its own root, not be parented to the head. Hat bow tails and lavender sprigs can use short pendulum chains. The skirt/apron/loose lace and puff sleeves can use cloth/spring physics with conservative drag to avoid clipping.

## Runtime promotion gate

Do not create `rig.json`, `pack.json`, or runtime part paths from this plan alone. Promote only after all part PNGs are real, canvas-aligned and native-alpha; all pivots/bounds are measured; all referenced images exist; pack-specific license terms are chosen; `npm run check:packs`, tests and build pass; and visual QA shows no holes or seams at extreme head/body/arm/tail poses.
