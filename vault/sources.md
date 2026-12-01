# Sources — where our information comes from

## In this repo
| Path | What |
|---|---|
| `docs/reports/` | Our own reports. Milestone 1 report (`101_preliminary_report.pdf`), 3-slide pitch |
| `docs/research/` | Papers: Eliasian 2024 (HS-AFM sim), Raveh 2025 (NPC sim, PNAS), Kozai 2025 (CP biology, Nat Cell Biol) |
| `vault/` | This knowledge base. Start at [[index]] |

## Data (HUJI CSE filesystem)
- Roi Eliasian's simulations: `/cs/labs/ravehb/roi.eliasian/NpcTransportExperiment/`. Full map in [[dataset-map]]. Read-only, and stay inside this directory.
- Our lab space: `/cs/labs/ravehb/ofir.1/` (Ofir). Avishai's directory is presumably `/cs/labs/ravehb/<avishai-login>/`, not verified.
- Engineering-project directory: `/cs/ep/101`.

## Code
- NPC simulator: https://github.com/integrativemodeling/npctransport (IMP), https://integrativemodeling.org/systems/npctransport
- HS-AFM simulator: https://github.com/xroi/HS-AFM-Simulation (alt: github.com/ravehlab/HS-AFM-Simulation)
- Roi's ML models: https://github.com/xroi/HS-AFM-Models
- Kozai CP tracker: https://github.com/toshiya-kozai/Single-Particle-tracking-on-AFM-kymograph
- Our repo: https://github.com/OfirLizbona/HS-AFM-ML

## Real experimental data
- Kozai et al. 2025 HS-AFM data on Zenodo: https://doi.org/10.5281/zenodo.15684361
- Potential: Lim lab, University of Basel (native NPCs + DNA-origami NuPODs). Contact pending.

## Infrastructure docs
- HUJI CSE wiki: https://wiki.cs.huji.ac.il/wiki/Main_page. Summary in [[cluster-access]].
  - Claude: fetch with `curl` and strip the HTML, because WebFetch gets an empty page.

## Project management
- Notion: https://app.notion.com/p/Projects-Tasks-2af2ad89bbce82539d2081b8a4cc8e93

## People to ask
- **Barak Raveh** (advisor): science, simulator design, priorities.
- **Gal Katzhendler** (mentor): day-to-day guidance.
- **Roi Eliasian**: author of the HS-AFM simulator and the dataset. Ask about file formats, missing `HS-AFM-Simulation/` dir, permissions on `HS-AFM-Models/` and `full_variants_{46,70}R`.
