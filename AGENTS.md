# Lang198x flagship

Read [PRINCIPLES.md](PRINCIPLES.md), MANIFESTO.md and PRACTICE.md. Follow the
[org context](https://github.com/lang198x/.github/blob/main/AGENTS.md) and
the 198x family's decision *Lang198x owns language analysis and language services* (private; not part of this repository).

This is the coordination/research hub. The AMOS implementation, current corpus,
plans and per-language decisions live in https://github.com/lang198x/amos.
The original proposal and corpus here are retained research snapshots, not
current implementation status or a second canonical test suite. No LSP or
compiler implementation is present here. Keep implementation files small, with
one supported instruction per Rust module in the AMOS repository.

- Preserve source spelling and locations; distinguish unsupported, invalid and
  unknown compatibility. A native syntax test also performs static checks and
  is not a pure grammar oracle.
- Model product, release, extensions and source representation explicitly.
- Separate parsing, static checks, semantics, file codecs and protocol delivery.
- Keep one canonical analysis implementation; editor and CLI adapters share it.
- Record independent original-runtime expectations and negative controls before
  implementing a supported surface. Do not hard-code curriculum examples.
- Published crates use `lang198x-`; Rust implementation follows edition 2024,
  Clippy clean and no unwrap in library code. Front ends build on the
  [shared syntax layer](decisions/shared-syntax-layer.md).
- Before building something for one assembler or language, look at how the
  family's other tools do the same thing, and build it once where they share
  it, not once per tool. Settle it in a cross-language record when it spans
  families, as [reading settings](decisions/reading-settings.md) does.
- Ask before adding dependencies, API breaks or new architectural patterns.
- Assess migrations against their callers, old failure modes and byte/diagnostic
  contracts.
- Never publish restricted media, snapshots, runtime-derived binary programs or
  private paths. Corpus source here is plain UTF-8 text, not native .AMOS files.

The root licence is GPL-2.0-or-later, following the sibling tool workspaces.
The maintained teaching snippets under corpus/ retain their upstream MIT licence
and notice. Future third-party source reuse needs a component-level rights check.
