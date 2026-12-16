# Level 5 → 6

## Goal
The password is in a file somewhere under `inhere` that is:
- human-readable
- 1033 bytes in size
- not executable

## Solution
```bash
find inhere -type f -size 1033c ! -executable
cat <path-from-find>
```

## What I learned
- `find` searches a directory tree and filters by properties:
  - `-type f` — regular files only (no directories)
  - `-size 1033c` — exactly 1033 bytes (`c` = bytes; without a unit, `find` counts in 512-byte blocks)
  - `! -executable` — `!` negates the test, so only files that are *not* executable
- Searching by properties is much faster than opening dozens of folders by hand.
