# QUANTUM CONSTRUCT // RED PILL PROTOCOL (V3.4)

## Master Design, Engineering, Pedagogical & Pre-Public Release Rules

* **Document Status:** Complete Pre-Public Release Specification & Verified Audit Sign-Off (Global + Missions 01–06)
* **Date Marked:** December 1, 2026
* **Collaboration & Attribution:** Developed by the Author with design, engineering, and review assistance from **Gemini (Google)**

## 1. Architecture & Single-File Delivery Rules

* **Single Self-Contained File:** All HTML structure, CSS styling, inline SVG diagrams/plots, and JavaScript application logic reside in one standalone `.html` file (`quantum_construct.html`) with zero build step required.
* **Minimal External Dependencies:** Only KaTeX `v0.16.11` (CSS, JS, and auto-render via jsDelivr CDN) is loaded externally for mathematical typesetting. All interactive charts, circuit diagrams, and animations are rendered natively via inline SVG and HTML5 Canvas.
* **Zero Blocking Dialogs:** Native browser `alert()`, `confirm()`, and `prompt()` popups are strictly forbidden. Destructive actions (such as `[RESET]`) use an inline, non-blocking confirmation banner below the HUD.
* **Local-Only Persistence:** Progress, earned XP, and active mission/step state are stored strictly in browser `localStorage` (`quantum_construct_v28_state`) with graceful `try/catch` fallbacks. No backend, cookies, or tracking.

## 2. Visual Design, Responsive Scaling & Portrait Rules

* **Fluid Responsive Typography:** Root font size uses CSS `clamp(14px, 0.45vw + 12.6px, 17px)` so text, equations, and UI controls scale smoothly across mobile phones, tablets, and desktop/laptop screens without manual font-scaling buttons.
* **Responsive Auto-Fitting Grids:** Multi-column grids (Mission Map, Scientist Dossier Codex, and 3-scientist rows) use `repeat(auto-fit, minmax(290px, 1fr))` plus clean `@media` breakpoints (`940px` and `680px`) so cards wrap cleanly and never split names or headers mid-word.
* **Locked Portrait Aspect Ratios (Zero-Squish):** Scientist portrait frames have explicit fixed flex-basis and dimensions (`flex: 0 0 72px; width: 72px; height: 78px;` on mission cards; `64px × 64px` in the Codex) and are explicitly excluded from flex-shrinking (`:not(.sci-portrait-frame)`).
* **Holographic Matrix Phosphor Effect + Full-Color Reveal:** Portraits default to a green phosphor scanline aesthetic and smoothly strip scanlines to reveal natural full color on hover, keyboard focus, or tap/click.
* **Resilient Image Fallbacks:** Every portrait includes `referrerpolicy="no-referrer"`, a bespoke high-contrast SVG silhouette fallback underneath, and an `onerror` handler that removes broken `<img>` tags cleanly so no broken-image icon ever appears.

## 3. Mathematical & Scientific Rigor Rules

* **Strict LaTeX / KaTeX Rendering:** All mathematical formulas, ket notation, complexity bounds, and Greek symbols are rendered via KaTeX (`$...$` inline, `$$...$$` display) with `text-transform: none !important` enforced on `.katex` so case-sensitive math symbols ($n, N, p, d, r, a$) are never altered by heading styles.
* **No Pop-Sci Hand-Waving:** Popular myths ("quantum parallelism computes all $2^n$ answers at once," "$O(\sqrt{N})$ is polynomial," "Grover breaks AES-128 easily," "a prime database + Grover replaces Shor") are explicitly audited and refuted using exact theorems (Holevo's theorem, Born rule, Zalka's parallelization bound, BBBV, Prime Number Theorem, Bekenstein/cosmic atom limits, and Surface Code Threshold Theorem).
* **Exact Quantitative Modeling:**
  * **Mission 01:** Two-sided unitarity ($U^\dagger U = I$ and $U U^\dagger = I$), exact 2-qubit Deutsch phase-kickback state vectors.
  * **Mission 02:** Exact $M = 4$ amplitude trace, elementary gate decomposition (Clifford vs. Toffoli cost), exact 2D Hilbert rotation angle $\theta = 2\arcsin(\sqrt{k/M})$, and sinusoidal over-rotation curve.
  * **Mission 03:** Full 5-stage BBBV hybrid argument, query magnitude conservation ($\sum_x q_x(t) = 1$), Cauchy–Schwarz step, and adversarial spotlight budget lab.
  * **Mission 04:** Exact modular arithmetic (`gcd`, `modPow`, multiplicative order), exact QFT probability spectrum with spectral leakage, real continued-fraction convergent extraction, and Shor vs. Regev vs. GNFS scaling.
  * **Mission 05:** Prime Number Theorem scaling ($\approx 2^{1013.5}$ primes for 1024-bit factors), $\log_2$ asymptotic wall plot against the $2^{266}$ observable-universe atom limit, and Gidney 2021 vs. 2025 physical qubit compression chart.
  * **Mission 06:** 2001–2026 hardware timeline, $d=3$ rotated surface code schematic, $2d^2 - 1$ physical qubits per logical qubit, and threshold suppression $\epsilon_L(d) = 0.1 \cdot (p / p_{\text{th}})^{(d+1)/2}$.

## 4. Pedagogical & Interactive Lab Rules

* **6-Mission, 4-Step Campaign Structure:** Every mission follows a consistent 4-step progression:
  * **Step 01 (+60 XP):** Foundational Theory & Architects
  * **Step 02 (+60 XP):** Stage-by-Stage Mathematical / Circuit Walkthrough (unlocks a full combined summary ledger at the final stage)
  * **Step 03 (+70 XP):** Hands-On Interactive Simulation / Audit Lab
  * **Step 04 (+60 XP):** 3 Red Pill Mastery Checks (+20 XP each)
* **Loophole-Free Interactive Verification:** In labs like the Mission 01 1-Shot Oracle Hack, classification buttons remain cryptographically locked until the user completes the full physical query protocol.
* **Immediate Diagnostic Feedback:** Every Red Pill Mastery Check provides an exact derivation when answered correctly and a targeted diagnostic hint explaining the specific misconception when answered incorrectly.
* **Authentic Author Voice:** Mission 05's "Prime Database Trap" is framed directly from the author's first-person perspective questioning whether a precomputed prime database + Grover could shortcut Shor's algorithm, then auditing the idea rigorously.

## 5. Gamification & Telemetry Rules

* **Transparent 1,500 XP Campaign (250 XP per Mission):** Persistent top HUD tracks Neural Sync percentage (0%–100%), exact XP (`earned / 1500 XP`), and Rank progression (`[INITIATE]` $\rightarrow$ `[RED PILL]` $\rightarrow$ `[OPERATOR]` $\rightarrow$ `[ARCHITECT]` $\rightarrow$ `[THE ONE]`).
* **Free Jump Enabled:** Users can jump freely between any mission node on the Mission Map or any step tab inside a mission without artificial paywalls or hard locks.

## 6. Attribution, Licensing & Accessibility Rules

* **Full Scholarly & Portrait Citations:** All 9 featured scientists (Feynman, Deutsch, Grover, Bennett, Brassard, Vazirani, Shor, Regev, Gidney) include primary paper citations and explicit archival portrait attributions/licenses both on individual cards and in the Codex Attribution Ledger.
* **AI Assistance & Release Date Disclosure:** Explicit attribution to **Gemini (Google)** and the **December 1, 2026** release/audit date appear in the HTML metadata header, visible site footer, and Codex header.
* **Sensory & Performance Controls:** `[RAIN: ON/OFF]` and `[AUDIO: ON/OFF]` toggles in the top HUD, plus `@media (prefers-reduced-motion: reduce)` support.
* **Keyboard & Screen-Reader Accessibility:** Semantic `<button>` tags, `role="button"`, `tabindex="0"`, `aria-label` attributes on SVGs and controls, and Enter/Space/Escape keyboard support.

## 7. Pre-Public Web Deployment & Online Hosting Rules

* Valid byte-0 `<!DOCTYPE html>` and `<html lang="en">` with zero stray wrapper characters.
* Complete `<head>` metadata (charset, viewport, title, description, Open Graph, Twitter Card, inline SVG data-URI favicon).
* HTTPS-only external assets with verified SHA-384 Subresource Integrity (`integrity` + `crossorigin="anonymous"`).
* Bounded KaTeX load guard, gesture-compliant Web Audio API initialization, zero horizontal overflow on mobile (`360px`–`430px`), and clear client-side privacy notice.

## 8. Phase 1 Audit Checklist — VERIFIED (Global Shell + Missions 01–03)

### A. Global Shell & Public Readiness Checks
* [x] Single self-contained `.html` file (`quantum_construct.html`); byte-0 valid `<!DOCTYPE html>` with stray fences removed; only KaTeX `v0.16.11` loaded externally.
* [x] Complete `<head>` metadata (charset, viewport, title, description, Open Graph, Twitter Card, inline SVG favicon).
* [x] **Gemini (Google) collaboration credit + December 1, 2026 date stamp** present in HTML metadata, visible footer, and Codex header.
* [x] Zero `alert()` / `confirm()` / `prompt()`; inline confirmation banner for `[RESET]`.
* [x] `localStorage` (`quantum_construct_v28_state`) wrapped in `try/catch`; privacy note present.
* [x] HUD telemetry verified (Neural Sync %, exact `1500 XP` across 6 × 250 XP missions, 5-tier rank scale, Free Jump enabled, `[RAIN]` and `[AUDIO]` toggles).
* [x] Responsive root `clamp(...)` font scaling, auto-fitting grids, `940px`/`680px` breakpoints, `.katex { text-transform: none !important; }`, zero horizontal overflow on mobile.
* [x] Portrait locks (`72px × 78px` / `64px × 64px`), phosphor-to-color reveal, `referrerpolicy="no-referrer"`, SVG silhouette + `onerror` removal.
* [x] Bounded KaTeX load guard, Web Audio gesture compliance, reduced-motion respect, and keyboard/ARIA accessibility.

### B. Mission 01 — Audited & Passed (250 XP)
* [x] **Step 01 (+60 XP):** Theory & Architects (Feynman, Deutsch) with primary citations and archival portrait licenses.
* [x] **Step 02 (+60 XP):** Exact two-sided unitarity ($U^\dagger U = I$, $U U^\dagger = I$) and exact 2-qubit Deutsch phase-kickback trace + combined summary ledger unlocked at Stage 4.
* [x] **Step 03 (+70 XP):** Loophole-free 1-Shot Oracle Hack locks classification until both $f(0), f(1)$ are queried (Classical) or Stages 0→4 + measurement complete (Quantum).
* [x] **Step 04 (+60 XP):** 3 Red Pill Mastery Checks (+20 XP each) with exact derivations and diagnostic hints.

### C. Mission 02 — Audited & Passed (250 XP)
* [x] **Step 01 (+60 XP):** Theory & Architect (Grover), primary citation, archival portrait license, and pop-sci myth refutations ($O(\sqrt{M}) = O(2^{n/2})$, Zalka's $\sqrt{K}$ bound, AES-128 reality).
* [x] **Step 02 (+60 XP):** Exact $M = 4$ amplitude trace, Clifford vs. Toffoli gate decomposition, and full ledger unlocked at Stage 3.
* [x] **Step 03 (+70 XP):** Interactive 2D Hilbert rotation plane ($\theta = 2\arcsin(\sqrt{k/M})$) and sinusoidal over-rotation probability curve.
* [x] **Step 04 (+60 XP):** 3 Red Pill Mastery Checks (+20 XP each) with complete derivations and targeted diagnostic hints.

### D. Mission 03 — Audited & Passed (250 XP)
* [x] **Step 01 (+60 XP):** Theory & Architects (Bennett, Brassard, Vazirani) with primary citations, portrait licenses, and clean responsive 3-card wrapping.
* [x] **Step 02 (+60 XP):** Full 5-stage BBBV hybrid argument, query magnitude conservation ($\sum_x q_x(t) = 1$), Cauchy–Schwarz derivation, and complete ledger unlocked at Stage 4.
* [x] **Step 03 (+70 XP):** Interactive adversarial spotlight budget lab accurately models uniform vs. starved-region worst-case $\ell_2^2$ separation.
* [x] **Step 04 (+60 XP):** 3 Red Pill Mastery Checks (+20 XP each) with complete derivations and targeted diagnostic hints.

## 9. Phase 2 Audit Checklist — VERIFIED & PUBLIC RELEASE SIGN-OFF (Missions 04–06)

### E. Mission 04 — Audited & Passed (250 XP)
* [x] **Step 01 (+60 XP):** Shor & Regev architect cards with verified portraits and citations; order-finding reduction, difference-of-squares split with $k \ge 2$ distinct odd prime factors defined, QFT shift invariance, and Regev's $\tilde{O}(n^{3/2})$ improvement.
* [x] **Step 02 (+60 XP):** Concrete $N = 15$ trace across coprime bases $a \in \{2, 7, 11, 13\}$, explaining why $Q = 16$ suffices when $r \mid Q$ vs. general $Q \ge N^2$, unlocking the full combined ledger at Stage 4.
* [x] **Step 03 (+70 XP):** Live QFT spectral leakage & continued-fraction cracker across $N \in \{15, 21, 33, 35\}$ with normalized Born-rule sampling, explicit `+70 XP` lab status indicator, and exact convergent table.
* [x] **Step 04 (+60 XP):** 3 Red Pill Mastery Checks (+20 XP each) covering Fourier shift invariance, Legendre's $Q \ge N^2$ bound, and Regev's lattice QFT.

### F. Mission 05 — Audited & Passed (250 XP)
* [x] **Step 01 (+60 XP):** Authentic first-person author framing of the Prime Database Trap, Craig Gidney architect card, Prime Number Theorem density ($\approx 2^{1013.5}$), $2^{266}$ cosmic atom limit, and QRAM loading wall.
* [x] **Step 02 (+60 XP):** 4-stage quantitative failure breakdown unlocking the complete RSA-2048 attack & resource ledger (Prime DB, Grover, GNFS, Gidney–Ekerå 2021, Gidney May 2025).
* [x] **Step 03 (+70 XP):** Interactive $\log_2$ Asymptotic Wall SVG with 4-curve inline legend, properly formatted `2^x` superscript telemetry, and Gidney 2021 vs. 2025 ($20\times$ qubit compression) chart.
* [x] **Step 04 (+60 XP):** 3 Red Pill Mastery Checks (+20 XP each) on the Prime Number Theorem, QRAM $\Omega(M)$ loading fallacy, and Gidney 2025 resource compression.

### G. Mission 06 — Audited & Passed (250 XP)
* [x] **Step 01 (+60 XP):** 2001–2026 quantum hardware & fault-tolerance timeline (IBM–Stanford NMR through Willow/neutral-atom below-threshold codes, Gidney 2025, and NIST ML-KEM/ML-DSA) plus Surface Code Threshold Theorem.
* [x] **Step 02 (+60 XP):** Rotated surface code walkthrough with inline $d=3$ lattice schematic ($9$ data + $8$ $X/Z$ stabilizer ancillas $= 17$ physical qubits), $2d^2 - 1$ derivation, and full $d = 3 \dots 27$ scaling ledger.
* [x] **Step 03 (+70 XP):** Interactive Surface Code Threshold & Footprint Simulator accurately demonstrating error amplification above $p_{\text{th}} = 1.0\%$ and exponential suppression below threshold, with case-safe KaTeX header rendering.
* [x] **Step 04 (+60 XP):** Final 3 Red Pill Mastery Checks (+20 XP each) completing the 1,500 / 1,500 XP campaign and unlocking `[THE ONE]` rank.

---

**FINAL RELEASE STATUS:** `READY FOR PUBLIC DEPLOYMENT` (Audited December 1, 2026).
