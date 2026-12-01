# Roadmap

Source: Milestone 1 report (Nov 2026) and the 3-slide pitch. Status as of 2026-12-01.

## Pipeline stages (from the pitch)
1. **Take HS-AFM simulated data**
   - Full-image raster scans: already exist (the ~1 TB / 600-run dataset).
   - Centre line scans: **must be generated** with the simulator (new mode).
2. **Extract the ground truth** from the simulators: plug presence, count, position, size, mobility, computed from receptor (NTR) positions.
3. **Signal processing + ML:** learn the plug's properties directly from the scans.

## Levels
- **Level 1 (baseline/MVP):** input = repeated centre line scans (kymograph). Output = plug presence and position over time, with confidence.
- **Level 2 (nice-to-have):** input = full-image scans. Adds size estimation and rare states (no plug, two plugs).

## Timeline
| When | What |
|---|---|
| Nov–Dec 2026 | Literature and biology background; learn and run both simulators on the HUJI cluster; explore the existing data |
| Dec 2026–Jan 2027 | Build the labelled dataset; first line-scan model |
| → **MVP** | Trained Level 1 model: simulated centre line scan → plug presence + position over time, with confidence, shown beside a classical baseline and the ground truth |
| Mar–Apr 2027 | Full model combining ML and signal processing |
| May 2027 | Evaluate model performance |
| Nice-to-have | Level 2 (full images); inference on real Basel data (native NPCs + DNA-origami NuPODs) |

## Baselines to beat
- **Eliasian BiLSTM** on raster rows: Pearson r = 0.432 (fast tip) / 0.281 (slow tip), x-coordinate only, single plug, location only. See [[eliasian-2024-hsafm-simulator]].
- **Kozai classical tracker** on experimental kymographs: low-pass filter → highest local maximum inside the central channel, per line. See [[kozai-2025-karyopherins-cp]]. This is a natural "classical baseline" for Level 1.

## Required reading (from the report)
HS-AFM review (Ando et al. 2014), NPC physics review (Hoogenboom et al. 2021), the simulator papers, Kalman smoothing for HS-AFM (Kubo et al. 2020), LSTMs (Hochreiter & Schmidhuber 1997).
Relevant courses: Intro to ML, Intro to Signal Processing, Advanced Signal Processing.
