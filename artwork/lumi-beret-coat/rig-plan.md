# Lumi Rig Plan — Beret & Coat Outfit

## Source of truth

Use the new neutral front master linked in `README.md`: 1086 × 1448 transparent PNG, 3:4. It depicts the white cat wearing a plush lavender beret with jeweled bow and chain, lavender double-breasted coat, large chest bow/brooch, cream lace underskirt, crossbody bag, fluffy tail, purple ankle cuffs and brown shoes.

The uploaded waving-pose illustration is a costume reference only. The earlier straw-hat/floral-dress master and its turnaround remain a separate variant and must not be mixed into this rig.

## Four-pass split

Follow the repository's canonical sequence:
1. **P1 Body:** background, rear fur/tail, body + coat + underskirt, arms/hands, whole head and headwear.
2. **P2 Face:** clean face base, brows, complete eyes, nose and mouth.
3. **P3 Head Fur:** face framing and opaque underlay behind the face, adapted for short plush cat fur (no bright duplicate face disk).
4. **P4 Eyes:** per-eye sclera, full iris/pupil, highlights, lashes and eyelid details.

Keep all pass outputs registered to the 1086 × 1448 master. Apply the repository's SIFT registration, restack comparison and rear-fur coverage QA before continuing.

## Outfit-specific follow-up splits

P1 groups several movable elements; split these into motion owners after the initial batch:

- **Headwear:** beret crown, folded band/inner rim, trim, main bow, each ribbon tail, jewel setting and gold chain.
- **Coat:** rear/under-coat base, left/right front panels, collar, torso, left/right sleeves, cuffs, pockets/buttons and hem details.
- **Underskirt:** cream lace skirt and separate hem edge visible below the coat.
- **Crossbody bag:** strap front/back, rear bag body, front body/flap, gold leaf applique and hanging fittings. Ensure the strap does not remain duplicated on the coat.
- **Body:** each arm and hand, neck shadow, legs, ankle cuffs, shoes and tail root/mid/tip.
- **Face:** split ears left/right, muzzle, whiskers, blush, eyes and mouth kit per the repository's 47-part specification.

Do not create a false apron, straw hat, wicker basket, flower bundle or floral dress for this variant.

## Draw order and contact rules

- Rear fur and tail remain behind the torso/coat; tail uses its own waist-root chain, not the head pivot.
- Each sleeve, arm and hand has one motion owner; hide each layer to find duplicate pixels.
- The bag strap crosses the coat diagonally. Split strap segments at occlusions and preserve the hidden coat surface beneath them.
- The bag body is a separate accessory with stable placement on the character's right side (viewer right) and a measured grip/contact region only if a paw actually holds it.
- The coat front panels and cuffs must cover the undercoat correctly when arms rotate; extend hidden shoulder, elbow and wrist surfaces.
- The lace underskirt remains behind the coat hem but needs enough overlap to move without revealing gaps.
- Organic ears use `head_fin_L/R`, not `cat_ear_*`, to avoid the LED tint behavior documented by the skill.

## Mesh / physics

Measure all pivots and bounds from actual registered RGBA layers; the mesh values in the manifest are suggestions only. Prioritize:
- head/neck joint, both eye centers and mouth;
- shoulder/elbow/wrist pivots for both arms;
- coat torso and lower hem deformation;
- each bow tail and the gold chain as small pendulums;
- crossbody strap and bag as a coupled accessory with conservative motion;
- tail root/middle/tip 3-stage chain;
- leg/knee/ankle and shoe pivots.

## Runtime promotion gate

Do not create `rig.json`, `pack.json` or runtime character paths from this plan alone. Promote only when every referenced PNG exists, has native alpha and exact canvas registration, all bounds and pivots are measured, hidden surfaces pass the pose checks, artwork terms are recorded, and all project tests/builds pass.
