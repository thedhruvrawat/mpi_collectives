
# 2D Mesh Collective Primitives in `MPI` (Broadcast, Reduce, Allreduce)

**Summary**: This project implements `broadcast`, `reduce`, and `allreduce` collectives on an `m x m` 2D mesh of MPI processes using only `MPI_Send` / `MPI_Recv`. The implementation simulates a planar topology (2D Cartesian grid) and restricts communication to the four mesh neighbors (left, right, up, down). The goal is an implementation that attempts to minimize the maximum data passed on any single mesh link.

**Key ideas:**
- Create a square mesh using `MPI_Cart_create`.
- Implement linear chain-based broadcast and reduce along rows and columns.
- Combine row- and column-wise collectives to implement planar versions.
- Build `allreduce` by composing `reduce` and `broadcast` (performed on sub-communicators).

This repository contains a small instrumentation wrapper `MPI_xSend`/`MPI_xRecv` that records how many messages and how many elements were sent to each destination (printed at `MPI_Finalize`).

## Features

- Broadcast on an arbitrary root across an `m x m` mesh using only send/recv.
- Reduce to an arbitrary root across an `m x m` mesh using a user-specified associative operator (sum/prod/min/max).
- Allreduce built from reduce + broadcast across rows and columns.
- Lightweight instrumentation of point-to-point sends (message count and total elements).

## Build

```bash
make all
```
> **Important**: number of MPI processes (`-np`) must be a perfect square (e.g. 4, 9, 16, ...). The code checks this at init and aborts otherwise.

## Implementation details

### Topology creation (`util.cpp`)

```cpp
MPI_Comm createSquareMesh(MPI_Comm comm) {
    int numProcs = getNumProcs(comm);
    int dims[2] = {(int) sqrt(numProcs), (int) sqrt(numProcs)};
    int periodic[2] = {0, 0};
    MPI_Comm mesh;
    MPI_Cart_create(comm, 2, dims, periodic, 1, &mesh);
    return mesh;
}
```

Creates a 2D Cartesian communicator of shape `m x m`. The communicator is used to derive row and column sub-communicators (via `MPI_Comm_split`) and to compute coordinates (`MPI_Cart_get`) for rank-to-(row,col) mapping.

### Instrumentation (`mpix.cpp`)

`MPI_xSend` and `MPI_xIsend` increment counters in `x_stats[dest]` recording message count and element count for later summary. `MPI_xFinalize` prints per-process stats to help analyze load on specific links.

This assists in verifying that the algorithm minimizes link congestion.

### Broadcast (linear and planar)

- `broadcastLinear` implements a chain-based broadcast: the root sends down the chain (or both ways when root is in middle) using `chainSend`. This is simple and produces `O(n)` messages but is easy to reason about.

- `broadcastPlanar` uses:
  1. Row-level broadcast: spread data along the root's row.
  2. Column-level broadcast: propagate the result from the root row to all other rows (by columns).

  This composes two linear broadcasts on row and column communicators. The implementation uses `MPI_Comm_split` to build row and column communicators.

### Reduce (linear and planar)

- `reduceLinear` uses `chainReduce` to perform reduction along a chain to a root rank.
- `reducePlanar`:
  1. Performs column-wise reductions to accumulate partial results into a single column (the root column).
  2. Performs row-wise reduction within the root row to consolidate the final result at the root process.

This structure reduces the number of messages crossing any one link compared to a naive all-to-one gather across the entire mesh.

### Allreduce

Implemented by composing `reduce` and `broadcast`. The planar `allReducePlanar` first does an `allReduceLinear` on columns, then on rows (or vice versa), so final reduced values appear on all processes.