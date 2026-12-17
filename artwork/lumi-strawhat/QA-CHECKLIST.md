# Lumi Asset QA Checklist

A planned layer is not accepted until all applicable checks pass.

## Source / reference
- [ ] Confirm current source is the straw-hat floral-dress design.
- [ ] Generate a clean neutral front master; current flat source is a pose/reference only.
- [ ] Generate a matching new 8-view turnaround; do not reuse beret/coat references.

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
- [ ] Move basket and inspect both paws, handle, basket front/back and flowers.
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
