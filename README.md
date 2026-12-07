# Prismalang — first runnable slice

This repository currently contains the first small C++ prototype inspired by the project concept: a generic vector, a 1D track, a transport moving along that track, and a dependency-free 2D ASCII projection. It is a proof of concept, not the Prismalang language, not an LLVM compiler, and not a production renderer or game engine.

## Requirements

- C++17 compiler (`c++` or `g++`)
- GNU Make
- No third-party libraries

## Build, run, test

```sh
make demo
make test
```

The demo simulates a train moving at 4 distance units per second along a 20-unit 1D track, advancing in half-second ticks. It exits successfully when the train reaches the endpoint. Tests cover vector arithmetic, track interpolation, movement/clamping, invalid inputs, and renderer output.

## Current boundaries

- `Vec<N>` and `Track<N>` are dimension-generic foundations; the demo exercises `N=1`.
- `Transport<N>` is a minimal constant-speed mover, not a physics or ECS system.
- `AsciiBackend2D` is a terminal visualization of a 1D route, not a windowed/GPU graphics backend.
- No Prisma-3x syntax, LLVM/JIT, hot reload, editor, package manager, or external SDK has been implemented.
- The 1D proof of concept is now verified. Subsequent roadmap work should be split into one bounded increment at a time rather than treated as already implemented.

See [`MEMORY_FILES/`](MEMORY_FILES/00_INDEX.md) for durable project context, constraints, and repository research.
