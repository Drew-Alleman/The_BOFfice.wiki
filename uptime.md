# uptime - Uptime

Reads system uptime via `GetTickCount64` and formats it as days plus HH:MM:SS. When `show_load` is `1`, calls `GetSystemTimes` twice with a 200 ms `Sleep` between samples, computes the idle/total ratio over that window, and appends a CPU load percentage. When `show_load` is `0`, only the uptime string is printed.

## Arguments
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `show_load` | `i` | yes | When 0, prints uptime only; when 1, also samples CPU load over 200 ms and appends a load percentage. |

**Test invocation:** `uptime 0`

## Behavior
Reads system uptime via GetTickCount64 and formats it as days plus HH:MM:SS. When show_load is 1, calls GetSystemTimes twice with a 200 ms Sleep between samples, computes the idle/total ratio over that window, and appends a CPU load percentage to the output. When show_load is 0, only the uptime string is printed.

Examples:
  uptime 0
  uptime 1

## Example
```
[!] Blight -- e280e12a (0s) ~> utilities uptime 1
[+] BOF: 1,579 bytes, 1 arg(s) (uptime.x64.o)
[04/19/26 21:07:43] INFO     Queued remote job with JobID: 9e2c62d3

[+] Results for BOF Package Manager (Job 9e2c62d3) in 2.1s:
Uptime: 3 days, 03:18:32  Load: 0.0%

[!] Blight -- e280e12a (1s) ~> utilities uptime 0
[+] BOF: 1,579 bytes, 1 arg(s) (uptime.x64.o)
[04/19/26 21:07:48] INFO     Queued remote job with JobID: 1f0ef7b4

[+] Results for BOF Package Manager (Job 1f0ef7b4) in 1.9s:
Uptime: 3 days, 03:18:37
```

## Source
- C source: [`output/uptime/uptime.c`](https://github.com/Drew-Alleman/The_BOFfice/blob/main/output/uptime/uptime.c)
- Compiled BOF: `output/uptime/uptime.x64.o`

> If your beacon registered this BOF as `uptime_bof` (collision with a bundled package), substitute that name in the examples.
