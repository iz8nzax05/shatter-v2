# Shatter V2

Interactive physics sandbox where orbs fall, bounce, collide, and crack the floor on impact. The
floor deforms permanently and the crack patterns are procedurally generated.

Each impact carves a bowl-shaped dent into the floor using a cosine falloff curve, and dents
stack — hit the same spot twice and it digs deeper. Harder impacts do more: under a certain
force nothing happens, then you get a tiny dent, then a dent with light cracks, up through deep
craters with heavy branching cracks at the top end. The cracks themselves grow as wobbly
segmented lines that can randomly branch once or twice as they spread, then get baked onto a
persistent surface so they don't need to be recomputed every frame.

Orbs also roll — each one samples the floor height just to its left and right to estimate the
local slope and gets pushed downhill accordingly, so they settle into the dents they've made
instead of just stopping dead. Collisions between orbs use real elastic impulse resolution, with
a sleep threshold so two resting orbs don't jitter forever.

```bash
pip install pygame
python shatter_v2.py
```

`shatter.py` is the original v1 prototype, kept for reference — simpler cracks, no UI panel, no
orb-on-orb collisions.
