# less - Less (Line Range Reader)

Show a specific chunk of a file without dumping the whole thing. You give it a file path, a starting line, and how many lines to show - it prints those lines back to you. Handy when you want lines 500-550. (Tries to simulate `less` without the interactive prompt.)

## Arguments
| Name | Type | Required | Description |
|------|------|----------|-------------|
| `path` | `z` | yes | Absolute path to the file to read on the target. |
| `start` | `i` | yes | Line number (1-based) at which output begins; must be 1 or greater. |
| `count` | `i` | yes | Number of lines to output starting from the start line; values below 1 default to 100, values above 1000 are clamped to 1000. |

**Test invocation:** `less <path> 0 0`

## Behavior
Opens a file on the target using CreateFileA, reads up to 2 MiB into memory, then outputs a slice of lines defined by a starting line number and a line count. The starting line must be 1 or greater. The line count is clamped to the range 1–1000; values of 0 or below default to 100.

Examples:
  less C:\Windows\System32\drivers\etc\hosts 1 50
  less C:\ProgramData\app\service.log 200 100

## Example
```
[!] Blight -- e280e12a (0s) ~>  utilities less C:\Users\drew\Desktop\blight-beta\blight-operator.py 500 51
[+] BOF: 2,310 bytes, 3 arg(s) (less.x64.o)
[04/19/26 12:34:44] INFO     Queued remote job with JobID: fc9bac55

[+] Results for BOF Package Manager (Job fc9bac55) in 1.9s:

    async def _check_exec_warning(self, agent_id: str, strategy) -> bool:
        """Check if we need to warn before executing. Returns True to proceed, False to abort."""
        state = self._get_exec_warnings(agent_id)

        # Determine execution type from the strategy.
        # Commands with powershell_command use CLR (helper) by default.
        # "raw" commands typed directly also use CLR.
        is_clr = hasattr(strategy, "powershell_command") and strategy.powershell_command

        if is_clr and not state["clr_warned"]:
            # Check if another operator already loaded CLR on this beacon
            await self._sync_clr_state(agent_id)
            if state["clr_warned"]:
                return True
.....
```

## Source
- C source: [`output/less/less.c`](https://github.com/Drew-Alleman/The_BOFfice/blob/main/output/less/less.c)
- Compiled BOF: `output/less/less.x64.o`

> If your beacon registered this BOF as `less_bof` (collision with a bundled package), substitute that name in the examples.
