# HS-AFM-ML

B.Sc. final project (HUJI EE & CS, group 101, Raveh Lab). Team: Ofir Lizbona, Avishai Shvimmer.
Goal: infer central-plug properties (presence, count, position, size, dynamics) in nuclear pore complexes from distorted, simulated HS-AFM scans using ML and signal processing.

## Layout
- `src/`: code
- `docs/`: our reports (`docs/reports/`) and papers (`docs/research/`)
- `vault/`: the shared knowledge base. **Start at `vault/index.md`.**

## Rules
- Before answering questions about the project, data, cluster or past decisions, read the relevant vault notes (`vault/index.md` lists them).
- **Never commit or push unless explicitly asked.** The team reviews diffs and pushes themselves.
- Keep the vault current. Record new decisions, findings, data locations and gotchas in the relevant note, with their source. Add a line to `vault/index.md` for each new note. Put unresolved issues in `vault/open-questions.md`.
- Roi's data at `/cs/labs/ravehb/roi.eliasian/NpcTransportExperiment/` is read-only. Never leave that directory when exploring. See `vault/data/dataset-map.md`.
- This machine has no Slurm. Jobs run from `phoenix-gw` (see `vault/infrastructure/cluster-access.md`). Prepare scripts; humans submit them.
- No data or model weights in git. `/cs/labs/ravehb` is nearly full, so ask before writing large outputs.
- Commit prefixes: `code:`, `vault:`, `docs:`.
