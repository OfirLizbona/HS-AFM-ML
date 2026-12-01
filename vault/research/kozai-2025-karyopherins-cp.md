# Kozai et al. 2025 — Karyopherins and the central plug (the biological target)

**"Karyopherins remodel the dynamic organization of the nuclear pore complex transport barrier."** T. Kozai, J. Fernandez-Martinez, L. E. Kapinos, …, R. Eliasian, …, B. Raveh, …, M. P. Rout, R. Y. H. Lim. *Nature Cell Biology* 27, 2089–2101 (Dec 2025). doi:10.1038/s41556-025-01812-9
- PDF: `docs/research/NPC מחקר.pdf`
- **Experimental HS-AFM data (public):** https://doi.org/10.5281/zenodo.15684361
- **CP tracking code:** https://github.com/toshiya-kozai/Single-Particle-tracking-on-AFM-kymograph
- Lim lab (University of Basel) = the potential source of real data for us.

## What they did
HS-AFM and HS-AFM line scanning on **isolated yeast (S. cerevisiae) NPCs**, plus mass spectrometry, in-vivo transport assays, FG hydrogels and DNA-origami NPC mimics (**NuPODs**: 32 Nsp1 FG domains in a 60 nm wide × 30 nm tall origami channel).

## Key findings
- **The CP is made of Kaps and cargo, not FG domains.**
  - Fresh isolated NPCs: essentially all have a CP (**+CP**), with diameter **26.4 ± 8.0 nm**.
  - After 72 h in buffer, ~60% lose it (**−CP**), while the FG Nups stay.
  - Mass spectrometry: +CP pores hold ~**15–20 Kap95** copies, and −CP pores lose over half of them along with Kap60, mRNA-export factors, Nup2 and Nup42.
- **Kap95 restores the CP** in a dose-dependent way (0.1 / 0.5 / 1.0 µM). At 1 µM it restores the height profile, but the dynamics are faster than the native CP, so other factors contribute to the native CP mass.
- **Barrier = two zones:**
  1. A **mobile CP** at the centre (a central exclusion zone)
  2. An **annular region** of rapidly fluctuating FG domains, through which facilitated transport goes
- **CP dynamics:** in kymographs the CP stays near the centre on average but explores the channel width. ACF decay time τ is larger (slower dynamics) within ~15 nm of the axis when the CP is present. Without the CP, the centre is faster and there are random "bursts" near the scaffold.
- **Height profile:** the CP protrudes from the channel. In −CP pores the centre retreats ~20 nm.
- **FG mutants:** ΔFG and Nsp1FGx2 (FG concentration ~69 mM, +30%). More FG means a damped, "overtightened" barrier and impaired import (N:C ratio −24%).
- **FG hydrogels ≠ NPC:** they are static, amyloid-like sponges with ~55 nm irregular holes, and Kap95 does not "melt" them. This argues against hydrogel-based models.
- **NuPODs + Kap95** form a mobile CP-like cluster, so geometry (rotationally symmetric tethering) matters.
- The CP is interpreted as a **liquid-like nanocluster of transport factors confined by FG tethers**.

## Experimental HS-AFM parameters (useful for realistic simulation)
- Full image: ~100 ms/frame; zoomed NPC images at **150 ms/frame**, 30–40 pN force.
- **Line scan:** 80 px at 1 nm/px, **1.875 ms/line** (0.9375 ms per direction, only left→right used).
- Processing pipeline and **classical CP tracker**: see [[hs-afm]]. The tracker is low-pass + highest local maximum within the channel, per line. It is a good classical baseline for our Level 1.

## Simulation content (Methods)
- Brownian dynamics of a simplified toroidal pore with **32 Nsp1-like FG domains** (4 layers × 8). Each domain has 16 beads (12 FxFG-like + 4 GLFG-like) of radius 8 Å.
- The pore is a 30 nm slab with a torus of R = 11 nm, r = 7.5 nm (**~22 nm pore**, "distinct from the NPC"). Bounding box 150 nm³.
- 50 runs ≥ 200 µs each after a 10 µs warm-up (≥ 10 ms total over 300 runs, ~5,000 CPU h).
- HS-AFM simulator with **τ_tip = 10 ns/pixel**. The paper notes this is "faster than experimental HS-AFM speeds, chosen to balance resolution with processing time". Same simulator as [[eliasian-2024-hsafm-simulator]].
- They used it to show that raster images capture motion faithfully *along* x (within lines) but not across y, which is the justification for line scanning.

## Relevance to us
- This is the **biological question** the project serves, and the source of the **real data** we may validate on.
- The figures we reuse in our report (Fig. 1e, f, l: kymographs with CP tracking) come from here.
- See also [[npc-biology]].
