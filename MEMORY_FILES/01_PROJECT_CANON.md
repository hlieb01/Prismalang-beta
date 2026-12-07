# Prismalang — project canon (owner-provided plan)

**Version/status of the source plan:** concept 0.1.0; architecture recorded, implementation early-stage per the source note. This records intent, not verified code.

## Product

Prismalang is a game-development ecosystem with three parts:

1. **Prisma-3x** — statically typed scripting language, intended to use LLVM IR; JIT for editor workflows and AOT for release builds.
2. **Prismatical** — one game engine with dimension-generic mathematics and renderer backends, intended to cover 1D–10D rather than becoming ten separate engines. The stated product focus is 1D–3D; higher dimensions are niche/art/research.
3. **SDKShop** — package registry based on a GitHub-hosted `index.yaml`.

Core pitch: one codebase and one `Vec<N>` foundation, from 1D rhythm games to higher-dimensional visualizations; hot reload and an in-editor REPL are planned differentiators.

## Language design (planned)

- Static typing with type inference; LLVM IR backend; dynamic function lookup by string via a symbol table in `.prismdl`.
- Five delimiter pairs have distinct meanings: `()` calls/grouping, `[]` arrays/indexing, `{}` blocks/records, `<>` lazy thunks, and `/\ ... \\/` pipelines.
- Soft borrow-checking levels: off, low, medium, high; the high level is intended to behave like a compile-time strict checker. `@leak(...)` is an explicit opt-out.
- These syntax and language capabilities are proposals in the concept note; do not describe them as implemented without source and tests.

## Engine design (planned)

- Layering: editor, script host (Prisma-3x and `.prismdl` JIT), gameplay (ECS/physics/scene/audio), renderer backends, and platform services.
- Dimension-generic `Vec<N>`/`Mat<N>` are intended to avoid duplicated dimension-specific cores.
- Planned features include MULTID scenes, state-preserving hot reload, an in-editor Prisma REPL, and scene dimension selection.
- Monaco via WebView and existing TextMate grammars were preferred over building an editor/highlighter from scratch.

## Formats and package safety (planned)

- `.prisma`: source; `.prismdl`: compiled module/LLVM bitcode; `.prismlib`: native engine library; `.prismidl`: IDL; `.prismat`: asset; `.prismas`: scene.
- Proposed shared module container sections: header, symbols, types, code, thunks, dependencies, metadata. `.prismdl` is reloadable bitcode; `.prismlib` is native object code with stable ABI and no hot reload.
- SDKShop packages are described by `index.yaml`; required safeguards include SHA-256, Ed25519 author signatures, ABI compatibility, and engine-version bounds.
- Stability labels: stable, unstable, deprecated. JVM packages are editor-only/unstable (JVM 21 + ZGC); do not assume they work in runtime.

## Distribution and media (planned)

- v0.1 distribution: `install.sh` and GitHub Releases; desktop Hub later.
- Initial bundle targets: sdk-pc, editor-pc, runtime-pc for Windows x64, Linux x64, macOS ARM64. Android/VR/Web are reserved, not v0.1. Consoles are out of scope.
- YouTube plan: one channel, English primary, Russian and Ukrainian dubs, other listed languages via subtitles; Shorts are not duplicated into separate dubbed versions.

## Implemented prototype caveat

A first C++17 proof of concept exists in this repository: `Vec<N>`, `Track<N>`, `Transport<N>`, and a terminal-only `AsciiBackend2D` visualizing a 1D train. It does not implement Prisma-3x, LLVM/JIT, a production renderer, the editor, or the remaining engine/ecosystem roadmap. See `03_STATUS_AND_NEXT_STEP.md` for verified build/test results.
