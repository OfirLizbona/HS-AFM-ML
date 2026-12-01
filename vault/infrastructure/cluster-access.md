# Cluster access and Slurm (HUJI CSE)

Sources: HUJI CSE wiki, fetched 2026-12-01:
- [Connecting Remotely](https://wiki.cs.huji.ac.il/wiki/Connecting_Remotely)
- [Public Servers](https://wiki.cs.huji.ac.il/wiki/Public_Servers)
- [Slurm](https://wiki.cs.huji.ac.il/en/wiki/Slurm)
- [Phoenix cluster policy](https://wiki.cs.huji.ac.il/wiki/Phoenix_cluster_policy)
- [Disk space](https://wiki.cs.huji.ac.il/wiki/Disk_space)
- [Python / virtualenv](https://wiki.cs.huji.ac.il/wiki/Python)
- [Final Engineering Projects](https://wiki.cs.huji.ac.il/wiki/Final_Engineering_Projects)
- [Password and OTP](https://wiki.cs.huji.ac.il/wiki/Password_and_OTP)

Note for Claude: the wiki is rendered with JavaScript, so WebFetch returns an empty page. Fetch it with `curl` from a CS machine and strip the HTML instead. The content is inside `<template slot="contents">`.

## Hosts at a glance
| Host | Role |
|---|---|
| `bava.cs.huji.ac.il` | **Jump server** into the CS network from outside (needs an OTP) |
| `river` (= river-01 / pond / rory) | Public login servers. CPU time is limited to 40 min, so they are **not for heavy work** |
| `phoenix-gw` | **Submission node of the phoenix Slurm cluster.** Submit jobs from here. Don't compute on it |
| Workstations, e.g. `song` | A lab or university machine where Claude Code currently runs. `/cs/...` filesystems are mounted, but there is **no `sbatch`** |

## Connecting
**Inside the CS network, or on VPN / Eduroam:**
```bash
ssh <user>@<host>.cs.huji.ac.il
ssh phoenix-gw                 # from a CS machine
```
When using the CA VPN, log in to the VPN as `<ra-user>@huji.ac.il` to get the privileged connection.

**From outside, without VPN:** use bava as the jump host. It asks for an **OTP** first, then your CS password.
```bash
ssh -J <user>@bava.cs.huji.ac.il <user>@phoenix-gw
ssh -J <user>@bava.cs.huji.ac.il -CX <user>@river        # with X11
```
Suggested `~/.ssh/config` on a personal laptop. This is our convenience snippet, not copied from the wiki:
```
Host bava
    HostName bava.cs.huji.ac.il
    User <cs-user>
Host phoenix-gw river
    User <cs-user>
    ProxyJump bava
```

**Getting an OTP:**
- By SMS from http://shotp.cs.huji.ac.il, which sends 5 one-time passwords to use in order.
- With Google Authenticator, after registering at https://registrar.cs.huji.ac.il (hOTP).

**Port tunnels**, e.g. for Jupyter: `ssh -CTN -L <localport>:<cs-host>:<port> <user>@bava.cs.huji.ac.il`

## Slurm basics (run these on `phoenix-gw`)
```bash
sbatch --mem=400m -c4 --time=2:0:0 myscript.sh          # 4 CPUs, 400 MB, 2 h
sbatch --mem=10g -c2 --gres=gpu:1,vmem:6g myscript.sh   # generic syntax (but see GPU groups below)
sbatch --mem=1g -c2 --array=0-49 myscript.sh            # job array, $SLURM_ARRAY_TASK_ID
sbatch --wrap="python run.py"                           # no script file
srun --mem=4g -c2 --time=2:0:0 --pty $SHELL             # interactive shell
```
In-script form:
```bash
#!/bin/bash
#SBATCH --mem=4g
#SBATCH -c4
#SBATCH --time=1-0
#SBATCH --gres=gg:g0:1
#SBATCH --killable
#SBATCH --requeue
. /cs/labs/ravehb/<login>/venv/bin/activate
python train.py
```
Monitoring and control:
- `squeue -M phoenix` or `ssqueue` to see the queue
- `sacct`, `sacct -l`, `ssacct` for job history
- `scancel <id>` to cancel; `scontrol hold|release <id>` to pause or resume
- `sstat` for stats of running jobs
- `sinfo` / `ssinfo` for node information
- `susage` for cluster usage
- **`slimits`** to see the lab's usage and limits

### Rules and etiquette
- **Never run heavy compute on `phoenix-gw` or `river`.** Always go through `sbatch` or `srun`.
- Request realistic resources. Asking for too much delays the start and lowers priority for the user **and the lab**.
- The number of CPUs is rounded up to an even number (hyper-threading).
- **Use `--array` instead of looping over `sbatch`.** Don't loop or `watch` over `squeue`. Use `--mail-type` and `--dependency` instead.
- Avoid jobs shorter than ~5 min; batch several into one job.
- Don't keep idle interactive shells open overnight.
- Priority is fair-share: CPU time with a 7-day half-life, plus job age. QOS options are `high` (max 5 jobs per lab, don't abuse), `normal` (default) and `low`.

### Phoenix specifics
- **GPU groups** (since Mar 2025). A generic `--gres=gpu:N` **does not work** on phoenix. Request either a type (`--gres=gpu:a5000:1`) or a group (`--gres=gg:g0:1`):
  - `g0`: ≤ 40 GB VRAM (rtx2080 10G, a10 22G, a5000 24G, …)
  - `g4`: 40–100 GB (e.g. a6000 48G)
  - `g10`: > 100 GB
- **Lab limits** depend on what the lab contributed to the cluster.
- **Killable account:** every account can submit `--killable` jobs, which have no limit but can be preempted, so add `--requeue`. ⚠️ The wiki says *"Courses, projects (e.g. engineering), and labs which didn't contribute can only run on the killable account."* Roi's scripts also use `--killable --requeue`. **TODO:** run `slimits` / `sacctmgr show assoc user=$USER` on phoenix-gw to see whether we run under the `ravehb` account or only killable.
- The `cinder` cluster contains old phoenix nodes (older than 7 years) and has the same policy.

## Storage
| Path | What | Notes |
|---|---|---|
| `~` = `/cs/usr/<login>` | Home | Small quota (undergrad 6 GB). Check with `nquota`. **Don't put venvs or data here** |
| `/cs/labs/ravehb/<login>` | Our lab space (e.g. `/cs/labs/ravehb/ofir.1`) | Has snapshots (`.snapshot/`), **no backup**. ⚠️ `/cs/labs/ravehb` was **96% full (20 TB, ~1 TB free) on 2026-12-01**. Ask before generating large data |
| `/cs/ep/101` | Engineering-project group directory (group `ep86_101`) | 10 GB, group-writable. Set `umask 2` so the partner can edit files |
| `/cs/snapless/...` | Large volatile data without snapshots | Only if the lab has it. Ask the system group about heavy I/O |

## Python environment
- System Python is 3.13 (debian13). Create virtualenvs **on lab storage**:
  `virtualenv /cs/labs/ravehb/<login>/venv` then `. /cs/labs/ravehb/<login>/venv/bin/activate`
- Some packages (tensorflow, opencv, other Python versions) come through `module load ...` (lmod).
- Roi's AFM simulator used a venv at `.../HS-AFM-Simulation/venv_new`. That folder is **not present** in the current tree (see [[dataset-map]]).
- Useful system tools found on the workstations: `h5ls` and `h5dump` (HDF5 CLI). `h5py` is **not** installed globally.
