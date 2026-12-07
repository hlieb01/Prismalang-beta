# Prismalang — status and next step

## Verified repository state (2026-12-07 correction)

The Prismalang concept document describes a language named Prisma-3x and proposes static typing, LLVM IR, JIT/AOT, thunks, and dynamic function lookup. However, no Prismalang parser, compiler, language source implementation, or LLVM/JIT integration was verified in this repository.

The C++ `Vec<N>`/1D train/ASCII renderer prototype previously placed here is **Prismatical engine code**, not Prismalang. It is being transferred to `hlieb01/Prismatical-gameengine`. Do not count it as language implementation.

## Language next step

First inspect the current repository after the correction and decide the smallest language-specific increment from the concept. A sensible future starting point is a written grammar plus a tiny lexer/parser and tests, but this is only a proposal—not an owner-approved requirement. Confirm the grammar before implementing semantics or claiming LLVM support.

The engine roadmap (train, sprites, AABB, scenes) belongs in the separate Prismatical repository and must not be duplicated here.
