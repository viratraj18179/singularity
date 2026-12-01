# SINGULARITY

7,000 particles. Zero dependencies. One HTML file. Build your own black holes and watch the physics go feral.

**Live:** https://viratraj18179.github.io/singularity/

## Controls

| Input | Action |
|---|---|
| Click | Spawn a gravity well (up to 9) |
| Hold | Pull particles toward your cursor |
| Shift / right-click + hold | Repel |
| Space | Supernova shockwave at the cursor |
| 1 / 2 / 3 | Presets: single, binary, three-body chaos |
| C | Clear wells |
| Double-click | Reset |

## How it works

- Every particle feels softened inverse-square gravity from every well, plus your cursor.
- Wells attract each other, so binaries and three-body systems evolve on their own.
- Particles that cross a well's event horizon are swallowed and respawn at the edge.
- Color is mapped to speed, drawn with additive blending in batched buckets for speed.

Runs on desktop and mobile. Just open `index.html`.

MIT licensed.
