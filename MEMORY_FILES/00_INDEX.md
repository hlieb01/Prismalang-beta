# MEMORY_FILES index

Purpose: durable working memory for future assistant sessions on Prismalang. These files are project context, not product specifications that override newer owner decisions. Read this index first, then the relevant memory file. Keep them concise and update them when verified project facts or decisions change.

## Files

- `01_PROJECT_CANON.md` — project vision, components, formats, and key architecture from the owner.
- `02_DECISIONS_AND_CONSTRAINTS.md` — explicit scope boundaries and non-goals.
- `03_STATUS_AND_NEXT_STEP.md` — verified implementation status and next bounded step.
- `04_REPOSITORY_RESEARCH.md` — repository inspection findings and limitations.

## Source and confidence

Project vision comes from the owner-provided “Prismalang Project — официальное описание”, version 0.1.0 (concept), supplied 2026-12-07. Treat its architectural claims as the owner's plan, not proof of implementation. The C++ prototype and test claims in the status file were verified in this repository. Repository search findings are limited to the account/scope recorded in `04_REPOSITORY_RESEARCH.md`.

## Working rules

1. Before coding, inspect the actual repository, current branch, build instructions, tests, and existing conventions. Do not infer implementation from the concept document.
2. Confirm proposed changes against the owner's current request and repository state. Keep each change bounded; be explicit about what is implemented, planned, tested, and unknown.
3. Preserve the honest scope: 1D–3D are product targets; 4D is niche; 5D–10D are art/research targets, not promised games.
4. If repository evidence contradicts these notes, report the discrepancy and update memory from verified evidence rather than treating stale notes as truth.
5. The initial 1D proof of concept is verified. Do not interpret the broad roadmap as a request to implement every future subsystem at once; agree on one bounded next increment.
