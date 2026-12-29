# Classical & Disney/Pixar Animation Craft — Engineering & Craft Brief

Tailored for the interactive 3D Relativity course (Brian Cox intuition-first tone, minimal math, Astra-led WebGL/Three.js + optional Baku 3D assets), starting with Concept 1: **train → baseball → train-frame light clock → platform-frame light clock → time stretches**.

---

## Core Architecture: Decouple Physics from Presentation

Run two strictly separated layers driven by independent clocks:

- **Simulation / physics layer:** Driven solely by exact simulation time (`dt` clamped to `Math.min(dt, 0.1)` so tab switches never spike integrators or explode springs). Zero easing on constant-velocity trains, horizontal baseball velocity, or bouncing light. Interactive `v/c` (β) sliders must produce mathematically exact geometry for the instantaneous β value.
- **Presentation / framing layer:** Houses all cubic-Bézier / smoothstep easing, damped springs, cutaway fades, camera dollies, UI callouts, annotation staggers, and mirror reflection feedback. Never allow frame-rate jitter or UI smoothing to alter perceived physical speed.
- **Choreography model:** Author **pose-to-pose** explanatory states with deterministic scrubbing—never straight-ahead procedural improvisation—so every intermediate scrubbed frame remains geometrically valid.

---

## Motion Curves, Dynamics & Timing Specs

| Element | Law / Curve | Concrete Implementation |
| --- | --- | --- |
| **Train (inside measurement gate)** | Strictly linear (`dx/dt = const`) | Zero easing. Evenly spaced ties/catenary poles/brass ticks synced with live clock pulses so linear spacing visibly proves `v = d/t`. |
| **Train (outside gate only)** | Heavy ease-in/out + spring settle | Brief wheel-torque hesitation, chassis pitch-back on accel / nose-dip on braking, and 2–5 frame carriage-to-carriage coupling lag *strictly before/after* the measurement window. |
| **Baseball (Newtonian mass)** | Parabolic Y + linear X | Tight Y spacing near apex, wide at throw/catch. Constant X spacing per frame in train frame, stretched uniform `Δx` in platform frame. Three-phase thrower (anticipation pullback → sharp release impulse → follow-through) and underdamped glove/backstop recoil (`ζ ≈ 0.55–0.7`). |
| **Photon (both frames)** | Piecewise-linear triangle wave | **Zero** ease-in/out, **zero** apex deceleration, **zero** mirror dwell time, instantaneous direction reversal (sharp corners in graph editor = massless reflection). Platform frame **must** keep the exact same world-space linear speed magnitude `c`—let the diagonal arrival visibly lag behind the vertical period. |
| **Mirror / clock reflection event** | Impulse + exponential decay | Pre-launch cue: 150–300 ms highlight/dim pulse on origin marker (never delay the photon itself after trigger). On hit: 1–2 frame mirror emissive flare, exponentially decaying wavefront ring, optional `<2%` emissive compression (not cartoon recoil), crisp clock-hand tick via damped spring (`f ≈ 4–6 Hz`, `ζ ≈ 0.65`), tapering photon trail. |
| **Camera position** | Second-Order Dynamics ODE | Semi-implicit Euler spring-damper (`f ≈ 1.4–2.2 Hz`, `ζ ≈ 0.9–1.0`, `r ≈ 0.0–0.2`)—critically damped to grounded settle, zero nauseating wobble. Never use raw frame-rate-dependent `lerp(current, target, alpha)`. |
| **Camera `lookAt` target** | Slightly stiffer ODE | Lead the position dolly slightly so the eye locks onto the light clock before the camera finishes settling. |
| **Annotations & sub-assemblies** | Hierarchical stagger | Offset mechanical parts by 2–5 frames. Reveal annotations sequentially: `path → measurement bracket → clock readout`. |

**Rhythm & cognitive pacing rules:**
- Animate **one concept at a time**. Never combine camera orbit, train acceleration, photon bounce, and UI fades in the same beat.
- Alternate crisp transition "takes" with **moving holds**: lock camera and primary geometry completely still while preserving microscopic life (soft dust motes, faint emissive trail pulse, subtle rail-tie parallax fade) so holds read as deliberate tension rather than a frozen/buffering tab.
- Hold **1.5–3 seconds of silence** after the platform bounce completes and the path mismatch settles *before* delivering the punchline ("so time itself must stretch").
- **Beat-gated stepping:** Auto-pause at each concept's peak insight; require learner advance and permit live frame-toggling and scrubbing *during* the hold to eliminate the transient information effect (Sweller & Ayres) and respect segmenting (Mayer).

---

## Camera, Framing & Optical Specs

- **FOV / lens:** Lock to a compressed telephoto, near-orthographic **~28°–35° FOV** across measurement beats. Wide-angle WebGL defaults foreshorten depth and visually warp the vertical-vs-diagonal Pythagorean ratio.
- **Angles & spatial contrast:**
  - Beat 1 (`v = d/t`) and interior beats: pure side-profile silhouette / flat lateral ruler plane so spacing reads like a live diagram.
  - Platform reveal (Beat 4): elevated **30°–40°** telephoto diorama angle with mild parallax against the stationary platform so horizontal translation and diagonal light path read clearly in depth—keeping the light-clock triangle razor-sharp.
- **Continuity anchor:** Never hard-cut between train and platform frames. Transition continuously via damped camera pull-out while keeping mirror rails, train silhouette, and a persistent vertical crosshair locked as visual anchors.
- **Optics:** Subtle tilt-shift depth of field (`BokehPass` with narrow focus band centered on the hero track) and faint vignette for miniature photography feel—mirrors, photon, and diagonal triangle must remain tack-sharp.
- **UI safe zones:** Reserve deliberate negative space above the train roofline or below the platform deck for scrubbers, synchronized clocks, and captions. Never float cards or equations across the bouncing light silhouette.

---

## Diorama Staging, Lighting & Materials (Three.js + Baku)

Build a **bounded architectural cutaway diorama** on a chamfered walnut/slate plinth—never an infinite white void or a dark neon sci-fi grid. Give walls, floor joists, and rails chunky simplified bevels and visible thickness; keep fasteners and texture scale consistent to a handcrafted miniature.

- **Cutaway carriage:** Glass-and-frame cross-section with a dark, low-detail interior back wall acting as a quiet **rest area** so the photon, guide rail, and baseball hold peak luminance contrast.
- **Tone mapping & palette:** `ACESFilmicToneMapping` with a restrained, warm daylight palette (cream, terracotta, brushed brass, slate). Contrast beats neon saturation.
- **Material response (packed ORM maps, no flat `0`/`1` roughness):**
  - Enameled tin/wood train body: satin-matte roughness `0.45–0.65`, subtle dust/edge-wear/seam breakup.
  - Brushed brass/steel bogies & rails: high metalness, directional roughness.
  - Baseball: stitched matte leather/rubber.
  - Light-clock mirrors: crisp optical glass / silvered plates with restrained rim light.
  - Ambient occlusion: push crevice/map AO intensity slightly elevated (`1.2–1.5`) in rail crevices, window frames, and platform joints.
- **Lighting & grounding:** Single warm directional sun (`PCFSoftShadowMap`) + cool sky/studio fill via soft PMREM/overcast HDRI + tight `ContactShadows` under every resting and moving object. The train's ground shadow and the baseball's drifting floor shadow do real spatial work proving distance over time.
- **Value structure & color identity:** Lock persistent hues across every beat and hold (constant hue for the photon, distinct hues for vertical proper distance vs. diagonal coordinate distance, matched hues per clock).
- **Mandatory grayscale QA pass:** Desaturate the WebGL viewport and inspect at thumbnail size before fine-tuning textures. If the photon, mirrors, train nose, and platform reference clock do not separate unmistakably on **luminance alone**, fix lighting/values first.

---

## Visual Proof Mechanics ("Show, Don't Tell")

- **Stroboscopic "onion-skin" tick dots (equal `Δt`):** Expose crisp, faint breadcrumbs spaced strictly by simulation time intervals. Learners visually verify uniform train ticks, bunched baseball apex ticks vs. wide X ticks, and **identical per-tick spacing** along both the short vertical beam and the long diagonal hypotenuse—proving `c` didn't change while total ticks multiplied.
- **Persistent vertical ghost overlay:** When switching to Beat 4 (platform frame), retain Beat 3's vertical path as a faint ghost reference overlaid directly beside the glowing diagonal sawtooth trail. Never erase prior geometry and ask working memory to compare it from memory.
- **Dual anchor clocks:** Always display proper time (train clock) and coordinate time (platform clock) side-by-side with matched spacing during the time-dilation reveal so slowed ticks read as a geometric necessity of constant `c`, not cinematic slow motion.

---

## Concept 1 Beat-by-Beat Staging Blueprint

1. **Beat 1 — Moving train (`v = d/t`):** Pure side-profile silhouette. Anticipation and acceleration finish *before* the gate; inside the gate, cruise strictly linearly past evenly spaced ties/brass ticks with synced pulse cues and crisp ground shadow.
2. **Beat 2 — Baseball inside train:** Dim exterior scenery/contrast so the thrower, interior reference frame, and parabolic arc dominate. Let the interior vertical-ish throw read cleanly first; then introduce the stretched platform-frame parabolic arc and wider `Δx` ghost dots.
3. **Beat 3 — Light clock (train frame):** Smoothly quiet/desaturate carriage details into a mid-tone silhouette. Photon owns peak luminance. Run a steady metronomic triangle-wave loop (zero apex ease, crisp bounce flare/ring/clock tick) until the rhythm is internalized.
4. **Beat 4 — Light clock (platform frame):** Continuous damped camera pull-out with shared crosshair/rail anchor. Render the train shell semi-transparent or dark-outlined against the calm stationary platform; keep Beat 3's vertical trace ghosted in place. Fire the photon at the **identical linear speed `c`** along the diagonal hypotenuse so the top-mirror bounce visibly arrives later.
5. **Beat 5 — Time stretches (revelation hold):** Settle into a moving hold with vertical vs. diagonal trails overlaid and both clocks visible side-by-side. Give 1.5–3 seconds of silence before the intuition punchline; hold for learner-paced scrubbing and frame toggling before surfacing any equation.

---

## Anti-Patterns to Ruthlessly Avoid

- **Easing inertial physics:** Never apply `ease-in-out` or `smoothstep` to a cruising train, horizontal baseball velocity, or bouncing photon—viewers immediately read curvature as force/acceleration/mass.
- **Fake constant period:** Never speed up the photon along the diagonal to match the vertical round-trip time. That breaks the central postulate and destroys time-dilation intuition.
- **Cartoon deformation on physics actors:** Never squash/stretch the photon, baseball (beyond subtle glove catch feedback), or train car, and never add wind-up delays or mirror recoil. Accidental deformation visually mimics Lorentz length contraction before it is taught.
- **Wide-angle foreshortening:** Never compare vertical vs. diagonal light paths with default wide FOV (`>40°–45°`).
- **Hard cuts & erased references:** Never cut abruptly between train and platform frames or hide the vertical trail when entering Beat 4.
- **Telling before showing:** Never reveal formulas, multi-line cards, or narration punchlines before the visual path contrast lands—and never auto-advance past Beat 5 on a fixed timer.
- **Sci-fi neon or white-void aesthetics:** Avoid black grids with heavy additive bloom (signals magic, not physics) and sterile flat-white voids (kills contact grounding and scale cues).
- **Over-processed diorama optics:** Keep `BokehPass` blur and emissive bloom restrained; never soften the mirrors, photon pulse, or triangle edges.
- **Flat materials / missing occlusion:** Never leave roughness at `0` or `1`, skip `ContactShadows`, or omit crevice AO.
- **Visual noise & simultaneous motion:** Avoid detailed brick stations, passing trees, billowing steam, simultaneous camera orbits/accel/UI fades, or bouncy camera overshoot (`ζ < 0.7`) during explanation beats.
- **Frame-rate bugs:** Never use raw `dt`-unaware `lerp` or unclamped `dt` in springs/integrators.
- **Color-only encoding:** Never distinguish vertical vs. diagonal paths strictly by hue without luminance separation.
- **Dead freezes & unanchored slow-mo:** Avoid completely motionless pauses (use moving holds) and never slow down the train clock without the platform clock visibly ticking beside it.

---

*Coverage note: The input payload delivered complete reports 01–06 and the body of 07 before truncating inside report 07's sources; reports 08–10 were not present and are not extrapolated here.*