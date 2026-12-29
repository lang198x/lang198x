# Reading Blitz source

**Status:** finished, 2026-12-29, in `lang198x-blitz` 0.1.6. The work is in
[lang198x/blitz](https://github.com/lang198x/blitz), and the text below is the plan as it was
accepted.

| Checked against | Result |
| --- | --- |
| 857 small programs compiled in AmiBlitz 3.15.0 | It accepts 433 of the 436 that AmiBlitz 3 accepted, and misses 67 of the 421 that it refused |
| 1,096 programs that come with AmiBlitz 3 | No text lost. 82 have something invalid, mostly C headers that were never fully converted |
| Blitz Basic 2.10 | See [Reading Blitz Basic 2](blitz-basic-2.md) |

It does not check assembly, whether a variable, type or array exists, or whether a number is
too big.

A `lang198x-blitz` crate would read Blitz programs into the shared syntax tree, as
`lang198x-amos` does for AMOS. It would report what is wrong and what it does not
support, for the command line and for the [language server](https://github.com/lang198x/lsp).

It would start with **AmiBlitz 3**, then add **Blitz Basic 2** as a second dialect of
the same parser.

## What we have to work from

| Source | What it gives us | Licence |
| --- | --- | --- |
| [AmiBlitz 3](https://github.com/AmiBlitz/AmiBlitz3), at `43c6ed1` | The whole package: its compiler's source, command libraries, manuals, and 1,096 programs stored as text | GPL 2.0 or later, with a runtime exception |
| [Blitz Basic 2](https://github.com/nitrologic/blitz2), at `06bed90` | The source of version 2.15, published by one of its authors, with the Blitz User Magazine disks | None stated |
| [Chocolate Blitz Basic 2](https://github.com/earok/chocolate_blitzbasic2), at `38380b5` | A small update of the 2.15 source, with its changes marked | None stated |

- AmiBlitz 3's licence matches ours, so its tables can be used with credit.
- The other two state no licence. We would read them to learn how Blitz behaves, and
  copy nothing from them.
- [bb2ascii](https://github.com/kuro68k/bb2ascii) has a table of Blitz 2's command
  codes, but it is GPL 3.0. Using it would change our licence, so we would not.

This is a better start than AMOS had. Most of the programs are public, so anyone can
repeat our checks, and the tests can run in CI.

## How Blitz differs from AMOS

These come from reading the two compilers' source. Each needs a trial in the original
before the parser relies on it.

**Words end where you expect.** Blitz only takes a command if no letter or underscore
follows it. `Printer` is one name, where AMOS reads `Print` and a variable.

**Operators have an order of their own.** Those on the same row are worked out from
left to right. Both compilers have the same order, and AmiBlitz 3.15.0 followed it when we
tried it on 2026-12-28.

| Worked out | Operators |
| --- | --- |
| First | `BitTst`, `BitSet`, `BitClr`, `BitChg` |
| | `^` |
| | `LSL`, `ASL`, `LSR`, `ASR`. AmiBlitz 3 adds `<<`, `>>`, `ROL` and `ROR` |
| | `&`, <code>&#124;</code>, `MOD` |
| | `*`, `/` |
| | `+`, `-` |
| | `=`, `<>`, `<`, `<=`, `>`, `>=` |
| Last | `AND`, `OR`, `EOR` |

So `&` comes before `*`, but `AND` comes after `=`. AmiBlitz 3 knows `AND`, `OR`, `EOR`,
`MOD` and `NOT` only in capitals. `=<` means "not equal" and not "less than or equal",
while `=>` means what it says. The AmiBlitz 3 package itself uses `=<` in five places, so
`check` could point out a real trap there.

**Commands come from libraries.** A command library adds its own words, and a program
can only use those that are installed. The parser needs a list of libraries, and not
one fixed table. AmiBlitz 3's own library list names 236 of them.

**A program can change what its source means.** It can define macros, include other
files, and leave parts out when it is compiled.

## What real programs use

We searched the 1,103 text programs in AmiBlitz 3 and in
[a set of examples](https://github.com/k-berger/amiblitz-examples), which have 544,605
lines. The search matches patterns, so these are estimates.

| Feature | Programs |
| --- | --- |
| Constants, such as `#width` | 86% |
| Names with a type, such as `x.w` | 72% |
| Included files | 51% |
| Conditional compiling, such as `CNIF` | 49% |
| Calls with braces, such as `draw{x,y}` | 45% |
| Pointers, such as `*item` | 36% |
| `NEWTYPE` | 35% |
| Macro calls, such as `!wait` | 31% |
| 68000 assembly between the BASIC | 25% |

Much of this is the package's own system code. The programs of a beginner are simpler:
of these, the 15 Code198x samples use only names with a type.

## Decisions

### 1. AmiBlitz 3 first

Its programs are text, its licence fits, and it is what the Code198x lessons were
tested with. Blitz 2 programs are saved as tokens, so they need a file reader first.

Blitz 2 is the version that people used in the 1990s, so it must follow and not be
dropped. The two share one parser, and each gets a profile named after an exact
version. A program that passes for one is not assumed to pass for the other.

This does not choose a dialect for the Code198x course. That is still open there.

### 2. Its own repository and crate

`lang198x/blitz`, with the crate `lang198x-blitz`, under GPL 2.0 or later. This
follows the rule that dialects which share a parser share a repository. It would
depend only on `lang198x-syntax`.

### 3. Command names come from the libraries

A script would make the tables from AmiBlitz 3's own libraries, as we did for AMOS.
A command from a library that we do not have is reported as **unknown**, never as an
error. It may be a library that the reader has and we do not.

### 4. Read the source as it is written

The parser would not expand macros or open included files. It would read a macro's
body and its calls as they stand. If an included file or a macro could supply a name,
a missing one is reported as unknown and not as an error.

Both sides of a `CNIF` are read. Choosing one would hide mistakes in the other.

### 5. Keep assembly, but do not check it

An assembly line becomes one node, with its instruction and its operands as words.
Checking 68000 instructions belongs to Asm198x, and we have no 68000 front end yet.
When there is one, Blitz should use it.

## Steps

Each step is a pull request and a release.

1. **Words.** Split any program into words without losing a byte, with colouring kinds
   and the library tables.
2. **Expressions and types.** Values, operators, typed names, constants, pointers,
   `NEWTYPE` and paths such as `ship\x`.
3. **Structure.** `If`, `Select`, the loops, labels, `Statement` and `Function`,
   macros and conditional compiling.
4. **Commands.** Check the number and type of values from the library tables.
5. **Blitz Basic 2.** A reader for saved programs in Format198x, then the profile.
   See [Reading Blitz Basic 2](blitz-basic-2.md).

The language server could use step 1 for colour and hover, and step 3 for errors and an
outline.

## How we will know that it works

- **Nothing is lost.** Every one of the 1,103 programs comes back byte for byte.
- **Real programs pass.** We publish how many are supported after each step, and look at
  every error in a program that AmiBlitz 3 accepts.
- **The originals agree.** We type short programs into AmiBlitz 3 and Blitz 2 and record
  what they do. The operator order and `=<` come first.
- **Mistakes are caught.** Each rule has a program that must fail.

## Risks

- **AmiBlitz 3 needs a large Amiga.** It asks for a 68020, 8 MB of memory and
  Workbench 2.04 or later. Its compiler ran in Emu198x on 2026-12-28, on an A1200 with 8 MB
  of extra memory, which `--fast-ram 8M` now adds.
- **The programs were not all written to compile.** Some are old or unfinished. We
  need to compile a sample before treating a failure as our bug.
- **The library format is not studied yet.** If the tables are hard to extract, step 1
  takes longer. The manuals list the commands, and would be a check on the result.
- **A type can depend on another file.** Some checks will only ever say "unknown".

## Not included

Compiling or running Blitz, expanding macros, checking assembly, writing saved
programs, and other versions, such as Blitz Basic 1 and AmiBlitz 2.
