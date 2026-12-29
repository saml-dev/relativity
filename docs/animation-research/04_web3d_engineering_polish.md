# Interactive Web 3D Engineering & Craft Brief — Relativity Concept 1

*Tailored for the intuition-first, Brian Cox–toned Relativity course (train → baseball → train-frame light clock → platform-frame light clock → time stretches).*

> **Source coverage note:** The provided payload contained 7 complete reports (`31`–`37`) and the first portion of report `38` (diegetic SDF text and `CanvasTexture` clocks). Reports 9–10 and the remainder of `38` were truncated upstream; nothing below fabricates missing findings.

## Key Engineering Decisions (Conflicts Resolved)

1. **AgX over ACESFilmic everywhere:** Report `37` mentions `ACESFilmicToneMapping` for gleaming brass, whereas `33` and `34` mandate **`THREE.AgXToneMapping` / `ToneMappingMode.AGX`**. Standardize on **AgX**. Bright photon pulses and beam trails must roll off cleanly toward crisp white instead of clipping into harsh neon yellow/cyan. Compensate for AgX’s wider dynamic range by nudging key-light and emissive intensities up slightly—never switch back to ACESFilmic.
2. **One spring-driven camera rig, not competing tweens:** Use a single persistent `PerspectiveCamera` governed by a critically damped spring state machine (`smoothTime`), with pure-function shot targets per beat. Do **not** layer GSAP `camera.position` tweens on top of active `OrbitControls` damping.
3. **Closed-form math, zero iterative physics:** Evaluate train motion, baseball arcs, and photon bounces analytically as pure functions of canonical simulation time `t` and velocity `v/c`. Never integrate `dt` step-by-step for core pedagogy.

---

## 1. Core R3F & Scene Architecture

- **Single persistent `<Canvas dpr={[1, 2]}>` at the app root** inside `position: fixed; inset: 0` with CSS-driven sizing. Layer HTML overlays with `pointer-events: none` wrappers (enabling `pointer-events: auto` only on interactive buttons/sliders) so UI never triggers reflows, resizes, remounts, or blocks orbiting.
- **One permanently mounted scene graph across all beats.** Parent the light clock, baseball, interior passenger, and train-frame camera anchor inside `<group ref={trainRef}>`. Switch frames by blending the camera rig’s parent space—never by swapping scenes or conditionally mounting JSX (`{beat === 3 && <LightClock />}`). Toggle `object.visible` instead to preserve compiled `WebGLProgram` entries and GPU buffers.
- **Pure-function choreography:** Express every beat via `applyBeatState(beatIndex, localT, params)` driven by one canonical simulation time `t` plus user-controlled `v/c`. Forward playback, backward scrubbing, pausing, and direct beat jumps remain deterministic and desync-free.
- **Strict state split (zero React diffs at 60+ fps):**
  - **Continuous sim state** (`train.x`, baseball arc phase, photon phase, Lorentz `γ`, trail head index): mutable refs or Zustand read non-reactively via `useStore.getState()` inside `useFrame(state, delta)`.
  - **Discrete UI state** (current beat ID, play/pause label, narration text): standard React state.
- **Startup prewarm to kill Beat 3 → Beat 4 stutter:** Pre-allocate every beat’s visual aids (baseball arc, vertical beam, diagonal world-space ribbon, station clock, distance/time markers) with `visible={false}` and temporarily `frustumCulled = false`. Run `await renderer.compileAsync(scene, camera)` **and** `renderer.initTexture(map)` during startup before restoring frustum culling.
- **Zero-GC trails:** Pre-allocate `Float32Array` attributes on `THREE.BufferGeometry` for the baseball arc and diagonal light-clock trace; update in place via `needsUpdate = true` and `geometry.setDrawRange(0, activeCount)`.
- **Memory discipline:** Dispose all dynamically allocated geometries, materials, textures, and `CanvasTexture` instances on teardown so orphaned `WebGLProgram` entries never accumulate toward context loss.

---

## 2. Concept 1 Staging: Train → Baseball → Light Clocks → Time Stretches

| Beat | Frame & Camera Anchor | Visual Hero & Staging | Interaction & Diegetic Anchors |
| --- | --- | --- | --- |
| **1. Train** | Platform exterior establishing shot (side-on, slight 3/4 elevation) | Stylized cutaway train gliding past dusk platform; calm matte world, subtle volumetric headlamp cone | Grounded speed slider (`mph` or `m/s`); subtle velocity arrow; click train or scrub timeline |
| **2. Baseball** | Side-on interior → optional exterior pull-back | Stitched baseball following a closed-form parabolic arc inside the moving carriage; ghost arc anchored to the active frame | Click-to-throw on oversized invisible hit-proxy (`pointerup` `< 5 px` drag); scrubber notches for *thrown* / *caught* |
| **3. Train-frame light clock** | Locked inside `<group ref={trainRef}>` (lower ambient/fill, warm interior bounce readable) | Vertical photon pulse bouncing between top/bottom optical mirrors; straight vertical trail ribbon; `ClockHand_Proper` turning at reference rate | Smoothly transition speed slider into fractions of `c` (`0.0c–0.95c`); scrubber notches for *top hit* / *bottom return*; Troika SDF `d`, `c` |
| **4. Platform-frame light clock** | Velocity-preserving reparenting from train space to station space (`smoothTime` `0.6–0.9s`) | Identical photon bounce now draws a crisp sawtooth diagonal ribbon in world space; ghost trail makes path length unmistakable | Same speed slider visibly elongates the hypotenuse as `v/c` climbs; diegetic mirror impact flashes sync to every tick |
| **5. Time stretches** | Pulled-back side-on comparison view showing full diagonal + both clocks | Side-by-side comparison of train-frame vertical distance vs. station-frame diagonal hypotenuse with synchronized onboard (`ClockHand_Proper`) and station (`ClockHand_Dilated`) dials | Bidirectional scrubbing across a full bounce cycle lets learners directly feel why ticks space further apart at higher `v/c` |

---

## 3. Hybrid Asset Strategy (Baku/Blender `.glb` vs. Procedural Three.js)

Build hero silhouettes with tactile bevels in Baku/Blender; keep everything parametric, repeating, or mathematically reactive procedural in Three.js.

- **4 `.glb` hero shells** (styled with Pixar / Ciechanowski chunky readability, **2–3 segment Bevel Modifier + Weighted Normals**, baked crevice AO, high-contrast roughness):
  1. **Cutaway stylized train car** — chunky chamfered window mullions, bogies, rivets.
  2. **Brass pocket/station clock** — beveled bezel, separate named child hand nodes (`ClockHand_Proper`, `ClockHand_Dilated`) driven directly by code.
  3. **Optical mirror mounts** — machined collars, thumbscrews, thin glass panes, named bounce markers (`Mirror_Top`, `Mirror_Bottom`).
  4. **Baseball** — named origin (`Ball_Origin`) with sculpted/baked seam normal map so spin reads clearly.
- **Procedural Three.js:** Station platform, tracks/ties/sleepers/ballast/rivets/posts via **`InstancedMesh`** (single draw call per class), bouncing photon trails (`TubeGeometry` or dynamic ribbon `ShaderMaterial`), Lorentz triangles, velocity vectors, reference-frame grids, and tick marks.
- **Single source of truth:** Never bake motion paths, light rays, or time-dilation keyframes into `.glb` files. Compute exact reflection points and path lengths from named anchors in code.
- **Export & compression pipeline (`gltf-transform`):**
  - Principled BSDF, `+Y` up, applied modifiers, OpenGL non-color normals (**never** DirectX inverted green).
  - Packed ORM texture (`R=AO`, `G=Roughness`, `B=Metalness` — wire proper `UV2` if unpacking `aoMap`).
  - **`EXT_meshopt_compression`** (~1 GB/s decode for instant startup & smooth scrubbing; pick over Draco, never stack both).
  - **KTX2 / Basis Universal** (`UASTC` for normal maps & brass gradients; `ETC1S` for softer diffuse) to prevent a single 2K PNG expanding to 16–22 MB VRAM on mobile.
  - Self-host Meshopt/Basis WASM decoders from `three/examples/jsm/libs/`. Use singleton `GLTFLoader` / `KTX2Loader` and call `ktx2Loader.detectSupport(renderer)` once at startup.

---

## 4. Camera Rig, Motion Curves & Direct Manipulation

- **Critically damped spring core:** `x'' + 2ωx' + ω²(x - target) = 0`, where `ω = 2 / smoothTime`. Advance using exact exponential decay (`Math.exp(-ω·Δt)`) or Padé approximation `1 / (1 + x + 0.48x² + 0.235x³)` (`x = ω·Δt`). Converges fastest with **zero overshoot** and identical feel at 30 / 60 / 120 Hz.
- **Quaternion rotations only:** Damp rotations via swing-twist error or `slerp`—never raw Euler angles (no gimbal lock or `0°/360°` flips).
- **Exact velocity-preserving reparenting (`train ↔ platform`):** When changing parent frame, transform **both** position and velocity into the destination space on the handoff frame:
  - `posLocal = posWorld - newOrigin`
  - `velLocal = velWorld - newFrameVel`
- **Same-tick update order:** Step train/baseball/photon kinematics **before** advancing the camera spring inside the exact same tick—eliminates 1-frame rubber-banding of the light beam against the window frame.
- **Clamp `dt` & `maxSpeed`:** Cap `dt = Math.min(rawDt, 0.05)` and enforce `maxSpeed` in `SmoothDamp` so tab switches and direct beat jumps glide safely without clipping geometry.
- **Camera state machine & `smoothTime` spec:**

| State | `smoothTime` | Behavior |
| --- | --- | --- |
| `FRAME_TRANSITION` (train ↔ platform lock) | `0.6–0.9 s` | Contemplative reference-frame shift; zero overshoot |
| `USER_ORBITING` (drag damping) | `0.12–0.18 s` | Responsive tactile drag; instant override on `pointerdown`, preserving velocity |
| `RETURNING_TO_BEAT` (post-idle decay) | `1.2–1.6 s` | Gentle critically damped return of `userOrbitOffset` toward `(0, 0, 0)` after idle grace delay |

- **Additive spherical inspection layer:** `finalPos = frameOrigin + spring(choreoOffset + userOrbitOffset)` where `userOrbitOffset` is spherical `(azimuth, polar, radius)`. Bound inspection strictly:
  - `maxPolarAngle = Math.PI / 2 - 0.05` (epsilon prevents near-plane floor slicing)
  - `minPolarAngle = 0.2`
  - Tuned `minDistance` / `maxDistance` keeping full train or diagonal path legible
  - Clamp camera target inside a bounding box every frame so users never pan into void.
  - If using `OrbitControls` directly, `enableDamping = true`, `dampingFactor ~0.05`, and always cancel guided transitions on `start`.
- **Direct manipulation affordances:**
  - Disambiguate orbit vs. click-to-throw / click-to-fire: fire raycast only on `pointerup` when pointer travel `< ~5 px`.
  - Use invisible oversized hit-proxy meshes for forgiving touch/mouse targets on the baseball and emitter.
  - On `pointermove` hover over interactive actors: `cursor: pointer`, subtle emissive/outline highlight, micro-scale pulse.
- **Scrubbing state machine:** `Playing → Scrubbing (auto-pause on pointerdown) → Paused at T → Resume`. Add magnetic notch markers on the timeline for *ball thrown*, *ball caught*, *top-mirror hit*, and *bottom-mirror return*. Use triangle-wave closed-form math for mirror bounces so photons never tunnel at high `v/c`.

---

## 5. Lighting, Color Pipeline & Post-Processing

- **Linear PBR color pipeline:**
  - Albedo/diffuse maps: `THREE.SRGBColorSpace`
  - Roughness / metalness / normal / AO maps: `THREE.NoColorSpace`
  - Renderer tone mapping: **`THREE.NoToneMapping`** when using `EffectComposer`; apply **`ToneMappingMode.AGX`** + sRGB conversion **exactly once** at the end (`OutputPass` or merged `EffectPass`).
  - Target exposure `~1.0–1.2`.
- **Procedural PMREM dusk IBL (zero HDRI download):** Build a temp scene with emissive gradient planes (warm amber low horizon, deep slate-blue zenith, soft neutral overhead bounce), bake via `PMREMGenerator.fromScene()`, assign to `scene.environment`, and immediately dispose generator and temp scene. Keep `scene.background` deep dusk slate.
- **Warm-key / cool-fill / soft-rim rig:**
  - **Key:** Low golden-hour `DirectionalLight`, `castShadow = true`, `2048×2048` map, tight orthographic frustum tracking only the active train/platform zone.
  - **Fill:** Shadowless cool twilight light opposite the key (lower ambient/fill slightly in Beats 3–4 while preserving readable warm interior bounce).
  - **Rim:** Soft backlight separating the train silhouette from the dusk sky.
- **Two-scale shadow grounding:** `PCFSoftShadowMap` (`shadow.radius ~3–4`, `bias ~-0.0005` to `-0.0001`, `normalBias ~0.02`) + localized blurred ground-contact shadow decal/planar pass beneath train bogies and baseball.
- **Single-pass selective HDR bloom (`pmndrs/postprocessing`):**
  - `HalfFloatType` composer target with WebGL2 **`samples: 4` MSAA** (sharp diagonal rays; skip redundant SMAA unless WebGL1 fallback or shader shimmer).
  - Fuse `BloomEffect` + subtle vignette/polish + `ToneMappingEffect (AGX)` into **one merged `EffectPass`**.
  - Bloom settings: `mipmapBlur: true`, `luminanceThreshold: 1.0`, `luminanceSmoothing: 0.15–0.2`, `intensity: 0.35–0.6`.
  - Keep all matte world materials `<= 1.0`. Set **`toneMapped: false`** and **`emissiveIntensity: 2.0–4.0`** *only* on the photon sphere and light-clock beam trail so nothing else glows.
- **DPR & mobile frame-rate budget:** Cap `Math.min(window.devicePixelRatio, isMobile ? 1.5 : 2)`. If frame rate drops below `55 FPS`, degrade gracefully by dropping DPR to `1.0` or setting bloom `intensity = 0`.

---

## 6. Custom GLSL Shaders & Diegetic Typography

Sync **every** shader uniform to canonical simulation time—never raw `clock.getElapsedTime()`. Keep the world calm and matte so the photon is unmistakably the hero.

- **Photon pulse + halo (no raymarching):** Core sphere/capsule wrapped in a slightly larger `THREE.AdditiveBlending` shell (`depthWrite: false`), view-dependent falloff `pow(abs(dot(normalize(vNormal), normalize(vViewDir))), uFalloff)`. Keep HDR linear values slightly above `1.0` for natural bloom core.
- **Swept light-beam trail ribbon:** Subdivided `PlaneGeometry` / dynamic `BufferGeometry` strip. Taper head-to-tail with `smoothstep` on `vUv.y`; feather edges with `smoothstep(0.0, 0.2, vUv.x) * (1.0 - smoothstep(0.8, 1.0, vUv.x))`. Optional subtle `fract` + `smoothstep` UV striations—never alter geometric path length.
- **Mirror impact glints:** Thin metallic PBR / Blinn-Phong specular (`pow(max(dot(N, halfDir), 0.0), 64.0)`) + UV-centered radial impact flash `exp(-age * k)` driven by `uImpactTime` / `uBouncePhase`. Viewers *feel* every bounce and immediately perceive the longer interval in the platform frame.
- **Fresnel silhouette separation:** `pow(1.0 - abs(dot(vViewDir, vNormal)), uRimPower)` (`uRimPower` `2.0–3.5` for soft glass edges on carriage walls/housing; `4.0–6.0` for crisp specular rims).
- **Procedural dusk sky dome:** Inverted `SphereGeometry(500, 32, 15)`, `THREE.BackSide`, `depthWrite: false`, recentered on `camera.position` each frame. Shaped horizon-to-zenith curve `pow(clamp(viewDir.y, 0.0, 1.0), 0.6)`, haze `exp(-upwardFactor * 4.0)`, Rayleigh `pow(sunAlign, 2.0)` + Mie `pow(sunAlign, 32.0)`, and **`±0.5/255` screen-space noise dithering** to eliminate 8-bit banding.
- **Volumetric headlamp/projector cone:** Open-ended `ConeGeometry` translated `(0, -height/2, 0)` so origin is at lamp apex; `DoubleSide`, `AdditiveBlending`, `depthWrite: false`; length attenuation `pow(distFactor, uAttenuation)` × view-angle Fresnel; soften floor clipping with `FogExp2`.
- **Diegetic 3D text (zero DOM jitter):** Use `@react-three/drei` `<Text>` (`troika-three-text`) for world-anchored labels (`d`, `Δt`, `v`, `c`, vertical vs. diagonal lengths) with `sdfGlyphSize={96}`, `material-depthWrite={false}`, `transparent={true}`. Reserve `<Html>` strictly for low-count interactive controls/overlays (skip `CSS2DRenderer` in R3F).
- **Two-layer diegetic clocks:** Static high-DPI `CanvasTexture` dial face (power-of-two `512` or `1024` × `dpr`, `ctx.scale(dpr, dpr)`, `SRGBColorSpace`, `generateMipmaps = true`, `LinearMipmapLinearFilter` / `LinearFilter`, `anisotropy = Math.min(8, maxAnisotropy)`) paired with separate 3D mesh hands animated directly from proper/coordinate time (zero per-frame `needsUpdate`).

---

## 7. Anti-Patterns to Ruthlessly Avoid

**Architecture & Scrubbing**
- Calling `setState` inside `useFrame` or storing window dimensions in React state to resize `<Canvas>`.
- Conditionally mounting/unmounting `<Canvas>` or beat meshes (`{beat === 3 && <LightClock />}`).
- Running synchronous `renderer.compile()` mid-transition, or calling `compileAsync()` without `initTexture()` and temporary `frustumCulled = false`.
- Using iterative `dt` physics integration for the baseball/light clock (causes drift on scrub reversal and mirror tunneling at high `v/c`).
- Driving shader trails or pulse scrolling from wall-clock `clock.getElapsedTime()` instead of canonical simulation time.
- Skipping `.dispose()` on geometries, materials, textures, and `CanvasTexture` maps.

**Camera & Controls**
- Frame-dependent `lerp(a, b, 0.05)` or resetting spring velocity to `0` on `train ↔ platform` reparenting.
- Mixing world-space root targets with local-space child targets during blends, or stepping physics and camera spring on different cadences.
- Damping Euler angles instead of quaternions, or letting unconstrained user orbit slip under the platform (`maxPolarAngle = Math.PI / 2` with no `-0.05` epsilon).
- Fighting `OrbitControls` internal inertia with external tweens, or forgetting `controls.update()`.
- Firing click-to-throw / click-to-fire on `pointerdown` instead of travel-thresholded `pointerup`, or requiring pixel-exact raycasts on tiny actors.
- Failing to auto-pause playback when the user grabs the timeline scrubber, or missing `pointer-events: none` on overlay wrappers.

**Shaders, Lighting & Post-Processing**
- Per-pixel volumetric raymarching in a teaching browser app.
- Leaving `depthWrite: true` on additive halos, trails, or volumetric cones.
- Over-saturating the whole scene with additive glow or setting bloom `luminanceThreshold < 1.0` (destroys photon hierarchy).
- Using `ACESFilmicToneMapping` on bright colored emissives, or leaving `renderer.toneMapping` enabled alongside `EffectComposer` (double tone mapping / clipped bloom).
- Using `UnsignedByteType` render targets (clips HDR + ugly sky banding), omitting dithering on smooth gradients, or relying on canvas `antialias: true` with `EffectComposer`.
- Stacking both hardware MSAA and SMAA, or using blurry FXAA that softens the vertical vs. diagonal comparison.
- Tagging roughness/metalness/normal/AO maps as sRGB, omitting `scene.environment` for brass/mirrors, or using harsh white default `RoomEnvironment` in a dusk scene.
- Letting the `DirectionalLight` shadow frustum span the entire track, leaving `AmbientLight` too high, or letting Retina/mobile run unclamped `dpr` (`3×` = 9× fill-rate cost).

**Assets**
- Razor-sharp 90° edges on hero props (no bevels = flat programmer boxes).
- Shipping uncompressed 2K/4K PNG/JPEG textures inside `.glb` files (crashes iOS Safari VRAM).
- Stacking Draco + Meshopt, relying on external CDNs for WASM decoders, or exporting DirectX-convention normal maps.
- Baking motion paths, light rays, or dilation keyframes into `.glb` assets.