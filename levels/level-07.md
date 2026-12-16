# Level 7 → 8

## Goal
The password is in `data.txt`, next to the word `millionth`.

## Solution
```bash
grep millionth data.txt
# millionth   <redacted>
```

## What I learned
- `grep PATTERN file` prints only the lines that contain the pattern. It's the fastest way to find one line in a large file.
