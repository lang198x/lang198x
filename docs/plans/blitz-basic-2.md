# Reading Blitz Basic 2

**Status:** finished, 2026-12-29. The reader is `format198x-commodore-amiga-blitz` 0.1.0, and
the rest is in `lang198x-blitz` 0.1.6. The text below is the plan as it was accepted.

| Checked against | Result |
| --- | --- |
| 1,509 small programs compiled in Blitz Basic 2.10 | The parser accepts 771 of the 772 that 2.10 accepted, and misses 112 of the 737 that it refused |
| 239 public programs, read as saved | No text lost. 8 have something invalid |

**Programs that call their own procedures may need `RunErrsOff` first.** On our copies of
version 2.10, the debugger file is older than the debug library, so a program stops at its
first call while the debugger is on.

This is step 5 of [Reading Blitz source](blitz-front-end.md). It would read programs
saved by Blitz Basic 2, the 1990s original, and check them against its own rules.

It needs a file reader in Format198x, a table of Blitz Basic 2's words, and a second
profile in `lang198x-blitz`.

## What we found

**The file format is simple.** A line is plain text that ends with a zero byte. A
command is stored as two bytes, the first with its top bit set. The number gives the
library and the command's place in it. The file does not say which version saved it, or
which libraries were installed.

**One version's table names nearly everything.** We read the command libraries that
came with version 2.10, and looked up every command in the 239 saved programs in the
[public Blitz Basic 2 repository](https://github.com/nitrologic/blitz2).

| Table | Commands it names, of 60,248 |
| --- | --- |
| Blitz Basic 2.10's own | 60,032 |
| AmiBlitz 3.15.0's, counting only names that agree with 2.10's | 56,625 at most |

The 216 that 2.10 does not name are in 21 programs. Most seem to belong to libraries
from other people.

**AmiBlitz 3's table is close, but not the same.** Blitz Basic 2.10's libraries have
1,611 commands. AmiBlitz 3 has 1,386 of them under the same number. It has another name
for 178, and nothing for 47. Its names would sometimes be wrong, with no warning.

**The original runs in Emu198x.** Version 2.10 starts on an A500 with 1 MB and on an
A1200, with no extra memory. We typed a short program into both, and both reported a
real syntax error in it. We have not yet run a correct program that we typed.

**Its editor finds words differently.** From the published source, it ignores capital
letters, so `print` is a command there and only a name in AmiBlitz 3. Older saved files
also show that it sees the `LSL` in `1LSL10`, which AmiBlitz 3 does not. Both need a trial.

## Decisions

### 1. Version 2.10 first

It is the last full release that we have, from 1995. The published source is of 2.15. We
have only a demo of that version, and its libraries hold the same number of commands as
2.10's. A later profile could cover 2.15 or an earlier release, if someone needs it.

### 2. The reader is a Format198x crate

`format198x-commodore-amiga-blitz` would turn a saved program into text, and keep the
place of each word in the file. It would only read. A number that it has no name for
would be shown as a number and reported, never guessed.

`lang198x-blitz` would then depend on it, as `lang198x-amos` does on the AMOS reader.

### 3. The table comes from the release's own libraries

A script would read each command's name, number and types of value from the library files
of version 2.10. The table would hold those facts and nothing else: no program code, and
none of the lines of help. Where AmiBlitz 3 has the same command, its help can be used,
because its licence allows that.

Blitz Basic 2 was sold commercially, and we have found no licence for it. We would publish
the list of names and say where it came from. We would not publish the libraries or any
saved program. CI could not rebuild the table, because it would not have the disk, so the
script would check the exact files that it is given.

The other choice is to use only AmiBlitz 3's table. That needs nothing from the original,
but up to 3,623 of the 60,248 commands above would have a wrong name or none.

### 4. One parser, two profiles

Blitz Basic 2.10 gets its own profile, with its own words, operators and commands. The
parser is shared. A rule that we have tested only in AmiBlitz 3 is not assumed to hold.

## Steps

Each step is a pull request and a release.

1. **The reader and its table,** in Format198x. The first version has to be published by
   hand, and then set up on crates.io for automatic releases.
2. **The words.** A 2.10 profile that splits a listing as the original editor does.
3. **The rules.** Run the AmiBlitz 3 trials again in 2.10, and change the profile where
   the two differ.
4. **Saved programs.** Check one directly, and give each report's place in the file.

## How we will know that it works

- **Listings match the original.** Version 2.10 saves the same programs as tokens and as
  text, and our text must be the same.
- **Every public program is read.** Each of the 239 comes back byte for byte when its words
  are turned back into numbers. They are fetched for the check and never stored with us.
- **The original agrees.** Each rule in the profile has a trial in 2.10.

## Risks

- **Trials may be slow.** AmiBlitz 3 could compile many programs in one run. In 2.10 we
  have only used the editor so far, one program at a time.
- **A command's number depends on its library.** Two libraries from other people could use
  the same number. The reader would use the 2.10 names, and its documentation would say so.

## Not included

Writing saved programs, Blitz Basic 1, other libraries, and the `.xtra` file that the
editor saves beside a program.
