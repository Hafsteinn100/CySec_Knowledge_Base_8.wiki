# L03 — Command Line

## Why use it? 
- **It composes** - Chain small tools with pipes to do work Small tools joined by pipes do work no
single program was written for.
- **It is complete** - A GUI shows the options in its menus;
the CLI shows all of them, scripting ones included.
- **It is repeatable** - A script runs the same way twice; clicks
have to be remembered.
- **It is where the work is** - Servers are headless, reached
over SSH, and all that is left when a GUI will not start.

### The CLI (Command Line Interface / Command line) is also stable, as the commands are mostly the same across macOS and Linux for example.

## Different CLI Ecosystems
#### The Unix family:
- **Bash:** POSIX sh plus extras (arrays, [[ ]]); the
default on most Linux
- **Zsh:** the same language with more to configure; the
default on macOS 

#### The Windows family: same idea, different pipe
- **PowerShell:** the administration shell; its pipe
carries .NET objects, not text
- **CMD:** legacy and unmaintained, not deprecated
- **WSL:** Bash / Zsh run in a Linux system inside
Windows

## Useful Navigation Comands:
### Navigation & file manipulation
| Action | Bash / Zsh |
|---|---|
| Print Directory | `pwd` |
| List Files | `ls` |
| List Hidden Files | `ls -a` |
| Change Dir | `cd` |
| Create File | `touch file` |
| Copy | `cp` |
| Move/Rename | `mv` |
| Delete | `rm` |
| Force Delete | `rm -rf` |
| Show the manual | `man <command>` |
| History | `history` |
| Reverse search in history | `CTRL+R` |

### Reading & searching
| Action | Bash / Zsh |
|---|---|
| Read content | `cat` |
| Pager | `less` |
| First N lines | `head -n 10` |
| Last N lines | `tail -n 10` |
| Live Log | `tail -f` |
| Search Text | `grep "txt"` |
| Find File by Name | `find . -name "X"` |
| Find File by Content | `grep -R "txt"` |

## Pipes (very important):
Pipes glue commands together in the Command line with a vertical bar symbol: "|". 
They run from left to right with stdout of left one becoming the stdin of the command to the right.

### Pipeline example: 
- **ls -l** list all files.
- **sort -nk5** sort by Size column.
- **tail -n3** take last 3.

`ls -l | sort -nk5 | tail -n3`

## Redirection and text tools
- `2>/dev/null` hide errors · `| tee log.txt` save and show · `>` overwrite · `>>` append
- `cut -d, -f1` columns (CSV) · `awk '{print $2}'` columns (messy spaces) · `sort | uniq -c` count (sort first) · `sed -E 's/a/b/g'` replace · `jq -r '.items[].name'` JSON
- `grep -E` extended regex · `grep -F` plain text, no regex

## Shell rules
- "double quotes" expand `$var`; 'single quotes' keep it literal
- `$?` = exit status (0 = ok) · `#!/bin/bash` shebang, `chmod +x`, run with `./s.sh`

## Dangers
| Danger | Fix |
|---|---|
| Unquoted `rm $f` splits into extra arguments | `rm -- "$f"` |
| `curl ... \| sudo bash` runs unread code | Download, verify, read first |
| `.` in `$PATH` → fake `ls` | Never add `.` to PATH |
| `chmod 777`, working as root | Least privilege, `sudo` |
| File named `-rf` + `rm *` | `rm -- *` or `rm ./*` |

## Connections
Permissions → [L04](L04-Operating-System-Security) · `nmap`/`ss` → [L07](L07-Network-Security) · least privilege → [L11](L11-Principles-of-Defense)

## Question (Further Studies)
**Why is `sudo` safer than logging in as root?** You're only root for one command, and each command is logged under your own name (audit trail).

## Sources
L03 slides, Stephan Schiffel, RU 2026 · [GNU Bash manual](https://www.gnu.org/software/bash/manual/) · [grep man page](https://man7.org/linux/man-pages/man1/grep.1.html)