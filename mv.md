# mv - Move / Rename File

Moves or renames a file via `MoveFileExA` with `MOVEFILE_COPY_ALLOWED` (so cross-volume moves work as a copy+delete). Overwrite is **not** enabled - if the destination already exists, the move fails. On failure the Win32 error code is resolved through `FormatMessageA` so you see the real reason instead of a bare `(error N)`.

## Arguments
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `src` | `z` | yes | Absolute path of the file to move or rename. |
| `dst` | `z` | yes | Absolute path of the destination file or directory target. |

**Test invocation:** `mv <src> <dst>`

## Behavior
Calls MoveFileExA with MOVEFILE_COPY_ALLOWED to move or rename a file. If the move succeeds, reports the source and destination paths. If it fails, retrieves the Win32 error code via GetLastError and formats a human-readable message via FormatMessageA before reporting. Overwrite is not enabled; if the destination already exists the operation will fail.

Examples:
  mv C:\Windows\Temp\stage.bin C:\ProgramData\stage.bin
  mv C:\Users\Alice\old.txt C:\Users\Alice\new.txt

## Example
```
[!] Blight -- 5f5cfb9a (5s) ~> utilities mv C:\Windows\Temp\bof_test\mv_b.txt C:\Windows\Temp\bof_test\sample.txt
[+] BOF: 1,399 bytes, 2 arg(s) (mv.x64.o)
[04/19/26 22:02:04] INFO     Queued remote job with JobID: fa6057d7

[+] Results for BOF Package Manager (Job fa6057d7) in 3.8s:
mv: moved 'C:\Windows\Temp\bof_test\mv_b.txt' -> 'C:\Windows\Temp\bof_test\sample.txt'
```

## Source
- C source: [`output/mv/mv.c`](https://github.com/Drew-Alleman/The_BOFfice/blob/main/output/mv/mv.c)
- Compiled BOF: `output/mv/mv.x64.o`

> If your beacon registered this BOF as `mv_bof` (collision with a bundled package), substitute that name in the examples.
