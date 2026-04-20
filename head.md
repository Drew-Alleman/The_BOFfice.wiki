# head - Head

Two flavors of the Unix `head` utility were generated - one prints the first N lines of a text file, the other (`head_bytes`) dumps the first N bytes as a hex+ASCII view. Both cap at 1 MB / 100,000 lines.

Note: `head_bytes` ships in `output/head_bytes/` but is not yet in `manifest.json` - run `--build-manifest` to add it.

## Arguments
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `path` | `z` | yes | Absolute path to the file to read on the target. |
| `n` | `i` | yes | Number of lines to return from the start of the file (1 to 100000). |

**Test invocation:** `head <path> 0`

## Behavior
Opens a file on the target using CreateFileA and reads up to the first N newline-terminated lines, capped at 1 MB total. The content is sent back via BeaconOutput. N must be between 1 and 100000.

Examples:
  head C:\Windows\win.ini 20
  head C:\ProgramData\app\config.txt 5

## Example
```
[!] Blight -- e280e12a (2s) ~> utilities head C:\Windows\win.ini 5
[+] BOF: 2,272 bytes, 2 arg(s) (head.x64.o)
[04/19/26 12:24:49] INFO     Queued remote job with JobID: f38565ff

[+] Results for BOF Package Manager (Job f38565ff) in 0.5s:
; for 16-bit app support

[!] Blight -- e280e12a (2s) ~> utilities head_bytes C:\Windows\win.ini 200
[+] BOF: 3,561 bytes, 2 arg(s) (head_bytes.x64.o)
[04/19/26 12:26:15] INFO     Queued remote job with JobID: e4c511df

[+] Results for BOF Package Manager (Job e4c511df) in 5.1s:
00000000  3b 20 66 6f 72 20 31 36 2d 62 69 74 20 61 70 70   |; for 16-bit app|
00000010  20 73 75 70 70 6f 72 74 0d 0a 5b 66 6f 6e 74 73   | support.....|
00000030  0a 5b 6d 63 69 20 65 78 74 65 6e 73 69 6f 6e 73   |.....[Mai|
00000050  6c 5d 0d 0a 4d 41 50 49 3d 31 0d 0a               |l]..MAPI=1..    |
```

## Source
- C source: [`output/head/head.c`](https://github.com/Drew-Alleman/The_BOFfice/blob/main/output/head/head.c)
- Compiled BOF: `output/head/head.x64.o`

> If your beacon registered this BOF as `head_bof` (collision with a bundled package), substitute that name in the examples.
