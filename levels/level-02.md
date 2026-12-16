# Level 2 → 3

## Goal
The password is in a file called `--spaces in this filename--` in the home directory.

## Solution
```bash
cat ./"--spaces in this filename--"
```

## What I learned
- Without quotes, the shell splits the name at every space and passes it as separate arguments. Quotes (or `\ ` before each space) keep it as one argument.
- A name that starts with `--` looks like an option to `cat`. Prefixing `./` makes it a path. `cat -- "--spaces in this filename--"` works too: `--` tells the command that everything after it is a filename, not an option.
- Pressing Tab completes the name and adds the escaping automatically.
