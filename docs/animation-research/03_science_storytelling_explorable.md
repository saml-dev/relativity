> **Coverage note:** The input payload contained 7 reports (`21_brian_cox_storytelling`, `22_3blue1brown_intuition`, `23_ciechanowski_3d_craft`, `24_kurzgesagt_veritasium_arcs`, `25_pixar_in_a_box_brilliant`, `26_explorable_explanations_3d`, and the Mayer CTML / Sweller CLT report whose trailing sources were cut off). Topics 28–30 were truncated before arrival; nothing below extrapolates beyond the 7 reports received.

---

# Engineering & Craft Brief: Science Communication & Interactive Explorable Pedagogy

**Target:** Interactive 3D Relativity course (Brian Cox intuition-first tone, minimal math, Astra-led WebGL/Three.js + optional Baku 3D assets).  
**Prototype scope:** Concept 1 — Train → Baseball → Train-frame light clock → Platform-frame light clock → Time stretches.

---

## Core Thesis & Resolved Design Tensions

Four places where top explainers disagree — and the calls we commit to for Concept 1:

1. **Unified stage vs. isolated canvases.** Ciechanowski favors one isolated canvas per figure; 3B1B/Veritasium/Explorable Explanations demand zero cuts between reference frames.  
   **Call:** Run Beats 1–4 inside **one unified WebGL scene and world space** (never cut to a new canvas between train-frame and platform-frame light clocks). Use `IntersectionObserver` to pause the render loop when off-screen, and only spin up separate canvases across major chapters that do not share an observer transition.
2. **Free 3D orbit vs. locked presets.** Exploration needs proof the scene is truly 3D; novices drown in 6-DoF cameras and perspective skew breaks geometric proofs.  
   **Call:** **Preset-first camera with tight bounded nudge.** Default to low-FOV / near-orthographic side elevation on Beats 3–4 so foreshortening never distorts vertical leg vs. hypotenuse. Allow subtle constrained drag-orbit with a one-tap snap back to Side Elevation.
3. **Warm Earthliness (Cox) vs. matte studio (Ciechanowski) vs. zero clutter (Mayer).**  
   **Call:** **Sunlit architectural minimalism.** One warm daylight key light, matte neutral ground and trackbed, clean stylized Baku carriage shell that fades to translucent glass during light-clock beats, and stripped-down motion anchors (rails, ties, minimal pillars). No dark-space neon/bloom haze, no photoreal rivets, no birds, passengers, luggage, ads, or ambient dust.
4. **Silent-first text vs. spoken narration.**  
   **Call:** Never pair narration with verbatim paragraph captions (CTML redundancy trap). Default silent mode uses **2–5 word diegetic 3D leader-line labels** plus one-line keyframe-synced beat prompts. Optional narration puts full transcripts behind an opt-in accessibility toggle.

---

## Concept 1 Beat-by-Beat Architecture

Reuse the **exact same carriage, rails, and marker geometry** across all four beats. Each beat introduces exactly one new variable while keeping prior spatial anchors alive.

| Beat | Question / Emotional Role | Camera & Staging | Active Controls (Hard Cap: 1–2) | Reveal / Exit Condition |
| --- | --- | --- | --- | --- |
| **1. Train (`v`)** | Grounded Earthly warmth. Motion as familiar human experience before any jargon. | Unhurried sunlit track-side view gliding with train across minimal landscape markers (ties, meter ticks, pillars). | Train speed `v`, distance/stopwatch marker toggle. | Learner feels `speed = d / t` intuitively without leading with the equation. |
| **2. Baseball (`v + u`)** | Build and *validate* Newtonian confidence. Respect the everyday rule so breaking it later hits hard. | Continuous blend from track-side into the cutaway carriage interior (no cut). Color-coded velocity arrows alive on screen. | **Prediction tap** before reveal (e.g., platform speed of thrown ball: 60 / 80 / 100 mph), then `v` and throw speed `u`. | System 1 intuition confirmed with crisp arrow summation. Learner feels invested and sure speeds add. |
| **3. Train-Frame Light Clock (`c`)** | "Same bounce, new projectile." Establish calm baseline normality. | Locked side-on interior view; swap baseball for emitter/mirror plates and bouncing photon pulse. Train shell begins translucent framing. | Play / Pause + reversible time scrubber `t`. | Several symmetrical, predictable vertical bounces + steady metronomic audio pulse. Zero tension yet. |
| **4. Platform-Frame Light Clock (`t` stretches)** | Controlled paradox → awe. Same photon, inescapable geometry. | **Single continuous dolly-out** through the translucent carriage wall onto the stationary platform. Photon keeps glowing and tracing its world-space path so the vertical line visibly stretches into a sawtooth diagonal. | Frame toggle (`Train` ↔ `Platform`), continuous `β = v/c` slider with snap-stops, `Keep time fixed (breaks c)` vs. `Keep c fixed (stretches tick)` conflict toggle, optional split/ghost compare. | **Paradox Pause** (slow-mo/silent hold when diagonal strikes ceiling mirror) → side-by-side vertical vs. diagonal trails → right-triangle overlay → dual clocks diverging → transfer beat (`0.866c` = 2× slower tick, including heartbeats, not just mirrors). |

**Ending Concept 1:** Do not close with a quiz summary. Gesture forward to the boundary of knowledge (Cox): this simple Pythagorean trade-off between space and time hints at the deeper puzzle of spacetime, gravity, and mass-energy. Keep length contraction and relativity of simultaneity strictly **out** of Concept 1.

---

## Narrative, Pacing & Motion Rules

- **Build the bridge before naming the thing.** Reveal order is strictly: *everyday motion → committed prediction → contradiction felt visually → geometric right triangle → name ("time dilation") → shorthand notation (`t'`, `γ`)*. Never open with Einstein's postulates, `γ`, or "time is relative."
- **Detective-story framing.** Present each beat as a testable dilemma (*"What breaks if the speed of light refuses to add like the baseball?"*), never a textbook claim or appeal to authority.
- **Modulated rhythm ("slow cinema" pivot).**
  - Beats 1–2: brisk, confident momentum once the grounded opening registers.
  - Beat 3: calm, even, metronomic vertical ticks (let at least a few full round-trips settle before pivoting).
  - Beat 4 pivot: decelerate playback or pause right as the diagonal beam reaches the ceiling mirror; hold **silent breathing room** with extraneous UI dimmed so the learner absorbs the contradiction emotionally before any label names it.
- **Continuous transformations (`Transform` continuity).** Every conceptual shift must interpolate in place — trackside → interior, vertical bounce → sawtooth diagonal, trail lengths → `t` and `t'` terms. Hard cuts break object permanence and invite skepticism that the simulation cheated.
- **Non-spoiling nudges.** When a learner stalls or predicts wrong, visually pulse the mismatched clocks or highlight the diagonal trail to redirect attention to invariant `c`. Do not flash `γ` or the answer.
- **Audio arc (optional, user-toggleable).** Inside the train, each photon bounce emits a steady, comforting heartbeat pulse. Switching to the platform view audibly stretches/slows the train clock's interval strictly in sync with the longer diagonal path. Drop audio to brief silence at the first diagonal mirror strike.

---

## Visual Staging, Lighting & Color Specs

- **Semantic color lock (one concept = one hue across the entire course):**
  - Train / carriage velocity `v`: **amber**
  - Baseball / Newtonian projectile: **cyan**
  - Photon pulse & world-space trail: **one dedicated high-contrast hue**, never reused for vectors or UI accents, identical in both frames
  - Reference ground / track ties / pillars: muted low-contrast neutrals (parallax cues only)
  - Carriage structure (optional Baku asset): clean low-noise beveled frame that smoothly fades to **translucent glass** whenever the photon path is active
- **Lighting & surface craft:**
  - Bright, warm daylight studio key light with soft shadow attenuation on a matte neutral floor.
  - Subtle specular highlights on metal rails and mirror plates only — matte everywhere else so edges and tick marks stay razor-sharp.
  - Crisp normals, beveled rails/mirror plates, procedural baseball seam, and `devicePixelRatio` scaling for Retina sharpness.
- **Camera spec:**
  - Side-elevation low-FOV / near-orthographic preset as the canonical comparison angle for Beats 3–4.
  - Camera frame switch = smooth interpolation of camera parent/target between train-anchored and platform-anchored space while keeping world geometry continuous.
  - Constrain orbital drag (polar/azimuth clamps) so users can verify 3D depth without warping path-length comparisons or fighting page scroll.
- **Diegetic labeling:**
  - Anchor 2–5 word labels directly to vertices, mirrors, vectors, or trails (`Vertical path`, `Diagonal path`, `Same light speed`) with crisp `CSS2DRenderer` / DOM leader lines. Zero corner legends or floating dashboard boxes.
- **Transient attention gating:**
  - Dim inactive layers (fade platform scenery when spotlighting the right triangle; fade train shell to glass when spotlighting the photon; keep vertical ghost reference line subtly visible next to the live diagonal trail).

---

## Deterministic Simulation & WebGL Architecture

- **Pure stateless simulation kernel:** Drive everything as `state = f(t, β)` where `β = v/c` and `γ = 1 / sqrt(1 - β²)`. **Never** integrate position via `requestAnimationFrame` delta-time — scrubbing backward, pausing mid-bounce, or dragging `β` while paused must snap cleanly with zero drift, trail tearing, or missed mirror hits.
- **Single shared physics state** across Beats 3 & 4 (one `c`, one mirror separation `L₀`, one `β`).
- **Analytic geometry (no faked keyframes):**
  - Train-frame vertical leg: `L₀`
  - Half-round-trip horizontal travel: `v · Δt / 2`
  - Platform-frame diagonal hypotenuse: `sqrt(L₀² + (v · Δt / 2)²)`
  - Render fading trajectory ribbons (baseball arc and photon pulse) from analytic path samples over `[t - Δ, t]`, plus faint **persistent bounce stamps** on both train floor and platform floor so path-length comparison survives scrubbing and defeats working-memory transience.
- **Side-by-side comparison:** Support either a translucent vertical ghost overlay inside the moving car or a toggleable split viewport (`renderer.setViewport` / `renderer.setScissor`) comparing proper path (`L₀`) against diagonal hypotenuse in lockstep.
- **Reactive `β = v/c` slider with dual-regime snap-stops:** Span continuously from everyday speeds (`~0.01c`, Newtonian limit where dilation is imperceptible) through relativistic speeds (`0.95c`–`0.99c`) with discrete snap-stops (`Bullet Train`, `0.5c`, `0.866c (2× slower)`, `0.99c`).
- **Coupled dual clocks:** Drive two physical/HUD phase dials strictly from photon round-trip events (`Δt₀` proper vs. `Δt` dilated) — never decorative timers.
- **Performance hygiene:** Gate WebGL render loops with `IntersectionObserver` so off-screen scenes consume zero GPU. Keep dependencies lightweight and custom shaders focused on clean trajectory ribbons/fades rather than heavy post-processing bloom.
- **Asset boundary (Astra + Baku):** Core geometric mechanisms (mirrors, photon pulse, ribbons, rulers, right-triangle overlay, tick stamps, vector arrows) must be **programmatic WebGL/Three.js** bound directly to the math state. Optional Baku 3D assets belong strictly to the grounded human-scale shell (beveled train carriage exterior, bogies, baseball, minimal platform furniture) and must never obscure or decouple from the glass cutaway / mirror plane.

---

## Anti-Patterns to Ruthlessly Avoid

- **Spoiling the punchline:** Naming "time dilation," displaying `γ`, or showing `t' = γt` before the viewer physically watches the diagonal trail break their expectation.
- **Hard cuts between frames:** Teleporting from "inside train" to "station platform" breaks object permanence and lets skeptical learners assume parameters changed behind the scenes.
- **Frame-delta physics for scrubbing:** Incremental animation state breaks backward scrubbing, mid-bounce pausing, and live `β` dragging.
- **Wide-FOV perspective distortion on Beat 3–4:** Perspective foreshortening visually falsifies the central geometric claim (hypotenuse > vertical leg).
- **Dark-space neon/bloom aesthetic:** Low contrast and glowing haze hurt precision, depth reading, and tick-mark legibility compared to clean daylight staging.
- **Seductive-detail bloat:** Photoreal interiors, swaying foliage, birds, passengers, ads, or camera shake spike extraneous cognitive load and bury the triangle.
- **Split-attention UI / knob-soup dashboards:** Corner legends, unanchored sidebar equations, or exposing `v`, `u`, `c`, `γ`, train length, and time scale all at once on Beat 1.
- **Redundancy overload:** Auto-displaying verbatim transcripts on top of spoken narration, or racing through the Beat 4 climax with continuous voiceover and busy bars.
- **Continuous unpausable loops:** Forcing learners to compare vanished motion in working memory without persistent trails, bounce stamps, or a pause/scrub handle.
- **Mocking Newtonian intuition or lecturing dogma:** Treating the baseball rule as "wrong" destroys trust; treating Einstein as unquestionable authority kills discovery.
- **Over-stuffing Concept 1:** Dragging length contraction, relativity of simultaneity, or matrix algebra into the first light-clock lesson.
- **Inconsistent semantic colors or static snapshots:** Reassigning colors across beats destroys tracking; showing two frozen "slow vs. fast" pictures misses the continuous deformation proof.
- **Passive quiz / "Next" movie wrappers:** Never turn direct manipulation into a gated multiple-choice test or a passive video with a Play button and no scrubber.
