# L03 — Command Line

## Why use it? 
- **It composes** - Small tools joined by pipes do work no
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
| **Navigation & file manipulation** | **Reading & searching** |
| Action | Bash / Zsh | Action | Bash / Zsh |
|---|---|---|---|
| Print Directory | `pwd` | Read content | `cat` |
| List Files | `ls` | Pager | `less` |
| List Hidden Files | `ls -a` | First N lines | `head -n 10` |
| Change Dir | `cd` | Last N lines | `tail -n 10` |
| Create File | `touch file` | Live Log | `tail -f` |
| Copy | `cp` | Search Text | `grep "txt"` |
| Move/Rename | `mv` | Find File by Name | `find . -name "X"` |
| Delete | `rm` | Find File by Content | `grep -R "txt"` |
| Force Delete | `rm -rf` | | |
| Show the manual | `man <command>` | | |
| History | `history` | | |
| Reverse search in history | `CTRL+R` | | |