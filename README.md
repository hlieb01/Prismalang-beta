# Prismalang — programming language

**Prismalang is a programming language; Prismatical is a separate game engine.** This repository is for the Prismalang/Prisma-3x language. The game engine repository is [Prismatical-gameengine](https://github.com/hlieb01/Prismatical-gameengine).

The owner-provided concept describes a statically typed language with type inference, a planned LLVM IR backend (JIT for editor workflows and AOT for release), lazy thunks, dynamic function lookup, and a configurable soft borrow checker. These are design goals, not claims of implemented behavior.

## Current implementation status

No lexer, parser, compiler, LLVM/JIT backend, or executable language implementation has been verified in this repository yet. The C++ train prototype that was previously placed here belongs to the separate Prismatical engine and is being relocated. It must not be counted as Prismalang implementation.

Before implementing the language, agree on a small language-specific milestone (for example, a grammar and a tested lexer/parser). See [`MEMORY_FILES/`](MEMORY_FILES/00_INDEX.md) for the clarified repository map and current status.
