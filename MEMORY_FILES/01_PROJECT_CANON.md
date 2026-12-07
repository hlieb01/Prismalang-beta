# Prismalang — programming language concept

## Identity and boundary

**Prismalang is a programming language. Prismatical is a separate game engine.** Prismalang is not the game engine; the engine may later use the language for scripting. Keep language/compiler work in `hlieb01/Prismalang-beta` and engine source in `hlieb01/Prismatical-gameengine`.

The concept calls the language implementation **Prisma-3x**: a statically typed scripting language with type inference, planned LLVM IR backend (JIT for editor workflows, AOT for release), and dynamically named function lookup via a symbol table in `.prismdl`.

## Proposed language design (not verified as implemented)

Five delimiter pairs are intended to have distinct meanings: `()` calls/grouping, `[]` arrays/indexing, `{}` blocks/records, `<>` lazy thunks, and `/\ ... \\/` pipelines. A soft borrow checker has levels off/low/medium/high; `@leak(...)` is an explicit opt-out. Other proposed features include serialized thunk graphs, hot reload support, and ECS-aware optimization, which would require engine integration.

Example syntax from the owner-provided concept:

```prisma
Package Testeapp.tryprisma.com;

Import prismalang.provider.lib.log;
Import prismalang.provider.lib.ui;

Let Fruity = 12;

Function Alaaala() {
    Prisma(function).GET(log) < 235 + Fruity >;
    Return Fruity;
}

Function.run("Alaaala");
```

Treat syntax and semantics as proposals until parser/compiler behavior is implemented and tested. Do not present this code as currently executable.

## Formats and integration boundary

- `.prisma`: planned language source.
- `.prismdl`: planned compiled module/LLVM bitcode, including symbols, types, code, thunk/dependency data, and metadata.
- `.prismidl`: IDL associated with engine libraries; implementation ownership must be clarified when needed.
- `.prismlib`: planned native library format for Prismatical, not the language compiler itself.

The language is intended to integrate with Prismatical; that does not merge the projects or their repositories.
