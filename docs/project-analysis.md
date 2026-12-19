# Project analysis

Analysed on 2026-12-19 at commit `81008fb` (branch `master`).

## What it is

A personal practice archive: C solutions to the first beginner problems (1001 to 1005) of URI Online Judge, which was later renamed beecrowd. There is no application, library, build system or test suite. Each file is a complete program meant to be pasted into the judge.

## History (from git)

| Date | Author | Change |
|---|---|---|
| 2019-06-26 | asifulmamun | Initial commit (README, `.gitattributes`), then 1001 Extremely Basic |
| 2019-06-27 | asifulmamun | Solved 1002 to 1005 |
| 2019-11-10 | Al Mamun (GitHub web) | Deleted committed binaries `1005-Average 1.exe` and `1005-Average 1.o` |
| 2022-07-26 | asifulmamun | Moved `BEGINNER-C/` into `urionlinejudge/BEGINNER-C/` (repo renamed) |

7 commits, one author (Al Mamun / asifulmamun), one branch (`master`).

## Contents

| Problem | Concept | Types | Notes |
|---|---|---|---|
| 1001 Extremely Basic | read two ints, add | `int` | prints `X = %d` |
| 1002 Area of a Circle | `pi * R^2` with `pi = 3.14159` | `double`, `pow()` | needs `-lm` on Linux |
| 1003 Simple Sum | add | `int` | prints `SOMA = %d` |
| 1004 Simple Product | multiply | `int` | prints `PROD = %d` |
| 1005 Average 1 | weighted average (3.5 / 7.5) | `float` | prints `MEDIA = %.5f` |

## Verification

All five files compile with GCC 13 (`-Wall -O2 -lm`); the only warnings are the usual "ignoring return value of scanf". With the judge's sample inputs every program printed the expected sample output (see the table in the README).

## Known issues (recorded, not fixed)

1. **1005 uses `float`** while the problem statement asks for double precision. It passes the samples but may lose precision on other inputs. The same weights would be safer with `double` and `%lf`.
2. **1005 is not UTF-8.** Its problem-statement comment contains Windows-1252 curly quotes (bytes `0x92`, `0x93`, `0x94`), which show as garbage in many editors and on GitHub.
3. **Inconsistent file names.** `1001 - Extremely Basic.c` uses ` - ` while the others use `-`. All names contain spaces, so shell commands must quote them.
4. **Old problem URLs.** The header comments point to `www.urionlinejudge.com.br`; the judge now lives under the beecrowd name, so these links may redirect or stop working.
5. **Binaries in history.** A `.exe` (28 KB) and `.o` (1 KB) were committed and later deleted; they remain in git history. Harmless, but there is no `.gitignore` to stop it happening again.
6. **Small typos and style.** "Addisiton and asign" in 1001; indentation of `return 0;` differs from the rest; 1005 has no indentation inside `main`.
7. **Unchecked `scanf` return values.** Fine for a judge, flagged by compiler warnings.

## Secrets and sensitive data

None found. The repo holds only C source, a two-line `.gitattributes` and the README.
