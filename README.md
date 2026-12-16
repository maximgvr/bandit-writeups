# Bandit Writeups

[Bandit](https://overthewire.org/wargames/bandit/) is a beginner wargame by OverTheWire
for learning Linux and the command line. You log in to a server over SSH, and each level
hides the password for the next one somewhere on the system. Finding it means using
the right commands.

This repo documents my way through it: one short writeup per level with the goal,
the commands I used, and what I learned.

## Skills covered
- **Remote access:** `ssh` with passwords and private keys, running commands over SSH
- **Files:** hidden files, awkward filenames, file types with `file`, comparing files with `diff`
- **Searching:** `find` by size, owner, group and permissions
- **Text processing:** `grep`, `sort`, `uniq`, `tr`, pulling text out of binary files with `strings`
- **Shell basics:** quoting, globs (`*`), pipes (`|`), redirection, writing shell scripts and loops
- **Data formats:** Base64, ROT13, hex dumps (`xxd`), compressed archives (`gzip`, `bzip2`, `tar`)
- **Networking:** `nc`, SSL/TLS connections with `openssl s_client`, port scanning with `nmap`
- **Permissions:** setuid binaries, running commands as another user
- **Automation:** cron jobs and the scripts they run
- **Restricted environments:** breaking out of limited shells and pagers (`more`, `vi`)
- **Git:** cloning repos, reading history, branches and tags

## Progress
Levels 0–10 completed.

| Level | Topic | Writeup |
|-------|-------|---------|
| 0 → 1 | SSH login, reading a file | [level-00](levels/level-00.md) |
| 1 → 2 | Filename `-` | [level-01](levels/level-01.md) |
| 2 → 3 | Filename with spaces and dashes | [level-02](levels/level-02.md) |
| 3 → 4 | Hidden files | [level-03](levels/level-03.md) |
| 4 → 5 | Finding the human-readable file | [level-04](levels/level-04.md) |
| 5 → 6 | `find` by size and permissions | [level-05](levels/level-05.md) |
| 6 → 7 | `find` by owner and group, hiding errors | [level-06](levels/level-06.md) |
| 7 → 8 | `grep` for a word | [level-07](levels/level-07.md) |
| 8 → 9 | Unique line with `sort` and `uniq` | [level-08](levels/level-08.md) |
| 9 → 10 | Text in binary data with `strings` | [level-09](levels/level-09.md) |
| 10 → 11 | Base64 decoding | [level-10](levels/level-10.md) |

## Notes
Passwords are redacted in line with OverTheWire's rules.
Challenges by the [OverTheWire](https://overthewire.org) community.
