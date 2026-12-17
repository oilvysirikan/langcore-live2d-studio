# Lumi Asset QA Checklist

A planned layer is not accepted until all applicable checks pass. This file records the actual state; a reference image is never treated as a separated layer.

## Source / reference

- [x] Confirm current source design: straw-hat floral dress, purple bow/jewel/lavender sprigs, blue eyes, white fur, fluffy tail and brown shoes.
- [x] Generate a standalone front neutral master with arms slightly separated from the bodice.
- [x] Generate a matching 8-view straw-hat turnaround reference sheet.
- [ ] Download/archive the transparent master from the Magnific creation entry into the repository's source-art folder.
- [ ] Validate native alpha, transparency edge quality and canvas registration before P1.
- [ ] Create individually registered angle images only if multi-angle 3D/turntable reconstruction is required; the current turnaround is one composite reference sheet.
- [ ] Run the repository's 4-pass split and inspect its restack/contact sheets.

**Current master:** 1086 × 1448 px, 3:4, transparent PNG. See the Magnific master entry linked in `README.md` and the Canva working copy. The master intentionally omits the flower basket so it does not occlude arm/paw joints; basket/flowers are optional extra prop parts.

## Every PNG layer

- [ ] PNG with native RGBA alpha; no fake checkerboard, white matte or key-color fringe.
- [ ] Same logical canvas dimensions and exact alignment as master.
- [ ] Part-specific transparent pixels and tight bounds are valid.
- [ ] Part is isolated: no duplicate pixels remain in adjacent layers.
- [ ] Hidden underlap is complete where another part moves away.
- [ ] Correct left/right anatomical naming.
- [ ] No accidental text, labels or background remains.

## Anatomy / overlap

- [ ] Hide each arm and inspect shoulder underlap.
- [ ] Hide each sleeve / hand and inspect body and paw coverage.
- [ ] Rotate head both directions and inspect face/neck/rear-fur coverage.
- [ ] Move both ears independently and inspect roots / inner ear borders.
- [ ] Rotate hat and inspect brim, ear overlap, bow and sprig connections.
- [ ] Move skirt/apron and inspect bodice and legs beneath.
- [ ] Move tail at limits and inspect its waist connection.
- [ ] If basket is added, move it and inspect both paws, handle, basket front/back and flowers.
- [ ] Check both legs/shoes separately.

## Rig / runtime

- [ ] Measured pivots and bounds (no estimates copied from reference sheets).
- [ ] Mesh density checked on curved fur, face, brim, lace and skirt.
- [ ] No duplicated visible part and no broken z-order at neutral pose.
- [ ] No detachments / holes / seams at tested yaw, pitch, roll, arm, body, skirt and tail limits.
- [ ] All part IDs are compatible with `src/engine/partRole.ts` or explicitly handled without engine-specific character hacks.
- [ ] Every `rig.json` part src exists; every pack asset path exists.
- [ ] `npm run check:packs`, `npm test`, and `npm run build` pass.
- [ ] Desktop and mobile Playwright QA passes.

## Legal / packaging

- [ ] Confirm source and generated-art rights.
- [ ] Add creator attribution and pack-specific `LICENSE.md`.
- [ ] Add the `pack.json` only after the complete runtime pack exists.
