# hexdump - Hex Dump

Reads up to N bytes from a file (capped at 512 KB) and prints them back as a canonical hex+ASCII dump - 8-digit hex offset, two columns of 8 hex bytes with a gap between them, and the printable-ASCII sidebar (non-printable bytes shown as dots). Read-only, shared-read open via `CreateFileA` - the file is never modified.

## Arguments
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `filepath` | `z` | yes | Absolute or relative path to the file to read; passed directly to CreateFileA. |
| `count` | `i` | yes | Number of bytes to read from the file; must be between 1 and 524288 inclusive. |

**Test invocation:** `hexdump <filepath> 0`

## Behavior
Opens the specified file with CreateFileA (read-only, shared read) and reads up to the requested byte count, capped at 524288 (512 KB). The actual bytes returned by ReadFile are formatted into 16-byte rows: an 8-digit hex offset, space-separated hex bytes with an extra space after byte 8, and a printable ASCII column (non-printable bytes shown as dots). The formatted dump is sent back over the Beacon channel via BeaconOutput. The file is never modified.

Examples:
  hexdump C:\Windows\System32\drivers\etc\hosts 256
  hexdump C:\ProgramData\secret.bin 524288

## Example
```
[!] Blight -- 5f5cfb9a (0s) ~> utilities hexdump C:\Windows\System32\drivers\etc\hosts 256
[+] BOF: 2,289 bytes, 2 arg(s) (hexdump.x64.o)
[04/19/26 21:57:38] INFO     Queued remote job with JobID: 60b4a5d5

[+] Results for BOF Package Manager (Job 60b4a5d5) in 2.7s:
00000000  23 20 43 6F 70 79 72 69 67 68 74 20 28 63 29 20 |# Copyright (c)
00000010  31 39 39 33 2D 32 30 30 39 20 4D 69 63 72 6F 73 |1993-2009 Micros
00000020  6F 66 74 20 43 6F 72 70 2E 0D 0A 23 0D 0A 23 20 |oft Corp...#..#
00000030  54 68 69 73 20 69 73 20 61 20 73 61 6D 70 6C 65 |This is a sample
00000040  20 48 4F 53 54 53 20 66 69 6C 65 20 75 73 65 64 | HOSTS file used
00000050  20 62 79 20 4D 69 63 72 6F 73 6F 66 74 20 54 43 | by Microsoft TC
00000060  50 2F 49 50 20 66 6F 72 20 57 69 6E 64 6F 77 73 |P/IP for Windows
00000070  2E 0D 0A 23 0D 0A 23 20 54 68 69 73 20 66 69 6C |...#..# This fil
00000080  65 20 63 6F 6E 74 61 69 6E 73 20 74 68 65 20 6D |e contains the m
00000090  61 70 70 69 6E 67 73 20 6F 66 20 49 50 20 61 64 |appings of IP ad
000000A0  64 72 65 73 73 65 73 20 74 6F 20 68 6F 73 74 20 |dresses to host
000000B0  6E 61 6D 65 73 2E 20 45 61 63 68 0D 0A 23 20 65 |names. Each..# e
000000C0  6E 74 72 79 20 73 68 6F 75 6C 64 20 62 65 20 6B |ntry should be k
000000D0  65 70 74 20 6F 6E 20 61 6E 20 69 6E 64 69 76 69 |ept on an indivi
000000E0  64 75 61 6C 20 6C 69 6E 65 2E 20 54 68 65 20 49 |dual line. The I
000000F0  50 20 61 64 64 72 65 73 73 20 73 68 6F 75 6C 64 |P address should
```

## Source
- C source: [`output/hexdump/hexdump.c`](https://github.com/Drew-Alleman/The_BOFfice/blob/main/output/hexdump/hexdump.c)
- Compiled BOF: `output/hexdump/hexdump.x64.o`

> If your beacon registered this BOF as `hexdump_bof` (collision with a bundled package), substitute that name in the examples.
