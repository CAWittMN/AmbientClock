# AmbientClock

**34 animated HTML wallpaper clocks, organized into four curated collections, with a simple macOS CLI.**

Designed for [Plash](https://sindresorhus.com/plash) and a multi-monitor Mac setup. Each design runs directly from a local HTML file (no web server required). The CLI changes the root-level `index.html` and tells Plash to reload it.

## Quick start

```bash
# After you put the contents of this project in ~/Documents/AmbientClock:
cd ~/Documents/AmbientClock
bash install.sh
source ~/.zshrc

clock switch            # Terminal menu: collection → clock
clock use forest        # Or jump straight to Forest Canopy
```

**In Plash:** choose **Add Website → Local Website**, then select the *root* `~/Documents/AmbientClock` folder. If your Git checkout is somewhere else, select that actual checkout folder. Do **not** select an individual clock folder. You only need to configure this once.

If you already have Plash pointed at this same root directory, no Plash configuration changes are necessary.

## Commands

| Command | Description |
| --- | --- |
| `clock switch` | Choose a collection, then a clock using number keys |
| `clock use metropolis` | Activate a clock by ID or alias |
| `clock use ocean` | Activate Ocean Tide (final V16) |
| `clock use supernova` | Activate Stellar Cycle (Space and Time) |
| `clock use solar-system` | Activate the live Solar System orrery (alias `orrery`) |
| `clock use lensing` | Activate Gravitational Lensing (alias `einstein`) |
| `clock use kerr` | Activate the spinning Kerr Black Hole (alias `interstellar`) |
| `clock use pulsars` | Activate Pulsar Time, the Voyager pulsar map (alias `voyager`) |
| `clock use light-cone` | Activate Look-Back Time (alias `look-back`) |
| `clock use gravity-clocks` | Activate Gravity’s Clocks, clocks falling into a black hole (alias `gps`) |
| `clock use constant-light` | Activate Constant Light, light passing you at c however fast you move (alias `relativity`) |
| `clock use quasar` | Activate the Quasar, an active galactic nucleus you can turn to view from any side (alias `blazar`) |
| `clock use candle` | Activate Candle, a wax candle that burns down over twelve hours (Slow Process — Home) |
| `clock use bioshock` | Alias for Metropolis Abyssal |
| `clock use fallout` | Alias for Chronotron Atomic Wasteland |
| `clock list` | List all 34 designs grouped into collections |
| `clock current` | Identify the current root wallpaper |
| `clock reload` | Ask Plash to reload its current wallpaper |
| `clock update` | Fast-forward `main` and put your current wallpaper back |
| `clock preview aurora` | Open the original HTML in your default browser |
| `clock help` | Help and examples |

### Curated collections

**Retro-Futurist** (9)

| ID | Clock |
| --- | --- |
| `synthwave` | [Neon Horizon — Synthwave](collections/retro-futurist/01-Synthwave-Neon-Horizon-Final/index.html) |
| `metropolis` | [Metropolis — Classic](collections/retro-futurist/02-Metropolis-Classic/index.html) |
| `metropolis-abyssal` | [Metropolis — Abyssal](collections/retro-futurist/03-Metropolis-Abyssal/index.html) |
| `chronotron` | [Chronotron — Classic](collections/retro-futurist/04-Chronotron-Classic/index.html) |
| `chronotron-fallout` | [Chronotron — Atomic Wasteland](collections/retro-futurist/05-Chronotron-Atomic-Wasteland/index.html) |
| `starliner` | [Starliner 07 — Classic](collections/retro-futurist/06-Starliner-07-Classic/index.html) |
| `starliner-derelict` | [Starliner 07 — Derelict](collections/retro-futurist/07-Starliner-07-Derelict/index.html) |
| `blackhole` | [Event Horizon — Original](collections/retro-futurist/08-Black-Hole-Original/index.html) |
| `blackhole-v2` | [Event Horizon — V2](collections/retro-futurist/09-Black-Hole-V2-Final/index.html) |

**Quiet Worlds** (6)

| ID | Clock |
| --- | --- |
| `forest` | [Forest Canopy](collections/quiet-worlds/01-Forest-Canopy/index.html) |
| `nebula` | [Nebula Drift](collections/quiet-worlds/02-Nebula-Drift/index.html) |
| `alpine` | [Alpine Trail](collections/quiet-worlds/03-Alpine-Trail/index.html) |
| `ocean` | [Ocean Tide](collections/quiet-worlds/04-Ocean-Tide/index.html) |
| `aurora` | [Aurora Night](collections/quiet-worlds/05-Aurora-Night/index.html) |
| `rain` | [Rainy Window](collections/quiet-worlds/06-Rainy-Window/index.html) |

**Space and Time** (13)

Sharper, scientific, more ephemeral: physics, cosmology and change, in the spirit of JWST imagery. Six are WebGL2 shader scenes (Plash's WebKit supports them) and seven are Canvas 2D drawings; every one has an analog dial that pivots on its subject. See [collections/README.md](collections/README.md) for the lineup.

| ID | Clock |
| --- | --- |
| `supernova` | [Stellar Cycle — Supernova](collections/space-and-time/01-Stellar-Cycle/index.html) |
| `solar-system` | [Solar System — Orrery](collections/space-and-time/02-Solar-System/index.html) |
| `lensing` | [Gravitational Lensing — Einstein Ring](collections/space-and-time/03-Gravitational-Lensing/index.html) |
| `kerr` | [Kerr Black Hole — Spinning](collections/space-and-time/04-Kerr-Black-Hole/index.html) |
| `pulsars` | [Pulsar Time — The Voyager Map](collections/space-and-time/05-Pulsar-Time/index.html) |
| `light-cone` | [Look-Back Time — Light Cone](collections/space-and-time/06-Look-Back-Time/index.html) |
| `gravity-clocks` | [Gravity’s Clocks — Time Dilation](collections/space-and-time/07-Gravity-Clocks/index.html) |
| `constant-light` | [Constant Light — Relativity](collections/space-and-time/08-Constant-Light/index.html) |
| `quasar` | [Quasar — Relativistic Jets](collections/space-and-time/09-Quasar/index.html) |
| `half-life` | [Half-Life — Radioactive Decay](collections/space-and-time/12-Half-Life/index.html) |
| `entropy` | [Entropy — The Arrow of Time](collections/space-and-time/13-Entropy/index.html) |
| `foucault` | [Foucault Pendulum — Earth Turns](collections/space-and-time/14-Foucault-Pendulum/index.html) |
| `gravitational-waves` | [Inspiral — Gravitational Waves](collections/space-and-time/10-Gravitational-Waves/index.html) |

**Slow Process — Home** (6)

Everyday processes that run slowly enough to read as a clock: the state of the candle, the stick, the ink, the tea, the ice or the sand *is* the time of day. Each is a Canvas 2D drawing with a digital readout and a small analog dial in the opposite corner. See [Slow Process — Home](#slow-process--home-how-they-work) below.

| ID | Clock |
| --- | --- |
| `candle` | [Candle — Twelve Hours](collections/slow-process-home/01-Candle/index.html) |
| `incense` | [Incense — The Hour](collections/slow-process-home/02-Incense/index.html) |
| `ink-water` | [Ink in Water — The Hour](collections/slow-process-home/03-Ink-In-Water/index.html) |
| `tea-cooling` | [Tea Cooling — The Hour](collections/slow-process-home/04-Tea-Cooling/index.html) |
| `melting-ice` | [Melting Ice — Two Hours](collections/slow-process-home/05-Melting-Ice/index.html) |
| `sand-glass` | [Sand Glass — The Hour](collections/slow-process-home/06-Sand-Glass/index.html) |

### Stellar Cycle (supernova): timing and dev controls

`supernova` plays one very long loop: main sequence, red supergiant, core collapse, supernova, remnant, gravitational infall, and the birth of a new star. Every phase is a continuous function of one number, so nothing "switches" between phases.

- One star generation takes 4 hours (`PRODUCTION_LOOP_SECONDS` at the top of the script). The star keeps its place across reloads, Plash restarts, sleep and shutdown: its phase is saved in the browser (`localStorage`, key `ambientclock.stellar-cycle`) and advances only while frames are arriving, so time the Mac spends asleep does not count. Add `?fresh` to begin a new star at phase 0 (this does not overwrite the saved one). Add `?sync` to lock the loop to the Unix clock instead, so every display and every reload shows the same moment of the cycle (the generation counter then counts 4 h periods since 1 Jan 2026). For development there is a 5 minute loop (`DEV_LOOP_SECONDS`): add `?gen=dev` to the URL or press `f`.
- In a browser: `?loop=60` sets the short loop's length (and starts in it), `?t=0.78` freezes one moment, `?dev` shows a debug overlay. Keys: `space` pause, `←`/`→` scrub (hold `shift` for bigger steps), `1`–`8` jump to a stage, `[`/`]` halve or double speed, `d` toggle the overlay, `f` (or the on-screen chip with `?dev`) toggle one star generation between 4 hours and the 5 minute dev loop, keeping the current moment of the cycle; the star's spin, pulsation and drift scale with the length. `?gen=dev` starts in the short mode. The spin is calibrated on the 4 h generation (about one turn every 3 minutes), so the 5 minute loop spins about 48 times faster; `?spin=2` or `?spin=.5` scales it.

### Solar System (solar-system): how it stays accurate

`solar-system` shows where everything actually is, right now. Positions are computed every frame from the system clock using the JPL (Standish) Keplerian elements for 1800 to 2050 (accurate to roughly an arcminute), so there is no network access, no stored state, and no drift: it is just as correct after three years of uptime as after three seconds. Mercury to Pluto, the asteroid belt, Jupiter's Trojans, the Kuiper belt, Halley's Comet (on its real orbit), Saturn's rings and the Moon (lunar series, shown on an exaggerated orbit around the Earth) are all included. Distances are compressed logarithmically so the whole system fits on one screen, while directions, inclinations and positions along each orbit stay true. The clock dial lies in the ecliptic plane around the Sun. The year bar shows the Earth's place in its orbit with the equinoxes and solstices, computed from the same model (they agree with the published times to within minutes). The wallpaper is interactive when you want it to be: drag along the year bar to scrub through the year (it snaps onto the equinoxes and solstices), pick any date from 1800 to 2050 with the date field (or step by day or year with the arrows), jump straight to one of about thirty notable moments from the dropdown under it (great conjunctions, transits of Venus and Mercury, solar eclipses, record Mars approaches, Neptune's return, Pluto crossing Neptune's orbit, Halley's perihelion, mission milestones; each one was checked against the scene's own model), and press `NOW` (or `r`) to glide the whole system back to the present, after which real time resumes. Left alone, it never leaves the present.

- Outside 1800 to 2050 the elements degrade slowly, so the positions stay plausible but are no longer arcminute-accurate.
- In a browser: `?date=2026-03-20T14:46Z` shows a moment, `?speed=86400` runs time-lapse (86,400 is one day per second), `?freeze` pauses, `?dev` shows a debug overlay. Keys: `space` pause, `←`/`→` step a day (`shift`: a month), `[`/`]` change the time-lapse speed (real time up to one year per second), `r` back to real time, `d` toggle the overlay.

### Gravitational Lensing (lensing): how it works

`lensing` looks through a massive galaxy cluster at the sky behind it. Every pixel is traced back through a physical lens model (a main dark-matter halo, a sub-cluster, ten member galaxies and a little external shear) to the background sky, which is a field of procedural galaxies on a plane far behind. Surface brightness is conserved, so the arcs, mirrored images and the pairs and trios of copies of the same galaxy come out of the optics and are not drawn by hand. The sky slowly slides behind the cluster, so arcs creep, split, merge and fade. Twice per loop one bright hero galaxy passes exactly behind the cluster and is stretched into a ring.

The overlay solves the lens equation for that hero galaxy on the CPU, marks each of its images and prints its magnification (a `↺` marks a mirror-reversed image). The table gives the Einstein radius, the source's offset from the line of sight in units of it, the image count, the peak magnification and the time to the next alignment. The dial's hands pivot on the cluster's brightest galaxy.

- One loop is 4 hours (`PRODUCTION_LOOP_SECONDS`), starting at an alignment on every load (add `?sync` to lock it to the Unix clock), with the alignments at the start and the middle. For development there is a 5 minute loop: add `?gen=dev` to the URL or press `f`.
- In a browser: `?t=0` freezes the exact alignment (`?t=0.012` a little after it), `?loop=60` sets the short loop's length, `?crit` shows the critical curve, `?dev` shows a debug overlay. Keys: `space` pause, `←`/`→` scrub (hold `shift` for bigger steps), `[`/`]` halve or double speed, `a` jump to just before an alignment, `c` toggle the critical curve, `f` toggle 4 hours / 5 minutes, `r` reset, `d` toggle the overlay.

### Kerr Black Hole (kerr): how it works

`kerr` is a ray-traced rotating black hole: 10^8 solar masses (a supermassive hole like Gargantua), spin a/M = 0.998 (the astrophysical limit for a hole fed by a thin disk), seen from 8 degrees above the plane of its disk. Nothing is painted on. Every pixel's light ray is followed backwards through the Kerr metric by integrating the null geodesic equations (Carter's constants, in Mino time, with a fourth-order Runge-Kutta integrator), and ends in one of three places: the event horizon (the black shadow), the thin accretion disk (the glowing gas, including the second image of its far side that wraps over the top and under the bottom of the hole) or the distant sky (where the same bent rays distort and magnify the stars and Milky Way, with the stretching and magnification taken from how neighbouring rays diverge). The rays are traced once into a lookup table when the page loads (recording up to two crossings of the disk plane, because the gas is translucent and the light behind it shows through the thin outer clouds, which fade out softly at both edges), so the animation itself is cheap. The bright parts of the picture then bloom: the image is lit in linear half-float light, filtered down through four blurred copies and added back before the tone-map.

The disk is a thin, translucent, cloudy layer of orbiting gas from the prograde innermost stable circular orbit (1.24 M at this spin) out to 17 M, fading over the outer third. Its emission follows a softened thin-disk profile, its colour a black-body temperature, and its brightness and colour are shifted by the exact Kerr redshift of gas on circular orbits (Doppler, gravitational and transverse together): the side that is turning toward us is brighter and bluer. The gas rotates differentially (Kepler, with the Lense-Thirring correction), so the inner turbulence laps the outer, here sped up about 1000 times so that gas at 3 M laps every 20 seconds. The dial pivots on the hole, a white marker on the day bar is you and an amber one is the time at the disk's inner edge, where a clock runs about 11 times slower than yours. The sky turns slowly, as if the camera were circling the hole once a day.

- The beaming has three levels (key `b` or `?doppler=0..1`): cinematic (none, as in the film), balanced (default) and physical (full relativistic beaming, where one side of the disk nearly disappears). The overlay shows the shadow's critical curve with `c` (or `?crit`). `?bloom=0` turns the bloom off (`?bloom=1.5` is stronger).
- Two sliders appear at the top right when the pointer moves (they fade away after a few seconds): **pitch**, the viewing angle above the plane of the disk (1° to 70°; the overlay table gives it as degrees off the spin axis), and **roll**, which tilts the whole picture about the hole (-90° to +90°). Moving either re-traces the light paths in a fraction of a second, with the previous picture held on screen meanwhile. Double-click a slider to reset it. The black hole looks very different from each angle: edge-on, the far side of the disk arches over the hole as in the film; from above, it becomes a glowing ring around the shadow.
- In a browser: `?a=0.9` sets the spin (above 0, up to 0.9995), `?incl=70` the inclination from the spin axis in degrees (20 to 89), `?roll=25` the roll, `?zoom=1.5` zooms in, `?t=300` freezes one moment, `?dev` shows a debug overlay. Keys: `space` pause, `[`/`]` change speed, `b` beaming, `c` critical curve, `↑`/`↓` pitch, `←`/`→` roll, `r` reset (including the view), `d` toggle the overlay.
- It needs a GPU with float render targets (any Mac running Plash has them). The light-path table takes a few seconds to appear on load.

### Pulsar Time (pulsars): how it works

`pulsars` redraws the map engraved on the Pioneer plaques and the Voyager golden records: fourteen pulsars, located by the direction and distance from the Sun, with the clock dial pivoting on the Sun at the centre. A line's direction is the pulsar's galactic longitude (the galactic centre is at 12 o'clock, as seen from above the Galactic plane), and its length is its distance, compressed by a square root so the near and the far both fit. Along every line a train of pulses flows toward the Sun, all at the speed of light, so the spacing between pulses is that pulsar's true period: you can see the Crab's thirty pulses a second as a solid thread and the 3.7 second B0525+21 beat as widely spaced dots. A small arc on the ring around the Sun lights as each pulse arrives.

The periods are real. Each pulsar's spin frequency is evaluated every frame from its published timing solution (frequency, spin-down and higher derivatives at a reference epoch) from the ATNF Pulsar Catalogue (v2.6.1, Manchester et al. 2005), so they are correct for today's date and drift slowly with spin-down. The phase is illustrative, not a barycentric timing model: pulses are aligned to the Unix clock. A pulsar that spins faster than about 3 times a second is shown as the steady glow your eye would see anyway, instead of strobing at 30 fps. The table gives the focused pulsar's period and spin rate, its distance in light-years (which is also how many years ago its light left) and height above the Galactic plane, how many pulses are in flight between it and you, the number received since midnight, its characteristic spin-down age, and its period written the way the Voyager record does, as a binary multiple of the hydrogen line's 0.704 nanosecond period. The bar at the bottom places every period on a log axis, with your own second marked.

- Distances come from parallax where measured, otherwise from the catalogue's independent estimates (B1240-64, B1727-47) or the dispersion measure (B0525+21, B2217+47). Focus moves to the next pulsar every 9 seconds.
- In a browser: `?focus=B0531+21` (a name, or a 0-based number) starts on one pulsar, `?nocycle` stops the auto-cycle, `?t=<unix seconds>` freezes one moment, `?dev` shows a debug overlay. Keys: `space` pause, `[`/`]` change speed (1/64 to 8 times), `←`/`→` choose a pulsar, `f` toggle the auto-cycle, `r` back to real time, `d` toggle the overlay. Clicking a pulsar focuses it.

### Look-Back Time (light-cone): how it works

`light-cone` is a map of the past. The middle is here and now. Every object is placed at the moment its light left it: the distance from the middle is how far back in time you are looking (on a logarithmic scale, from seconds to billions of years) and its bearing is its right ascension on the sky (declination is ignored). So the Moon is just 1.3 seconds out, the Sun 8 minutes, Voyager 1 about a day, Proxima 4 years, Andromeda 2.5 million years, and the farthest galaxies Webb has found lie close to the outer ring, which is the afterglow of the Big Bang itself (the cosmic microwave background, from 370,000 years after it). Nothing can be seen beyond it. Rings mark every decade of time with what the Earth was doing then, and photons stream inward along each ray at one speed on the page (the light from the farthest objects is stretched toward the infrared on the way, as the universe's expansion does to it).

The numbers are computed, not typed in. Nearby objects have a distance in light-years, which is their look-back time. For the far ones the page integrates a flat Lambda-CDM universe (Planck 2018: H0 = 67.66, Omega_m = 0.3111, plus radiation) from the measured redshift to get the look-back time, the age of the universe then, the distance to the object today and, using the event horizon (about 16.6 billion light-years), whether light sent from it today will ever reach us (for anything beyond redshift of about 1.85: never). The table gives all that for the focused object, together with the geological era on Earth when the light left it and what share of all of time it has been travelling. The timeline at the bottom is linear, from the Big Bang to today, so it shows how little of history even Andromeda's light covers. The Sun, Moon and Voyager 1 are live (Voyager 1 passes one light-day from Earth in November 2026 and is extrapolated at 16.9 km/s).

- The tour visits the objects in order of look-back time, 9 seconds each (the first object after the page loads is Sirius). Distances are from Hipparcos and Gaia parallaxes for the stars, and the best published distances and spectroscopic redshifts for the galaxies. The most distant galaxies are among the most distant known when this was written and will be passed.
- In a browser: `?focus=Andromeda` (a name, or a 0-based number in tour order) starts on one object, `?nocycle` stops the tour, `?t=<unix seconds>` freezes one moment, `?dev` shows a debug overlay. Keys: `space` pause, `[`/`]` change speed (1/64 to 4096 times), `←`/`→` choose an object, `f` toggle the tour, `r` back to real time, `d` toggle the overlay. Clicking an object (or the outer ring) focuses it.

### Gravity's Clocks (gravity-clocks): how it works

`gravity-clocks` shows time dilation by letting clocks fall into a black hole of about 61,000 Suns. Every 12 seconds a clock is let go at your position (six o'clock on the dial, 5 horizon radii out), not falling but moving sideways at about a third of the speed of light, so it spirals in, winding one to two and a half times round the hole before the plunge. Each second of its own time it sends out one dot of light toward you. Early on the dots reach you about 1.4 seconds apart, stretched by the sideways motion; they bunch up to as little as 0.6 s apart as it swings round toward you, and near the end the gaps stretch without limit, the dots redden and dim, and the clock's image creeps onto the horizon, where its face is wrapped round the hole into a thin arc and fades from sight. A faint line shows the track each clock has followed. Several clocks are in view at once, and the panel follows one of them (click a clock to choose).

The physics is the Schwarzschild metric. The clock follows a true geodesic, integrated step by step in its own time: `dr/dτ = v`, `dv/dτ = -M/r² + L²/r³ - 3ML²/r⁴`, `dφ/dτ = L/r²`, `dt/dτ = E/(1 - 2M/r)`. It is drawn where it is in the far-away frame, where it never quite reaches the horizon and approaches it as `exp(-t/2M)`, while its own time to the horizon is finite (the panel shows its own time against yours). Each dot follows a true light ray from the clock to you: its orbit obeys `d²u/dφ² = 3Mu² - u` (with `u = 1/r`), its impact parameter is found by shooting so it leaves the clock and reaches you the short way round, and its far-away time is integrated along it (`dt/dφ = 1 / (b u² (1 - 2Mu))`), so the bending round the hole and the delay climbing out of the well are both exact. The gap between dots is stretched by `[(E - v k^r) / (1 - 2M/r) - s b L / r²] * sqrt(1 - 2M/r_you)`, using each ray's impact parameter `b`, its outward slope `k^r = dr/dλ` at the clock, and `s = ±1` for whether it leaves in the direction the clock is circling: the gravitational stretch plus the Doppler shift of both the fall and the sideways motion.

- Locally light always moves at c. Seen from far away it is slower deep in the well (straight out, `dr/dt = 1 - 2M/r`), and the dial shows that directly: dots slow as they approach the hole and speed up as they climb out, reaching c only far from it. The redshift stays after they climb out.
- The hole's size is chosen so a fall takes about half a minute to a minute of your time (27–46 s of the clock's own time); with a tick of one second this makes it an intermediate-mass black hole. A stellar one would be over in milliseconds.
- The face is stretched in polar coordinates (its width becomes angle and its height radius), and the wrap grows smoothly as it nears the horizon. It is a picture of the effect, not a ray-traced image.
- The redshift is exact for each dot's ray; between dots the panel interpolates it in the clock's own time. The dial's radius is the Schwarzschild radius itself, so the picture is the true geometry and light's speed on it is `dr/dt = 1 − 2M/r`: slow deep in the well, approaching c far away. Radial light therefore moves slowest at the bottom of the fall. The scale is linear in r, so the final approach is small on the screen.
- In a browser: `?t=<unix seconds>` freezes one moment, `?dev` shows a debug overlay. Keys: `space` pause, `[`/`]` change speed, `r` back to real time, `d` toggle the overlay. Clicking a clock follows it.

### Constant Light (constant-light): how it works

`constant-light` is about the one thing special relativity insists on: light passes you at the same speed however fast you are moving. You are always at the middle of the screen; the arrow keys change your velocity (hold one to speed up that way, the square to slow to rest), and the picture shows what that does to the world: emitters and clocks in a lab frame, with their light drawn as photons that always cross the screen at the same speed. Changing your speed changes when you see things, how long moving things look, how fast clocks tick and the colour of their light (blue-white if it is pushed up, red if stretched), but never the photons' speed. A button switches to Galilean physics for contrast, and you can ride an emitter, or fly to a different point of view along a smooth path that slows down before it nears c.

- The transforms are the Lorentz ones, `t' = γ(Δt - v·Δx/c²)`, with photon velocities composed relativistically so the result is always c. The speed bar at the bottom shows your speed against the speed of light.
- The clock is an analog dial pivoting on you at the centre, drawn faintly under the light, showing the time of day.
- In a browser: `?mode=g` starts in Galilean mode. Keys: arrows change your speed, `r` back to rest, `g` switch Lorentz and Galilean, `e` pick an emitter for the panel, `,`/`.` or `0`-`6` choose a point of view, `space` pause, `[`/`]` change speed, `d` toggle the overlay.

### Quasar (quasar): how it works

`quasar` is a model of an active galactic nucleus that you can turn to look at from any side. The angle is the one between your line of sight and the jet axis: 0° has one jet pointing straight at you, 180° the other, 90° is side-on. By default the view sweeps slowly from one end to the other (about 15 minutes for the round trip) so the same object turns from a blazar through a quasar to a radio galaxy and back. Drag the angle slider (top right), press `←`/`→`, or press `s` to stop the sweep. The zoom slider below it zooms in and out (double-click to reset to ×1). The sweep resumes 45 seconds after you last change the angle.

For every pixel a ray is marched through a disk, a dusty torus, two jets with knots and the radio lobes where the jets end, with a distant (orthographic) camera. The jets are drawn with relativistic beaming: gas at a Lorentz factor of 8 (99.2 % of the speed of light) has a Doppler factor `1 / (Γ (1 - β cos θ))` that makes the jet coming toward you brighter and bluer and the one going away dimmer and redder. The knots are placed by retarded time, so their apparent speed on the screen is the true `β sin θ / (1 - β cos θ)`, which reaches 8 times the speed of light about 7° from the axis. The torus is a soft ring of dust rather than a hard-edged wedge: from about 60° it starts to dim the disk and the nucleus, by half at 80°. The panel gives the angle, what the object would be called from there (blazar, quasar or radio galaxy), the Doppler factor, the real brightness ratio of the two jets, and the apparent and true speed of the knots.

- The picture uses the real jet beaming power (2.7 = 2 + α, with a floor that stands for a slower, unbeamed sheath), so looking down a jet makes it dazzling and the far jet stays visible. The panel quotes the real ratio, which at 35° is about 460 to one.
- Sizes are schematic: the disk is 1 across, the torus 3 and the jets 9.6 long, which is not to scale. The knots leave every 24 seconds.
- The renderer needs WebGL 2 and half-float render targets, and was not timed on a GPU (only in a software renderer); `?px=1.2e6` lowers the render resolution.
- In a browser: `?angle=35` starts at (and holds) one angle, `?roll=68` sets the tilt of the picture, `?zoom=1.2` starts at that zoom, `?t=<unix seconds>` freezes one moment, `?bloom=0..3`, `?dev` shows a debug overlay. Keys: `space` pause, `[`/`]` change speed, `←`/`→` angle, `s` sweep, `r` reset, `d` toggle the overlay.

### Half-Life (half-life): how it works

`half-life` is a lattice of 2400 atoms, each one a nucleus that can decay. An atom has no memory: in every second it has the same chance of going, so its decay time is drawn once, as `τ = −T½ · log₂(u)` for a uniform random `u`. That gives `P(τ > t) = 2^(−t/T½)` exactly, so the number still standing follows `N(t) = N₀ · 2^(−t/T½)`. The draws are a hash of the atom's number and the sample's number, so the scene keeps no state: any moment shows the same sample.

- The clock is an analog dial centred on the lattice: its face sits behind the atoms and its hands over them, showing the time of day with a seconds hand, as in the other scenes of this collection.
- The graph is the measured count, a staircase with one step per decay, over the dashed ideal curve. It is the sum of many single random events, so it only looks smooth for many atoms. The decay rate on the panel is `λN`, with `λ = ln 2 / T½`.
- Time is scaled: the half-life is `24 s` by default, so a decay can be watched. `?half=` sets it. Each sample is prepared again after eight half-lives (0.4 % of the atoms are left by then).
- In a browser: `?half=60` sets a longer half-life, `?t=<unix seconds>` freezes one moment, `?dev` shows a debug overlay. Keys: `space` pause, `r` back to real time, `d` toggle the overlay.

### Entropy (entropy): how it works

`entropy` is a box of 1000 particles, each one a random walker that reflects off the walls. They start packed into one corner cell, the most ordered state the box can be in. The box is coarse-grained into a 5 × 5 grid, and a macrostate is only the number of particles in each cell. The number of particle arrangements that give those counts is `W = N! / ∏ nᶜ!`, and Boltzmann's entropy is `S = k ln W`. The walk does not prefer the crowded side: there are simply vastly more arrangements with the particles spread out, so `S` climbs to its maximum and then fluctuates very slightly around it. With a million particles the fluctuations would be far too small to see.

- The panel shows `S / k = ln W`, its share of the maximum (the uniform box), the number of arrangements `W` as a power of ten, and the particles in the first cell. The graph is the entropy over the cycle, from zero to its maximum.
- Each step is a random walk, not a billiard collision, so this is diffusion rather than gas kinetics. The walk runs on a fixed 120-steps-per-second clock, so a moment in time always shows the same arrangement.
- The preparation at the start of each 120 s cycle is the one step that is not physics: it is the cycle beginning again.
- The clock is a faint analog dial centred on the box, drawn behind the particles, showing the time of day with a seconds hand.
- In a browser: `?t=<unix seconds>` freezes one moment, `?dev` shows a debug overlay. Keys: `space` pause, `r` back to real time, `d` toggle the overlay.

### Foucault Pendulum (foucault): how it works

`foucault` is a heavy bob on a long wire, seen from a tilted view over a floor of pins. The swing stays in one plane as far as the room is concerned, but the Earth turns beneath it. At latitude `φ` the plane turns clockwise (seen from above in the northern hemisphere) once every `24 h / sin φ`, which is `15.04 · sin φ` degrees an hour. At 45° that is one turn in about 34 hours; at the pole it is one a day, and at the equator it does not turn at all.

- The turn is computed from the sidereal day, `Ω = (2π / 86164 s) · sin φ`, and the bob's swing has its own (much shorter) period, so the two are separate. The data panel gives the precession period, the turns an hour and the plane's bearing.
- The ring of pins stands just beyond the bob's reach on the floor (`L sin α`), so the bob knocks them down at the ends of its swing. The fallen ones lie outward, and are stood up again once the plane has turned a quarter turn past them, which is a convenience for the picture. The faint fan on the floor is the plane's past, one line for every 2° it has turned, and the bright line is the bob's live path.
- The plane turns clockwise seen from above in the northern hemisphere (the panel's bearing, measured from north, increases). The small dial hanging at the pivot and the digital clock show the real time of day, not the sped-up time: only the Earth's turning runs at the time-lapse rate (`?speed=`, `[`/`]`), and the panel labels it `EARTH × N`.
- In a browser: `?lat=30` sets the latitude (0 to 90 degrees), `?speed=600` sets how many seconds of the Earth pass per real second (1/16 to 3600), `?t=<unix seconds>` freezes one moment, `?dev` shows a debug overlay. Keys: `←`/`→` latitude in 5° steps (hold `shift` for 1°), `[`/`]` speed, `space` pause, `r` back to real time, `d` toggle the overlay.

### Inspiral (gravitational-waves): how it works

`gravitational-waves` shows two equal black holes, 30 solar masses each, spiralling together. An orbit loses energy by sending out gravitational waves, so it shrinks and speeds up. The waves are a rotating quadrupole, so their pitch rises as the orbit tightens (the chirp), until the holes merge and the remnant rings down.

- The orbit is Peters' circular inspiral, `a⁴ = a₀⁴ − 4β·t` with `β = (64/5) μ M²` in units G = c = 1. It starts at 20 M (1,772 km) and is followed to 6 M, the innermost stable circular orbit, where the picture switches to the remnant's ringdown. The phase has a closed form, so any moment can be drawn without stored state.
- The ripples are the wave pattern in the plane of the orbit, `cos(2φ − Ψ(t − r)) / r`, with the amplitude rising as `Ω^(2/3)`, which is the strain of a chirp at a fixed distance. After merger the wave is the fundamental quadrupole mode of a Schwarzschild hole, `ω = 0.3737 / M`, with a damping time of 11.2 M. It is a picture of one polarisation, not a full ray-traced strain.
- The units are 60 solar masses: `M = 2.955 × 10⁻⁴ s` and 88.6 km. The real inspiral from 12 Hz to merger lasts 3.66 s, and the loop shows it in 60 s, so the picture runs about 16 times slower than life. Light covers 1 M in about 0.005 s of screen time, so the ringdown's 3.3 ms e-folding (11.2 M) is about 0.05 s on screen and it fades within a fraction of a second; its 201 Hz ring is shown on the graph.
- The clock is an analog dial pivoting on the merger point, showing the time of day with a seconds hand, as in the other scenes of this collection. The digital time stays in the corner.
- The thin rings are ring traces: each one is the wavefront of a single emission moment, one per half orbit (the pattern repeats twice per orbit). Its radius is how far light has travelled since then, `(τ − t_emit)` in M, so the rings spread at the true speed of light and are spaced by one wavelength (one gravitational-wave period is half an orbit).
- The graph is the gravitational-wave frequency, `Ω / π`, on a log scale, rising from 12 Hz to 73 Hz at merger. The panel gives the separation, the time to merger in real seconds, and the slowdown.
- In a browser: `?t=<unix seconds>` freezes one moment, `?dev` shows a debug overlay. Keys: `space` pause, `r` back to real time, `d` toggle the overlay.

### Slow Process — Home: how they work

Every scene in this collection is a slow, everyday process whose state is a function of local time. Nothing is stored; each frame is drawn from the clock. The digital time sits in the bottom-left corner with a small analog dial in the bottom-right, and `?t=<unix seconds>` freezes the state for screenshots.

- **Candle** (`candle`): a twelve-hour pillar candle. The wax burned so far is the fraction of the 12 hours that has passed since midnight or noon, read against twelve hour ticks on the side. Wax runs down the sides as it burns, and the runnels that reach the table harden into small pools and beads around the base. Ten seconds before 12:00 and 00:00 the flame goes out, the wick glows and a wisp of smoke rises; at the mark the burnt candle is swiped off to the right, a new one slides in from the left, and it is lit a few seconds later.
- **Incense** (`incense`): a stick that burns for one hour. Its burnt length is the minute of the hour, with the ember at the tip and smoke rising from it. A new stick appears at each :00.
- **Ink in Water** (`ink-water`): a drop of ink goes into a glass at each :00 and spreads by diffusion. The Gaussian blob widens with the minute of the hour until the water is evenly tinted by about :59. In the last 9 seconds of each hour the glass tips and pours out onto the table, rights itself, fills with clean water from a thin stream, and the new drop lands exactly at :00. A small Reset button (bottom right, or press `R`) runs the same pour-and-refill on demand and restarts the ink from a fresh drop, which then spreads at the normal pace until the next hour's sequence.
- **Tea Cooling** (`tea-cooling`): a fresh cup at 85 °C each hour cools towards room temperature by Newton's law, `T = Troom + (85 − Troom)·e^(−k·m)`, with `k` chosen so it reads about 30 °C at :59. The temperature is shown under the time and the steam thins as it cools.
- **Melting Ice** (`melting-ice`): a cube is placed at each even hour and melts over two hours. Its remaining volume is `1 − p`, where `p` is the fraction of the two-hour block elapsed. The puddle on the plate grows as it melts, and the readout gives the time left in the block.
- **Sand Glass** (`sand-glass`): an hourglass that runs for one hour. The split between the bulbs is the minute of the hour, and the glass turns over at each :00.

## Project structure

```text
AmbientClock/
├── README.md
├── .gitignore
├── install.sh                 # One-time macOS installation
├── welcome.html               # Tracked first-run page template
├── index.html                 # Gallery in Git; local wallpaper after `clock use`
├── bin/
│   └── clock                  # Explicitly curated CLI catalog
└── collections/
    ├── retro-futurist/
    │   ├── 01-Synthwave-Neon-Horizon-Final/index.html
    │   └── ... 8 more
    ├── quiet-worlds/
    │   ├── 01-Forest-Canopy/index.html
    │   └── ... 5 more
    └── space-and-time/
        ├── 01-Stellar-Cycle/index.html
        ├── 02-Solar-System/index.html
        ├── 03-Gravitational-Lensing/index.html
        ├── 04-Kerr-Black-Hole/index.html
        ├── 05-Pulsar-Time/index.html
        ├── 06-Look-Back-Time/index.html
        ├── 07-Gravity-Clocks/index.html
        ├── 08-Constant-Light/index.html
        ├── 09-Quasar/index.html
        ├── 10-Gravitational-Waves/index.html
        ├── 12-Half-Life/index.html
        ├── 13-Entropy/index.html
        ├── 14-Foucault-Pendulum/index.html
        └── slow-process-home/     # Candle, Incense, Ink in Water, Tea Cooling, Melting Ice, Sand Glass
```

**Git detail:** Root `index.html` is the tracked gallery. `clock use` overwrites it for Plash and marks that file with `git update-index --skip-worktree`, so the wallpaper does not show up as a local change. `bash install.sh` saves the committed gallery to `.backup/index.html` (untracked) and does not overwrite an existing wallpaper. `clock update` can run from any directory. It checks `origin/main` first. When there are new commits, it keeps only the clock id from `.clock-current`, puts the gallery back, fast-forwards, then runs the same copy as `clock use <id>` so a wallpaper updated in that pull is what gets installed, and reloads Plash. `.backup/index.html` is the gallery, not a saved wallpaper.

## What does the installer do?

- Creates a symlink from `~/.local/bin/clock` to this repository's `bin/clock` so Git updates automatically update the command.
- Saves any previous `~/.local/bin/clock` as a timestamped backup before replacing it.
- Adds `~/.local/bin` to `~/.zshrc` (only once) and creates a first-run `index.html` if missing.
- Saves the committed gallery to `.backup/index.html` once, and marks an already-local `index.html` as skip-worktree.
- Does **not** download dependencies, need `sudo`, or change Plash's selected monitor.

If you move/rename this repository later, run `bash install.sh` again to update the symlink.

## How switching works

1. `bin/clock` uses **explicit hardcoded arrays and paths** to define the collections. It does not discover arbitrary folders.
2. The chosen `collections/.../index.html` is copied atomically to the root `index.html`.
3. The script saves the selected clock ID to `.clock-current` (ignored by Git) and, when `index.html` is tracked, marks it skip-worktree.
4. On macOS, it runs `open -g 'plash:reload'`, using Plash's [documented URL scheme](https://sindresorhus.com/plash).

The source files under `collections/` are never modified. Your chosen background remains the root `index.html` after reboot.

## Maintaining the collection in Git

The `bin/clock` script is the **source of truth** for both menus and command names. To add a new design:

1. Put its `index.html` under a named folder in `collections/retro-futurist/`, `collections/quiet-worlds/`, `collections/space-and-time/` or `collections/slow-process-home/`.
2. Add its identifier to `RETRO_IDS`, `QUIET_IDS`, `SPACE_IDS` or `HOME_IDS` in `bin/clock`.
3. Add the matching folder path and label to the `clock_meta()` `case` statement.
4. Add an alias to `canonical_id()` if desired, then update the README.
5. Add it to `tests/smoke.sh`, and add a card plus a `thumbs/<id>.jpg` (800×450) to the gallery `index.html`.

You can version-control your own revisions to each clock separately. The command always copies the latest design from the catalog's path.

## Migration from your existing AmbientClock directory

If `~/Documents/AmbientClock` already exists, copy **the contents of this ZIP's `AmbientClock/` folder** into that existing directory, not the enclosing folder itself. Your current `index.html` may be replaced if you overwrite it during extraction, so back it up first if you want to preserve the current active wallpaper:

```bash
cp ~/Documents/AmbientClock/index.html ~/Desktop/ambient-clock-before-repo.html
```

Then run `bash install.sh`. Avoid committing your old versioned ZIP archives to Git—this package already contains the final 34 designs.

## Troubleshooting

- **`clock: command not found`:** open a new iTerm2 tab, or run `source ~/.zshrc` and confirm `~/.local/bin` is in your `PATH`.
- **Wallpaper isn't changing:** make sure Plash points to the *root* checkout folder, then run `clock reload`.
- **Preview is blocked in ChatGPT:** use `clock preview ocean` to open the HTML locally in Chrome/Safari.
- **Script doesn't reload on non-macOS:** this is expected; use `CLOCK_SKIP_RELOAD=1 ./bin/clock use forest` for local/test use.
- **To reset to the welcome page:** `cp welcome.html index.html && clock reload`.

All designs are intended as local, personal ambient wallpapers. One synthwave design may request an optional Google Font when online; it has a fallback when offline.

## Smoke test

After changing the catalog or adding designs, run:

```bash
bash tests/smoke.sh
```

This uses a temporary directory, exercises all 34 selections plus the menus and aliases, and leaves your running wallpaper untouched. No Plash process or network connection is required.
