# How we work

## Team and repo
- Two people (Ofir, Avishai) on one GitHub repo: https://github.com/OfirLizbona/HS-AFM-ML
- One repo for **code (`src/`) + knowledge (`vault/`) + documents (`docs/`)**.
- Pull before starting a session. Commit prefixes: `code:` / `vault:` / `docs:`.

## Working with Claude
- **Claude does not commit or push.** Claude writes or edits files locally, a human reviews the diff, and the human commits and pushes. Only commit or push when explicitly asked.
- Claude keeps the vault up to date. New knowledge (decisions, experiment results, data locations, gotchas) goes into the relevant note, and [[index]] gets a line for each new note.
- Facts in the vault should cite their source (paper, file path, wiki URL, or who said it), so they can be verified later. See [[sources]].
- Questions and gaps go to [[open-questions]] until they are resolved.

## Running things
- Claude Code runs on a CS workstation (e.g. `song`). It can read `/cs/labs/...`, but **cannot submit Slurm jobs**, because `sbatch` exists only on `phoenix-gw`. Prepare scripts here; a human submits them from phoenix-gw.
- Heavy compute only through Slurm on phoenix. Never on the gateway or on `river`. See [[cluster-access]].
- Lab storage (`/cs/labs/ravehb`) is nearly full: 96% on 2026-12-01. Check with the lab before writing large outputs.

## Data rules
- Roi's data under `/cs/labs/ravehb/roi.eliasian/NpcTransportExperiment/` is **read-only** for us. Never modify, move or delete anything there. Don't wander outside that directory, since the rest is unrelated. See [[dataset-map]].
- Write derived data (line scans, labels, caches) to our own space, never into the repo. Data and model weights stay out of git.

## Vault conventions
- Markdown, Obsidian-compatible `[[links]]`, one topic per note.
- Folders:
  - `project/`: goals, plans, workflow
  - `background/`: domain knowledge
  - `research/`: paper notes
  - `data/`: datasets
  - `infrastructure/`: cluster and tools
- Language: English (technical terms).
