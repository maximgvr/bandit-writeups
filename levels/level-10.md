# Level 10 → 11

## Goal
The password is in `data.txt`, which contains Base64-encoded data.

## Solution
```bash
base64 -d data.txt
# The password is <redacted>
```

## What I learned
- **Base64** is an *encoding*, not encryption: it turns any data into plain text characters (A–Z, a–z, 0–9, `+`, `/`, often ending in `=`). Anyone can reverse it, no key needed.
- `base64 -d` decodes; plain `base64` encodes.
