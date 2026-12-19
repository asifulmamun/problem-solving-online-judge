# Problem Solving - Online Judge

My C solutions to beginner problems from **URI Online Judge** (the judge has since been renamed **beecrowd**). Each file is one complete program that reads from standard input and prints the answer in the exact format the judge expects.

## About

| | |
|---|---|
| Author | Al Mamun ([@asifulmamun](https://github.com/asifulmamun)) |
| Started | 26 June 2019 (first commit) |
| Last code change | 27 June 2019 (problems 1002 to 1005) |
| Last commit | 26 July 2022 (moved the solutions into `urionlinejudge/`) |
| Language | C (standard library and `math.h` only) |
| Default branch | `master` |

## What is inside

| Problem | Title | File |
|---|---|---|
| 1001 | Extremely Basic | [`urionlinejudge/BEGINNER-C/1001 - Extremely Basic.c`](urionlinejudge/BEGINNER-C/1001%20-%20Extremely%20Basic.c) |
| 1002 | Area of a Circle | [`urionlinejudge/BEGINNER-C/1002-Area of a Circle.c`](urionlinejudge/BEGINNER-C/1002-Area%20of%20a%20Circle.c) |
| 1003 | Simple Sum | [`urionlinejudge/BEGINNER-C/1003-Simple Sum.c`](urionlinejudge/BEGINNER-C/1003-Simple%20Sum.c) |
| 1004 | Simple Product | [`urionlinejudge/BEGINNER-C/1004-Simple Product.c`](urionlinejudge/BEGINNER-C/1004-Simple%20Product.c) |
| 1005 | Average 1 | [`urionlinejudge/BEGINNER-C/1005-Average 1.c`](urionlinejudge/BEGINNER-C/1005-Average%201.c) |

## How to open and run

You need a C compiler: GCC or Clang on Linux and macOS, or MinGW / Code::Blocks / Dev-C++ on Windows.

1. Clone the repository.
   ```bash
   git clone https://github.com/asifulmamun/problem-solving-online-judge.git
   cd problem-solving-online-judge/urionlinejudge/BEGINNER-C
   ```
2. Compile one solution. File names contain spaces, so keep the quotes. Add `-lm` because 1002 uses `math.h`.
   ```bash
   gcc -Wall -O2 -o area "1002-Area of a Circle.c" -lm
   ```
3. Run it and type the input, or pipe the judge's sample input in.
   ```bash
   echo "2.00" | ./area
   # A=12.5664
   ```
4. To check all five at once:
   ```bash
   for f in *.c; do gcc -O2 -o "${f%.c}.out" "$f" -lm || echo "FAILED: $f"; done
   ```
   Then delete the `*.out` files. Do not commit compiled files.

On Windows, open a `.c` file in Code::Blocks or Dev-C++ and press **Build and run**, or use `gcc` from a MinGW terminal the same way.

### Sample runs (checked on 19 Dec 2026 with GCC 13)

| Problem | Input | Output |
|---|---|---|
| 1001 | `10 9` | `X = 19` |
| 1002 | `2.00` | `A=12.5664` |
| 1003 | `30 10` | `SOMA = 40` |
| 1004 | `3 9` | `PROD = 27` |
| 1005 | `5.0 7.1` | `MEDIA = 6.43182` |

## Adding a new solution

Put it in the folder for its category (for example `urionlinejudge/BEGINNER-C/`), name it `<number>-<Title>.c`, and start the file with a comment that holds the problem number, title and URL. See [AGENTS.md](AGENTS.md) for the full conventions.

## Docs

- [docs/index.md](docs/index.md): map of the project docs
- [docs/project-analysis.md](docs/project-analysis.md): what the repo holds and known issues
- [docs/architecture.md](docs/architecture.md): how each solution is built
- [docs/structure.md](docs/structure.md): full file tree
