# Level 4 → 5

## Goal
The password is in the only human-readable file in the `inhere` directory.

## Solution
```bash
file ./inhere/*
# one file shows "ASCII text", the others "data"
cat ./inhere/<the-ascii-file>
```

## What I learned
- `file` identifies a file's type from its contents, not its name. "ASCII text" means human-readable; "data" means binary/unknown.
- `*` is a glob: the shell expands it to every file in the directory, so one command checks all of them.
- These filenames start with `-` too, so the `./inhere/` prefix keeps them from being read as options.
