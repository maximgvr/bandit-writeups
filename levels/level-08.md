# Level 8 → 9

## Goal
The password is in `data.txt` and is the only line that occurs exactly once.

## Solution
```bash
sort data.txt | uniq -u
```

## What I learned
- `|` (pipe) sends the output of one command into the next.
- `uniq` only compares **neighbouring** lines, so the file must be sorted first. That puts identical lines next to each other.
- `uniq -u` prints only the lines that appear once. (`uniq -c` counts how often each line appears.)
