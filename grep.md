# grep - Grep

Searches a file for a literal string and prints every line that contains it, along with the line number. You pass a file path, the text to find, and whether to ignore case (`0` = case-sensitive, `1` = case-insensitive). It's the part of grep operators actually use on engagements - "does this log mention 'authentication failed'?", "is `aws_access_key_id` in this config?". No regex, no recursive search, no fancy flags. File size cap 5 MB.

**Operational examples:**
- `grep C:\Windows\System32\drivers\etc\hosts localhost 0` - exact-case lines containing "localhost"
- `grep C:\logs\auth.log "authentication failed" 1` - case-insensitive substring match (catches "Authentication Failed", "AUTHENTICATION FAILED", etc.)

## Arguments
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `path` | `z` | yes | Absolute path to the file to search. |
| `needle` | `z` | yes | String to search for within each line of the file. |
| `icase` | `i` | yes | Set to 1 to perform case-insensitive matching; set to 0 for case-sensitive matching. |

**Test invocation:** `grep <path> <needle> 0`

## Behavior
Opens a file (up to 5 MiB) with CreateFileA, reads its full contents into memory, then scans each line for the given needle string. Matching lines are printed to the operator with their line number. The file must exist and be readable; files larger than 5 MiB are rejected.

Examples:
  grep C:\Windows\System32\drivers\etc\hosts localhost 0
  grep C:\Windows\win.ini version 1

## Example
```
[!] Blight -- e280e12a (0s) ~>  utilities grep C:\Windows\System32\drivers\etc\hosts localhost 0
[+] BOF: 2,636 bytes, 3 arg(s) (grep.x64.o)
[04/19/26 12:37:23] INFO     Queued remote job with JobID: 8461b968

[+] Results for BOF Package Manager (Job 8461b968) in 3.9s:
19: # localhost name resolution is handled within DNS itself.20: #      127.0.0.1       localhost21: #  ::1             localhost
```

## Source
- C source: [`output/grep/grep.c`](https://github.com/Drew-Alleman/The_BOFfice/blob/main/output/grep/grep.c)
- Compiled BOF: `output/grep/grep.x64.o`

> If your beacon registered this BOF as `grep_bof` (collision with a bundled package), substitute that name in the examples.
