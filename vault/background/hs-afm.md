# High-Speed AFM (HS-AFM)

Sources: [[kozai-2025-karyopherins-cp]] (experimental details), [[eliasian-2024-hsafm-simulator]] (simulation).

## How it works
- A nanometre-sharp tip on an oscillating cantilever (**~0.5 MHz**, free amplitude 2–3 nm) taps the sample in liquid and measures **surface height**.
- Resolution: ~2–3 nm in xy (nm-scale), **~0.1–0.15 nm in z**.
- Gentle: forces < 50 pN (30–40 pN for zoomed NPC images). The impulse is ≥4 orders of magnitude smaller than conventional AFM.
- Output is a **height map** (topography), not a density map. Deeper material is hidden below whatever the tip touches first.

## Raster scanning, and why images are distorted
- The tip moves along the **fast axis (x)** pixel by pixel, then steps one row along the **slow axis (y)**, in a zig-zag pattern.
- A full image of the NPC channel (~80×80 nm) takes **~100 ms** (150 ms/frame for the zoomed NPC images in Kozai).
- So **every pixel is taken at a different time**. Neighbouring pixels in a row are close in time, while neighbouring rows are far apart.
- Result: in a fast-changing sample like the NPC, images show **horizontal streak artifacts along x**, and the y direction is discontinuous. HS-AFM is reliable *within* a row but not *across* rows. This is the core problem of the project.

## Line scanning (HS-AFM-LS), our Level 1 input
- Disable the slow axis and repeatedly scan **one line through the pore centre**. The pore is centred during normal imaging first.
- The output is a **kymograph**: position along the line × time.
- Experimental parameters (Kozai 2025):
  - **80 pixels, 1 nm/pixel** for NPCs
  - **1.875 ms per line:** 0.9375 ms left→right, then 0.9375 ms return. **Only left→right data are used.**
  - ⇒ ~11.7 µs per pixel; each pixel is tapped ~6 times (200 ns contact per tap).
- This improves time resolution by more than 2 orders of magnitude over full images.
- Limitation: one line only sees a **chord** of the plug, so it cannot directly give 2D position or size.

## Standard processing of experimental kymographs (Kozai 2025)
1. Split into **600 ms segments** (320 lines).
2. Correct z drift and fast-axis tilt; set heights relative to the scaffold.
3. FFT filter to remove periodic noise at **50 and 150 Hz** (RMS ~0.08–0.09 nm).
4. **Autocorrelation (ACF)** per pixel over time → fit a single exponential from lag 1 (lag 0 is dominated by noise), keeping only points above the 95% CI → **decay time τ** vs distance from centre. τ is the readout of "dynamics". With a plug, the centre is slower (larger τ) within ~15 nm radius.
5. **CP tracking:** low-pass filter along the fast axis, search only within the central channel (exclude the scaffold), take the local maximum per line (if several, take the highest; if none, skip the line) → trajectory → histogram of CP position.

For full images: drift correction, first-order plane flattening, scaffold-relative heights, 2D Gaussian (σ = 1 px) for display, rotational alignment and averaging using the 8-fold symmetry.

## Known artefacts and noise sources to model in simulation
- Raster time-skew (the main one)
- z drift and tilt
- Mains-frequency periodic noise (50/150 Hz)
- Feedback and tracking errors of the tip
- Tip convolution (finite tip radius)
- Possible perturbation of soft FG domains by the tip (the simulator assumes none)

## Prior ML/SP work on HS-AFM (from the report's references)
- Kubo et al. 2020: Kalman smoother to resolve HS-AFM data asynchronicity.
- Kim et al. 2021: deep-learning image super-resolution for (slow) AFM.
- Vogt 2021: localization-based AFM super-resolution.
- Stanley et al. 2019: time-resolved AFM quantification inside real and synthetic NPCs.
