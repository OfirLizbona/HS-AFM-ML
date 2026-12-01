# Eliasian & Raveh 2024 — HS-AFM simulator (MOST IMPORTANT PAPER)

**"Super-Resolution Interpretation of HS-AFM Imaging for Characterizing Nuclear Pore Complex Dynamics."** R. Eliasian, B. Raveh. HUJI CSE, Sept 2024. Unpublished report/thesis-style paper.
- PDF: `docs/research/Super_Resolution_Interpretation_of_HS_AFM_Imaging_for_Characterizing_Nuclear_Pore_Complex_Dynamics.pdf`
- Simulator code: https://github.com/xroi/HS-AFM-Simulation (also cited as github.com/ravehlab/HS-AFM-Simulation)
- ML code: https://github.com/xroi/HS-AFM-Models
- The same simulator is described again (slightly updated) in the Methods of [[kozai-2025-karyopherins-cp]].

## What it is
A simulator that turns NPC Brownian-dynamics trajectories ([[raveh-2025-npc-simulator]], minimized model) into realistic HS-AFM images, plus a dataset and a first ML attempt to infer the central-plug location at super temporal resolution. **This is the direct predecessor of our project.**

## Simulator pipeline
1. **Run the NPC simulation** and split the trajectory into consecutive intervals of length **τ_tip ∈ {1, 10, 100} ns** (time the tip spends per pixel).
2. **3D density map per interval:** voxel grid n_grid³ with 1 nm³ voxels. Each particle increments the voxel containing its centre, sampled twice per interval.
3. **2D non-rasterized height map per interval.** This is the "instant" HS-AFM image, as if the tip were infinitely fast:
   - Gaussian filter (3×3 kernel, σ = 1) to emulate a tip radius of 1.5 nm.
   - For each (x, y) column, sum the *weighted* densities from the top down toward the pore midplane. Height Z = the highest z at which the cumulative sum ≥ threshold **D_max** (0.001 in the Kozai version).
   - **FG chain weight** w_FG = N(0, σ₁) pdf of the chain's "verticality score" (z-extent of the chain in this interval), σ₁ = 117.738 Å (RMS end-to-end distance). This penalizes vertical chains because real HS-AFM doesn't show them.
   - **Diffusing molecule (NTR/passive) weight** w_Diff = f_p2(z) · f_p3(d) · r · K · w. It is a Gaussian penalty on height and on radial distance from the pore (σ₃ = (2R + r)/2 = 147.5 Å), multiplied by the Stokes radius r, a balance constant **K = 37.888** and a free parameter **w = 0.1**.
4. **Rasterize:** the tip starts at the origin (lower-left) and moves along x at τ_tip per pixel, taking each pixel from the corresponding interval's height map. The return to the line start takes n_grid·τ_tip, and the reset between images also takes n_grid·τ_tip. In the Kozai version τ_tip = 10 ns and the return takes 400 ns, which implies **n_grid = 40**.
5. **Key simplification:** the tip is not simulated physically, so imaging does **not** perturb the NPC.

Validation against experiment (Kozai 2023 preprint):
- Horizontal raster streak artifacts appear along x.
- Central height "swells" as NTR concentration increases (0 → 200 µM).

## Dataset (~1 TB, ~57,000 CPU hours, HUJI cluster)
- **600 runs = 6 variants × 100 independent runs.**
- Variants: NTR concentration **{0, 200 µM}** × tip velocity **{1, 0.1, 0.01 nm/ns}** (i.e. τ_tip = 1/10/100 ns per pixel).
- Each run contains 4 objects:
  1. **Trajectories:** all particle positions (full information)
  2. **Density maps:** time series of 3D arrays
  3. **Rasterized HS-AFM images:** realistic scans (model input)
  4. **Non-rasterized HS-AFM images:** infinite-speed tip (used for labels)
- Underlying NPC model: **minimized** — 32 FG domains anchored on a torus in 4 layers × 8. The pore is 18.5 nm in radius at the slab faces and ~11 nm at the midplane, so ~22 nm across at the narrowest (see [[open-questions]]).
- **On disk:** `/cs/labs/ravehb/roi.eliasian/NpcTransportExperiment/HS-AFM-Dataset/dataset/`, with the NPC runs in `mini_*` and the AFM pickles in `afm/new/mini_*_40x40`. Full layout and file formats in [[dataset-map]]. Note: the 1/10/100 ns variants also differ in simulated length (33 / 150 / 680 µs), and each pickle has only ~1–4 raster images but thousands of non-rasterized maps.

## Label generation (tracking algorithm)
- Applied to the non-rasterized image series. First spatio-temporal averaging, then per frame a **single point**: the local maximum inside the central channel (radius < outer constriction).
- It is a proxy for "high-density region" = NTR-enriched = the central plug.
- Limitations: it assumes **exactly one** plug and gives no size. It is defined from height, not from actual NTR positions.

## ML model
- **Bidirectional LSTM** (hidden size 2×100) → FC (200→100) → FC (100→4). Trained with Adagrad, MSE loss, Optuna for hyperparameters, in PyTorch.
- **Input:** time series of line scans (raster rows of 40 pixels) concatenated with a time-indicator vector (80×1).
- **Output:** many-to-many. **40 predictions per line scan** of (X, Y, X_err, Y_err). So the architecture does output a predicted-error term (worth checking in the code: [[open-questions]]).
- Temporal super-resolution: labels are sampled 40× faster than the line rate.

## Results
- Test set: 10 independent simulations. Only the **X coordinate** (the fast-scan axis) is reported, because Y was "sub-optimal".
- **Pearson r = 0.432** for the fast tip (0.1 nm/ns) and **0.281** for the slow tip (0.01 nm/ns). A faster tip gives better results.
- Error plots show predictions **shrinking toward the centre**: the error is smallest near x = 0 and grows to ~6–8 nm at the edges. That pattern looks like regression to the mean, meaning the model mostly learned "the plug is near the centre".

## Takeaways for our project
- This is the baseline to beat, and the dataset and code are our starting point.
- The simulator already has everything needed for a **centre line-scan mode**: freeze y at the centre row and repeat.
- Ideas the paper didn't do, which match our plan:
  - Labels from **NTR coordinates in the trajectories**, enabling count, size and presence.
  - Realistic **noise**.
  - Predictions with calibrated uncertainty.
  - Classical SP baselines (ACF, Kalman, peak tracking).
  - Modern sequence models (Transformers, temporal CNNs).
- The authors list as future work the tip force in z perturbing FG domains (impulse ~110 pN · 2.5 µs).
