# MEMORY_FILES index

Purpose: durable working memory for future assistant sessions on Prismalang. These files are project context, not product specifications that override newer owner decisions. Read this index first, then the relevant memory file. Keep them concise and update them when verified project facts or decisions change.

## Files

- `01_PROJECT_CANON.md` — the project vision, components, formats, and key architecture described by the owner.
- `02_DECISIONS_AND_CONSTRAINTS.md` — explicit scope boundaries and non-goals; do not silently broaden scope.
- `03_STATUS_AND_NEXT_STEP.md` — stated implementation status and immediate priority.
- `04_REPOSITORY_RESEARCH.md` — repository inspection findings and what remains unverified.

## Source and confidence

The source of the project facts is the owner-provided document “Prismalang Project — официальное описание”, version 0.1.0 (concept), supplied in this task on 2026-12-07. Treat architectural claims as the owner's current plan, not proof of implementation. Repository findings are limited to the authenticated GitHub account and checks recorded in `04_REPOSITORY_RESEARCH.md`.

## Working rules

1. Before coding, inspect the actual repository, current branch, recent commits, build instructions, tests, and existing conventions. Do not infer implementation from the concept document.
2. Confirm a proposed change against the owner's current request and the repository. Do not add features, dependencies, languages, or packages unless requested or necessary for the immediate agreed step.
3. Be explicit about what is implemented, what is only planned, what was tested, and what remains unknown.
4. Preserve the project's honest scope: 1D–3D are product targets; 4D is niche; 5D–10D are art/research targets, not promised games.
5. When repository evidence contradicts these notes, report the discrepancy and update memory from verified evidence rather than treating stale notes as truth.

