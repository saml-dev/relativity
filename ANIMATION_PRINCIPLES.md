# Animation Principles — Interactive 3D Relativity Course

This playbook defines the creative, visual, pedagogical, and technical contract for building an interactive 3D Relativity course starting with **Concept 1** (moving train → baseball throw → train-frame light clock → platform-frame light clock → time stretches). It is written for the director, orchestrator, Astra (Three.js / R3F / GLSL), and Baku (headless Blender `.glb` assets).

---

## 1. North Star & Tone

Every lesson is an interactive 3D diorama you can scrub — built to make the weirdness of relativity *felt* in the gut before it is named or written as algebra.

- **Brian Cox warmth, not textbook authority.** Treat physics like a detective story set in a real, tactile world. Start from grounded human intuition (riding a train, tossing a ball), honor everyday reasoning so its breakdown lands cleanly, and end by gesturing toward the deeper mystery of spacetime rather than throwing a quiz at the viewer.
- **Pixar / Ciechanowski tactile craft.** Aim for the physical calm of a handcrafted science-museum model photographed in late-afternoon light — chunky bevels, brushed brass, matte wood, clean shadows, and optical glass. Never dark sci-fi grids, neon wireframes, or sterile infinite white voids.
- **Build the bridge before naming the thing.** Strict reveal order: everyday motion → committed prediction → contradiction felt visually → right-triangle geometry → name ("time dilation") → shorthand notation (`τ`, `t`, `γ`). Never open with Einstein's postulates or formulas.
- **One unified style decision before scaling.** Concept 1 exists to lock our lighting, color grammar, camera rig, shader craft, and pacing. Keep length contraction, relativity of simultaneity, and matrix math strictly out of Concept 1.

### Decisions Locked Across the Stack

| Tension | Committed Call | Rationale |
| --- | --- | --- |
| Tone mapping | **AgX** (`ToneMappingMode.AGX`) everywhere | Bright HDR photon pulses roll off cleanly toward crisp white instead of clipping into harsh neon yellow/cyan like ACESFilmic. |
| Mood / lighting | **Golden-hour architectural diorama** | Warm low-angle daylight grounds Beats 1–2 with human warmth; cooler slate shadows and a quieted carriage back wall give Beats 3–4 crisp luminous contrast without dark-space cliché. |
| Stage continuity | **One persistent WebGL scene & canvas** | Hard cuts between train and platform invite skepticism that parameters changed. Every transition interpolates continuously in one world space. |
| Physics math | **Closed-form analytic `state = f(t, β)`** | Never integrate `dt` step-by-step for core pedagogy. Forward play, reverse scrubbing, pausing, and live `β` drags stay exact with zero drift. |
| Camera control | **Preset-first side elevation + bounded drag** | Perspective skew destroys geometric proofs. Default to locked telephoto side views for comparisons; allow subtle constrained orbit with one-tap snap back. |
| Audio / text mode | **Silent-first, diegetic labels, zero caption walls** | 2–5 word world-anchored labels + keyframe-synced single-line prompts. Full transcripts live behind an opt-in narration toggle. |

---

## 2. Disney/Pixar Animation Principles Adapted for Interactive 3D Physics

Animation craft serves honesty here, never decoration. Every easing curve has meaning: viewers instinctively read deceleration as friction, curvature as force, and squash as mass or length contraction.

### Decouple Physics from Presentation

Run two strictly separated layers driven by different clocks:

1. **Simulation / physics layer (stateless, closed-form):** Driven purely by canonical simulation time `t` and parameters (`v`, `u`, `β = v/c`, mirror height `L₀`). Zero easing on inertial motion. Interactive `v/c` sliders produce exact instantaneous geometry even while paused.
2. **Presentation / framing layer (clamped `dt` springs):** Driven by `dt = Math.min(rawDt, 0.05)`. Houses camera dollies, frame transitions, cutaway fades, thrower anticipation/follow-through, glove recoil, clock-hand ticks, and mirror flash decay. Never let frame jitter or UI smoothing alter perceived physical speed.

### Motion Curves & Timing Specs

| Element | Curve / Law | Concrete Implementation |
| --- | --- | --- |
| **Train (inside measurement gate)** | Strictly linear (`dx/dt = const`) | Zero easing. Evenly spaced track ties, catenary poles, and brass ticks synced to clock pulses visually prove `v = d/t`. |
| **Train (outside gate only)** | Heavy ease-in/out + spring settle | Wheel-torque hesitation, chassis pitch-back on accel / nose-dip on braking, and 2–5 frame coupling lag *strictly before/after* the measurement window. |
| **Baseball (Newtonian mass)** | Parabolic `y` + linear `x` | Closed-form projectile arc: tight `y` spacing near apex, wide at throw/catch, constant `Δx` per frame in train frame, stretched uniform `Δx` in platform frame. Three-phase thrower (anticipation pullback → sharp release → follow-through) and underdamped glove recoil (`ζ ≈ 0.55–0.7`). |
| **Photon (both frames)** | Piecewise-linear triangle wave | **Zero** ease-in/out, **zero** apex deceleration, **zero** mirror dwell, instantaneous direction reversal (sharp corners in velocity space = massless reflection). Identical world-space speed magnitude `c` in every frame. |
| **Mirror / clock reflection** | Impulse + exponential decay | Pre-launch cue: 150–300 ms highlight pulse on origin marker (never delay the photon after trigger). On hit: 1–2 frame flare, exponentially decaying wavefront ring, optional `<2%` emissive compression (no cartoon recoil), clock-hand tick via damped spring (`f ≈ 4–6 Hz`, `ζ ≈ 0.65`). |
| **Camera position** | Critically damped spring ODE | `smoothTime` exponential decay / Padé spring (`f ≈ 1.4–2.2 Hz`, `ζ ≈ 0.9–1.0`, zero overshoot). Never raw `lerp(a, b, alpha)`. |
| **Camera `lookAt` target** | Slightly stiffer spring ODE | Leads the position dolly slightly so the eye locks onto the light clock before the camera finishes settling. |
| **Annotations & sub-assemblies** | Hierarchical stagger | Offset mechanical reveals by 2–5 frames. Sequence annotations strictly: `path → measurement bracket → clock readout`. |

### Core Principles Adapted

- **Timing & Spacing:** Uniform spacing *is* the proof of constant velocity. Never cheat spacing to make a shot "snappier."
- **Squash & Stretch (Banned on Physics Actors):** Never squash or stretch the photon, cruising train, or baseball in flight. Accidental deformation reads as Lorentz length contraction before it is introduced. Reserve subtle compliance strictly for the catching glove/backstop.
- **Anticipation & Follow-Through:** Use human/mechanical anticipation only to clarify *when* an action starts (thrower wind-up, emitter pre-pulse). Never add hesitation or rebound to light.
- **Staging & One Concept Per Beat:** Never overlap a camera orbit, train acceleration, photon bounce, and UI reveal in the same beat. Isolate one visual variable at a time so attention never fractures.
- **Pose-to-Pose Determinism:** Choreograph key explanatory states (`applyBeatState(beatIndex, localT, params)`) rather than straight-ahead procedural motion so every scrubbed intermediate frame is geometrically valid.
- **Moving Holds & Beat-Gated Stepping:** Alternate crisp transitions with deliberate pauses where camera and primary geometry lock still while subtle life remains (faint photon breath, quiet mirror halo, warm contact-shadow grounding — never distracting floating dust snow). Auto-pause at each beat's peak insight; require learner advance and permit live scrubbing during holds.
- **The Paradox Silence (1.5–3 s):** Right as the platform-frame diagonal photon strikes the ceiling mirror for the first time, drop audio and hold **1.5–3 seconds of quiet** with extraneous UI dimmed before introducing the punchline ("so time itself has to stretch").
- **Secondary Action & Audio Arc:** Optional, user-toggleable sound reinforces time without narration clutter: muted cabin hum and steady metronomic pulse inside the train; warm wood/brass tick for proper time (`τ`) vs. crisp glass ping for coordinate time (`t`), audibly stretching apart as `v/c` climbs.

---

## 3. 3D Cinematography, Lighting, Materials & Color Script

Think handcrafted museum diorama lit like cinema — crisp figure-ground hierarchy, calm matte materials, and optical clarity that makes geometry indisputable.

### Staging Environment

Build a **bounded architectural cutaway diorama** resting on a chamfered walnut/slate plinth. Give carriage walls, window mullions, floor joists, and rails chunky simplified bevels and visible thickness. The cutaway carriage opens to a quiet, dark, low-detail interior back wall that acts as a visual rest area so the photon, guide rail, and baseball hold peak luminance contrast.

Keep the world ruthlessly clean: zero passing trees, brick clutter, luggage, birds, ads, passengers, or billowing steam. Include at most one minimal stylized silhouette observer/thrower strictly as human-scale and action anchor.

### Locked 60 / 30 / 10 Semantic Color Grammar

Lock these assignments across the entire course so learners build instant visual muscle memory. Never reassign a hue between beats.

- **60% World Foundation (low chroma, `roughness 0.7–0.95`, luminance `< 1.0`):** Cool desaturated slate, steel rails, stone ballast, and twilight-edge horizon sky. Distant pillars and ties recede via subtle horizon-matched `THREE.Fog` / `FogExp2`.
- **30% Structural Context:** Warm muted walnut/timber plinth and platform deck, ivory/cream enamel trim, brushed brass fixtures — establishes Earthly warmth and human scale.
- **10% Hero Physics Signals (high chroma; HDR strictly on light):**
  - **Photon pulse core (both frames):** Luminous cyan (`toneMapped: false`, HDR `emissiveIntensity: 2.0–4.0`). Identical identity in both frames so learners trust it is the *same* photon.
  - **Proper vertical path & proper clock (`τ`):** Cool cyan/ivory accent.
  - **Train velocity `v`, horizontal displacement, diagonal hypotenuse callout & coordinate clock (`t`):** Warm amber/gold. Contrasts cleanly against both cyan light and cool slate exterior.
  - **Baseball & Newtonian arc:** Matte vermilion/terracotta leather with cream raised seams.
  - **Inactive ghost reference:** Desaturated dashed line at `25–35%` opacity.

**Redundancy & Grayscale QA Rule:** Never encode meaning by color alone. Pair every semantic cue with value contrast, geometry (solid vs. dashed), and screen placement. Desaturate the viewport to grayscale and check at thumbnail size before fine-tuning textures — if the photon, mirrors, train nose, and both clocks do not separate unmistakably by **luminance alone**, fix lighting and values first.

### Camera, Lens & Rig Specs

| Parameter | Spec | Rationale |
| --- | --- | --- |
| Beat 1 establishing FOV | `32°–38°` vertical (~55–65mm eq.) | Elevated 3/4 view settling to side profile; parallel ties read proportionally without edge warp. |
| Beats 3–4 light-clock FOV | `28°–35°` vertical (**locked identical** across both) | Telephoto compression flattens depth so vertical leg vs. diagonal hypotenuse compare honestly. |
| Horizon & roll | `camera.up = (0, 1, 0)`, roll strictly `0°` | Prevents vestibular fatigue during lateral tracking. |
| Inertial rigs | Separate `platformRig` and `trainRig` | Blend in world space — **never** `train.add(camera)`, which propagates jitter and hides frame shifts. |
| Scale lock on switch | Hold focal length & vertical mirror height constant | Never dolly-zoom *during* Beat 3 → Beat 4. Reserve ortho/perspective constant-framing ramps (`tan(fov/2) * d = const`) only for an explicit "diagram mode" toggle. |
| Eye-trace continuity | Anchor photon/mirror screen coords on transfer | The viewer's eye never has to hunt across the screen during the reference-frame reveal. |
| User override | Any drag/scroll/scrub cancels scripted moves | Never trap the learner on a rollercoaster; restore via gentle snap-back or idle decay. |

Optics stay restrained: use subtle vignette and narrow tilt-shift DoF *only* if the mirrors, photon pulse, and diagonal triangle remain razor sharp. When in doubt, drop blur entirely.

### Lighting Rig, Shadows & Material Recipes

Treat lighting as hierarchy, not blind simulation:

- **Three-point golden-hour rig:**
  - *Key:* Warm low-angle `DirectionalLight` (`~30°–45°` off camera axis), `castShadow = true`, `2048×2048` shadow map, tight orthographic frustum tracking the active train/platform zone.
  - *Fill:* Shadowless cool twilight light opposite the key; gently dip ambient/fill in Beats 3–4 while keeping warm interior bounce readable.
  - *Rim:* Soft backlight + zero-cost view-dependent Fresnel term injected via `onBeforeCompile` / TSL (`pow(1.0 - saturate(dot(normalView, viewDirection)), p)`) on hero opaque props so the baseball, mirror caps, and emitter separate cleanly without extra shadow-casting lights.
- **Procedural dusk IBL (zero HDRI download):** Build a temp scene of warm-amber horizon, slate-blue zenith, and soft neutral overhead emissive softbox planes; bake via `PMREMGenerator.fromScene()`, assign to `scene.environment`, and immediately dispose the generator and temp scene.
- **Two-scale shadow grounding:** `PCFSoftShadowMap` (`shadow.radius ~3–4`, `bias -0.0005` to `-0.0001`, `normalBias ~0.02`). Freeze static shadow maps (`autoUpdate = false`), enable `receiveShadow` only on true contact surfaces, and reserve live updates for moving actors like the baseball. Ground bogies, mirrors, and observers with blurred orthographic contact shadows (`512–1024px`). The train's ground shadow and the baseball's drifting floor shadow do real spatial work proving distance over time.

| Material | Key PBR Values & Notes |
| --- | --- |
| **Brushed steel / brass** (rails, trim, clock bezels, mirror housings) | `MeshPhysicalMaterial`, `metalness: 1.0`, `roughness: 0.35–0.45`, `anisotropy: 0.7–0.9` aligned to grain, tangent-space brushed normal map, `maxAnisotropy`. |
| **Warm wood / plinth** (platform deck, cutaway frame) | Dielectric (`metalness: 0.0`), `bumpScale: 0.015–0.025`, roughness map `0.35–0.7`, optional subtle `clearcoat`. |
| **Enameled tin carriage body** | Satin-matte roughness `0.45–0.65`, subtle edge wear/seam breakup — never flat plastic. |
| **Optical glass & mirrors** (light clock) | **Single transmissive layer rule:** reserve full `transmission: 1.0`, `ior: 1.5`, `roughness: 0.03–0.06`, `thickness`, and subtle Beer-Lambert `attenuationColor` *only* for hero light-clock optics. Use simple thin/alpha glass on outer carriage windows to avoid stacked refraction passes. Mirror backing: pure metal (`metalness: 1.0`, `roughness: 0.0–0.02`). |
| **Baseball** | Matte leather dielectric (`roughness: 0.65–0.85`), vermilion/terracotta albedo with sculpted/baked cream seam relief. |

Layer three roughness frequencies (macro curvature, mid-frequency grain/brush, tight micro-grain) with broad chamfered bevels so specular bands glide smoothly. Avoid flat `0` / `1` roughness and pure `#000000` / `#ffffff` albedos. Pack AO (R), Roughness (G), and Metalness (B) into one **ORM texture** with `THREE.NoColorSpace` (linear); reserve `THREE.SRGBColorSpace` strictly for albedo maps. Push crevice/map AO slightly elevated (`1.2–1.5`) in rail joints, window frames, and platform seams.

### Color Pipeline & Single-Pass AgX Bloom

- Set `renderer.toneMapping = THREE.NoToneMapping` when using `EffectComposer` so tone mapping never fires twice.
- Use a `HalfFloatType` composer target with WebGL2 **`samples: 4` MSAA** (keeps diagonal rays razor sharp; skip redundant SMAA or blurry FXAA).
- Fuse `BloomEffect` + subtle vignette + `ToneMappingEffect (ToneMappingMode.AGX)` into **one merged `EffectPass`**. Target exposure `~1.0–1.2`.
- Bloom settings: `mipmapBlur: true`, `luminanceThreshold: 1.0`, `luminanceSmoothing: 0.15–0.2`, `intensity: 0.35–0.6`. Keep every matte surface `<= 1.0`; only the photon core, active beam trail, and bounce ripples exceed `1.0`.
- Cap DPR at `Math.min(window.devicePixelRatio, isMobile ? 1.5 : 2)`. If frame rate dips below `55 FPS`, degrade gracefully to DPR `1.0` or bloom `intensity = 0`.

---

## 4. Diegetic Visual Storytelling & Minimal HUD

Put distance, time, speed, and path comparisons *inside* the physical 3D world so the eye never splits between the simulation and a corner dashboard.

- **Stroboscopic equal-`Δt` tick dots:** Emit crisp, faint breadcrumbs spaced strictly by equal simulation time intervals. Learners directly *see* uniform train spacing, bunched baseball apex dots vs. constant horizontal spacing, and **identical per-tick step lengths** along both the short vertical beam and the long diagonal hypotenuse — proving `c` never changed while total ticks multiplied.
- **Persistent vertical ghost & floor bounce stamps:** When transitioning from Beat 3 to Beat 4, keep the vertical train-frame trace overlaid as a desaturated dashed ghost (`25–35%` opacity) next to the live glowing diagonal sawtooth. Leave faint persistent stamps on both the train floor and platform floor at every bounce so comparisons survive scrubbing without taxing working memory.
- **Dual side-by-side diegetic clocks:** Mount paired analog bulkhead/station clocks driven strictly by photon round-trip events (`ClockHand_Proper` for `τ`, `ClockHand_Dilated` for `t`) — never decorative timers. Build each as two layers: a static high-DPI `CanvasTexture` dial (`512` or `1024 × dpr`, `ctx.scale(dpr, dpr)`, `SRGBColorSpace`, mipmaps enabled, `anisotropy = Math.min(8, maxAnisotropy)`) paired with separate 3D code-driven mesh hands (zero per-frame `needsUpdate`). Add polar radial `v/c` or tick-progress arcs using `atan`, `length`, and `fwidth()`. Keep critical instrument glyphs self-illuminated near eye level (~1.5m world analogue) so shadows or glare never obscure them.
- **Sharp procedural rulers & velocity vectors:** Render carriage floor rulers and track meter ticks in custom GLSL using `fwidth()` inside `smoothstep()` and `mod()` so ticks remain razor sharp at any zoom with zero shimmer during pans. In Beat 2, attach crisp head-to-tail 3D velocity arrows (`v`, `u`, `v + u`) directly to the chassis and baseball.
- **Diegetic 3D labels:** Use `@react-three/drei` `<Text>` (`troika-three-text`, `sdfGlyphSize={96}`, `depthWrite={false}`, `transparent={true}`) for 2–5 word world-anchored labels (`Vertical path`, `Diagonal path`, `Same light speed`, `d`, `Δt`, `v`, `c`). Avoid `CSS2DRenderer` inside R3F. Reserve DOM / `<Html>` strictly for interactive controls, prediction prompts, and minimal beat captions.

### Minimal HUD & Interaction Grammar

- **Hard cap of 1–2 active controls per beat.** Progressive disclosure only — never expose `v`, `u`, `c`, `γ`, train length, and time scale on Beat 1.
- **Silent-first copy:** Pair beats with a single short keyframe-synced prompt line. Never auto-display verbatim transcript paragraphs next to spoken audio (CTML redundancy trap).
- **Reversible timeline scrubber with magnetic notches:** Auto-pause on `pointerdown`; resume smoothly or stay paused at exact `T`. Snap notches mark *ball thrown*, *ball caught*, *top-mirror hit*, and *bottom-mirror return*.
- **Dual-regime `β = v/c` slider:** Spans continuously from everyday intuition (`~0.01c`) through relativistic speeds (`0.95c–0.99c`) with tactile snap-stops at `Bullet Train`, `0.5c`, `0.866c (2× slower)`, and `0.99c`.
- **Non-spoiling nudges:** On Beat 2, prompt a quick prediction tap before revealing `v + u`. On wrong predictions or stalls, pulse the mismatched clocks or diagonal trail to redirect gaze — never flash `γ` or lecture the answer.
- **Safe negative space:** Reserve calm sky above the roofline and dark plinth/track margin below the deck for captions and scrubber controls. Never float cards over the bouncing light silhouette.

---

## 5. Interactive 3D Engineering & Motion Architecture

### Persistent Canvas & Pure-Function Scene Graph

- **Single root `<Canvas dpr={[1, 2]}>`** inside `position: fixed; inset: 0` with CSS sizing. Wrap HTML overlays in `pointer-events: none` (re-enable `pointer-events: auto` only on buttons/sliders). Gate the render loop with `IntersectionObserver` so off-screen canvases consume zero GPU.
- **Permanently mounted hierarchy:** Parent the light clock, baseball, interior silhouette, and train camera anchor inside `<group ref={trainRef}>`. Switch frames by blending the camera rig's space — never by remounting scenes or writing `{beat === 3 && <LightClock />}`. Toggle `object.visible` instead so compiled `WebGLProgram` entries stay warm.
- **Analytic kernel:** Compute every beat inside `applyBeatState(beatIndex, localT, params)` from `state = f(t, β)` with `γ = 1 / Math.sqrt(1 - β * β)`:
  - Train-frame vertical leg: `L₀`
  - Half-round-trip horizontal travel: `v · Δt / 2`
  - Platform-frame diagonal hypotenuse: `Math.sqrt(L₀² + (v · Δt / 2)²)`
- **Strict state split (zero React diffs at 60 fps):** Keep continuous values (`train.x`, ball phase, photon phase, `γ`, trail head index) in mutable refs or non-reactive `useStore.getState()` reads inside `useFrame`. Keep React state strictly for discrete UI changes (beat ID, play/pause, caption string).
- **Zero-stutter prewarm:** Pre-allocate every beat's visuals (arcs, vertical beam, diagonal ribbon, ghost overlay, clocks, rulers) with `visible={false}` and temporarily `frustumCulled = false`. Run `await renderer.compileAsync(scene, camera)` **and** `renderer.initTexture(map)` during startup before restoring frustum culling.
- **Zero-GC trails & cleanup:** Pre-allocate `Float32Array` attributes on trail `BufferGeometry`; update in place with `needsUpdate = true` and `geometry.setDrawRange(0, activeCount)`. Dispose dynamically created geometries, materials, textures, and `CanvasTexture` instances on teardown.

### Critically Damped Camera Rig & Frame-Lock Reparenting

Drive camera position and target with a frame-rate-independent critically damped spring (`x'' + 2ωx' + ω²(x - target) = 0`, `ω = 2 / smoothTime`), stepped via exact exponential decay (`Math.exp(-ω · dt)`) or the Padé approximation `1 / (1 + x + 0.48x² + 0.235x³)` (`x = ω · dt`). Damp rotations strictly as quaternions (`slerp` or swing-twist error) — never raw Eulers.

- **Exact velocity-preserving reparenting (`train ↔ platform`):** On the handoff frame, transform both position and velocity into the destination space so there is zero snap or wobble:
  - `posLocal = posWorld - newOrigin`
  - `velLocal = velWorld - newFrameVel`
- **Same-tick update order:** Step train, baseball, and photon kinematics *before* advancing the camera spring inside the same frame tick. This eliminates 1-frame rubber-banding of the photon against the window frame.
- **Clamp `dt = Math.min(rawDt, 0.05)` and `maxSpeed`** so tab switches and direct beat jumps glide cleanly without clipping geometry.

| Camera State | `smoothTime` | Behavior |
| --- | --- | --- |
| `FRAME_TRANSITION` (`train ↔ platform`) | `0.6–0.9 s` | Contemplative frame shift, zero overshoot |
| `USER_ORBITING` (drag damping) | `0.12–0.18 s` | Responsive tactile drag; instant override on `pointerdown` preserving velocity |
| `RETURNING_TO_BEAT` (post-idle decay) | `1.2–1.6 s` | Gentle return of `userOrbitOffset` toward `(0, 0, 0)` after idle grace |

Layer user inspection additively: `finalPos = frameOrigin + spring(choreoOffset + userOrbitOffset)` using spherical `(azimuth, polar, radius)` clamped to `minPolarAngle = 0.2`, `maxPolarAngle = Math.PI / 2 - 0.05` (epsilon stops floor clipping), tight `min/maxDistance`, and bounded target box. For direct interaction (click-to-throw / click-to-fire), raycast oversized invisible hit proxies on `pointerup` only when pointer travel `< 5 px` so orbits never trigger throws.

### Custom GLSL Shader Toolkit

Drive **every** shader uniform from canonical simulation time `t` — never wall-clock `clock.getElapsedTime()`:

- **Photon pulse + halo (no raymarching):** Core sphere/capsule wrapped in a slightly larger additive shell (`THREE.AdditiveBlending`, `depthWrite: false`) with view-dependent falloff `pow(abs(dot(normalize(vNormal), normalize(vViewDir))), uFalloff)`.
- **Swept light-beam trail ribbon:** Low-segment tube or camera-facing strip with baked `aProgress` (`0..1`) attribute. Taper head-to-tail via `smoothstep` on `vUv.y`, feather edges via `smoothstep(0.0, 0.2, vUv.x) * (1.0 - smoothstep(0.8, 1.0, vUv.x))`, optional subtle `fract` + `smoothstep` striations without altering path length. Zero CPU vertex churn.
- **Mirror impact glint:** Blinn-Phong specular glint (`pow(max(dot(N, halfDir), 0.0), 64.0)`) + UV-centered radial flash `exp(-age * k)` driven by `uImpactTime` / `uBouncePhase`.
- **Fresnel silhouette rim:** `pow(1.0 - abs(dot(vViewDir, vNormal)), uRimPower)` (`2.0–3.5` for glass wall edges, `4.0–6.0` for crisp opaque rim separation).
- **Procedural dusk sky dome:** Inverted `SphereGeometry(500, 32, 15)` (`BackSide`, `depthWrite: false`, recentered on `camera.position` each frame). Horizon-to-zenith curve `pow(clamp(viewDir.y, 0.0, 1.0), 0.6)`, haze `exp(-upwardFactor * 4.0)`, Rayleigh `pow(sunAlign, 2.0)` + Mie `pow(sunAlign, 32.0)`, plus **`±0.5/255` screen-space noise dithering** to kill 8-bit banding.
- **Volumetric headlamp cone:** Open-ended `ConeGeometry` shifted `(0, -height/2, 0)` to its apex; `DoubleSide`, `AdditiveBlending`, `depthWrite: false`, length falloff × Fresnel × `FogExp2` floor soften.

### Hybrid Asset Pipeline (Baku `.glb` vs. Procedural Three.js)

Use Baku/Blender for tactile beveled silhouettes; keep everything parametric, repeating, or mathematically bound procedural in Three.js.

- **4 hero `.glb` shells** (chunky 2–3 segment Bevel Modifier + Weighted Normals + baked crevice AO + high-contrast roughness):
  1. Cutaway stylized train car (chamfered mullions, bogies, seam trim)
  2. Brass pocket/station clock (separate named `ClockHand_Proper` and `ClockHand_Dilated` nodes)
  3. Optical mirror mounts (machined collars, thumbscrews, thin glass panes, named `Mirror_Top` / `Mirror_Bottom` anchors)
  4. Baseball (`Ball_Origin` + sculpted/baked seam normal map)
- **Procedural Three.js:** Station platform, trackbed, rails, sleepers, ballast, posts, and rivets via **`InstancedMesh`** (one draw call per class), photon trails, Lorentz triangle overlays, velocity arrows, tick stamps, and procedural rulers.
- **Never bake physics into `.glb`:** No keyframed paths, light rays, or dilation animations in Blender. Code reads named anchor nodes and computes exact reflection points.
- **Export & compression (`gltf-transform`):** Principled BSDF, `+Y` up, applied modifiers, OpenGL non-color normals (never inverted DirectX green), packed ORM texture (wire `UV2` if unpacking `aoMap`). Compress geometry with **`EXT_meshopt_compression`** (pick over Draco; never stack both) and textures with **KTX2 / Basis Universal** (`UASTC` for normals/brass gradients; `ETC1S` for diffuse). Self-host Meshopt/Basis decoders from `three/examples/jsm/libs/`; share singleton `GLTFLoader` / `KTX2Loader` and call `detectSupport(renderer)` once.

### Responsive Framing & Safe Zones

- **Frustum shift, never CSS crop:** Measure live DOM overlay rects and apply `camera.setViewOffset(fullW, fullH, safeX, safeY, safeW, safeH)` so the physics centers inside the unobstructed rectangle while preserving world projection and raycasting. Call `clearViewOffset()` + `updateProjectionMatrix()` on resize or overlay collapse.
- **Frame the full swept motion volume:** Fit distance against `safeAspect = safeW / safeH` using the entire throw-to-catch or emission-to-return horizontal span: `d = (maxDim / 2) / tan(fov / 2)`, scaled by `(objectAspect / safeAspect)` when the safe zone is narrower than the motion span.
- **Layout:** On desktop landscape, reserve an asymmetric top/left copy margin and dock the compact scrubber below the track bed. On portrait mobile, dock narration in a bottom card and shift the focal target / `setViewOffset` into the upper half.
- **Automated projection check:** On resize and layout tests, project key anchors (train nose, ball throw/catch, top/bottom mirrors, photon apex) via `vector.project(camera)` and assert they remain inside NDC `±0.6` to `±0.8`.

---

## 6. Concrete Choreography Blueprint for Concept 1

Reuse the **exact same carriage, rails, mirrors, and marker geometry** across every beat. Introduce exactly one new idea per beat while leaving prior spatial anchors alive.

| Beat | Emotional Role & Question | Camera & Staging | Controls (Cap: 1–2) | Visual Proof & Transition |
| --- | --- | --- | --- | --- |
| **1. Moving Train** (`v = d/t`) | Grounded warmth; familiar motion before any jargon. | Elevated 3/4 golden-hour establishing shot (`32°–38°` FOV) settling to crisp side profile through the measurement gate. Quiet lighting contrast so later beats pop. | Train speed `v`, distance/tick marker toggle. | Accel/wheel hesitation finish *before* the gate. Inside, train cruises strictly linearly past evenly spaced ties, brass ticks, and sharp ground shadow. |
| **2. Baseball Inside Train** (`v + u`) | Validate Newtonian intuition so breaking it later earns real surprise. | Continuous blend into cutaway interior; lateral tracking (`~30°–35°` FOV). Exterior dimmed slightly; matte vermilion ball + floor shadow pop against dark back wall. | **Prediction tap** (e.g., 60 / 80 / 100 mph), then `v` and throw speed `u`. | Thrower wind-up → release → glove recoil. Head-to-tail 3D arrows (`v`, `u`, `v+u`) and stroboscopic equal-`Δt` dots show tight vertical apex spacing and stretched uniform horizontal spacing from the platform view. |
| **3. Light Clock — Train Frame** (`c`) | Calm baseline normality: "same bounce, new projectile." | Damped arc to locked side-on cutaway (`28°–35°` FOV, `0°` roll, `trainRig`). Carriage shell shifts to quiet translucent framing. Interior is the zero-flow stillness anchor; exterior ties/pillars parallax behind. | Play/Pause + scrubber `t`. | Swap ball for optical mirrors and cyan photon pulse. Steady metronomic triangle-wave vertical bounces with flare, ripple, crisp `τ` clock tick, and quiet cabin hum. Let several full cycles settle. |
| **4. Light Clock — Platform Frame** (Hypotenuse) | Controlled paradox → awe: *"What breaks if light refuses to add like the baseball?"* | **Continuous velocity-preserving blend** from `trainRig` to `platformRig` (`smoothTime` `0.6–0.9 s`). Hold **exact same FOV & vertical mirror height**. Zero-flow anchor shifts to platform tiles and station clock. | Frame toggle (`Train ↔ Platform`), `β = v/c` slider with snap-stops, conflict toggle (`Keep time fixed → breaks c` vs. `Keep c fixed → stretches tick`). | Train shell goes semi-transparent against calm platform; Beat 3's vertical line persists as a `25–35%` dashed ghost. Photon fires at **identical linear speed `c`** along the warm-amber-framed diagonal sawtooth. First ceiling-mirror strike visibly arrives later → trigger **1.5–3 s Paradox Silence**. |
| **5. Time Stretches** (Revelation Hold & Transfer) | Inescapable geometric necessity, felt and scrubbed directly. | Locked comparative framing preserving both mirror contacts and diagonal apex (optional split/scissor viewport toggle). | Bidirectional scrubber + `β` slider (`0.866c` snap = `2× slower`). | Right-triangle overlay locks vertical leg (`L₀`), horizontal leg (`v·Δt/2`), and hypotenuse. Paired diegetic clocks (`τ` vs. `t`) visibly and audibly diverge while learners scrub to verify both frames agree on every local event (departure, mirror hit, return). Transfer beat: `0.866c` slows *every* tick by `2×` — clocks and heartbeats alike. |

**Closing Concept 1:** Do not end with a quiz summary. Gesture outward in Brian Cox's voice: this quiet Pythagorean trade-off between space and time is the first crack in everyday intuition — the door into spacetime itself.

### Physics Honesty Checks (Pass / Fail Before Sign-Off)

- [ ] **Constant `c` magnitude:** Measure world-space displacement per `Δt` of the photon in Beat 3 (vertical) and Beat 4 (diagonal) across `β = 0.2, 0.5, 0.866, 0.99`. Values match within floating-point tolerance; stroboscopic tick dots along both paths are identically spaced.
- [ ] **Zero inertial easing:** Train inside the measurement gate, horizontal baseball velocity, and photon bounce show strictly linear displacement-time slopes and sharp triangle-wave mirror reversals.
- [ ] **Scale honesty across frames:** Camera vertical FOV and projected mirror-to-mirror pixel height stay identical between Beat 3 and Beat 4 canonical views.
- [ ] **Event agreement under scrubbing:** Scrubbing backward/forward lands both frames on exact simultaneous emission, top-mirror impact, and return moments with zero drift or mirror tunneling at `0.99c`.
- [ ] **Exact Lorentz ratio:** At the `0.866c` snap-stop, `ClockHand_Dilated` advances `2.0×` for every `1.0×` turn of `ClockHand_Proper` (`γ = 1 / √(1 - 0.866²) ≈ 2`).
- [ ] **Grayscale legibility:** At desaturated thumbnail size, photon, mirrors, train silhouette, and both clocks separate cleanly by luminance alone.
- [ ] **NDC safe-zone pass:** Train nose, throw/catch points, top/bottom mirrors, and diagonal apex project inside NDC `±0.6`–`±0.8` across desktop landscape and portrait mobile resizes.

### Anti-Patterns Kill List

- **Physics & Pedagogy Lies**
  - Applying `ease-in-out` or `smoothstep` to a cruising train, horizontal ball motion, or photon.
  - Speeding up the photon along the diagonal to keep the period constant (destroys time dilation).
  - Adding mirror dwell time, bounce recoil, wind-up lag, or squash/stretch deformation on physics actors.
  - Naming "time dilation," showing `γ`, or displaying equations before the diagonal trail breaks intuition.
  - Hard-cutting between train and platform frames, erasing the vertical ghost reference, or mocking Newtonian baseball intuition.
  - Slowing the train clock without the platform clock visibly ticking right beside it (reads as cinematic slow-mo, not geometry).
  - Auto-advancing past Beat 5 on a timer, or trapping learners in an unpausable loop / passive quiz wrapper.
  - Stuffing length contraction or relativity of simultaneity into Concept 1.
- **Cinematography, Look & UI Traps**
  - Default wide WebGL lenses (`>40°` FOV) that foreshorten the Pythagorean comparison.
  - Changing focal length or mirror pixel height during the Beat 3 → Beat 4 frame switch.
  - Hard-parenting `train.add(camera)`, adding camera shake/roll, or locking out user pointer/scrub override.
  - Dark-space neon grids, global bloom (`luminanceThreshold < 1.0`), sterile white voids, or blurry `BokehPass` softening mirrors/beams.
  - Pure `#000000` / `#ffffff` albedos, flat `0` / `1` roughness, missing contact shadows, stacked transmissive window panes, or hue-only semantic coding.
  - Seductive-detail clutter (trees, birds, steam, crowds, dust snow), knob-soup dashboards, corner legends, or verbatim transcripts layered over spoken audio.
- **WebGL & Engineering Bugs**
  - Iterative `dt` physics integration (breaks reverse scrubbing and tunnels at high `v/c`).
  - Driving shader pulses from `clock.getElapsedTime()` instead of canonical simulation time `t`.
  - Calling `setState` inside `useFrame`, conditionally mounting beat meshes (`{beat === 3 && ...}`), or skipping `compileAsync()` + `initTexture()` prewarm.
  - Frame-dependent `lerp`, resetting spring velocity on reparenting, damping Euler angles, or stepping kinematics after the camera spring.
  - `ACESFilmicToneMapping` on bright colored emissives, double tone mapping alongside `EffectComposer`, `UnsignedByteType` render targets, missing sky-dome dithering, `depthWrite: true` on additive trails/halos, wrong texture color spaces, or missing `.dispose()`.
  - Firing throw/fire raycasts on `pointerdown` instead of `< 5 px` travel-thresholded `pointerup`, or omitting `pointer-events: none` on HTML overlay wrappers.
