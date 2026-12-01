# Dataset map — Roi Eliasian's simulation data

Explored 2026-12-01. **Root:** `/cs/labs/ravehb/roi.eliasian/NpcTransportExperiment/`

⚠️ Rules:
- Stay inside `NpcTransportExperiment/`. Everything above or beside it is unrelated.
- Treat this tree as **read-only**. It is Roi's data. Write outputs to our own space (see [[cluster-access]]).

Glossary for this note: "NPC sim" = npctransport Brownian dynamics ([[raveh-2025-npc-simulator]]). "AFM sim" = HS-AFM simulator ([[eliasian-2024-hsafm-simulator]]).

## Top level of `NpcTransportExperiment/`
| Path | What |
|---|---|
| `HS-AFM-Dataset/` | **The main thing.** Scripts plus `dataset/` (both NPC-sim and AFM-sim outputs) |
| `HS-AFM-Models/` | Roi's ML models. **No read permission for us** (drwx------). Code is public at github.com/xroi/HS-AFM-Models |
| `14-11-2023-{none,20mM,50mM,100mM,200mM,multi-ntr,multi-passive}/` | Older (Nov 2023) NPC runs. Private (drwx------) |
| `01-11-2023-*-10ns/`, `14-11-2023-10mM/`, `empty_dir/` | Empty directories |
| `Config/`, `Radii-Configs/`, `BarakTest/`, `ChannelsFig/`, `STATS_*`, `SlurmOutput/`, `stats/`, `test/` | Older experiments, figures, logs. Not needed for now |

⚠️ `HS-AFM-Simulation/`, which Roi's scripts reference at `.../NpcTransportExperiment/HS-AFM-Simulation/` along with its `venv_new`, **does not exist** here anymore. Use the GitHub code: https://github.com/xroi/HS-AFM-Simulation (entry point `src/main.py`, args read from file with `@args.txt`).

## `HS-AFM-Dataset/` (scripts and configs)
- `README.md`: "scripts used to generate a simulated HS-AFM dataset".
- `npctransport_multi_sim_25_12_2023.json`: the list of NPC-sim batches (config, output, step, stop, stats interval).
- `afm_multi_sim_25_12_2023.json`: the list of AFM-sim batches (input dir → `dataset/afm/new/...`, config).
- `scripts/npctransport/`: NPC-sim launch scripts (`LOCAL_npctransport_sequential_batch*.sh`, …).
  - `configs/`: `mini_{0,200}uM_{1,10,100}ns.py` (Python that builds the `.pb` config with IMP.npctransport) and the compiled `.pb` files.
  - Also `full_*`, `full_variants`, `multi_radii`, `full_dilated`, `full_diverged`, `interaction_sites_experiment`, and `npctransport.proto` (the protobuf schema of the config and output).
- `scripts/afm/`:
  - `LOCAL_afm_multi_sim.sh <json>` → `sbatch --array=1-N LOCAL_afm_batch.sh in out cfg` → `LOCAL_afm.sh` → `python3 HS-AFM-Simulation/src/main.py @ARGS`
  - `configs/new/*.txt` contains the AFM-sim argument files. **Use these as the template for our line-scan mode.**
- `scripts/notebooks/`: `npctransport_tutorial.ipynb`, `full_npc_simulation.ipynb`, `multi_radii_sims.ipynb`, `full_variants.ipynb`, `generate_scaffold_voxel_map.ipynb` (+ `scaffold_voxel_map.pickle`).
- Root files: `env.yaml` (conda env), `merge_rmfs.py`, `rmf_to_pdb.py`, `add_cylinder.py`, sample `*.movie.rmf`.

## `HS-AFM-Dataset/dataset/`: the data

### A. "mini" NPC-sim runs (the paper's 600-run dataset) ⭐
`mini_{0uM,200uM}_{1ns,10ns,100ns}/{1..100}/`: 6 variants × 100 runs.

**Model** (from `scripts/npctransport/configs/mini_200uM_10ns.py`):
- 32 FG chains named `fg0..fg31`, each 16 beads of radius 8 Å: 12 `_C` (FxFG-like) + 4 `_N` (GLFG-like). Anchored in 4 rings of 8.
  - Outer rings: radius 18.5 nm at z = ±7.5 nm.
  - Inner rings: radius 12 nm at z = ±3.75 nm.
- Slab 15 nm thick. `tunnel_radius` = 185 Å, torus pore: radius 18.5 nm at the faces, narrowing to **~11 nm at the midplane** (22 nm diameter).
- Simulation box 150 nm.
- `200uM` = **400 NTRs** of type `NTR30` (radius 3 nm, 5 FG-interaction sites). `0uM` = no NTRs.

**Variant naming:** `1ns/10ns/100ns` is the **output sampling interval** of the density histograms. It matches the AFM-sim `time-per-pixel`. The total simulated time also differs by variant:

| Variant | hdf5 every | Simulated time | Files per run | Size per run |
|---|---|---|---|---|
| `*_1ns` | 1 ns | 33 µs | 33,000 `.hdf5.gz` | ~6.5 GB |
| `*_10ns` | 10 ns | 150 µs | 15,000 `.hdf5.gz` | ~3.8 GB |
| `*_100ns` | 100 ns | 680 µs | 6,800 `.hdf5.gz` | ~3.3 GB |

**Files in a run directory** (number = simulation time in ns at the end of that output):
- `<t>.hdf5.gz`: **3D count histograms for one interval**, gzip-compressed HDF5.
  - `/fg_xyz_hist/fg{i}_{C,N}`: 64 datasets of shape 80×80×80, int64
  - `/floater_xyz_hist/NTR30`: **one combined channel for all NTRs**
  - Grid: 80 nm cube, 1 nm voxels, centred on the pore. z index 40 ≈ the midplane.
  - Counts are positions sampled every 1 ns. Example: `fg0_C` sums to 120 = 12 beads × 10 samples over a 10 ns interval.
  - ⚠️ These are densities, not per-particle identities.
- `<t>.hdf5` (uncompressed, only some): same content.
- `<t>.movie.rmf`: **particle trajectories** (RMF format, one per 1 µs chunk). The only place with **per-particle NTR coordinates**, which we need for count, size and cluster labels. Read with the `RMF`/`IMP` Python libraries.
- `<t>.pb.final.rmf`: final configuration of the chunk. `<t>.pb` (only the last two): npctransport protobuf output/config.

Inspecting without h5py:
```bash
zcat <t>.hdf5.gz > /tmp/x.hdf5 && h5ls -r /tmp/x.hdf5
```

### B. AFM-sim outputs for the mini runs ⭐
`dataset/afm/new/mini_{0,200}uM_{1,10,100}ns_40x40/`. Per run `N`:
- `N._ARGS.txt`: the exact AFM-sim arguments.
- `N_rasterized.gif`: visualization.
- **`N.pickle`**: a dict with three keys:
  - `non_rasterized_maps`: a **list of 40×40 float64 height maps, one per interval**. These are instantaneous images, i.e. ground truth.
  - `rasterized_maps`: a list of 40×40 raster-scanned images.
  - `args`: the full argument namespace.
- Pickles depend only on numpy (`numpy.core.multiarray._reconstruct`). Load them with `pickle.load` in a numpy environment.

Key AFM-sim settings (`scripts/afm/configs/new/mini_10ns_40x40.txt`):
- `--voxel-size-a 10`, `--tunnel-radius-a 185`, `--slab-thickness-a 150`, `--torus-slab`
- crop **x, y ∈ [20, 60), z ∈ [30, 80)** → 40×40 px at 1 nm/px, centred on the pore
- `--tip-custom-threshold 0.001`, `--tip-radius-px 1`
- `--fgs-sigma-a 117.738`, `--floaters-sigma-a 96.369`, `--floater-general-factor 0.37888`
- `--time-per-pixel-ns {1,10,100}`, `--time-between-scans-ns 0`, `--no-vertical-scanning`

| AFM variant | Sim window used | Non-raster maps | Raster images | Pickle size |
|---|---|---|---|---|
| `_1ns` | 20–33 µs | 13,000 | ~4 | ~167 MB |
| `_10ns` | 20–150 µs | 13,000 | 4 | ~167 MB |
| `_100ns` | 20–342 µs | 3,220 | ~1 | ~41 MB |

The first 20 µs are discarded as warm-up.

‼️ **Implication:** the existing data contains only a **handful of raster images per run**. One 40×40 image takes 40 lines × 80 px (forward + return) × τ, which is 32 µs at 10 ns/px. The real asset is the **non-rasterized map series**. Any scan pattern, including **centre line scans**, can be synthesized from it directly by sampling the centre row (y = 20) of consecutive maps, at the simulator's time scale. See [[open-questions]].

Missing runs: `mini_200uM_100ns_40x40` has 90 of 100 pickles; `mini_0uM_10ns_40x40` has 98.

Total `dataset/afm/` ≈ **52 GB**.

### C. Other experiments in `dataset/` (secondary)
| Dir | What (inferred from names and configs; verify with Roi before use) |
|---|---|
| `full_50uM_1ns/` | **Full yeast NPC** model, 1 ns sampling. Subdirs: `2/` (~102 µs, 102,100 hdf5), `1 (200uM, invalid)/` (marked invalid), `start-200us-with-fast-density/`, `divergences/` (50 runs), `mutations/{no-nsp1,no-nup100,no-nup116,test}/`. The hdf5 has named FG Nups (`Nsp1C/N/s/anchor`, `Nup100`, `Nup116`, `Nup145`, `Nup159`, `Nup1`, `Nup2`, `Nup49`, `Nup57`, `Nup60`, …) and floaters `kap35` (NTR) + `inert35` (passive) |
| `full_variants_{46,54,62,70}R/{2,4,6}_sites[_small]/` | Full NPC with different NTR valencies (2/4/6 sites), probably pore radius variants (46/54/62/70?). 30 runs each. Files `*.pb.hdf5` (not gz), `.movie.rmf`. ⚠️ `46R` and `70R` subdirs are **not readable** by us |
| `multi_radii/mini_r{185,220,255,295}/` | Mini model with different tunnel radii, 10 runs each (5.2 GB) |
| `interaction_site_experiment/{6,7}_sites/` | NTR valency experiment |
| `afm/new/full_{0,50}uM_1ns/` | AFM-sim of full-NPC runs: 80×80 px, 1 ns/px, 2–17 µs window, plus `.mp4` movies |
| `afm/new/free_parameter_scan/` | AFM-sim with different `w` free-parameter values (e.g. `0uM_100us_w0.65`) |

## Quick recipes
```bash
X=/cs/labs/ravehb/roi.eliasian/NpcTransportExperiment/HS-AFM-Dataset
ls $X/dataset/afm/new/mini_200uM_10ns_40x40/            # pickles
cat $X/scripts/afm/configs/new/mini_10ns_40x40.txt      # AFM-sim args
cat $X/scripts/npctransport/configs/mini_200uM_10ns.py  # NPC model definition
```
Note: in this shell, `ls` is aliased with `-F`, which appends `*` to executables. Use `command ls` when parsing.
