# Architecture

There is no shared code. Every solution follows the same single-file pattern.

## Program shape

```
header comment   problem number, title, judge URL
#include         stdio.h (and math.h when needed)
main()
  declare        variables named after the problem statement (A, B, X, SOMA, PROD...)
  read           scanf from stdin
  compute        one expression
  print          printf in the judge's exact format, ending with \n
  return 0
```

## I/O contract

- Input: whitespace-separated values on stdin, exactly as the problem describes.
- Output: one line on stdout that must match the judge character for character (labels, spaces around `=`, decimal places, trailing newline). A mismatch is a "Presentation Error" on the judge.
- No files, no arguments, no environment variables.

## Build

No build system. Each file is compiled on its own:

```bash
gcc -Wall -O2 -o prog "<file>.c" -lm
```

`-lm` is needed only for files that use `math.h` (1002), but it is safe to add to all.

## Organisation

- Top level `urionlinejudge/` = the judge.
- Second level `BEGINNER-C/` = problem category plus language. New categories or languages get their own folder (for example `urionlinejudge/AD-HOC-C/` or `urionlinejudge/BEGINNER-CPP/`).
- File name starts with the problem number so files sort in judge order.
