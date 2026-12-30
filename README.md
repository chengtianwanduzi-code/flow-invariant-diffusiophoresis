# Flow-Invariant Diffusiophoretic Forbidden Region (`S3-FLOW-INVARIANT`)

> **Status**: **Seeking Microfluidic / Soft-Matter Experimental Collaborator** (`Dry-Lab Verification Complete · Experimental Validation Partner Needed`)  
> **当前状态**：**需寻找实验合作方**（理论推导、强流场数值验证与实验误差预算门控已闭环，诚寻微流控/胶体光学实验课题组联合推进）

---

## Visual Summary: Flow-Invariant Shield Under Strong Vortex Stirring

**The core physical phenomenon in one animation (zero equations required):**  
An identical closed-chamber vortex flow ($Pe_s \approx 63$) tears both colloidal clouds into complex spiral filaments—yet **counterintuitively pre-loading fewer colloids on the high-salt side** keeps **100% of spatial pixels (`0 / 12,800` breaches)** strictly above an invisible phase-space shield, whereas conventional uniform loading plunges deeply into the forbidden region.

![Live 2D Vortex Stirring Simulation and Phase-Space Shield](./assets/flow_invariance_vortex_demo.webp)

### How to Read the Simulation in 30 Seconds
- **Left panels (Top vs. Bottom — identical vortex flow)**: Simulated fluorescence field of colloidal nanoparticles (`dark blue` = low concentration, `bright yellow-green` = high concentration) overlaid with white vortex streamlines and salt iso-contours.
- **Vivid crimson overlay = forbidden-zone breach alarm ($n < F(c)$)**: Under conventional uniform loading (top), up to `48%` of the chamber lights up in red breach zones as the vortex folds the interface. Under inverse pre-loading (bottom), the particle cloud is equally twisted into spiral filaments, yet **zero pixels ever breach the bound (`V = 0.00%`)**.
- **Top-right panel (Phase-Space Shield)**: All `12,800` pixels mapped live into the dimensionless `(Salinity, Colloid)` plane. Red dots (uniform control) plunge across the black shield curve into the hatched forbidden region; teal dots (inverse pre-loaded) bounce cleanly off the shield and contract upward regardless of stirring intensity.
- **Bottom-right panel**: Global violation metric $V(t)$ over time—persistent breach for uniform loading vs. machine-zero ($V_{\max} = 4.6 \times 10^{-16}$) across all `576` conservative solver steps for inverse pre-loading.

### Three-Stage High-Resolution Snapshot Comparison (Dimensionless)

![Three-Stage Vortex Roll-Up and Phase-Space Shield Comparison](./assets/fig_public_flow_invariance_showcase.png)

*(All visual coordinates above are strictly dimensionless and generated directly from our zero-clipping, strictly conservative 2D finite-volume solver; exact experimental operating concentrations and calibration parameters are reserved in our private Experimental Design Dossier for collaborating partners.)*

---

## Overview

In microfluidic and soft-matter transport, electrolyte gradients drive colloidal diffusiophoresis—yet in realistic devices, solutal buoyancy convection, wall diffusioosmotic slip vortices, and active or unintended stirring routinely distort concentration trajectories and break classical 1D analytical predictions.

We have formulated and computationally verified a **flow-invariant transport bound** for closed, no-flux single-electrolyte colloidal systems under **arbitrary shared incompressible flows** ($\nabla\cdot\mathbf{u} = 0$):

- By **counterintuitively pre-loading fewer colloidal particles on the high-salt side** along a unique nonlinear transport boundary $n_0 = F(c_0)$ determined by the coupled salt/colloid transport coefficients, the system enters a **one-sided forbidden-region regime** governed by a nonlinear convexity criterion $\mathcal{C}(c) \ge 0$.
- Whenever convexity holds, the joint particle–salt state satisfies a **flow-invariant lower bound** $n(\mathbf{x}, t) \ge F(c(\mathbf{x}, t))$ and monotonic violation contraction $V(t) \le V(0)$ **regardless of how strongly incompressible convection, wall-induced vortices, or stirring deform spatial trajectories**.
- The mechanism also exposes sharp, experimentally falsifiable failure modes—including sensitivity to nonlinear finite-EDL mobility vs. naive constant-mobility approximations, and non-monotonic dependence of experimental SNR on salt concentration ratios.

> **Mathematical Context**: The invariant-region geometry connects cleanly to the classical left-eigenvector positive invariant-region framework of Chueh, Conley & Smoller (*Indiana Univ. Math. J.* 26, 373–392, 1977). We treat CCS (1977) explicitly as the mathematical foundation; the physical contribution lies in the counterintuitive inverse pre-loading law, realistic nonlinear convexity phase diagram, strong-flow invariance verification, and experimentally falsifiable blind-test protocol.

---

## Completed Dry-Lab Milestone (Summary)

Before seeking experimental collaboration, we completed an audited computational feasibility gate covering four independent verification suites (all code, data, and figures are locked on our research server and cryptographically committed in [DRYLAB_PRIORITY_COMMITMENT.json](./DRYLAB_PRIORITY_COMMITMENT.json)):

| Verification Suite | Scope Completed | Verified Dry-Lab Outcome |
|---|---|---|
| **1. Literature & Equation Audit** | Equation-level PDE audit + 2014–2026 physical near-neighbor review | Clear distinction from open-channel upper bounds, 1D self-similar profiles, and qualitative chaotic-mixing studies |
| **2. Nonlinear Mobility & Convexity Scan** | 36 realistic finite-EDL / charge-regulation parameterizations across multiple 1:1 electrolytes & particle sizes | Broad experimentally accessible convex regime (`35/36` scenarios) + sharp falsifiable divergence from naive constant-mobility pre-loading |
| **3. Conservative 2D Strong-Flow Simulations** | 81 full-2D zero-clipping runs across 4 flow regimes (quiescent thin cell, solutal buoyancy, buoyancy + wall diffusioosmotic slip, time-dependent closed-chamber stirring) and 2 conservative flux schemes | Machine-zero bound preservation ($V_{\max} \le 2.3 \times 10^{-16}$), mass conservation `< 2.2e-12`, divergence `< 3.1e-15 s^-1`, independent PDE & grid-convergence cross-checks |
| **4. Realistic Experimental Noise & Error-Budget MC** | 36 experimental scenarios × 400 Monte Carlo batches modeling pixel noise, finite optical PSF, mobility pre-calibration error, and dual-inlet initial mixing defects | Identified a high-robustness operating window achieving **`> 5σ`** contrast with compact replication (`N_rep = 3`) while filtering out non-obvious experimental traps |

---

## Why Collaborate With Us? (What Is Shared Upon Partnership)

To protect priority prior to joint experimental validation and manuscript submission, this public repository intentionally hosts only the **conceptual overview, dimensionless flow-simulation showcase, collaboration brief, and SHA-256 priority commitment**.

Upon establishing a research collaboration, our group provides the complete turnkey theoretical and computational package directly to our partner:

1. **Complete Experimental Design Dossier**: Exact optimal electrolyte/concentration operating window, initial mixing-width & PSF tolerances, nonlinear-vs-constant-mobility falsification controls, and flow-regime thresholds needed to cleanly separate spatial trajectory distortion from phase-space invariance.
2. **Full Audited Simulation & Calibration Codebase**: Conservative 2D finite-volume multi-flow solver, nonlinear finite-EDL / charge-regulation mobility calibration toolkit, and the full experimental noise/PSF Monte Carlo optimizer.
3. **Frozen Blind-Analysis Pipeline**: Pre-registered scoring scripts ready to process co-registered salt and particle image stacks without post-hoc parameter tuning.
4. **Full Theory, Numerical Support & Manuscript Drafting**: Targeted at *Physical Review Letters* or *Nature Communications* with transparent shared authorship / co-leadership.

See [COLLABORATION_BRIEF.md](./COLLABORATION_BRIEF.md) for required experimental capabilities and the compact 3-stage validation workflow.

---

## Priority Commitment & Future Release

- **Cryptographic Commitment**: [DRYLAB_PRIORITY_COMMITMENT.json](./DRYLAB_PRIORITY_COMMITMENT.json) records the SHA-256 digests of our locked dry-lab code, simulation summaries, figures, and technical reports completed on **2026-12-25**. *(Disclosure: this is a local dry-lab archive committed via SHA-256 at the time of public repository creation, not a third-party pre-registration of wet-lab outcomes.)*
- **Open Release Plan**: Full source code, numerical datasets, and reproducible figure scripts will be released publicly under an open-source license alongside the joint manuscript submission / publication.

---

## Contact & Inquiries

If your group works on **microfluidic diffusiophoresis, colloidal hydrodynamics, or quantitative optical imaging of solute–colloid transport** and is interested in a compact, high-clarity joint experimental–theoretical study:

- Please open a GitHub Issue in this repository or reach out via the contact links on the [`chengtianwanduzi-code`](https://github.com/chengtianwanduzi-code) profile.
