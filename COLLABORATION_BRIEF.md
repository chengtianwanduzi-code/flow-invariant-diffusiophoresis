# Collaboration Brief: Microfluidic Validation of Flow-Invariant Diffusiophoretic Bounds

- **Project**: `S3-FLOW-INVARIANT`
- **Status**: **Seeking Experimental Collaborator**
- **Target Venues (upon clean experimental validation)**: *Physical Review Letters* (*PRL*) or *Nature Communications*

---

## 1. Ideal Experimental Partner Profile

We specifically aim to collaborate with an experimental group that **already operates** standard microfluidic/colloidal optical instrumentation (so no custom optics need to be built from scratch):

- **Microfluidic platform**: Closed, no-flux dual-inlet stopped-flow cells (both thin quiescent channels and deeper convective or actively stirred closed chambers);
- **Colloidal tracer system**: Standard dilute fluorescent colloidal nanospheres (e.g., carboxylated polystyrene) with routine DLS / zeta-potential stability screening;
- **Simultaneous quantitative salt-field readout**: Co-registered quantitative salt concentration imaging (e.g., quantitative phase microscopy, digital holography, interferometric refractive-index imaging, or an independently calibrated salt-sensitive optical channel — **not** an ordinary passive fluorescent dye whose diffusivity differs from the electrolyte).

---

## 2. Compact Three-Stage Joint Workflow

Detailed operating parameters, exact salt ratios, mixing-width tolerances, and control-arm specifications are documented in our private Experimental Design Dossier and shared immediately upon mutual interest.

1. **Stage 1 — Same-Batch Stability & Mobility Calibration**
   - Verify colloidal stability (DLS) and independently calibrate fluid-frame diffusiophoretic mobility across the target electrolyte window to confirm convexity and stay within the required calibration error budget.
2. **Stage 2 — Decisive Thin-Cell Multi-Arm Blind Test**
   - Perform compact randomized, mirrored-gradient runs (`N_rep = 3` per arm) comparing the pre-calibrated inverse pre-loading arm against uniform and mismatched/control arms using our frozen blind analysis script.
3. **Stage 3 — Strong-Flow Invariance & Cross-Chemistry Blind Prediction**
   - Introduce controlled strong closed-chamber flow (verified independently to heavily deform spatial trajectories) while confirming that joint $(c, n)$ states remain strictly bounded above the forbidden region, followed by a blind cross-electrolyte or cross-charge prediction test.

---

## 3. Proposed Division of Labor & Authorship

- **Our group (Theory / Computation / Analysis)**: Complete mathematical derivations, nonlinear mobility/convexity calibration fits, custom 2D/3D simulations matched to your exact cell geometry, frozen blind-analysis code, and collaborative manuscript/SI writing.
- **Experimental partner**: Microfluidic experiments across Stages 1–3, experimental diagnostics (stability, optical registration, velocity/deformation verification), and experimental section writing.
- **Authorship**: Shared co-first / co-corresponding authorship agreed transparently before experiments begin.

To request the full **Experimental Design Dossier** (including figures, exact operating window, and audited simulation package), please open an Issue or contact [`chengtianwanduzi-code`](https://github.com/chengtianwanduzi-code).
