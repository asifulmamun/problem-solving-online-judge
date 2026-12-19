# Problem Solving - Online Judge: agent guide

A personal archive of C solutions to beginner problems from URI Online Judge (now beecrowd). Every `.c` file is a standalone program: read from stdin, print the exact judge format to stdout. No build system, no dependencies, no tests.

Default branch: `master`. Author: asifulmamun.

## Hard rules

1. One problem per file. Keep each file self-contained (`stdio.h`, `math.h` only).
2. Output must match the judge byte for byte, including spaces around `=` and the final newline.
3. Never commit compiled files (`*.o`, `*.exe`, `a.out`, `*.out`). They were committed once and removed in 2019.
4. File names have spaces. Always quote paths in shell commands.
5. Save sources as UTF-8 (one older file is Windows-1252, see `docs/project-analysis.md`).
6. Code comments and technical docs in English.

## Conventions

- Folder: `urionlinejudge/<CATEGORY>-<LANG>/`, for example `urionlinejudge/BEGINNER-C/`.
- File name: `<number>-<Title>.c`, for example `1006-Average 2.c`.
- Header comment at the top of each file:
  ```c
  /*
      1006 - Average 2
      Url: <problem URL>
  */
  ```
- Use `double` and `%lf` when a problem says "double precision".

## Commands

| Task | Command |
|---|---|
| Compile one | `gcc -Wall -O2 -o prog "<file>.c" -lm` |
| Run with sample | `echo "<input>" \| ./prog` |
| Compile all in a folder | `for f in *.c; do gcc -O2 -o "${f%.c}.out" "$f" -lm; done` |

## Docs and workflow

- Map of docs: [docs/index.md](docs/index.md)
- Analysis and known issues: [docs/project-analysis.md](docs/project-analysis.md)
- Architecture: [docs/architecture.md](docs/architecture.md)
- Full structure: [docs/structure.md](docs/structure.md)
- Plans: `docs/plans/` ([index](docs/plans/index.md))
- Tasks: [docs/tasks/index.md](docs/tasks/index.md) (open a task file only from the index)
- Logs: [docs/logs/index.md](docs/logs/index.md) (do not read logs unless the index points you to one)
- Skills: `skills/<name>/SKILL.md`

| Skill | Use when |
|---|---|
| [task-log-manage](skills/task-log-manage/SKILL.md) | Starting, updating or finishing a task, and writing a work log |
