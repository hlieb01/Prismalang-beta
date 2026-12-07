# Prismalang — language constraints and decisions

These notes capture the owner's language concept; a newer explicit owner decision takes precedence.

- Prismalang is the programming language. Prismatical is a separate game engine. Never label engine code as Prismalang implementation.
- LLVM IR is the planned backend; the note distinguishes JIT for editor use and AOT for release. Do not claim LLVM/JIT exists without source and tests.
- The delimiter pairs have intended distinct roles: `()` call/grouping, `[]` array/indexing, `{}` block/record, `<>` thunk, `/\ ... \\/` pipeline.
- Borrow checking is planned to have configurable strictness (`off`, `low`, `medium`, `high`); do not claim safety guarantees until implemented and validated.
- Dynamic `Function.run("name")` is planned via a module symbol table; do not present it as working without an implementation.
- Avoid asserting language features are implemented based only on the concept document. Distinguish syntax proposals, compiler implementation, integration and tests.
- This repo is the language project; engine implementation belongs in `Prismatical-gameengine`. Cross-repo integration must preserve the project boundary.
