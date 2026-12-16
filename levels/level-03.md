# Level 3 → 4

## Goal
The password is in a hidden file in the `inhere` directory.

## Solution
```bash
ls -la inhere
cat inhere/<hidden-filename>
```

## What I learned
- A file whose name starts with `.` is hidden. Plain `ls` doesn't show it.
- `ls -a` shows all files, including hidden ones. `-l` adds details (permissions, owner, size, date).
