# Level 0 → 1

**Login:** `ssh bandit0@bandit.labs.overthewire.org -p 2220` (password given on the level page)

## Goal
Log in to the game server over SSH, then read the password from a file called `readme` in the home directory.

## Solution
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
ls
cat readme
```

## What I learned
- `ssh user@host -p port` opens a remote shell. `-p` is needed because the server doesn't use the default SSH port 22.
- `ls` lists the files in the current directory, and `cat` prints a file's contents.
