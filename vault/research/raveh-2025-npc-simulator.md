# Raveh et al. 2025 — Integrative NPC transport model (the NPC simulator)

**"Integrative mapping reveals molecular features underlying the mechanism of nucleocytoplasmic transport."** B. Raveh, R. Eliasian, S. Rashkovits, …, M. P. Rout, D. Cowburn, A. Sali. *PNAS* 122(42), e2507559122 (Oct 2025). doi:10.1073/pnas.2507559122
- PDF: `docs/research/raveh-et-al-2025-integrative-mapping-...pdf`
- Code: https://github.com/integrativemodeling/npctransport (built on IMP, the Integrative Modeling Platform). Also at https://integrativemodeling.org/systems/npctransport

## What it is
A **coarse-grained Brownian dynamics** model of transport through a single yeast NPC. Its parameters were fit to many experimental datasets, and it was validated on others it was not fit to. It is coupled to a cell-level kinetic (ODE) model of the Ran cycle through **Bayesian metamodeling**. Transport *emerges* from components and interactions, with no phenomenological assumptions. This is the simulator that produces the trajectories fed into [[eliasian-2024-hsafm-simulator]].

## Representation
- **Scaffold:** a static ring embedded in the nuclear envelope (a slab with a toroidal pore). FG Nups are anchored at known sites from the integrative NPC structure.
- **FG repeat domain** = a string of beads, **1 bead = 20 residues**, each bead with one FG-motif interaction site. The whole NPC goes from 112,736 residues to **5,488 beads**.
- **NTRs** = spherical beads with **multiple** FG-interaction sites (the valency, varied 0–16). **Passive molecules** = spheres with no interaction sites.
- Energy terms: excluded volume, harmonic FG polymer springs (with a relaxation-time coupling), weak FG:FG cohesion, and FG:NTR interactions.
- Dynamics: Brownian dynamics at 297.15 K with Stokes–Einstein diffusion coefficients.

## Main findings (10 "design features")
1–3. **Virtual gating:** pore + flexible FG repeats form a size-dependent **entropic barrier**, and transient NTR–FG interactions lower it. Buoyancy analogy: FG repeats push out big passive molecules, and NTRs act as ballast.
4. **Exponential coupling** of rates to the free-energy barrier (as in transition-state theory). Passive permeability scales ~**MW⁻³**, facilitated ~**MW⁻⁴ᐟ³**. Selectivity is 30× at 14 kDa and 1000× at 133 kDa.
5. **RanGTP gradient coupling** boosts transport of very large cargo (resolved via the metamodel).
6. **Redundant FG mass:** deleting Nsp1 (−32% FG mass) keeps selectivity.
7. **NTRs in the channel** reinforce the barrier against passive diffusion (the Kap-centric view).
8. **Weak "fuzzy" FG:FG interactions** fine-tune selectivity but are **not obligatory**. Overly strong cohesion *hurts* selectivity, which is evidence against the strong hydrogel model.
9. **Multivalency:** large cargo (>400 kDa) needs ≥6 interaction sites. Up to ~6–8 sites helps small cargo, beyond that returns diminish.
10. **Slide-and-exchange** NTR–FG binding increases facilitated permeability by **1–2 orders of magnitude**. Diffusion in the channel is only 32–43% slower than in the cytoplasm.

Other results:
- Transport pathways for large particles peak ~**10 nm off the central axis**, which matches cryo-EM of pre-60S ribosomes.
- Several pre-ribosome-sized particles can occupy the channel simultaneously.
- **Pore dilation** (radius 13 → 25 nm, in the *minimal 32-chain cylindrical pore model*) raises facilitated permeability ~10× and passive permeability even more.

## Scale
- 70 combinations of size × valency, ×100 runs × 80 µs = 7,000 trajectories (0.56 s total).
- Dilation study: 100–200 trajectories of 20 µs per radius.

## Relevance to us
- It is the **ground-truth generator**: NTR positions over time define the plug labels (presence, count, position, size, mobility).
- The HS-AFM dataset uses the **minimized** 32-FG-chain version, not the full yeast NPC (see [[open-questions]]).
- Biology context: [[npc-biology]].
