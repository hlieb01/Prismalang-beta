# Decisions, constraints, and non-goals

This is a memory of decisions stated in the owner-provided concept note, not an immutable policy. A newer explicit owner instruction takes precedence.

## Scope guardrails

- **Do not add new packages, features, or languages before the 1D train demo runs.** The immediate milestone is compile and run the stated 1D foundation.
- Do not describe Prismalang as a Unity/Godot/Unreal replacement or promise it is superior. The goal is a different project with an honest scope.
- Do not promise commercial 5D–10D games: these dimensions are for art, demos, visualization, and research. The realistic product focus is 1D–3D; 4D is niche.
- No console targets (Xbox/PlayStation/Switch): explicitly excluded due to NDA, dev-kit, and corporate requirements.
- Android, VR, and Web are reserved/future possibilities, not v0.1 delivery targets.
- JVM packages are editor-PC only, unstable, and require JVM 21 + ZGC; not supported in runtime-PC.
- Do not implement FTP; the note explicitly rejects it as obsolete/insecure.
- One YouTube channel, not four. English is primary; Russian and Ukrainian are dubs; Chinese, Turkish, and German are subtitles with editing. One Shorts version, English audio plus on-screen text and subtitles.

## Architecture choices recorded

- One engine/core with generic N-dimensional math and renderer backends, rather than ten separate engines.
- Dimension is a project/scene parameter; MULTID scenes may transition between dimensions.
- Monaco via WebView for editor text editing; do not build an editor from scratch absent a new reason.
- TextMate grammar for Prisma-3x; use existing grammar support for Rust and Go.
- SDKShop metadata via GitHub `index.yaml`; package integrity/authenticity and ABI/version compatibility are mandatory design requirements, not optional polish.
- `.prismdl` and `.prismlib` are related containers with different code payloads and runtime semantics; do not conflate reloadable bitcode with native libraries.

## Caution

These are plans and constraints from the concept document. Before implementation, verify the latest user intent and the actual repository state. Resolve conflicts by asking or reporting the mismatch; do not silently expand scope.
