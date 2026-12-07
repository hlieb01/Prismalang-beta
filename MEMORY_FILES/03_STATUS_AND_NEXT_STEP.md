# Status and next step

## Status from the owner-provided note (2026-12-07)

- Project status is described as “concept + architecture recorded; code in development.”
- The note says a 1D train skeleton is written but not yet built.
- It claims `Vec<1>`, `Track<1>`, `Transport<1>`, and `backend-2d` are written and need compiling/running.
- These implementation claims have **not** been verified against source files in this session. The candidate GitHub repository `hlieb01/Prismalang-beta` was empty when inspected; see `04_REPOSITORY_RESEARCH.md`.

## Immediate next step (per owner note)

1. Locate the actual source files/worktree for the 1D train skeleton.
2. Inspect build files, compiler/toolchain requirements, and repository conventions.
3. Build and run the smallest working 1D train demo using only existing components.
4. Record the exact command, environment, output, failures, and tests. Do not proceed to new packages/features until the train runs.

## Roadmap as stated (planning estimates, not commitments)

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
