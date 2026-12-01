# Open questions and gaps

Gaps that came up while reading the papers against our plan (2026-12-01). Worth raising with Barak and Gal. Mark each one resolved with a link to the decision once it is answered.

## 1. Time-scale gap between simulated and real line scans ⚠️ (likely the biggest)
- Real line scan: 80 px in 0.9375 ms, so **~11.7 µs per pixel**, with a line every 1.875 ms.
- Simulator: τ_tip = **1–100 ns per pixel**, so the simulated tip is ~100–10,000× faster than reality.
- Simulation length: runs are ~200 µs (Kozai Methods). One run at realistic speed would yield only ~100 line scans, and fewer than one full image.
- The report says line scans "need only the HS-AFM stage re-run". That holds for *simulated* speeds, but generating *realistic* 1.9 ms/line kymographs may need much longer trajectories or an agreed time-rescaling.
- **To decide:** train at simulated speeds and rely on scale invariance, rescale time, or request longer runs? How does this affect transfer to real data?

## 2. Geometry gap
- The dataset uses the **minimized model**: 32 FG chains, torus R = 11 nm, r = 7.5 nm, so a **~22 nm pore**.
- In the real yeast NPC the channel is ~50 nm and the CP alone is ~26 nm.
- The simulated grid is 40 px × 1 nm, while the real line is 80 px × 1 nm.
- **To decide:** are size and position labels meaningful in absolute nm? Do we need normalization (e.g. relative to pore radius) to transfer to real data?

## 3. What exactly is a "plug" in the simulation?
- Eliasian labels = a single local maximum of the smoothed non-rasterized height map, which is a proxy.
- We plan labels from **NTR positions** (presence, count, position, size, mobility).
- **To decide:** the cluster definition (distance threshold or DBSCAN on NTR coordinates? minimum NTR count?), how to define size (radius of gyration? convex hull?), and how to handle the 3D → line-scan projection (is a plug that sits off the scanned row "present"?).

## 4. Diversity of plug states in the existing data
- Dataset NTR concentrations: only **0 and 200 µM**.
- Do the 200 µM runs ever show 0 or 2 plugs? Is there enough variety for presence and count classification, or are more concentrations needed (the validation figure used 0, 10, 20, 50, 100, 200 µM)?

## 5. Noise model
- The simulator is noise-free. Real data has z drift, tilt, 50/150 Hz periodic noise, feedback errors and tip convolution (see [[hs-afm]]).
- Our "realistic noise" line-scan mode needs a noise model. Can we estimate it from the public Kozai Zenodo data?

## 6. Does the Eliasian model already output uncertainty?
- The architecture figure shows a 4×1 output (X, Y, X_err, Y_err). Our report says the prior work gives "no estimates of size or uncertainty".
- Check `xroi/HS-AFM-Models` to see whether the error outputs were trained or used, and adjust the wording in future reports if needed.

## 7. Minor inconsistencies to keep straight in writing
- Full-image time is "~150 ms" in our report, ~100 ms in the Eliasian paper and the Kozai text, and 150 ms/frame for Kozai's zoomed NPC images. Both numbers are fine but cite the context.
- Line time: the report says "1.9 ms" in the text and 1.875 ms in the figure caption. The exact value is 1.875 ms.
- The Eliasian paper cites the NPC model as "Raveh et al., 2024 (bioRxiv)". The published version is PNAS 2025.
