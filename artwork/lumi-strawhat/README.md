# Lumi · Straw-hat Floral Dress — Live2D Source Pack

**Status: planning scaffold only. Not yet a runtime character pack.**

This folder records the layer plan for the *current* Lumi design: a white fluffy cat with blue eyes, a wide woven straw hat with lace trim and a purple bow/jewel/lavender sprigs, a lavender floral dress with a cream lace collar and apron, a layered skirt, a flower basket, a fluffy tail and brown shoes.

## Source references

- Current flat artwork supplied in chat: `a_high_quality_cute_3d_cgi_style_illustration_on.png` (1199 × 1312 RGB).
- The current source is a single flattened illustration with a raised paw and basket interaction. It is not an A-pose master and does not contain editable source layers.
- The previously discussed `turnaround-8-views.png` depicts the earlier lavender beret/coat variant. **Do not use it as the turnaround for this straw-hat design.** A new matching turnaround must be produced.

## What's in this folder

- `layer-manifest.json`: planned part IDs, semantic groups, suggested mesh density and draw order.
- `rig-plan.md`: extraction, alignment, rig and integration sequence.
- `QA-CHECKLIST.md`: acceptance gates before promoting this plan into a runtime pack.

## Important distinction

The generated Face/Eyes/Mouth/Ears/Hat/Body/Tail sheets from the conversation are *visual reference sheets*. They are not the individual PNG cutouts. No PNG parts, registered pivots, measured bounds, Cubism `.moc3`, or runnable Studio character are claimed by this scaffold.

## Next production steps

1. Create a clean front neutral A-pose master on the target 3:4 canvas and a new 8-view turnaround matching this outfit.
2. Run the repository's 4-pass NB3 split; generate remaining missing parts individually.
3. Inspect registration, native alpha, hidden surfaces and restack comparisons.
4. Use `scripts/rigkit/index.mjs` to atomically write cropped part PNGs and schema-2 `rig.json` after all measurements are known.
5. Add a pack-specific license and `src/characters/lumi-strawhat/pack.json` only after source rights and every runtime asset are confirmed.
6. Run `npm run check:packs`, `npm test`, `npm run build`, then desktop/mobile visual QA.

See the repository's `.agents/skills/nb3-live2d-studio/SKILL.md` and references for the required pipeline.
