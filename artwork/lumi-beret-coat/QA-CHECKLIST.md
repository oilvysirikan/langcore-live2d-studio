# Lumi Beret & Coat — Asset QA Checklist

This checklist applies only to the lavender beret / double-breasted coat / crossbody bag variant.

## Source
- [x] Latest user outfit reference inspected.
- [x] New front neutral A-pose master generated.
- [x] Master background removed; transparent cutout created.
- [ ] Archive the original PNG under source art and confirm native alpha / no edge halo.
- [ ] Generate a matching 8-view turnaround for this outfit; do not reuse the straw-hat version.

## Four passes
- [ ] P1 Body: tail/rear fur, body/coat/underskirt, arms/hands, head and beret.
- [ ] P2 Face: face base, brows, eyes, nose and mouth.
- [ ] P3 Head Fur: complete opaque rear-fur underlay without bright duplicate face disk.
- [ ] P4 Eyes: sclera, full iris/pupil, highlights, upper/lower lashes and eyelid details.
- [ ] SIFT registration log recorded for every crop pass.
- [ ] Compare/restack and contact sheets inspected.

## Every final PNG part
- [ ] Native RGBA alpha; no painted checkerboard, white matte or halo.
- [ ] Same logical canvas dimensions and exact alignment as master.
- [ ] No duplicate pixels remain in neighboring layers.
- [ ] Hidden underlap is complete.
- [ ] Correct left/right anatomical naming and measured bounds.

## Outfit-specific checks
- [ ] Beret crown, band, bow, jewel and chain are independently layered where needed.
- [ ] Both ears remain separate and have roots hidden beneath the beret.
- [ ] Coat front panels do not duplicate under the body base.
- [ ] Shoulder, elbow and wrist coverage remains complete when arms move.
- [ ] Lace underskirt remains behind the coat and does not show holes during coat sway.
- [ ] Crossbody strap does not remain duplicated on the coat; bag front/back and applique are separate.
- [ ] Tail root remains attached to the waist; tail is not parented to the head.
- [ ] Both ankle cuffs and shoes are independent.

## Rig / runtime
- [ ] Measured pivots and mesh bounds (not estimates from reference sheets).
- [ ] No gaps/seams at extreme yaw, pitch, roll, arm, coat, bag or tail motion.
- [ ] Every `rig.json` part source and asset path exists.
- [ ] `npm run check:packs`, `npm test`, and `npm run build` pass.
- [ ] Desktop and mobile visual QA passes.

## Legal / packaging
- [ ] Confirm rights to the source and generated artwork.
- [ ] Add pack-specific `LICENSE.md` and attribution.
- [ ] Add `pack.json` only after the complete runtime pack exists.
