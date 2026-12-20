# Shatter V2

Interactive physics sandbox where orbs fall, bounce, collide, and crack the floor on impact. The
floor deforms permanently and the crack patterns are procedurally generated.

Each impact carves a bowl-shaped dent into the floor using a cosine falloff curve. Dents stack,
so hitting the same spot twice digs it deeper, and harder impacts do more: a soft hit barely
dents the floor, while a hard one cracks it wide open with branching fractures running out from
the point of impact. Those cracks grow as wobbly segmented lines that can randomly branch once or
twice as they spread, then get baked onto the floor permanently so nothing needs to be redrawn
every frame.

Orbs roll too. Each one samples the floor height just to its left and right to estimate the
local slope and gets pushed downhill, so they settle naturally into the dents they've made
instead of stopping dead. Collisions between orbs use real elastic impulse physics, with a sleep
threshold so two resting orbs don't sit there jittering forever.

Controls: click to spawn an orb, click and drag to pick one up and throw it, `C` clears the
canvas, `Tab` toggles the UI panel, `D` shows debug markers for dent centers and radius rings.

```bash
pip install pygame
python shatter_v2.py
```

`shatter.py` is the original v1 prototype, kept for reference. Simpler cracks, no UI panel, no
orb-on-orb collisions.
