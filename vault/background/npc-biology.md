# NPC biology (what an engineer needs to know)

Sources: [[raveh-2025-npc-simulator]], [[kozai-2025-karyopherins-cp]], [[eliasian-2024-hsafm-simulator]].

## The nuclear pore complex
- A huge protein assembly embedded in the nuclear envelope. It is the only gateway between nucleus and cytoplasm. NPC defects are linked to cancer, viral infection, aging and neurodegeneration.
- Built from hundreds of proteins called **nucleoporins (Nups)**.
- **Scaffold:** ring-shaped with **8-fold rotational symmetry**, surrounding a central channel (**central transporter, CNT**) about **50 nm wide** in yeast.
- **FG Nups:** a subset of Nups that have an ordered anchor domain fixed to the scaffold and a long **intrinsically disordered FG-repeat domain** (rich in phenylalanine-glycine motifs) that fills the channel like flexible strands.
  - Two flavours: **FxFG** (less cohesive, near the nuclear/cytoplasmic faces) and **GLFG** (more cohesive, at the channel midplane).
  - FG motif concentration in the channel: ~20–50 mM.

## Transport
- **Passive diffusion:** small molecules (ions, metabolites, proteins < a few dozen kDa) pass freely. Permeability drops continuously with size (~MW⁻³) and there is no sharp cutoff.
- **Facilitated diffusion:** large cargoes bind **nuclear transport receptors (NTRs)**, also called **karyopherins (Kaps)**. NTRs have multiple binding sites for FG motifs, which lets them "sink" into the FG mesh. The size dependence is much weaker (~MW⁻⁴ᐟ³).
- **Active transport:** directionality and energy come from the **RanGTP gradient** across the nuclear envelope.
- **Kap95** = the main yeast import receptor (importin-β). **Kap60** = its adaptor.
- Transit times: ~10 ms for proteins, up to ~200 ms for mRNA.

## Competing models of the barrier
- **Virtual gating / entropic barrier** (Rout, Lim): flexible FG strands repel big molecules entropically. The Raveh 2025 model supports this and adds a buoyancy analogy, in which NTRs act as "ballast".
- **Selective phase / hydrogel** (Frey & Görlich): FG repeats form a cohesive sieve-like gel that NTRs "melt". Kozai 2025 shows that in-vitro FG hydrogels look nothing like real NPCs (static, amyloid-like, with ~50 nm holes).
- **Kap-centric:** a resident pool of Kaps is itself part of the barrier. Kozai 2025 strongly supports this.

## The central plug (CP), which is our object of study
- A dense, mobile blob seen at the centre of many NPCs in EM and HS-AFM. Its identity and function have long been debated.
- **Kozai et al. 2025 findings:**
  - It is mostly **transport factors (Kaps) and cargo**, not FG domains. It is labile: ~60% of isolated NPCs lose it after 72 h in buffer, while all FG Nups stay.
  - Adding Kap95 (0.1 → 1.0 µM) restores it in a dose-dependent way.
  - Size: **26.4 ± 8.0 nm** diameter in isolated yeast NPCs; ~30 nm diameter and ≥20 nm tall per lobe (~40 nm across both).
  - Behaviour: it stays near the pore centre on average, but is mobile enough to explore the channel width.
  - Proposed role: a **central exclusion zone**. Transport goes through the **annular region** around it, which is consistent with MINFLUX tracking of Kaps travelling off-axis.
  - Barrier = two "temporal zones": a mobile CP plus a rapidly fluctuating annulus of FG domains.
- **Open questions** our project can help with: Is the CP always one blob? Can there be zero or two? How big is it over time? How does it move? See [[overview]].

## Time scales (why HS-AFM struggles)
| Process | Time scale |
|---|---|
| Molecular fluctuations | ps–ns |
| Transport / dwell time | µs–ms |
| HS-AFM line (line scan mode) | ~1.9 ms |
| HS-AFM full image | ~100–150 ms |

See [[hs-afm]].
