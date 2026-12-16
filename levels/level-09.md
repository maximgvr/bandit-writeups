# Level 9 → 10

## Goal
The password is in `data.txt`, in one of the few human-readable strings, preceded by several `=` characters.

## Solution
```bash
strings data.txt | grep "==="
# ========== <redacted>
```

## What I learned
- `data.txt` is mostly binary, so `grep` on the raw file can report "binary file matches" without showing the line.
- `strings` pulls out only the readable text sequences from a binary file. Piping that into `grep` filters it to the lines with `===`.
