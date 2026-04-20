# rm - Remove File

Deletes a single file. Stat's the path with `GetFileAttributesA` first - if the path doesn't exist, reports the Win32 error; if it's a directory, refuses outright. Only after both checks does it call `DeleteFileA`. Doesn't touch directories - there is no `rmdir` companion in this pack.

## Arguments
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filePath` | `z` | yes | ASCII path to the file to delete; must not be empty and must not point to a directory. |

**Test invocation:** `rm <filePath>`

## Behavior
Resolves the attributes of the given path with GetFileAttributesA. If the path does not exist or cannot be stat'd, reports the Win32 error and stops. If the path is a directory, refuses and stops. Otherwise calls DeleteFileA and reports success or the Win32 error on failure.

Examples:
  rm C:\Windows\Temp\stage.bin
  rm C:\Users\Alice\Desktop\secret.txt

## Example
```
[!] Blight -- 5f5cfb9a (1s) ~> utilities rm C:\Windows\Temp\bof_test\sample.txt
[+] BOF: 1,280 bytes, 1 arg(s) (rm.x64.o)
[04/19/26 22:04:34] INFO     Queued remote job with JobID: 601f96d2

[+] Results for BOF Package Manager (Job 601f96d2) in 5.0s:
Deleted: C:\Windows\Temp\bof_test\sample.txt
```

## Source
- C source: [`output/rm/rm.c`](https://github.com/Drew-Alleman/The_BOFfice/blob/main/output/rm/rm.c)
- Compiled BOF: `output/rm/rm.x64.o`

> If your beacon registered this BOF as `rm_bof` (collision with a bundled package), substitute that name in the examples.
