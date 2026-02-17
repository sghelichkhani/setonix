# Setonix Architecture Reference

## Node Types

### CPU Nodes
- **CPUs per node**: 256 (2 sockets, 64 cores each, 2-way SMT)
- **Topology**: `2:64:2` (sockets:cores:threads)
- **Architecture**: AMD EPYC 7003 (Milan / Zen3), target `craype-x86-milan`
- **Node naming**: `nid[XXXXXX]` (Cray Shasta convention)

### GPU Nodes
- **CPUs per node**: 128
- **GPUs per node**: 8
- **Topology**: `8:8:2`
- **Node naming**: `nid[XXXXXX]`

### Data Mover Nodes
- **CPUs per node**: 64
- **Topology**: `1:32:2`
- **Node naming**: `setonix-dm[01-04]`

## Full Partition Table

| Partition | Default | Max job size | Time limit | CPUs/node | Notes |
|---|---|---|---|---|---|
| `work` | Yes (`*`) | 1-unlimited nodes | 1 day | 256 | Main compute |
| `long` | No | 1 node | 4 days | 256 | Long-running jobs |
| `copy` | No | 1-unlimited nodes | 2 days | 64 | Data mover nodes (`setonix-dm[01-04]`) |
| `askaprt` | No | 1-unlimited nodes | 1 day | 256 | ASKAP radio telescope reserved |
| `debug` | No | 1-4 nodes | 1 hour | 256 | Quick debugging |
| `highmem` | No | 1 node | 4 days | 256 | High-memory nodes |
| `gpu` | No | 1-unlimited nodes | 1 day | 128 + 8 GPUs | GPU workloads |
| `gpu-dev` | No | 1-unlimited nodes | 4 hours | 128 + GPUs | GPU development |
| `gpu-highm` | No | 1-unlimited nodes | 1 day | 128 + GPUs | GPU + high memory |
| `casda` | No | 1-unlimited nodes | 1 day | 64 | CSIRO ASKAP Science Data Archive |

## Default Module Stack

Loaded automatically on login:

```
 1) craype-x86-milan        5) xpmem/2.4.4              9) cray-dsmml/0.2.2       13) pawsey
 2) libfabric/1.15.0.0      6) pawseyenv               10) cray-mpich/8.1.19      14) pawseytools
 3) craype-network-ofi      7) gcc/12.1.0               11) cray-libsci/22.08.1.1  15) slurm/22.05.2
 4) perftools-base/22.09.0  8) craype/2.7.17            12) PrgEnv-gnu/8.3.3       16) singularity/3.8.6-nompi
```

Key components:
- **Compiler**: `gcc/12.1.0` via `PrgEnv-gnu/8.3.3`
- **MPI**: `cray-mpich/8.1.19`
- **Math libs**: `cray-libsci/22.08.1.1`
- **Containers**: `singularity/3.8.6-nompi`
- **Scheduler**: `slurm/22.05.2`

## Filesystem Layout

| Path | Purpose |
|---|---|
| `/scratch/<project>/<user>/` | Scratch storage (Lustre, high-performance, not backed up) |
| `/software/projects/<project>/<user>` | Software installs |
| `/software/setonix/current/containers/views/modules` | System container-based modules |
| `/software/projects/<project>/<user>/setonix/modules/zen3/gcc/12.1.0` | User Spack modules |
