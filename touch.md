# touch - Touch

Opens the target file with `OPEN_ALWAYS` via `CreateFileA`. If the file did not previously exist, it is created empty and no content is written. If the file already existed, `GetSystemTimeAsFileTime` retrieves the current system time and `SetFileTime` updates the last-access and last-write timestamps, leaving the creation time unchanged. Errors from `CreateFileA` or `SetFileTime` are reported via `BeaconPrintf`.

## Arguments
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filePath` | `z` | yes | ASCII path to the target file; created empty if absent, or has its last-access and last-write timestamps updated to the current system time if it already exists. |

**Test invocation:** `touch <filePath>`

## Behavior
Opens the target file with OPEN_ALWAYS via CreateFileA. If the file did not previously exist, it is created empty and no content is written. If the file already existed, GetSystemTimeAsFileTime retrieves the current system time and SetFileTime updates the last-access and last-write timestamps, leaving the creation time unchanged. The handle is closed on all paths. Errors from CreateFileA or SetFileTime are reported via BeaconPrintf.

Examples:
  touch C:\Windows\Temp\marker.txt
  touch C:\Users\Alice\Desktop\newfile.txt

## Example
```
[!] Blight -- e280e12a (2s) ~> utilities touch_bof C:\Windows\Temp\test.txt
[+] BOF: 1,559 bytes, 1 arg(s) (touch.x64.o)
[04/19/26 21:12:38] INFO     Queued remote job with JobID: df7be19e

[+] Results for BOF Package Manager (Job df7be19e) in 3.6s:
touch: C:\Windows\Temp\test.txt
```

## Source
- C source: [`output/touch/touch.c`](https://github.com/Drew-Alleman/The_BOFfice/blob/main/output/touch/touch.c)
- Compiled BOF: `output/touch/touch.x64.o`

> If your beacon registered this BOF as `touch_bof` (collision with a bundled package), substitute that name in the examples.
