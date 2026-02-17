---
name: setonix
description: "Pawsey Setonix supercomputer workflows. Write SLURM job scripts, use modules, manage files, and submit jobs on Setonix. Use when: (1) writing or debugging SLURM job scripts for Setonix, (2) questions about Setonix partitions, nodes, or architecture, (3) loading software modules on Setonix, (4) navigating Setonix filesystems ($MYSCRATCH, $MYSOFTWARE), (5) submitting, monitoring, or cancelling jobs, (6) setting up job arrays, (7) any Pawsey/Setonix HPC task."
---

# Setonix Supercomputer

Setonix is Pawsey Supercomputing Research Centre's flagship system. AMD EPYC Milan (Zen3) CPUs, Cray Shasta platform, SLURM scheduler, Lmod modules.

## Login

```bash
ssh username@setonix.pawsey.org.au
```

Prompt after login: `username@setonix-01:~>`

## Environment Variables

Pawsey pre-configures these for all users:

| Variable | Example | Description |
|---|---|---|
| `$USER` | `sbeecroft` | Username |
| `$PAWSEY_PROJECT` | `pawsey1086` | Default project code |
| `$MYSCRATCH` | `/scratch/courses/cou001/` | Scratch directory (Lustre, not backed up) |
| `$MYSOFTWARE` | `/software/projects/courses/cou001` | Software install directory |

## SLURM Commands

| Command | Purpose |
|---|---|
| `sinfo` | View partitions and node states |
| `squeue` | View running/pending jobs |
| `squeue -u $USER` | View your own jobs |
| `squeue -p work` | View jobs in a specific partition |
| `sbatch script.sh` | Submit a job script |
| `scancel JOBID` | Cancel a specific job |
| `scancel -u $USER` | Cancel all your jobs |

Job states: `R` = running, `PD` = pending. Pending reasons: `Priority`, `Resources`, `ReqNodeNotAvail`.

## Partitions

See `references/architecture.md` for the full partition table. Key partitions:

| Partition | Time limit | CPUs/node | Use case |
|---|---|---|---|
| `work` (default) | 1 day | 256 | General compute |
| `long` | 4 days | 256 | Long-running (max 1 node) |
| `debug` | 1 hour | 256 | Quick tests |
| `highmem` | 4 days | 256 | High-memory (max 1 node) |
| `gpu` | 1 day | 128 + 8 GPUs | GPU workloads |
| `gpu-dev` | 4 hours | 128 + GPUs | GPU development |
| `copy` | 2 days | 64 | Data transfers |

## Modules (Lmod)

```bash
module avail blast          # Search for a module
module load blast/2.12.0--pl5262h3289130_0  # Load specific version
module list                 # Show loaded modules
module unload blast         # Unload a module
module help                 # Module system help
```

Default loaded modules after login include: `PrgEnv-gnu/8.3.3`, `gcc/12.1.0`, `cray-mpich/8.1.19`, `craype-x86-milan`, `singularity/3.8.6-nompi`, `slurm/22.05.2`, and other Cray PE modules.

Module paths: `/software/setonix/current/containers/views/modules` (system), `/software/projects/<project>/<user>/setonix/modules/zen3/gcc/12.1.0` (user Spack).

Always load required modules in job scripts with `module load`.

## Writing Job Scripts

All job scripts start with `#!/bin/bash -l` and use `#SBATCH` directives.

### Basic job script

```bash
#!/bin/bash -l
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=1
#SBATCH --cpus-per-task=1
#SBATCH --mem=100M
#SBATCH --time=00:05:00
#SBATCH --export=NONE

module load <software>
# commands here
```

### Common SBATCH directives

| Directive | Description |
|---|---|
| `--nodes=N` | Number of nodes |
| `--ntasks=N` | Total number of tasks |
| `--ntasks-per-node=N` | Tasks per node |
| `--cpus-per-task=N` | CPUs per task |
| `--mem=SIZE` | Memory per job (e.g. `1000M`, `4G`) |
| `--mem-per-cpu=SIZE` | Memory per CPU |
| `--time=HH:MM:SS` | Wall-clock limit |
| `--export=NONE` | Clean environment (recommended on Setonix) |
| `--account=PROJECT` | Project to charge |
| `--partition=NAME` | Target partition |
| `--output=FILE-%j.log` | Output file (`%j` = job ID) |
| `--job-name=NAME` | Job name |
| `--array=RANGE` | Job array (e.g. `1-4`, `0-3`, `1,3-4`) |

Always use `--export=NONE` on Setonix to ensure a clean environment.

## Job Arrays

Use arrays to run the same program over multiple inputs in parallel.

### Numbered files (1.fasta, 2.fasta, ...)

```bash
#!/bin/bash -l
#SBATCH --nodes=1
#SBATCH --cpus-per-task=1
#SBATCH --mem-per-cpu=1000M
#SBATCH --time=00:05:00
#SBATCH --export=NONE
#SBATCH --output=MYJOB-%j.log
#SBATCH --array=1-4

module load blast/2.12.0--pl5262h3289130_0
blastp -use_sw_tback -query ${SLURM_ARRAY_TASK_ID}.fasta -db zebrafish.1.protein.faa -out result${SLURM_ARRAY_TASK_ID}.txt
```

### Non-numerical filenames

Use 0-indexed array with bash array variable:

```bash
#!/bin/bash -l
#SBATCH --nodes=1
#SBATCH --cpus-per-task=1
#SBATCH --mem-per-cpu=1000M
#SBATCH --time=00:05:00
#SBATCH --export=NONE
#SBATCH --output=named_array-%j.log
#SBATCH --array=0-3

FILES=($(ls *.fasta))
FILENAME=${FILES[$SLURM_ARRAY_TASK_ID]}
echo "My input file is ${FILENAME}"

module load blast/2.12.0--pl5262h3289130_0
blastp -use_sw_tback -query ${FILENAME} -db zebrafish.1.protein.faa -out result.${FILENAME}.txt
```

Key array variables: `SLURM_ARRAY_JOB_ID` (parent job), `SLURM_ARRAY_TASK_ID` (sub-job index), `SLURM_ARRAY_TASK_COUNT`, `SLURM_ARRAY_TASK_MIN`, `SLURM_ARRAY_TASK_MAX`.

## Resources

- `references/architecture.md` — Full partition table, node specs, and default module stack
