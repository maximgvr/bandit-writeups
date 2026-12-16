# Level 6 → 7

## Goal
The password is stored *somewhere on the server* in a file that is:
- owned by user `bandit7`
- owned by group `bandit6`
- 33 bytes in size

## Solution
```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat <path-from-find>
```

## What I learned
- `find /` searches the whole file system, starting at the root.
- `-user` and `-group` filter by the file's owner and group.
- Searching everything prints lots of "Permission denied" errors. Those go to **stderr** (stream 2). `2>/dev/null` redirects stream 2 to `/dev/null`, which discards it, so only the real result is left.
