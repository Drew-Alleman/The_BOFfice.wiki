# wc - Word Count (wc)

Opens a file read-only and counts newline characters in 64 KB chunks to produce a line count plus the file size in bytes. For files larger than 10 MB, only the size is reported (line counting is skipped to keep the BOF responsive on big logs).

## Arguments
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `path` | `Z` | yes | Wide string path to the file to read and count. |

**Test invocation:** `wc <path>`

## Behavior
Opens the specified file with read-only access and reads it in 65536-byte chunks. For files up to 10 MB, counts newline characters to produce a line count and reports both the line count and file size in bytes. For files larger than 10 MB, reports only the file size and skips line counting.

Examples:
  wc C:\Windows\win.ini
  wc C:\ProgramData\app\config.txt

## Example
```
[!] Blight -- e280e12a (1s) ~> utilities wc C:\Windows\System32\drivers\etc\hosts
[+] BOF: 2,316 bytes, 1 arg(s) (wc.x64.o)
[04/19/26 12:43:10] INFO     Queued remote job with JobID: 7c066070

[+] Results for BOF Package Manager (Job 7c066070) in 2.3s:
21 824 C:\Windows\System32\drivers\etc\hosts
```

## Source
- C source: [`output/wc/wc.c`](https://github.com/Drew-Alleman/The_BOFfice/blob/main/output/wc/wc.c)
- Compiled BOF: `output/wc/wc.x64.o`

> If your beacon registered this BOF as `wc_bof` (collision with a bundled package), substitute that name in the examples.
