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