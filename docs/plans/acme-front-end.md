# Plan: the ACME front end

**Status:** Accepted, 2026-12-29. Steps 1 and 2 are under way.

**Binding records:** this repository's
[shared syntax layer decision](../../decisions/shared-syntax-layer.md), and stage 6 of the
198x family's decision *The assembly source layer moves to Lang198x* (private): other
dialects move one at a time, each under the same gate.

ACME is the cross-assembler that the 198x course uses for its Commodore 64 programs.
Asm198x still reads ACME source with its own code, so the language server cannot use it.
This plan gives ACME a front end in Lang198x and moves Asm198x onto it.

## Why a new reader, not a move

We compared Asm198x built from its `main` branch with ACME 0.97 on 203 short programs,
written to try ACME's less common features. They are not a sample of real source.

| Result | Programs |
|---|---|
| The same bytes, or both refuse | 134 |
| ACME assembles it and Asm198x refuses it | 63 |
| Both assemble it, to different bytes | 3 |
| ACME refuses it and Asm198x assembles it | 3 |

Most of the differences come from how the current reader is built:

- **ACME's values are not only whole numbers.** They can be decimals, strings and lists, with
  functions such as `sin()`, `int()` and `len()`. The current reader has only whole numbers.
- **ACME reads the source again and again** until every name has a value, so `x = y+1` can come
  before `y = 2`. The current reader goes through once.
- **A block can be on one line**, as in `!while i < 3 { !byte i }`. The current reader expects
  a new line after many of the braces.
- **Some words are missing**, such as `!info`, `!nowarn`, `!al` and `!break`, and so are
  `@cheap` labels and `//` comments.

The three with different bytes are `!text "a\nb"`, `16 >>> 1` and `!text "a" + "b"`.
Asm198x gives no error for these.

## What we have to work from

- **ACME's own source,** at Subversion revision 448, which Asm198x's checks already pin. It is
  about 11,900 lines of C, under GPL 2.0 or later. Our licence matches, so we may copy its
  tables if we say so where we do.
- **1,350 recorded results from ACME 0.97** in Asm198x. They include 138 course programs.
- **A real ACME that runs in seconds.** Every rule can be tried before it is written.

## Choices

### 1. A new repository, `lang198x/acme`

The crate is `lang198x-acme`. ACME is not in ca65's family: the two share a processor, but not
their words, blocks, labels or values. Its only required dependency is our own
`lang198x-syntax`. The optional `ir` feature adds `asm198x-ir`, as in the other assemblers.

The first and only profile is ACME 0.97 at revision 448. The processor is an axis of that
profile, because `!cpu` changes it part of the way through a file.

### 2. The front end works out ACME's values

A string, a list or a decimal can decide what the source means: `!if len(s) > 3 {`, or
`!for c in "abc" {`. `asm198x-ir` has only whole numbers, and it should stay that way.

So the front end follows ACME's method. A *runner* reads the source from the top, one
statement at a time, and works out each value. Asm198x tells it the address, runs it again
while names still change, and receives whole numbers and bytes. The SjASMPlus front end already
works like this.

The tree is separate. It holds one file exactly as written, needs no values, and is what the
language server and the formatter read.

### 3. ACME decides, faults included

The new reader matches ACME, not Asm198x's current reader. For example, `asl a` is an error
in ACME 0.97 unless the program has a symbol called `a`, and Asm198x accepts it today. Source
that relied on Asm198x being more relaxed would stop assembling, and the release notes would
say so.

## Steps

Each step is at least one pull request, and is released when it passes its checks.

1. **Record the differences.** Add these 203 programs, and more for each part of the language,
   to Asm198x's recorded results.
2. **The words and the tree.** Create the repository, split any ACME source into words without
   losing a byte, and parse it into a tree with error reports. The language server could use
   this step on its own.
3. **Values.** Numbers, decimals, strings, lists, operators and functions, each tried in ACME.
4. **The runner.** Conditions, loops, macros, zones, includes and repeated passes.
5. **The switch.** Asm198x reads ACME through the new crate, beside its current reader, until
   every recorded result matches, both for the bytes and for what is refused. Then the new one
   becomes the default.
6. **Finish.** Move the formatter and the dialect converter over, then delete the old reader:
   about 5,300 lines of code, and about 2,800 lines of tests to move or replace.

## How we will know that it works

- **All the recorded ACME results match,** including those that ACME refuses.
- **The course's ACME programs give the same bytes** before and after the switch.
- **No source is lost.** Property tests and fuzzing check that the tree gives back every byte,
  and that no input makes the parser crash or run without end.
- **Formatting changes nothing.** Real ACME gives the same bytes before and after.

## Risks

- **Size of numbers.** ACME works with C's decimals and whole numbers. `sin()` could differ in
  its last digit between computers, which would matter only when the result is close to a whole
  number. We would try such cases first.
- **Endless programs.** A `!while` can run for ever, so the runner needs limits, as the Z80 one
  has.
- **Two readers for a time.** Until the switch, a fault in the old reader is fixed only if it
  affects learners now.

## Not included

- Other versions of ACME. Older source may need `--dialect` options that 0.97 still has. Those
  would be a later step.
- Changing how Asm198x links, or writes `.prg` files.
- The language server's own code, which is in
  [lang198x/lsp](https://github.com/lang198x/lsp).
