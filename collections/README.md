# Curated collections

`retro-futurist/`: 9 clocks. `quiet-worlds/`: 6 clocks. `space-and-time/`: 13 clocks. `slow-process-home/`: 6 clocks.

Collection membership and aliases are deliberately controlled by `../bin/clock`, not auto-discovered.

## Space and Time

Design language: sharper (little to no bloom), scientific, elegant and ephemeral. Philosophical and awe-inspiring, like JWST imagery. Subjects are time passing, physics, cosmology and change. Each scene is a WebGL2 shader (or, where that suits the subject, a Canvas 2D drawing) with an analog dial that pivots on the subject and quiet scientific annotations. Pausing (`space`) holds the subject's animation only: the digital clock and the analog dial always show the real time of day. (The Solar System's time machine is the exception when it is set to another date, where the clock shows that moment.) They are built and reviewed one at a time.

| # | ID | Scene | Status |
| --- | --- | --- | --- |
| 01 | `supernova` | **Stellar Cycle**: one star's whole life, death and rebirth over a very long loop | done |
| 02 | `solar-system` | **Orrery**: true present-day positions and orbits, computed from orbital elements so it stays correct for years (no network) | done |
| 03 | `lensing` | **Gravitational Lensing**: a galaxy cluster bending the light of background galaxies into arcs and Einstein rings | done |
| 04 | `kerr` | **Kerr Black Hole**: a spinning black hole ray-traced through the Kerr metric, with its accretion disk, shadow and lensed sky | done |
| 05 | `pulsars` | **Pulsar Time**: the Voyager-plaque pulsar map, each pulsar pulsing at its true period, computed from published timing solutions | done |
| 06 | `light-cone` | **Look-Back Time**: everything from the Moon to the Big Bang's afterglow at its real look-back time, with the Earth's eras and the expanding universe's own arithmetic | done |
| 07 | `gravity-clocks` | **Gravity’s Clocks**: clocks thrown from your position into a black hole, each sending a dot of light every second of its own time, the dots stretching, reddening and fading as it smears onto the horizon | done |
| 08 | `constant-light` | **Constant Light**: you steer your own speed with the arrow keys and light still passes you at c, while the lab's clocks, lengths and colours change, with a Galilean mode for contrast | done |
| 09 | `quasar` | **Quasar**: an active galactic nucleus you can turn to see down either jet, from blazar through quasar to radio galaxy, with relativistic beaming | done |
| 10 | `gravitational-waves` | **Inspiral**: two compact objects spiral in and merge, spacetime ripples spreading outward | done |
| 11 | `cosmic-calendar` | **Cosmic Calendar**: 13.8 billion years compressed into one year, with today's real date placed on it | planned |
| 12 | `half-life` | **Half-Life**: a lattice of atoms decaying at random, with a visible exponential curve | done |
| 13 | `entropy` | **Entropy**: an ordered box of particles diffusing toward equilibrium, with the clock as the arrow of time | done |
| 14 | `foucault` | **Foucault Pendulum**: precession matched to the Earth's rotation at your latitude | done |

## Slow Process — Home

Design language: warm, tactile and human-scale. Everyday objects doing something slowly, in a quiet room. Each scene is a Canvas 2D drawing whose state is a function of local time, so the process itself is the clock: the candle has burned as far as the time of day says, the ink has spread as far as the minute says. The digital time sits in the bottom-left corner in the Quiet Worlds style, with a small analog dial in the bottom-right and no physics readouts. Nothing is stored between sessions, and `?t=<unix seconds>` freezes the state for screenshots. Pausing (`space`) holds only the motion (flame, smoke, drips), never the time.

| # | ID | Scene | Status |
| --- | --- | --- | --- |
| 01 | `candle` | **Candle — Twelve Hours**: a pillar candle that burns down over twelve hours, read against twelve hour ticks on its side | done |
| 02 | `incense` | **Incense — The Hour**: a stick that burns for exactly one hour, its burnt length the minute of the hour | done |
| 03 | `ink-water` | **Ink in Water — The Hour**: a drop released at :00 that diffuses until the water is evenly tinted by :59 | done |
| 04 | `tea-cooling` | **Tea Cooling — The Hour**: a cup poured at 85 °C each hour, cooling by Newton's law, with the temperature shown | done |
| 05 | `melting-ice` | **Melting Ice — Two Hours**: a cube placed at each even hour that melts over two hours into a growing puddle | done |
| 06 | `sand-glass` | **Sand Glass — The Hour**: an hourglass whose sand split is the minute of the hour, turned at each :00 | done |

### Next: Slow Process — Nature

The second collection in this line keeps the same rule (a slow natural process whose state is the time of day) but moves outdoors. Planned scenes: snow or rain accumulating on a surface, leaf colour changing through the seasons, and rock eroding under wind. It will be built after Home is reviewed.
