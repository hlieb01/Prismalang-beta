# Status and next step

## Verified implementation (2026-12-07)

The repository now contains a minimal C++17 proof of concept: `Vec<N>`, `Track<N>`, `Transport<N>`, and `AsciiBackend2D` (a terminal/ASCII projection only). `src/main.cpp` simulates a train on a 20-unit 1D track. This is not Prisma-3x, not LLVM/JIT, and not a real graphical renderer or production engine.

Verified from the current repository:

- `make test` passes with `-Wall -Wextra -Wpedantic -Werror`.
- `make demo` builds and completes at `distance=20/20`, reporting `arrived=yes`.
- The test binary also passes with AddressSanitizer and UndefinedBehaviorSanitizer enabled.
- Tests cover vector arithmetic, track length/interpolation, movement, endpoint clamping, zero-length tracks, invalid input, and renderer updates including both endpoints.

## Next step

The immediate v0.1 proof-of-concept milestone is satisfied. Before expanding into the larger v0.2 roadmap (2D sprites, AABB, tiles, and scenes), inspect the current implementation and agree on the first specific increment. Treat this code as a learning prototype, not evidence that the rest of the concept is implemented.

## Original plan (estimates, not commitments)

- v0.1: 1D train, `Vec<1>`, `Transport<1>`, backend-2d — 2 weeks.
- v0.2: 2D sprites, AABB, tiles, scenes — 2 months.
- v0.3: ABI 1 freeze, SDKShop CLI, `install.sh` — 1 month.
- v0.4: 3D via wgpu/BGFX, meshes, lighting — 3–6 months.
- v0.5: 4D projection 4D→3D→2D — 2–3 months.
- v0.6: editor (Console, Assets, Monaco) — 2 months.
- v0.7: Prisma REPL via JIT — 1 month.
- v1.0: state-preserving hot reload — 2 months.
- v1.5+: 5D–10D, Android, VR, Web considered individually.

The source note cautions that the project is a one-person effort by a young student and the roadmap is measured in years overall; estimates should not be presented as guaranteed delivery dates.
