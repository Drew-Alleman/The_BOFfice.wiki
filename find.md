# find - Find Files

Walks a directory looking for filenames that match a pattern and lists what it finds. You give it a starting directory, a filename glob (`*.ps1`, `backup.*`, `*.*`), and how deep to recurse - 1, 2, or 3 levels. Intended for the quick "does this file exist anywhere under `C:\Users\Public`?" or "what `.log` files live in this folder tree?" questions operators ask during recon. Hard-capped at depth 3.

## Arguments
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `dir` | `Z` | yes | Root directory path where the recursive search begins. |
| `glob` | `Z` | yes | Wildcard pattern matched against each file name using PathMatchSpecW (e.g. *.txt, secret*). |
| `depth` | `i` | yes | Maximum recursion depth into subdirectories; must be between 1 and 3 inclusive. |

**Test invocation:** `find <dir> <glob> 0`

## Behavior
Walks a directory tree up to the specified depth (1 to 3), matching non-directory entries against a wildcard glob pattern using PathMatchSpecW. Matching file paths are collected and returned as UTF-8 output. The walk stops early if 10,000 entries are scanned or 500 matches are found.

Examples:
  find C:\Users\Alice\Documents *.docx 2
  find C:\Windows\System32 *.dll 1

## Example
```
[!] Blight -- e280e12a (3s) ~>  utilities find C:\Windows\System32\drivers\etc *.* 1
[+] BOF: 3,104 bytes, 3 arg(s) (find.x64.o)
[04/19/26 12:44:21] INFO     Queued remote job with JobID: 83775d3f

[+] Results for BOF Package Manager (Job 83775d3f) in 1.8s:
C:\Windows\System32\drivers\etc\hosts
C:\Windows\System32\drivers\etc\lmhosts.sam
C:\Windows\System32\drivers\etc\networks
C:\Windows\System32\drivers\etc\protocol
C:\Windows\System32\drivers\etc\services
```

## Source
- C source: [`output/find/find.c`](https://github.com/Drew-Alleman/The_BOFfice/blob/main/output/find/find.c)
- Compiled BOF: `output/find/find.x64.o`

> If your beacon registered this BOF as `find_bof` (collision with a bundled package), substitute that name in the examples.
