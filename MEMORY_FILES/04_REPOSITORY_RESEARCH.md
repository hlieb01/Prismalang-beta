# Prismalang repository research log

**Checked:** 2026-12-07 via authenticated GitHub account `hlieb01`.

## Repository ownership map confirmed by the owner

- `hlieb01/Prismalang-beta` — **Prismalang programming language**. Keep language source/compiler work here.
- `hlieb01/Prismatical-gameengine` — **Prismatical game engine**. Engine source belongs here.
- `hlieb01/Prismatical-workshop` — a separate workshop repository; empty when inspected.

The owner clarified that Prismalang is the programming language and Prismatical is the engine. The assistant previously put an engine prototype in the language repo by mistake; it is being moved to the separate engine repository. Do not repeat this conflation.

## Search findings and caveats

Before the assistant-generated project files were added, these candidate repositories were empty. GitHub code search scoped to owner `hlieb01` returned no matches for `Prisma-3x`, `Prismalang`, or `MEMORY_FILES` at that time. This does not prove no copy exists outside the account/scope or indexed search.

At the time of this correction, no parser/compiler/LLVM/JIT implementation for Prismalang had been verified. Any current implementation status must be checked against the repository after engine-code removal.
