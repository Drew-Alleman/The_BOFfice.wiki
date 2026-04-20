# cp - Copy File

Copies one file from source to destination. You give it two paths and an overwrite flag - `0` means fail if the destination already exists, anything non-zero means clobber it.

**Operational examples:**
- `cp C:\Users\victim\Documents\creds.txt C:\Windows\Temp\stage.bin 0` - fail if a prior run already staged that file (safer default)
- `cp C:\Windows\Temp\bad.exe C:\Windows\Temp\bad.exe.bak 1` - force-overwrite when you know you want to

## Arguments
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `src` | `Z` | yes | Wide string path to the source file to be copied. |
| `dst` | `Z` | yes | Wide string path to the destination where the file will be written. |
| `overwrite` | `i` | yes | Set to 1 to overwrite an existing destination file, or 0 to fail if the destination already exists. |

**Test invocation:** `cp <src> <dst> 0`

## Behavior
Uses CopyFileW to copy the file at src to dst. After a successful copy, opens the destination with CreateFileW and reports the copied file size in bytes via BeaconPrintf. The overwrite argument controls whether an existing destination file is replaced: set to 1 to overwrite an existing file, or 0 to fail if the destination already exists.

Examples:
  cp C:\Users\Alice\secret.txt C:\Windows\Temp\secret.txt 1
  cp C:\ProgramData\app\config.ini C:\Windows\Temp\config.ini 0

## Example
```
[!] Blight -- e280e12a (2s) ~> utilities cp C:\Windows\win.ini C:\Windows\Temp\winini-copy.ini 0
[+] BOF: 1,879 bytes, 3 arg(s) (cp.x64.o)
[04/19/26 12:47:29] INFO     Queued remote job with JobID: dd60c5e5

[+] Results for BOF Package Manager (Job dd60c5e5) in 4.5s:
copied 92 bytes
```

## Source
- C source: [`output/cp/cp.c`](https://github.com/Drew-Alleman/The_BOFfice/blob/main/output/cp/cp.c)
- Compiled BOF: `output/cp/cp.x64.o`

> If your beacon registered this BOF as `cp_bof` (collision with a bundled package), substitute that name in the examples.
