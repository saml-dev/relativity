# Concept 1 Engineering & Craft Brief: Train → Baseball → Light Clock

*Source note: Synthesized from the 8 complete/partial reports delivered (reports 9–10 and the tail of report 8 were truncated). Duplicate advice and generic animation theory have been stripped.*

## Core Grammar

Run the entire lesson inside **one continuous 3D world** with **one persistent visual grammar**: fixed equal-distance track markers (space), discrete diegetic clock ticks (time), and a side-locked camera. Never cut to a separate diagram, swap scenes, or float a corner `v = d / t` card. The Brian Cox intuition comes from earning every leap visually—establish ordinary speed as a rhythm, watch the baseball obey everyday velocity addition, lock light inside the exact same car, detach the camera without popping, and let the viewer *hear* time stretch before showing a single Lorentz symbol.

Keep **coordinate measurement** visually distinct from **camera optics**. Label this module clearly as a slowed-down geometric thought experiment (lowering `c` as a magnifying glass, not a physical claim about chemistry or Gamow-style everyday optics). Save Doppler shift, searchlight beaming, finite light-travel delay, and Terrell-Penrose rotation for a later optical-realism toggle so nothing conflates viewing lag with time dilation.

---

## Beat-by-Beat Choreography

### Beat 1: Constant Train (Speed as Rhythm)
- **Stage:** Side-orthographic or low-FOV telephoto profile locked to the track. Foreground glowing distance markers via `InstancedMesh`, midground/distant parallax tier (station pillars, horizon lines) so the scene never reads as a flat scrolling conveyor.
- **Motion & feedback:** No warp-speed FOV, motion blur, or heavy bloom. Each time the train's nose crosses a marker, fire a brief emissive flare that decays into a faint strobe trail. Lock a world-space clock's discrete integer tick (sweep detent + gentle click) to an exact marker count (e.g., `1 tick = 2 markers lit`).
- **Scaffolding:** Layer one cue at a time: moving train over markers → ticking clock synced to crossings → diegetic numeric pairing anchored beside the active span (never stacked fractions or `v, d, t` variables).
- **Control:** One train speed slider. Dragging it live immediately shifts crossing tempo against the fixed beat.

### Beat 2: Thrown Baseball (Galilean Addition)
- **Stage:** Keep the exact same train, markers, and low-FOV side profile. Replace or ghost the side wall to thin, desaturated fresnel glass (never heavy refractive glass over the playfield).
- **Pitcher timing:** Three-beat physical rhythm—slow weight-back wind-up (anticipation), crisp 2–3 frame wrist snap at release, catcher mitt recoil/squash on arrival. Keep the lob slow enough to read individual intervals.
- **Single-sim dual trails:** Simulate the ball **once** in world space. Derive the train-frame overlay strictly via `x_world - v_train * t`. Attach the short arc to the car's local transform and plot the stretched arc in world space.
- **Proof cue:** Drop stroboscopic ghost balls along both arcs at identical equal-time intervals (e.g., every `0.1 s`). Match peak height `y(t)` and total flight duration exactly. Add faint horizontal connectors or vertical drop-markers linking simultaneous pairs to show forward carry `v_train * t`. At release, briefly project tip-to-tail vertical throw and horizontal train vectors.
- **Optional control:** Single flight-time scrub slider `t` and smooth pan between car-tracking (`v_train` zeroed) and platform-locked.

### Beat 3: Train-Frame Light Clock (Inertial Calm)
- **Stage:** Calm-inside vs. moving-outside contrast. Keep train, mirrors, photon, and co-moving camera parked near `(0, 0, 0)` on a floating-origin treadmill. Window mullions and vertical stanchions form a rigid plumb grid behind the mirrors so perpendicularity is self-evident.
- **Exterior motion:** Three parallax depth tiers through the window—fast foreground (poles, gravel, fences), medium midground (trees, buildings), slow distant (mountains, horizon)—softened by atmospheric haze and lower contrast/saturation than the interior. Project subtle rhythmic passing-shadow sweeps/light bars across the cabin interior synced to the foreground treadmill period.
- **Photon rule:** **Zero easing, zero squash-and-stretch, zero anticipation mid-flight.** The photon moves at strictly linear constant speed. Channel all tactile animation craft into the *mirrors* (white-core impact flash + expanding concentric ripple) and the *dial* (crisp escapement detent + spring settle + click).
- **Leak guard:** Show no diagonal trail and no world-space persistence while in the train frame. Lock the learner's baseline expectation for proper time ($\Delta t_0$): straight up, straight down, hits the exact same center spot every bounce.

### Beat 4: Platform-Frame Reveal (Predict → Observe → Reveal)
1. **Predict:** Brief on-screen prompt before detaching (*"When we step onto the platform, will the beam move faster or take longer per tick?"*). Unguided sandbox play alone rarely breaks Newtonian intuition.
2. **Observe (camera detach):** Blend smoothly with zero pop from train-locked to platform-locked without swapping scenes. First pass shows **no trails**—just the surprising diagonal path and synchronized mirror impact rings proving both observers agree the photon hits squarely (killing the "misses the top mirror" misconception).
3. **Reveal (geometric proof):** Fade in the ghosted train-frame vertical leg (`L`), platform-anchored horizontal base (`v * t/2`), and glowing hypotenuse (`c * t/2`) directly atop the live zigzag ribbon. Run **equal-speed pace comparison**—either twin pulses or animated arc-length ruler ticks moving identical world distance per second on both vertical and diagonal segments—so the viewer watches the vertical pulse hit its mirror while the diagonal pulse is still mid-flight.
- **Hold back formulas:** Only surface the Lorentz factor $\gamma$ readout *after* the longer-path/same-speed race visually clicks.

### Beat 5: Time Stretches & Reciprocity
- **Identical twin clocks:** Put an upright mirrored clock on the platform next to the identical twin inside the train, each driving a diegetic sweep dial or stacked tick-bar accumulator on its housing (and ideally pair with a tiny non-light digital/mechanical tick so learners know the mirror isn't "mechanically dragging").
- **Wavefront proof:** Emit a subtle circular reference wavefront ring expanding at speed `c` the instant the photon leaves the bottom mirror. In platform view, the photon rides cleanly on the rim at every slider speed—visually proving light isn't dragged like the baseball.
- **Side-by-side freeze/ghost:** Allow pausing/ghosting at one completed train tick to juxtapose vertical round-trip `2L` against the straight platform distance `2Lγ` covered in the same interval.
- **Reciprocity flip:** Provide a smooth platform ↔ train toggle. Stepping back onto the train flips the platform clock into the diagonal zigzag running slow—proving neither frame is "truly at rest."

---

## Simulation & Rendering Architecture

- **Floating-origin treadmill:** Never translate the train and camera endlessly along world `x`. Keep the hero assembly at `(0, 0, 0)` and recycle exterior geometry backward by `speed * delta` (or wrap positions with GLSL `mod()` on `uTime * uSpeed`). Eliminates WebGL float32 jitter, Z-fighting, and shadow-map swimming.
- **Single animation loop:** Drive exterior scrolling, shadow sweeps, baseball motion, photon bounce, and clock audio from one `requestAnimationFrame` accumulator with clamped `delta`. Cap `renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2))`.
- **Track markers shader:** Single `THREE.InstancedMesh` + custom GLSL `mod()` wrapping (`0` CPU matrix updates/frame), additive falloff fragment shader, and nose-pass flare impulse.
- **Exact Pythagorean photon driver:** Fix visual `c`. Derive `v_x = beta * c` and `v_y = c * Math.sqrt(Math.max(0, 1 - beta * beta))` (no transverse length contraction, so mirror gap `L` stays fixed).
- **Continuous proper-time integration:** **Never** compute displayed train time as `t / gamma` from the live slider `v` (dragging `v` snaps clocks backward/forward). Integrate accumulated phase every fixed step:
  ```ts
  tau += dt * Math.sqrt(Math.max(0, 1 - beta * beta));
  ```
- **Collision-coupled ticks:** Fire mirror flash, ripple shader, dial escapement detent, and Web Audio tick **strictly from the mirror-boundary bounce event** (`y = ±L/2`). Never use `setInterval` or an independent clock timer.
- **Pop-free camera detach:** Compute train-frame world pose `M_train * M_camLocal` and platform-frame pose `M_platformCam` every frame; `Matrix4.decompose` both into `Vector3` + `Quaternion` and interpolate with a parametric `alpha` (`0 → 1`) using cubic ease-in-out (`lerp` / `slerpQuaternions`). If reparenting at `t = 0`, use `scene.attach(camera)`, never `parent.add(camera)`.
- **Ring-buffered trail geometry:** Allocate a fixed-size ring buffer for photon history and update in place (no per-frame `BufferGeometry` rebuilds or GC stalls during the reveal). Use camera-facing triangle-strip ribbons with `aProgress` (`0..1`) and `aSide` (`-1..1`) attributes—**never** `THREE.Line` (capped at 1px on most WebGL/ANGLE backends). For static/dashed reference overlays, use `Line2` / `LineMaterial`.

---

## Look-Dev, Materials, Lighting & Shader Specs

- **Camera:** Locked side-orthographic or very low-FOV telephoto during Beat 1, Beat 2, Beat 3, and the Beat 4 comparison window. Zero gratuitous camera shake/bobbing during light-bounce beats.
- **Train windows vs. hero mirrors (performance budget):**
  - *Train side wall:* Thin, desaturated fresnel glass (`MeshPhysicalMaterial` low opacity or custom rim shader + subtle PMREM reflection). **Do not** use `transmission: 1.0`—it triggers a secondary scene render pass and blurs/refracts the baseball and trails behind it.
  - *Hero light-clock mirrors (sandwich construction):* Reserve `transmission: 1.0` strictly for the two hero beveled dielectric glass slabs (`ior: 1.5`, `roughness: 0.02`, explicit `thickness`, chamfered physical edge loops or baked edge bevel normal map) flush against high-metalness silvered backing plates (`metalness: 0.95`, `roughness: 0.08`) inside dark anodized instrument mounts.
- **Environment & tone mapping:** Always supply an HDR `scene.environment` map—low-roughness dielectric glass without one looks flat and invisible. Use `ACESFilmicToneMapping` routed through `EffectComposer` + `UnrealBloomPass` with a high threshold (`~0.85`) so **only** the photon core, trail tip, and mirror impact flash bloom—never the glass bevels or cabin interior.
- **Impact flash & concentric ripple:** Additive disk shader placed at bounce coordinates `y = ±L/2`: 1–2 frame white-core flash followed by an expanding, decaying `smoothstep` ring over `180–250 ms`.
- **Photon orb & ribbon trail shader:**
  - *Orb:* Custom radial `smoothstep` falloff (bright white core → saturated cyan/amber corona), `AdditiveBlending`, `depthWrite: false`.
  - *Live ribbon:* `AdditiveBlending`, `transparent: true`, `depthWrite: false`, `DoubleSide`, tail fade `pow(vProgress, 2.0)`, hotter head `uColor * (1.5 + (1.0 - vProgress) * 2.0)`, `smoothstep` taper on oldest vertices.
  - *Baseball trail ribbons:* Same `AdditiveBlending` + `depthWrite: false` rule with UV `v` tail alpha fade to prevent transparent sorting pops behind the glass wall.
- **Ghost & reference layer (`renderOrder` below active beam):** `NormalBlending`, `depthWrite: false`, opacity `0.15–0.25`, desaturated slate/cyan tint, thin dashed strokes (`Line2`/`LineMaterial` with animated `dashScale`/`dashSize`/`gapSize` for equal-speed pace ticks). Cap visible zigzag history and apply temporal opacity falloff or subtle `THREE.FogExp2` so the newest triangle always wins figure-ground hierarchy.
- **Exterior vs. interior separation:** Exterior scenery sits lower in contrast, saturation, and sharpness than the clock cavity, so high-speed parallax never out-competes the photon.

---

## Audio-Visual Rhythm & Speed Detents

Audiovisual "temporal ventriloquism" sells dilation faster than decimals. Give the **platform clock** a crisp, neutral metronome click and the **train clock** a slightly warmer, lower-timbre click panned spatially inside the car.

Ramp `β = v/c` smoothly from `≈ 0` to `~0.90–0.95c` with subtle detents at audible harmonic polyrhythms (never linger around `0.1c–0.2c` where `γ = 1.005–1.02` feels indistinguishable from `1:1`):

| Slider `v / c` | Tick rate (`1 / γ`) | Audible / visual relationship |
| --- | --- | --- |
| `0% c` | `1.000×` | `1:1` unison |
| `50% c` | `~0.866×` | Gentle phasing drift |
| `60% c` | `0.800×` | `4:5` polyrhythm |
| `80% c` | `0.600×` | `3:5` polyrhythm |
| `86.6% c` | `0.500×` | Exact `1:2` half-speed landmark |
| `90% c` | `~0.436×` | Dramatic Lorentz knee |

---

## Non-Negotiable Anti-Patterns

- **Speeding up the diagonal photon** (adding `sqrt(c² + v²)` instead of fixing `|v_photon| = c`)—teaches the baseball rule for light and destroys the lesson.
- **Easing, squashing, or anticipating the photon mid-flight**—falsifies constant speed `c`.
- **Recomputing clock time as `t / gamma`** when scrubbing `v`—makes hands teleport backward/forward.
- **Driving the dial with `setInterval` or an independent timer**—drift breaks the causal link between bounce and tick.
- **Wide-angle perspective or free orbit during first comparisons**—foreshortening fakes acceleration, height mismatches, and false leg/hypotenuse ratios.
- **Stacking `transmission: 1.0` windows over transmissive mirrors**—tanks frame rate and distorts trajectories.
- **Using `THREE.Line` for photon trails**—drops to 1px on ANGLE/WebGL backends.
- **Using `parent.add(camera)` on frame detach**—causes a jarring local-offset teleport.
- **Per-frame `BufferGeometry` rebuilds**—causes GC stutter right during the reveal shot.
- **Low bloom threshold or missing `ACESFilmicToneMapping` / HDR `scene.environment`**—muddy glare or dead invisible glass.
- **Depth-writing or additive ghost layers**—causes sorting soup that steals luminance from the live photon.
- **Unbounded zigzag trail history**—destroys figure-ground separation.
- **Introducing front-to-back train clocks in Concept 1**—mixing relativity of simultaneity with tick-rate dilation overloads beginners.
- **Framing the platform as "truly stationary"** or letting viewers mistake optical viewing lag / mechanical drag for time dilation.
- **Showing `T = γ T₀` before the visual race clicks**—flips the learner from intuition to memorization.
- **Claiming un-aberrated geometry is "what a camera sees at 0.8c"** or showing flattened/pancaked objects without noting Terrell-Penrose rotation.

---

## Recommended Asset Split (Astra vs. Baku)

- **Astra (procedural Three.js / GLSL):** Track marker `InstancedMesh` + `mod()` wrap shader, floating-origin parallax layers & passing shadow sweeps, photon orb/ribbon ring buffer, impact flash + ripple shaders, circular `c` wavefront ring, `Line2` equal-speed pace ticks & ghost layers, camera `alpha` pose blender, fixed-step `tau` accumulator, and Web Audio spatialized ticks.
- **Optional Baku 3D assets (polish & weight):** Clean beveled mirror housing / anodized optical mounts (with true chamfered edge loops), minimalist diegetic clock dial/escapement hand, streamlined train carriage shell (keeping window panes separate for cheap fresnel material assignment), distant station pillars, and a readable side-profile pitcher/catcher rig staged for the three-beat wind-up/snap/recoil.
