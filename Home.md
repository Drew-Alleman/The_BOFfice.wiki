# The_BOFfice Wiki

Per-BOF reference for the [The_BOFfice](https://github.com/Drew-Alleman/The_BOFfice) BOF pack. Each page lists arguments, behavior, a working example, and a link to the C source.

> **Naming heads-up.** Many of these collide with BOFs in Blight's bundled `AI` and `blight-bofs` packages, so on install Blight's collision resolver renames yours with a `_bof` suffix (e.g. `cp_bof`, `find_bof`, `touch_bof`). Substitute as needed; check `bof list --pkg the_boffice` to see what was registered.

| BOF | Pretty Name | Quick Description |
|-----|-------------|-------------------|
| [`cp`](cp) | Copy File | Copy a file from one path to another, with optional overwrite control. |
| [`find`](find) | Find Files | Recursively search a directory for files matching a glob pattern. |
| [`grep`](grep) | Grep | Search a file for lines containing a string, printing matches with line numbers. |
| [`head`](head) | Head | Print the first N lines of a file (text variant) or first N bytes as hex+ASCII (head_bytes). |
| [`hexdump`](hexdump) | Hex Dump | Read up to N bytes from a file and emit a hex+ASCII dump over Beacon. |
| [`less`](less) | Less (Line Range Reader) | Read and output a range of lines from a file on the target. |
| [`mv`](mv) | Move / Rename File | Move or rename a file from a source path to a destination path. |
| [`rm`](rm) | Remove File | Delete a single file, refusing if the path is a directory. |
| [`stat`](stat) | Stat | Reports file size, timestamps, and attributes for a given path. |
| [`touch`](touch) | Touch | Create a file if absent, or update its timestamps if it exists. |
| [`uptime`](uptime) | Uptime | Reports system uptime; optionally appends a CPU load sample. |
| [`wc`](wc) | Word Count | Count lines and bytes in a file on the target (files up to 10 MB). |
