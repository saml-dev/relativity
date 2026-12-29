# Art Direction, Polish, Accessibility & 3D Verification Brief
*Interactive 3D Relativity Course · Concept 1 (`train → baseball → train-frame light clock → platform-frame light clock → time stretches`) · Astra-led Three.js/WebGL + optional Baku/Blender assets*

> **Input scope note:** This synthesis integrates complete reports `51`–`57` plus the visible opening of report `8` (constant-cadence light-speed breadcrumb fix). Report `8` was truncated mid-sentence and reports `9`–`10` were omitted from the prompt payload; no content from the missing reports has been guessed or invented.

---

## 1. Visual Direction & Lighting Script: "Architectural Dusk Instrument"

Commit to a single hybrid mood rather than picking one static theme: warm architectural miniature craft for everyday Newtonian intuition, shifting seamlessly into cool cosmic-dusk optical precision when relativity turns strange.

| Parameter | Beats 1–2 (Train & Baseball) | Beats 3–5 (Light Clock & Time Stretch) |
| --- | --- | --- |
| **Mood / Backdrop** | Warm architectural twilight diorama on a floating plinth; slate-indigo sky `#1e293b` | Dimmed twilight sky dome: zenith `#020208` (luminance `0.01–0.03`) → `#0f172a` → horizon `#1e293b` / `#2e1f3d` |
| **Key Light** | Directional `0xffedd5` (~4800K), intensity `2.2`, 3/4 high angle, `PCFSoftShadowMap` `2048×2048` | Smoothly dim exterior key ~40% so emissive light owns figure-ground hierarchy |
| **Fill / Bounce / Rim** | Cool sky fill `0x38bdf8` (~8000K, `0.8`) + `HemisphereLight` (sky `0xdbeafe`, ground `0x573b24`, `0.6`) + subtle rim | Keep hemisphere lift + add Fresnel rim shading on train edges, mirror housings, and platform markers so dark steel never crushes into silhouette blobs |
| **Materials** | Cream plaster `#f2e9dc`, terracotta accents `#c85a3a`, slate rails `#3b4252`, sage plinth `#5c6f68`, matte roughness `0.35–0.70`, metalness `0.0–0.15` | Fade nearside carriage wall/roof to full cutaway (or ultra-thin low-IOR glass); machined brass mounts `#b88a44`–`#d4a359` (`metalness: 0.90`, `roughness: 0.22–0.32`) |
| **Depth Anchoring** | Subtle SAO or baked AO on diorama plinth and rail ties to lock miniature scale | Persistent thin additive diagonal trace ribbon in platform frame |

**Renderer & bloom contract (all beats):**
- `renderer.outputColorSpace = THREE.SRGBColorSpace`
- `renderer.toneMapping = THREE.ACESFilmicToneMapping`, `toneMappingExposure ≈ 1.0`
- `EffectComposer` → `RenderPass` → `UnrealBloomPass` (`strength: 0.6–0.8`, `radius: 0.4`, `threshold >= 0.85`) → `OutputPass`
- Cap all diffuse albedos well below `#ffffff` and keep warm interior carriage lamps (`#d9bfa0`–`#ffdfb0`) **below** the bloom threshold. Reserve `emissiveIntensity > 1.0` strictly for light-speed cues (photon core, emitter pulse, mirror impact ring).
- Volumetric/trail beams must use `THREE.AdditiveBlending`, `depthWrite: false`, soft core-to-edge shader falloff, and opacity `<= 0.35` so overlapping intersections never blow out to white.
- **Refraction rule:** Never use high-IOR/thick refractive `MeshPhysicalMaterial` transmission over the light-clock interior—visual bending ruins the straight-line geometric proof. Prefer cutaway framing or ultra-thin low-IOR glass.

---

## 2. Locked Semantic Palette & Dual-Encoding Contract

Reports `52` and `53` propose slightly different accent colors. Resolve that conflict **once** at the system level: keep the backdrop dark lifted charcoal/slate-indigo (never `#000000`), keep environment lighting free of semantic hues, and lock one colorblind-safe Okabe-Ito-inspired encoding where **every** physics quantity is distinguished by color, luminance, bloom, *and* geometry/dash pattern (survives protanopia, deuteranopia, tritanopia, and grayscale):

| Physical Quantity | Hex Token (dark-canvas lifted) | Geometry / Pattern Dual-Encoding | Bloom |
| --- | --- | --- | --- |
| **Light / Photon (`c`, vertical & diagonal paths)** | Core `#F8FAFC` → Cyan `#56B4E9` / `#E0F2FE` (or `#99DDFF` halo) | Solid glowing ribbon + sphere + evenly spaced `0.1s` breadcrumb ticks | Yes (`> 0.85`) |
| **Classical / Mechanical (train `v` arrow, baseball arc)** | Vermilion-Orange `#E69F00` / `#D55E00` | Dashed thin arc + cross-marks / tip-to-tail arrow shafts | No |
| **Proper-Time Clock Ticks (train frame)** | Mint `#44BB99` | Tick ring / segmented dial notches | Subtle |
| **Station / Platform Reference & Vertical Baseline** | Neutral Slate `#94A3B8` / `#CBD5E1` (or `#99DDFF` *only* when dim/unbloomed) | Dotted vertical reference rail + ground scale markers | No |

*Why this wins over warm-yellow photons:* Warm carriage wood/plaster/lamps in Beats 1–2 live in amber-cream territory; a cyan/ice-white blooming photon separates sharply from both warm mechanical cues (`#E69F00`/`#D55E00`) and the dark twilight sky, while avoiding pure saturated blue (`#0000FF`), deep Okabe-Ito `#0072B2`, Paul Tol's Dark palette, and pure red-vs-green pairings. Use the exact same token on its matching HTML slider thumb/chip/toggle so zero color legend is needed.

---

## 3. Storyboard Architecture, Lenses & Motion Laws

Author a declarative storyboard config (JSON/TS) before writing render-loop logic. Model Concept 1 as 5 explicit state nodes (`train-speed`, `baseball-addition`, `light-clock-inside`, `light-clock-platform`, `time-stretches`), each declaring camera position, `lookAt`, FOV, active props, lighting rig multiplier, and 1–2 line overlay copy. Drive transitions via a two-layer state machine (chapter transitions + interactive sub-state) so scrubbing or clicking ahead gracefully interrupts active dollies without competing tweens.

**Previs first:** Block out box train, spheres, and emissive lines and verify the interior-to-exterior `CatmullRomCurve3` dolly-out clears walls and window mullions *before* spending effort on Baku assets or shaders.

**Shot & optical rules:**
- **180-degree rule (non-negotiable):** The train moves **left-to-right in every beat**. Never flip direction or spin arbitrarily across reference-frame transitions.
- **Lens progression:**
  - Inside train (Beat 3): **35mm-equiv FOV** to convey spatial enclosure and clear floor-to-ceiling bounce distance.
  - Platform comparison (Beats 4–5): smoothly transition to **85mm-equiv telephoto FOV** to flatten perspective foreshortening so the vertical leg and diagonal hypotenuse read as an honest Euclidean right triangle.
- **Constant-cadence light proof (from report `8`):** In Beat 2, physically lengthen the baseball arrow tip-to-tail when thrown inside the train. In Beats 3–4, lock the photon to constant 3D world-space speed with evenly spaced glowing breadcrumb ticks every `0.1s` along both vertical and diagonal paths so learners *count* more ticks on the diagonal instead of taking "light stays `c`" on faith.
- **Eye trace & hold:** Fire a brief anticipation glow pulse at the emitter before launch. When cutting/dollying to the platform view, **hold the Beat 3 vertical ghost trail in place** as the train advances right so the eye bridges straight from vertical leg to emerging hypotenuse. Hold **2–3 beats of stillness** after the triangle completes so *"time itself must stretch"* lands before the UI invites scrubbing.

**Motion curves:**

| Motion Type | Curve | Reason |
| --- | --- | --- |
| Train translation, baseball horizontal, photon travel | **Linear (`ease: "none"`)** | Inertial motion must never feel accelerated or forced |
| Camera dolly / FOV transitions & UI panels | **`power2.inOut`** or **critically damped spring** | Conveys physical rig weight and empathy without snapping |
| Reduced-motion frame switch | **Instant hard cut (`0ms`)** | Eliminates vestibular triggers while preserving pose clarity |

---

## 4. Micro-Details & Tactile Polish

Every micro-detail must prove the photon is physical light inside a real instrument—never decorative clutter:

- **Mirror impact ripples (GPU normal perturbation):** Custom `ShaderMaterial` or `onBeforeCompile` on floor/ceiling mirror discs driven by `(uImpactTime, uImpactPos)`. Render damped concentric rings via `sin(d * freq - age * speed) * exp(-age * decay) * exp(-d * falloff)` perturbing fragment normals—zero subdivided mesh cost.
- **Traveling photon illumination:** Attach **one** tightly bounded, physically decaying `PointLight` to the photon with a brief impact flash synced to the mirror ripple so ceiling/floor bevels catch moving specular highlights. Cap rapid bounce/flash cadence at **`<= 3 Hz`** for photosensitive safety.
- **GPU infinite parallax particles:** Use camera-bound modulo-wrapped `THREE.Points` (`mod(pos - uCameraPos + box*0.5, box) - box*0.5 + uCameraPos`) for two depth layers: slow warm interior dust motes (faintly brightened near the photon) and exterior starlight/signal lamps. Add soft-particle depth fading so motes never clip harshly against mirrors, floors, or glass. Scale `gl_PointSize` and cap count by `renderer.getPixelRatio()` with `depthWrite: false`, `AdditiveBlending`.
- **Heavy-rig camera breathing:** Layer 2–3 phase-offset low-frequency Perlin/simplex noise octaves (`~0.12–0.2 Hz`) on micro translation/rotation. Never use `Math.random()` jitter.
- **Secondary cues:** Subtle baseball floor shadow/motion-blurred arc before numbers appear; faint recharge sheen on the light-clock emitter housing.

---

## 5. Full-Bleed HUD, Typography & Ergonomics

- **Viewport discipline:** 90–100% live full-bleed canvas immediately. Zero navbars, sidebars, scroll walls, or opaque modal cards. Railway bleeds edge-to-edge across phone, tablet, and desktop aspect ratios.
- **Calm camera safe lanes:** Frame the 3D action so the **top 10%** and **bottom 18–22%** stay visually calm (ballast, sky gradient, horizon haze) for 1–2 line Brian-Cox-style narrative copy.
- **Scrim, not boxes:** Place narrative copy over a thin directional linear-gradient scrim (`0.7 → 0.3 → 0%` alpha). Never wrap prose in rectangular cards, and never run `gl.readPixels()` luminance checks in the render loop.
- **Native DOM overlay:** Render all copy and controls as HTML/CSS inside a `pointer-events: none` wrapper (`pointer-events: auto` on controls only) for subpixel AA, screen-reader access, and 200% zoom/reflow. Never bake essential UI text into WebGL textures or SDF labels.
- **Type & contrast:** Font weight `400–500` (never `100–300` over motion), tracking `0.02em`, safety shadow `0 2px 4px rgba(0,0,0,0.8), 0 0 1px rgba(0,0,0,0.9)`. Meet WCAG **4.5:1** body text and **3:1** large text / control tracks against worst-case bright frames.
- **Tactile glass only on controls:** `backdrop-filter: blur(12px)`, low-alpha dark tint, `1px` hairline border strictly on interactive controls (play/pause, velocity scrubber, frame toggle)—never on narrative copy.
- **Single-focus progressive disclosure:** Pin one pill segmented toggle (`On the train` / `On the platform`) inside the bottom safe area for Beats 3 ↔ 4; fade inactive controls. Project sparse numeric readouts (tick counts, path lengths) via `Vector3.project(camera)` → CSS `translate3d()` **only** during the comparison beat.
- **Touch targets:** Respect device safe-area insets; enforce `>= 44×44px` (`44×44pt`) minimum hit targets.

---

## 6. Accessibility, Touch & Reduced Motion

- **Keyboard map & ARIA:** Bind semantic DOM buttons/tabs to story beats (`ArrowLeft`/`ArrowRight` step beats or nudge `t`; `Space` play/pause; `Escape` reset camera; `F` toggle Train/Platform frame). Sync focus to camera presets and announce beat changes via `aria-live="polite"`. Set `role="img"` + concise `aria-label` on `<canvas>`. Mirror live metrics in real HTML plus a compact hidden or toggleable semantic comparison table (Train vs. Platform path length, `c`, elapsed ticks).
- **Mobile scroll-trap fix:** Whenever the canvas lives inside a scrolling page, override OrbitControls' injected `touch-action: none` with `touch-action: pan-y !important` and remap `controls.touches.ONE = THREE.TOUCH.NONE`, `TWO = THREE.TOUCH.DOLLY_ROTATE` (or use an explicit *"Tap to explore 3D"* toggle releasing on outside tap / `Done`).
- **`prefers-reduced-motion: reduce` (live `change` listener):** Never freeze `requestAnimationFrame` into a dead image. Instead: hard-cut camera poses on beat/frame switches, pause auto-playback and ambient drift by default, keep manual scrubbing and beat-stepping live, and draw photon + baseball paths as static dashed/strobed world-space trail arcs with numbered ghost markers (`t0, t1, t2`) so vertical vs. diagonal length reads instantly without motion.
- **Photosensitivity hard cap:** Never exceed **3 flashes/pulses per second** on photon bounces or mirror ripples.

---

## 7. Optional Baku / Blender Asset Pipeline

Use this contract for any `.glb` hero train, platform, baseball, or light-clock hardware:

1. **Scale & frame:** Strictly `1 Blender unit = 1 meter`. Run `transform_apply(location=False, rotation=True, scale=True)`—**never** `location=True` on animated/pivoted parts. Export with `export_yup=True`, `export_normals=True`, `export_extras=True`.
2. **Named pivots & invariants:** Place train root on rail centerline at `Y = 0`, wheelsets centered on axles (spin coupled to distance), and emitter/mirror Empties at exact bounce plane coordinates. Read anchors via `gltf.scene.getObjectByName(...)` and invariants (rail gauge, mirror height `L`, wheel radius) via Blender Custom Properties (`node.userData`) so visuals stay mathematically locked to physics.
3. **Edge craft & modularity:** Apply `Bevel` (`segments = 1–2`, clamp overlap) + `Weighted Normal` (auto-smooth `~30°–40°`) for crisp specular catches at low triangle cost. Keep train shell, window glass, wheelsets, floor/ceiling mirrors, and baseball as **separate named sub-meshes** for runtime cutaway fading, procedural wheel rotation, and clean depth sorting.
4. **PBR discipline:** Strictly `Principled BSDF` inputs; bake procedural node graphs to packed ORM textures (`R=AO`, `G=Roughness`, `B=Metallic`). Set explicit `Alpha Blend` or `Alpha Clip` on glass.
5. **Two-stage headless build:**
   - Blender CLI (`--background --python export.py`): run `orphans_purge`, strip embedded cameras/lights, emit uncompressed intermediate `.glb`.
   - `glTF-Transform` (`@gltf-transform/cli optimize`): compress geometry with **Meshopt** (chosen over Draco for much faster CPU/mobile decode and cleaner animation support) and textures with **KTX2 / Basis Universal** (~75% GPU VRAM reduction to avoid mobile WebGL context loss).
6. **Pre-integration gate:** Verify every `.glb` in a standalone glTF viewer before debugging Three.js code.

---

## 8. Deterministic Simulation & 3D Verification Contract

- **Closed-form physics (non-negotiable):** Compute train position, baseball parabola, photon bounce count, diagonal trail geometry, and both clock readings as **pure functions of coordinate time `t` and Lorentz factor `gamma`**. Zero `pos += vel * dt`, zero `mixer.update(delta)` drift, zero mutable edge triggers. Backward scrubbing and random-access seeking must render byte-identical frames to forward playback.
- **Verification API & URL boot params:**
  - `window.__RELATIVITY_DEBUG__`: `pause()`, `seek(t)`, `setScene(id)`, `setCamera(preset)`, `setSpeedBeta(vOverC)`, `getState()` (pure read, zero side effects; returns world positions, screen-space projected bounding boxes, clock readouts, and path lengths).
  - URL params on boot: `?scene=4&t=1.25&beta=0.6&frame=platform&view=side&debug=1&frozen=1`.
  - Readiness flag: set `window.__READY__ = true` **only** after fonts, geometries, `renderer.initTexture()` uploads, and initial shader compilation finish—never rely on sleeps or `networkidle`.
- **Concept 1 verification matrix (capture & assert):**
  - *Beat 1 (Train):* `t = 0, mid, end` confirming `d = v * t` markers.
  - *Beat 2 (Baseball):* throw, apex, catch comparing train-frame vs. platform-frame velocity arrows.
  - *Beat 3 (Train-frame light clock):* bottom mirror, top mirror, return.
  - *Beats 4–5 (Platform-frame clock & stretch):* identical proper-time ticks asserting **`diagonal === c * t_platform`** and **`t_platform === gamma * t_train`** alongside pixels.
  - *Viewport sweep:* desktop `1280×720`, tablet, and narrow mobile verifying no HUD, clock, or train-end clipping.
- **Headless screenshot stack:** `deviceScaleFactor: 1`, `preserveDrawingBuffer: true` in verification mode, matched Chromium flags locally and in CI (`--use-gl=angle --use-angle=swiftshader`), and tuned diff tolerance (`threshold: 0.2`, `maxDiffPixels: 150`) to absorb AA jitter on thin diagonal beams.

---

## 9. Anti-Patterns to Ruthlessly Ban

- Opaque rectangular copy cards, navbars, sidebars, persistent equations, or simultaneous dual-frame labels before the visual paradox hits.
- Ultra-thin UI font weights (`100–300`), WebGL-textured HUD labels, raw `text-shadow` without a directional scrim, or per-frame `gl.readPixels()` luminance sampling.
- Ease-in-out on inertial motion (train, baseball horizontal, photon) or crossing the 180-degree line between beats.
- Wide-angle lens distortion during the platform right-triangle proof, or skipping rough 3D previs before polishing assets.
- Full-scene low-threshold bloom (`< 0.85`), pure `#ffffff` diffuse albedos under ACES, pure `#000000` backgrounds, pure red-vs-green encoding, high-IOR glass distortion over the light beam, or flashes `> 3 Hz`.
- Unbaked procedural Blender shaders, `transform_apply(location=True)` on pivoted meshes, uncompressed 2K/4K PNG textures in hero `.glb`s, or skipping standalone glTF viewer validation.
- Default `OrbitControls` `touch-action: none` scroll traps inside scrollable pages, or disabling manual scrubbing when `prefers-reduced-motion` is on.
- CPU-updated particle loops, `Math.random()` camera shake, or dust motes missing soft-particle depth fades.
- Delta-time physics accumulation, `preserveDrawingBuffer: false` in test capture, comparing hardware GPU baselines against SwiftShader with zero tolerance, or pixel-only checks without numeric physics assertions.