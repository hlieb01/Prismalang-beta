# Repository research log

**Checked:** 2026-12-07. **Account:** `hlieb01` via the session's authenticated GitHub CLI. This records only the search performed in this task; it is not proof that no other copies exist outside the visible account/scope.

## Initial inspection

Before the project scaffold was added, the following repos were empty:

- `hlieb01/Prismalang-beta` — public; empty before this task's first project-code commit.
- `hlieb01/Prismatical-gameengine` — public; empty at inspection.
- `hlieb01/Prismatical-workshop` — public; empty at inspection.

GitHub code search scoped to owner `hlieb01` returned no results for `Prisma-3x`, `Prismalang`, or `MEMORY_FILES` at inspection time. Search indexing and permissions can be incomplete; do not infer that unrelated/private repositories contain no relevant work without inspecting them if the owner asks.

## Current repository state

`Prismalang-beta` now has the `MEMORY_FILES/` working-memory directory and a small C++17 1D train proof of concept. Its scope and limitations are documented in the root `README.md` and memory files. Build/test verification for the prototype passed: `make test`, `make demo` (reaches `distance=20/20`, `arrived=yes`), plus AddressSanitizer/UndefinedBehaviorSanitizer tests. These results apply only to the committed prototype, not to the planned Prisma-3x compiler, LLVM/JIT, full engine, GUI renderer, editor, or SDKShop.

`Prismatical-gameengine` and `Prismatical-workshop` remain untouched. `Prismalang-beta` was chosen as the home for the combined language/engine concept because its name most directly matches the project; this is an organizational choice, not proof it is the eventual canonical source repository.
