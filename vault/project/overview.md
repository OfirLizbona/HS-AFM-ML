# Project overview

**Title:** Decoding Dynamics in Nuclear Pore Complexes from High-Speed AFM Scans
**Subtitle:** Extracting information from distorted HS-AFM data with machine learning and signal processing tools
**Course:** 67546 — B.Sc. final project, EE & CS, Hebrew University of Jerusalem (Group 101)

## People
- **Team:** Ofir Lizbona, Avishai Shvimmer
- **Advisor:** Dr. Barak Raveh — Raveh Lab, School of CSE, HUJI (author of the NPC simulator, co-author of the HS-AFM simulator)
- **Mentor:** Gal Katzhendler
- **Potential external collaborator:** Lim lab, University of Basel (experimental HS-AFM on native NPCs and DNA-origami pores). Contact being established as of Nov 2026.

## The problem in one paragraph
The nuclear pore complex (NPC) gates traffic between the nucleus and the cytoplasm. Many NPCs contain a dense, mobile **central plug (CP)**, made mostly of transport receptors (Kaps/NTRs), and its role is debated. HS-AFM images a pore pixel by pixel: one full image takes ~100–150 ms, but the pore contents move far faster, so each row of the image shows a different moment and the information is smeared or lost. See [[hs-afm]] and [[npc-biology]].

## Goal
Recover physical properties of the central plug from distorted HS-AFM scans:

| Property | Question |
|---|---|
| Presence | Is there a plug? |
| Count | None, one, or two? |
| Position | Where is it? |
| Size | How large? |
| Dynamics | How does it move? |

The properties are predicted over time, with confidence estimates, and validated against simulations with known ground truth.

## Chosen approach (from the Milestone 1 report)
We considered three options:
- **A. Image restoration** (e.g. U-Net that restores one image to a single instant). Rejected: the problem is ill-posed because one image mixes thousands of moments, and the model would tend to invent detail.
- **B. Learning features with ML + signal processing. ← CHOSEN.** Infer specific physical quantities instead of whole images, combining classical signal processing (filtering, peak tracking, autocorrelation, Kalman smoothing) with ML models.
  - **B.1 Line scanning** (baseline, "Level 1"): repeated scans of one row through the pore centre. Each row is captured almost instantly and revisited every ~1.9 ms instead of ~150 ms.
  - **B.2 Full-image scanning** ("Level 2"): needed for size estimation and rare states (no plug or two plugs), since one row only sees a chord of the plug.

**Why B:** predicting physical quantities is better-posed than reconstructing images, directly answers the lab's research questions, and uses the simulators' exact ground truth.

## Key components
- **Data engine:** existing NPC simulator ([[raveh-2025-npc-simulator]]) + HS-AFM simulator ([[eliasian-2024-hsafm-simulator]]), plus a **new centre line-scan mode with realistic noise** that we need to build.
- **Labeller:** exact plug presence, count, position, size and mobility, computed from the simulated receptor positions.
- **Signal processing:** drift correction, filtering, autocorrelation features, classical baselines.
- **Models:** CNN, recurrent (LSTM), Transformer.
- **Evaluation:** held-out simulations (~20% of the data), plus visual comparison to ground truth and feedback from researchers.
- **Bonus:** run the same pipeline on real scans (Basel data; public Kozai data on Zenodo, see [[kozai-2025-karyopherins-cp]]).

## Resources
- ~1 TB of simulated data: 600 runs with full ground truth (see [[eliasian-2024-hsafm-simulator]]). For line scans, only the HS-AFM stage needs to be re-run (per the report; but see [[open-questions]]).
- HUJI CSE cluster.
- Stack: Python, NumPy, PyTorch; simulators `npctransport` (IMP) and `HS-AFM-Simulation`.

## Challenges (from the report)
- Limited biology background.
- Sim-to-real gap: the model is trained on simulated data only.
- Inherent information loss: the scanning mechanism itself caps how much can be recovered.

## Links
- GitHub: https://github.com/OfirLizbona/HS-AFM-ML
- Notion: https://app.notion.com/p/Projects-Tasks-2af2ad89bbce82539d2081b8a4cc8e93
- Reports: `docs/reports/101_preliminary_report.pdf` (Milestone 1), `docs/reports/Decoding NPC Dynamics from HS-AFM Scans.pdf` (3-slide pitch)
- Plan and timeline: [[roadmap]]
