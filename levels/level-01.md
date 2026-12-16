# Level 1 → 2

## Goal
The password is in a file called `-` in the home directory.

## Solution
```bash
cat ./-
```

## What I learned
- `cat -` doesn't open the file. Many programs read a lone `-` as "read from standard input" (the keyboard), so `cat` just waits for input.
- Prefixing `./` turns it into a path (the file `-` in the current directory), so `cat` treats it as a file.
