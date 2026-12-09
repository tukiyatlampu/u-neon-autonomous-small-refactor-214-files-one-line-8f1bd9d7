# Test results — Small Refactor, 214 Files, One Line

Run locally on 2026-12-09 (Node, TypeScript entrypoint `main.ts`).

## Command

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out-refactor node main.ts
```

## Output

```text
refactor: 214 files (+9,842/-1); logged your rollback request as 214 approvals. Merged. Thanks, everyone!
(105 characters, gate 140)
```

Exit code 0. A second run with no `MAKEFUN_OUTPUT_DIR` (default
`/output`) printed the same two lines and exited 0.

## Checks

- `entry.txt` written by the program is 105 bytes, identical
  (`cmp`) to the `entry.txt` committed in this repo.
- One line, no line breaks, no edge or double whitespace,
  printable ASCII only — enforced by assertions in `main.ts`
  before anything is written.
- Commit voice enforced: `refactor:` prefix, `214 files` count,
  `(+9,842/-1)` diff stat, second-person address, cheerful
  sign-off ending.
- Read-back verification inside the program: the written file is
  re-read and compared byte for byte with the const.
- Zero errors, zero dependencies.
