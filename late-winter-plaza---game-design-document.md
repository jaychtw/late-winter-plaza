# Game Design Document: Late Winter Plaza

**Version:** 1.0 (Reverse-Engineered from `late_winter_plaza.html`)\
**Genre:** First-Person 3D Atmospheric Mystery / Interactive Memorial\
**Platform:** Web Browser (HTML5 / WebGL / Three.js r128)\
**Architecture:** Single-file, zero-asset-dependency prototype (all geometry, textures, audio, and shaders generated procedurally)

---

## 1. High Concept & Thematic Direction

**Late Winter Plaza** is a short, solemn first-person atmospheric mystery set in a quiet civic memorial courtyard at night. Returning to retrieve a girlfriend's dropped keychain triggers a sudden, impenetrable fog and wakes a physical Plaza Clock counting down from `05:00`. To break the mist before time expires, the player must restore dignity and truth to the monument across five modular rituals.

### Narrative & Symbolic Framing ("Those Who Know Will Know")

* **Tone:** Grounded, respectful, melancholic, and eerie—avoiding cheap jumpscares or explicit political/historical names.
* **Coded Lore:** Rather than referencing explicit dates or real-world organizations, the monument uses stylized ink-wash illustrations, modernist architectural symbolism (a split bronze bell, staggered basalt/verdigris fins), and restrained copy evoking late-winter remembrance and erased memory.

---

## 2. Core Gameplay Loop & State Machine

The game operates on a six-state finite state machine (`STATE`):

| State | Environment & Lighting | Player Objective & Mechanics | Exit Condition |
| :--- | :--- | :--- | :--- |
| **`TITLE`** | Live 3D night-lit plaza; camera orbits centerpiece sculpture (`r = 16.5`). | Read premise & controls; click **Enter the Plaza**. | Transitions to `NIGHT`. |
| **`NIGHT`** | Calm evening (`fog.density = 0.02`), warm streetlamps, idle clock (`23:55`). | Free scouting phase with no timer. Locate and pick up the glinting keychain near the reflecting pool steps. | Picking up keychain triggers `FOGGY`. |
| **`FOGGY`** | Dense mist sealing exits; streetlamps dim; Plaza Clock wakes at `05:00`; HUD Sound Meter & Charm Light unlock. | Complete all **5 modular puzzles** in any order, then ignite the **Central Memorial Flame**. | Central Flame lit $\rightarrow$ `DAWN`. Clock hits `00:00` $\rightarrow$ `LIMBO`. |
| **`DAWN`** | Sky & fog crossfade to pale morning light; morning birdsong plays; girlfriend walks into view (`"You found my keychain! THANK you."`). | Playable slow-walk (`0.45x` speed) during 7.2s resolution sequence. | Transitions to `ENDED` (Dawn Overlay + Run Stats). |
| **`LIMBO`** | 8.0s playable non-Euclidean Atmospheric Collapse + 1.5s static hold (see Section 6). | Movement slows (`0.65x`, decaying to `0` after `6.0s`) as the plaza folds inward. | Transitions to `ENDED` (Limbo Overlay). |
| **`ENDED`** | Static or dawn backdrop with modal overlay. | View completion stats (Dawn) and choose **Play Again** or **Exit** to Title. | Resets plaza state. |

---

## 3. Controls, Ergonomics & UI Systems

### Input Mapping

* **Movement:** `WASD` or Arrow Keys (`5.0 u/s` base walk; hold `Shift` for `7.1 u/s` brisk walk).
* **Camera Look:** Mouse look via Pointer Lock API (with automatic click-and-drag fallback if Pointer Lock is unavailable).
* **Interact:** `E` or `Left Click` (raycast reach: `4.5` units). Hold `2.5s` to silence the hidden radio.
* **Cancel Photo Selection:** `Right Click` (or re-clicking the selected frame).
* **Keychain Charm Light:** `F` toggles a close-range warm point light (`intensity = 1.15`, `distance = 7.5`) attached to the camera during `FOGGY` mode.
* **Pause / Back:** `Esc` closes the Plaque inspection modal or toggles the Pause menu.

### Ergonomics & Settings

* **Auto-Pause:** Listens to `document.visibilitychange` and automatically pauses during `NIGHT` or `FOGGY` if the player switches tabs so the timer never drains unfairly.
* **Pause Menu Controls:** Mouse Sensitivity slider (`0.4–2.2`), Master Volume slider (`0–1`) + Mute toggle, Head Bob toggle (`ON/OFF`), Ritual Tracker HUD mode (`Minimalist` hidden vs. `Guided` checklist), and a collapsed **Playtest / Debug** drawer (`Trigger Fog Now`, `Test Dawn Ending`, `Test Limbo Collapse`).
* **WebGL Fallback:** Displays a clean diagnostic overlay if Three.js or WebGL fails to initialize.

---

## 4. Environment & Spatial Layout

The courtyard is a circular plaza (`radius = 32`, walkable boundary `r = 22.3`) with circle and AABB axis-sliding collision.

### Key Landmarks

1. **Modernist Centerpiece Sculpture (`0, 0, 0`):**
   * Multi-tiered dark basalt reflecting basin (`r = 6.6`) with animated water ripple ring (`r = 3.2–6.25`), south access bridge, and 8 radial brass pavement inlays acting as subtle fog wayfinding.
   * **Five Asymmetrical Curved Monolith Fins:** Procedurally extruded along `CatmullRomCurve3` paths in alternating dark basalt and oxidized verdigris bronze with burnished brass edge trims.
   * **Suspended Split Cast-Bronze Sphere:** Two openwork hemispherical halves hung from the fin tips via tension cables above the central stone altar and sheltered Central Memorial Candle.
2. **Physical Plaza Clock Pillar (`0, 0, -14.2`):**
   * Replaces any HUD countdown timer. Features a high-DPI dynamic canvas showing an analog clock face and retro amber LED readout (`05:00` $\rightarrow$ `00:00`).
   * Emits a sharp mechanical *CLACK* at every minute boundary and whenever a player incurs a plaque penalty.
3. **Revisionist Plaque Pedestal (`0, 0, 7.6`):** Recessed stone slab facing south.
4. **East Memorial Gallery Wall (`11.2, 0, -1.0`):** Warmly spotlit stone wall housing the three archival frames and always-visible brass plaques.
5. **Perimeter Props:** 6 streetlamps (`r = 17.5`), 4 stone benches, 6 banyan-style trees with aerial roots, a distant colonnade pavilion (`-14, -21`), a park utility box (`-19.5, -2.5`), and a dark-green park trash bin (`-7.8, 12.2`).

---

## 5. Modular Puzzle Specifications

All five puzzles are strictly independent and can be completed in any order. Each completed puzzle grants a permanent fog-density relief (`-0.008`, capped at `0.025`).

### Puzzle 1: Perimeter Candles

* **Setup:** 5 unlit wax candles placed around the reflecting pool steps.
* **Mechanic:** Single interaction (`E` / Click) strikes a match and ignites the candle.
* **Payoff:** Each lit candle creates a permanent flickering warm point light (`distance = 14`), carving safe visual anchors through thickening fog.

### Puzzle 2: Revisionist Plaque (Peel-the-Lie)

* **Setup:** Inspecting the south pedestal opens a 3-panel stone slab overlay. Two panels are false vinyl overlays; one is authentic carved stone.
* **Content:**
  * **Panel A (False Sticker):** *"Late winter celebrates the joyful arrival of the island’s new guardians."* $\rightarrow$ Peels to reveal: *"Late winter remembers the silence that took an entire generation."*
  * **Panel B (True Stone):** *"It began at dusk beside a small street vendor’s overturned cart."*
  * **Panel C (False Sticker):** *"This quiet park has known only unbroken peace and public harmony."* $\rightarrow$ Peels to reveal: *"For forty winters, no one dared speak aloud what happened here."*
* **Penalty:** Attempting to peel Panel B scrapes solid stone, increments `mistakesMade`, flashes chromatic aberration, triggers a loud Plaza Clock clack, and deducts **15 seconds** from the clock.

### Puzzle 3: Old Pictures (Memorial Gallery Wall)

* **Setup:** 3 procedural ink-wash archival illustrations mounted side-by-side on the East Gallery Wall, initialized out of order (`(idx + 1) % 3`). Large, always-visible engraved brass plaques sit directly beneath each frame:
  * **I. THE DUSK SPARK:** *"A tipped wooden cart under rain-slick streetlamps."*
  * **II. THE VOICE IN THE TREES:** *"A stone broadcast house standing beside the park pond."*
  * **III. THE LONG WINTER:** *"White lilies laid before an empty stone plinth in mist."*
* **Mechanic:** Click a frame to select it (pulsing 3D amber border + bottom HUD cue); click a second frame to swap with a wooden thud and soft flash. Correctly placed photos illuminate a subtle golden corner sheen on their brass plaque. All three lock with a chime once solved.

### Puzzle 4: Plaza Litter

* **Setup:** 5 small litter items scattered across the courtyard (*Crushed Can, Crumpled Wrapper, Paper Cup, Discarded Flyer, Glass Bottle*).
* **Mechanic:** Multi-item stack pickup (collect any number, deposit all carried items in a single trip at the Park Trash Bin with a metallic bin-flap SFX).

### Puzzle 5: Hidden Broadcast Radio

* **Setup:** A small vintage transistor radio spawns randomly in 1 of 4 obscure perimeter spots (behind utility box, banyan roots, outer wall corner, or stone bench).
* **Tracking:** Driven by dual-axis proximity + look-angle math:
  * **3D Stereo Audio:** Procedural AM static + LFO-modulated muffled voice cadence panned dynamically via `StereoPannerNode`.
  * **HUD Sound Meter:** Bottom-left dB bar (`14–100 dB`) with color-coded thresholds and a trembling analog VU needle.
* **Mechanic:** Aim at the radio and hold `E` / Left Click for `2.5` seconds (tracked by a circular SVG progress ring) to shut it off.

### Climax: Central Memorial Flame

* Attempting to light the sheltered central altar candle before all 5 puzzles are solved triggers a cold winter gust (`playWindSnuff`) and reports how many restorations remain.
* Once all 5 puzzles are solved, lighting the flame triggers the **`DAWN`** ending.

---

## 6. Escalation & Limbo Atmospheric Collapse

* **Fog Density:** Scales smoothly upward from `0.048` as remaining time drops, offset by `fogRelief` from solved puzzles.
* **75%–35% Time Left:** Subtle low tension drone (`55 Hz` triangle wave) fades in.
* **Under 35% Time Left:** Tension drone intensifies and perimeter streetlamps begin flickering erratically.

### Limbo Collapse Sequence (`00:00`)

Triggered when `timeRemaining <= 0`, executing a 4-phase shader and audio collapse:

1. **Phase 1 — Vacuum Snuff (`0.0s – 1.2s`):** All candles, streetlamps, and core lights extinguish instantly. A `0.14s` negative cyan screen flash fires alongside a sub-bass pressure drop (`115 Hz` $\rightarrow$ `26 Hz`) and a rising `40 Hz` concrete groan.
2. **Phase 2 — World-Space Horizon Fold (`1.2s – 3.8s`):** Every scene material injects a shared vertex displacement shader:

   $$
   y_{\text{offset}} = k(t) \cdot \|\mathbf{p}_{xz} - \mathbf{c}_{xz}\|^2
   $$

   where $k(t)$ ramps quadratically to `0.038`, bending the flat courtyard upward into an inverted stone bowl. Simultaneously, the two halves of the suspended split bronze bell pull apart (`±0.85` units) and tremble.
3. **Phase 3 — Temporal Shear & Inversion (`3.8s – 6.2s`):** The Plaza Clock flares blinding amber and whips its hands backward; a sweeping directional light rotates overhead; camera FOV stretches (`68°` $\rightarrow$ `92°`); post-processing ramps radial chromatic aberration (`1.15`) and posterized photographic-negative bone/charcoal inversion (`0.92`). Ash particles freeze (`3.8s–4.4s`), then accelerate upward.
4. **Phase 4 — Signal Erosion (`6.2s – 9.5s`):** Player movement decays to zero. A screen-space Voronoi + monochrome static snow + CRT scanline shader eats the frame inward while white noise rises and a `420 Hz` dead-carrier tone pitch-bends down toward silence. At `9.5s`, the **Consumed by Limbo** overlay appears.

---

## 7. Procedural Audio & Rendering Architecture

* **Procedural Textures:** All surfaces (`createStoneTexture`, `createVerdigrisTexture`, `createWaterRippleTexture`, `createArchivalArtTexture`, `createBrassPlaqueTexture`, and `drawPlazaClock`) are rendered via offscreen HTML5 `<canvas>` elements—requiring zero external image files.
* **Web Audio Synthesizer (`SoundEngine`):** Pure Web Audio API graph with master volume/mute bus, filtered pink/white noise generators, stereo-panned AM broadcast, stride-synced footsteps, foley SFX (match, vinyl tear, stone scrape, wood swap, bin flap, clock clack), Dawn birdsong timer, and Limbo synthesis.
* **Post-Processing Pipeline:** Renders the 3D scene into a Retina-capped `WebGLRenderTarget` (`pixelRatio <= 2`) and composites a single full-screen `ShaderMaterial` quad handling vignette, cyan flash, radial chromatic aberration, negative posterization, and Voronoi static erosion.