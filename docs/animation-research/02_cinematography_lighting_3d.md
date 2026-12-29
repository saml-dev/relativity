# 3D Cinematography, Camera, Lighting & Diegetic Design — Engineering & Craft Brief

Tailored for an intuition-first, minimal-math interactive 3D Relativity course (Astra-led WebGL/Three.js + optional Baku 3D assets), starting with Concept 1: **train → baseball → train-frame light clock → platform-frame light clock → time stretches**.

---

## Core Design Decisions (Resolving Trade-Offs Up Front)

1. **One fixed semantic color grammar across every beat** (sources disagreed on frame vs. photon hues—lock this once and never swap):
   - **60% Environment (world foundation):** cool desaturated slate/steel rails, station masonry, and horizon sky; matte/low-contrast (`roughness 0.7–0.95`, bounded luminance well below `1.0`).
   - **30% Structural Context:** muted warm tungsten/timber train interior and platform deck to ground human scale and calm the Newtonian opening beats.
   - **10% Hero Physics Signals (high chroma + HDR where emissive):**
     - **Photon pulse & active light beam:** luminous cyan core (HDR `emissiveIntensity 2.5–5.0`, e.g., `vec3(0.0, 2.0, 5.0)`).
     - **Platform-frame (stretched/relativistic) path & train motion cues:** warm amber/gold (contrasts cleanly against both cool cyan and cool slate exterior). When overlaying both frames, keep the inactive prior trace as a desaturated dashed ghost at `25–35%` opacity.
     - **Baseball & Newtonian throw arc:** crisp matte vermilion/terracotta leather with cream seam relief.
     - **Diegetic clocks & rulers:** high-contrast ivory/brass markings so instruments never compete with cyan or amber.
   - Never encode meaning by hue alone—pair color with value contrast, solid vs. dashed geometry, and spatial placement. Test every beat in **grayscale** first.

2. **Two explicit inertial camera rigs, never hard-parented.** Maintain `platformRig` (locked to station origin) and `trainRig` (tracking `train.position.x + localOffset`) in world space. Blend between them smoothly—never call `train.add(camera)`, which propagates jitter and hides the inertial-frame shift.

3. **Separate motion math for cameras vs. physics.**
   - **Camera moves & parameter ramps:** critically damped springs (zero overshoot, C1/C2 continuity) or `smootherstep` (`6t^5 - 15t^4 + 10t^3`), frame-rate independent.
   - **Constant-velocity actors (train, baseball, photon):** strictly **linear** motion. Any easing makes learners subconsciously read acceleration.

4. **Preserve vertical mirror scale across the frame switch.** Never dolly-zoom *during* the Beat 3 → Beat 4 transition. Hold focal length and vertical mirror framing constant so the Pythagorean hypotenuse proof is visually indisputable. Reserve constant-framing perspective-to-ortho interpolation (`tan(fov/2) * distance = const`) exclusively as a deliberate slow toggle for entering "measurement diagram" mode within a locked view.

---

## Camera, Lens & Framing Specs

| Parameter | Spec | Rationale |
| --- | --- | --- |
| Establishing FOV (Beat 1) | `32°–38°` vertical (~55–65mm eq.) | Parallel track ties and distance markers read proportionally without wide-angle edge warp. |
| Light-clock FOV (Beats 3–4) | `28°–35°` vertical (locked identical across both beats) | Telephoto compression flattens depth so vertical vs. diagonal lengths compare honestly. |
| Horizon & Roll | `camera.up = (0, 1, 0)`, roll strictly `0°` | Prevents vestibular discomfort and motion fatigue during lateral tracking. |
| User Override | Any pointer drag, scroll, or scrubber input immediately cancels scripted camera moves | Prevents the "trapped on a rollercoaster" feeling; keep soft orbit/zoom guardrails so trails stay readable. |
| Timeline Driving | Single normalized progress float (`0..1`) evaluated inside the render loop | Never mutate camera matrices directly inside scroll/resize event callbacks. |

### Safe-Zone Framing & Responsive HUD
- **Frustum shifting over CSS clipping:** Measure live DOM overlay rects and drive `camera.setViewOffset(fullWidth, fullHeight, safeX, safeY, safeWidth, safeHeight)` so the unobstructed sub-rectangle centers the physics cleanly while preserving true world-space projection and pointer picking. Call `camera.clearViewOffset()` and `camera.updateProjectionMatrix()` whenever overlays collapse or viewports resize.
- **Frame the swept volume, not the resting mesh:** Compute bounding-box camera distance against `safeAspect = safeWidth / safeHeight` using the *full motion span* (throw-to-catch for Beat 2; emission-to-return horizontal travel for Beats 3–4): `distance = (maxDim / 2) / Math.tan(fov / 2)`, multiplied by `(objectAspect / safeAspect)` when the safe zone is narrower than the travel span.
- **Layout & orientation:**
  - *Desktop landscape:* reserve an asymmetric top or left margin for minimal copy; dock compact playback/scrub controls below the track bed so the lower mirror contact is never occluded.
  - *Portrait mobile:* dock narration as a bottom card, lift the focal target / `setViewOffset` into the upper half, and dolly back or slightly widen vertical FOV to keep horizontal travel intact.
- **Automated check:** On resize and layout tests, project key anchors (train nose, baseball release/catch, upper/lower mirrors, photon apex) via `vector.project(camera)` and assert they stay inside NDC `±0.6` to `±0.8`.

---

## Concept 1 Shot-by-Shot Staging

| Beat | Camera & Optical Flow | Visual & Audio Staging |
| --- | --- | --- |
| **1. Train speed (`d/t`)** | Elevated, locked-horizon 3/4 establishing shot (`32°–38°` vertical FOV). | Quiet, lower-contrast lighting setup so later relativistic beats land with punch. Sharp parallel track ticks and sleepers establish scale. |
| **2. Baseball velocity addition** | Lateral tracking at slight offset; no whip-pans. | Telephoto compression layers the interior throw arc directly over exterior track ticks. Attach head-to-tail 3D velocity arrows directly to the baseball and chassis in distinct hues updating live. |
| **3. Light clock — train frame** | Damped arc to locked side-on cutaway (`28°–35°` vertical FOV, `0°` roll). Floor & ceiling mirrors anchored. | Interior is the **zero-flow stillness anchor** (floorboards, window frame, seated passenger sharp). Stratify exterior parallax: fast sleepers/pillars → moderate midground → near-zero sky/horizon. Muted interior cabin hum. Photon bounces unmistakably vertically. |
| **4. Light clock — platform frame** | Hold **exact same FOV & vertical mirror height**. Blend smoothly from `trainRig` to `platformRig` (or brief 200ms soft fade if jumping scale), using eye-trace continuity so the photon bounce holds screen coordinates on transfer. Optional brief bullet-time ramp during blend. | Shift zero-flow anchor to platform tiles, station clock, and standing observer; subtly lower contrast on inactive background elements. Keep the fading ribbon trail alive so the vertical bounce visibly unfolds into a warm-amber diagonal sawtooth against a muted `25–35%` dashed vertical ghost. Introduce cooler, deeper-value exterior atmosphere + passing rail wind/Doppler cue. |
| **5. Time stretches** | Locked comparative framing preserving both mirror contacts and diagonal apex. | Paired bulkhead/station diegetic clocks visibly diverge (proper time `τ` vs. coordinate time `t`). Sync each mirror bounce with an expanding ripple ring and pitch-distinct chime (warm wood/brass tick for train clock, crisp glass ping for platform clock). Scrubbing lets learners verify both frames agree on every local event (departure, mirror hit, return). |

---

## Lighting, Depth & Stylized PBR Spec (Three.js / Baku Assets)

Treat lighting as **visual hierarchy**, not blind physical simulation—borrow Pixar's discipline of art-directed clarity inside a handcrafted science-museum look (Ciechanowski tactility).

### Lighting Rig & Shadows
- **Three-point key/fill/rim:** Warm directional key (`~30°–45°` off camera axis) + cool soft fill (never flat evenness, never crushed black cabin interiors).
- **Zero-cost Fresnel rim on hero opaque props:** Inject a view-dependent Fresnel term into `MeshStandardMaterial` via `onBeforeCompile` or TSL nodes (`pow(1.0 - saturate(dot(normalView, viewDirection)), p)`) to separate the baseball, mirror caps, and emitter cleanly without extra shadow-casting lights or transparency sorting bugs.
- **Selective lighting / layer masks:** Keep background scenery and outer glass walls from blowing out under hero rim/kick lights.
- **Softbox PMREM environment:** Build a custom `THREE.Scene` of warm/cool emissive softbox planes fed into `PMREMGenerator.fromScene()` (or start from `RoomEnvironment`) so brushed metal and mirrors read with deliberate studio highlight bands.
- **Shadow budget:** Freeze static shadow maps (`light.shadow.autoUpdate = false`), enable `receiveShadow = true` only on true contact surfaces (floor, tracks, table), and reserve live updates strictly for moving actors like the thrown baseball. Anchor wheels, mirrors, and passengers with blurred orthographic contact shadows (`512–1024px`, `frames={1}` style).
- **Aerial perspective:** Apply subtle `THREE.Fog` or `THREE.FogExp2` matched to the horizon tint so distant station pillars and rails drop in contrast and saturation behind the glass carriage.

### PBR Material Recipes & Color Pipeline
- **Brushed steel (rails, window trim, light-clock housing):** `MeshPhysicalMaterial`, `metalness: 1.0`, `roughness: 0.35–0.45`, `anisotropy: 0.7–0.9` aligned to grain, tangent-space brushed normal map, `maxAnisotropy` texture filtering to prevent shimmer during pans.
- **Warm wood (train interior, platform deck):** dielectric (`metalness: 0.0`), sRGB albedo (avoid `#000000` / `#ffffff`), `bumpScale: 0.015–0.025`, roughness map `0.35–0.7`, optional low `clearcoat`.
- **Light-clock optical glass & mirrors:** Glass covers use `transmission: 1.0`, `ior: 1.5`, `roughness: 0.03–0.06`, `thickness`, subtle Beer-Lambert `attenuationColor` / `attenuationDistance`, `opacity: 1.0`. Mirror backing is pure metal (`metalness: 1.0`, `roughness: 0.0–0.02`). **Single transmissive layer rule:** reserve full `transmission` for hero light-clock optics; use simple thin/alpha glass for outer carriage windows to avoid stacked refraction passes.
- **Baseball:** matte leather dielectric (`roughness: 0.65–0.85`), warm cream albedo just under white, subtle seam relief.
- **Tactile craft finish:** Layer three roughness frequencies (macro curvature, mid-frequency brush/grain, tight micro-grain) with broad chamfered bevels so highlights read as calm, machined bands instead of CG plastic.
- **Texture packing & color space:** Pack AO (R), Roughness (G), and Metalness (B) into one ORM texture with `THREE.NoColorSpace` (linear). Reserve `THREE.SRGBColorSpace` strictly for albedo maps.
- **Post-processing:** Cap DPR at `Math.min(window.devicePixelRatio, 2)`. Run `ACESFilmicToneMapping` + `OutputPass` with selective `UnrealBloomPass` threshold `>= 0.85–1.0` so only HDR photon pulses, bounce rings, and active beam paths bloom while steel, wood, ticks, and UI stay razor sharp.

---

## Visualizing Invisibles & Diegetic Instruments

- **Shader-driven photon pulse & trail:** Model the beam as a low-segment `TubeGeometry` (4–8 radial segments) or camera-facing ribbon with a baked normalized `aProgress` (`0..1`) vertex attribute. Animate the glowing head and `smoothstep`/`pow` tail purely in GLSL via `uTime`—never mutate vertices on the CPU. Render with `transparent: true`, `depthWrite: false`, `THREE.AdditiveBlending`, and HDR emissive multipliers (`> 1.0`).
- **Crisp procedural rulers & ticks:** Render carriage floor rulers and track distance markers with custom GLSL using `fwidth()` (`length(vec2(dFdx(x), dFdy(x)))`) inside `smoothstep()` and `mod()` so major/minor ticks stay infinitely sharp at any zoom level with zero raster blur or panning shimmer.
- **Bulkhead instruments:** Embed paired analog-style light clocks directly on the train bulkhead and platform edge (driven strictly by `τ` and `t`) plus polar radial `v/c` / elapsed-tick arcs (`atan`, `length`, `fwidth`). Keep critical glyphs self-illuminated at a consistent eye-level horizon band (~1.5m world analogue) so shadows, glare, or parallax never obscure them.
- **Progressive layering & direct scrubbing:** Start with bare unmistakable primitives (train, floor ticks, speed arrow), then layer one invisible quantity per beat—never two at once. Couple a single timeline scrubber synchronously to camera blend, train position, baseball arc, photon phase, and both diegetic clocks.

---

## Anti-Patterns to Ruthlessly Avoid

- **Default wide WebGL lenses (`45°–75°` vertical FOV):** Edge distortion falsifies the diagonal light-path comparison and breaks geometric trust.
- **Hard-parenting the camera (`train.add(camera)`) with procedural bumps:** Micro-shakes destroy the core physics message that a constant-velocity train is indistinguishable from rest.
- **Changing focal length or vertical mirror height between Beat 3 and Beat 4:** Makes it impossible to trust that the vertical leg stayed identical.
- **Dramatic fly-through sweeps, banked rolls, whip-pans, or hard interior-to-exterior cuts:** Induce simulator sickness and force learners to re-orient spatially right before the reveal.
- **Locking out user input during guided camera moves:** Always allow instant pointer/scrub interruption.
- **Framing only the stationary train mesh:** Causes thrown baseballs, diagonal trails, or mirror contacts to clip behind HUD overlays during playback.
- **High-saturation "toybox" environments or global low-threshold bloom:** Destroys the 10% accent budget, washes out ticks and windows, and muddies figure-ground separation.
- **Pure `#000000` / `#ffffff` albedos, flat default roughness, or missing `scene.environment`:** Kills bounce light, clips highlights, and turns metals/glass dead or plastic.
- **Wrong texture color spaces or stacked `transmission` panes:** Gamma-shifted roughness ruins PBR response; overlapping transmissive windows tank mobile WebGL frame rates.
- **Blanket `receiveShadow = true` or per-frame static shadow updates:** Wastes GPU fill-rate when baked/frozen shadows and cheap contact cards read cleaner.
- **CPU vertex updates for traveling pulses or `depthWrite: true` on additive trails:** Causes GC stutter and harsh orbit sorting artifacts.
- **Floating 2D corner readouts replacing diegetic clocks/rulers:** Splits gaze and disconnects `Δx`/`Δt` from physical space.
- **Ease-in-out on constant-velocity physics:** Subconsciously teaches learners that inertial frames accelerate.

---

> Note: The input payload was truncated mid-way through Report 8 (`18_*`), so Reports 9–10 were not present in the source text. This brief synthesizes all received material with no fabricated items.