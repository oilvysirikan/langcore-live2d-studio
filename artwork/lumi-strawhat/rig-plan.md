# Lumi Rig Plan

## Rig intent

Lumi is a small stylized quadruped-derived mascot presented upright. Treat the face/ears/hat as the head rig, the torso and dress as the body rig, the two arms as independent shoulder/elbow chains, the legs/shoes as lower-body pivots, and the tail as a separate multi-segment spring chain. The basket is a held prop and must maintain contact with the supporting paw.

## Canonical master required before extraction

The supplied artwork is a single front-facing illustration but has one raised paw and a basket. It is useful for design fidelity only. Before running the split, create a neutral symmetrical 3:4 front master:
- target canvas 864×1152, with extra headroom around the hat and ear tips;
- eye line roughly 24–28% of canvas height;
- arms slightly separated from the bodice, elbows and paws visible;
- legs separated enough to identify the two shoes;
- tail silhouette not fused to the dress;
- full hat brim and floral sprigs inside the canvas;
- calm open eyes, closed neutral mouth, soft even lighting, no scene background.

A new 8-view turnaround must depict this exact straw-hat / floral-dress variant.

## Four-pass split

Follow the repository template:
1. **P1 Body:** background, rear fur/tail, torso + dress/skirt, arms/hands and held prop, head, headwear.
2. **P2 Face:** clean face base, brows, complete eyes, nose/mouth.
3. **P3 Head fur / rear coverage:** face framing and opaque underlay where required. For Lumi, adapt the hair terminology to head/rear fur; never paint a bright duplicate face disk behind the muzzle.
4. **P4 Eyes:** per-eye sclera, full round iris, highlights, lashes and eyelid details.

Then complete all costume-specific pieces that were grouped together in P1: hat crown/brim/inner/band/lace, bow/jewel/sprigs, apron and lace, sleeves/arms/hands, basket front/back/handle/flower bundle, tail segments, legs and shoes. Use per-part prompts from `nb3-part-decomposition.md` when the batch does not return a required independent part.

## Layer & draw-order rules

- The JSON plan orders from rear to front; all z-order must be reviewed against the actual master and rebuilt from real registered results.
- Keep rear tail/body parts behind skirt and body; keep the basket rear wall/handle behind the paws where it is visually occluded, then its front wall and flowers above the paw only where appropriate.
- Keep each arm, sleeve and hand owned by a single motion chain. Do not leave duplicate arm pixels in the torso or rear body.
- Use the standard eye/mouth IDs already recognized by `src/engine/partRole.ts`.
- Use `head_fin_L` / `head_fin_R` for organic articulated cat ears rather than `cat_ear_*`, following the project skill's warning about cyan LED tint on white fur.
- Use `headdress_*` and `bow_head_*` IDs for hat/headwear parts; use `tail` / `tail_*` for tail segments.
- Keep small embroidery attached to the cloth layer unless it needs independent motion; lace overlays can be separate only where the skirt/apron moves independently.

## Pivots and mesh

No pixel pivot or bounds are included here: those must be measured from the registered, native-alpha layer files. Suggested mesh density is only a starting point and appears in `layer-manifest.json`.

Important pivots to measure:
- head pivot at the neck join;
- neck pivot under the jaw;
- eye centers and mouth center from the master;
- shoulders and elbows for both arms;
- wrists / paw centers and a shared basket contact point;
- waist/tail root, intermediate tail pivots and tail tip;
- hip/knee/ankle and shoe pivots;
- headwear pivot near crown center, with bow tails and lavender sprigs separately articulated.

Tail motion should use a 3-stage coupled S-wave along its own root, not be parented to the head. Hat bow tails and lavender sprigs can use short pendulum chains. The skirt/apron/loose lace and puff sleeves can use cloth/spring physics with conservative drag to avoid clipping.

## Runtime promotion gate

Do not create `rig.json`, `pack.json`, or runtime part paths from this plan alone. Promote only after all part PNGs are real, canvas-aligned and native-alpha; all pivots/bounds are measured; all referenced images exist; pack-specific license terms are chosen; `npm run check:packs`, tests and build pass; and visual QA shows no holes or seams at extreme head/body/arm/tail poses.
