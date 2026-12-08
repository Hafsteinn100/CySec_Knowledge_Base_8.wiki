# Tools and Commands

## Shell & Text Processing

| Name | Purpose | Syntax / Example | OS | Documentation |
|---|---|---|---|---|
| `grep` | Find lines that match a pattern (`-r` recursive, `-h` no filenames, `-i` ignore case, `-v` invert, `-E` extended regex) | `grep -rhi "cron" /var/log \| grep "2025-12-09" \| sort` | Linux / macOS | [man page](https://man7.org/linux/man-pages/man1/grep.1.html) |
| `find` | Search for files by name, type, permissions, etc. | `find / -perm -4000 -type f 2>/dev/null` (SUID files) | Linux / macOS | [man page](https://man7.org/linux/man-pages/man1/find.1.html) |
| `awk` | Split lines into fields (`$1`, `$2`…) and print or filter them | `awk -F: '$3==0 {print $1}' /etc/passwd` (root accounts) | Linux / macOS | [GNU manual](https://www.gnu.org/software/gawk/manual/gawk.html) |
| `sort` + `uniq` | Sort lines, then remove or count duplicates (`uniq` needs sorted input) | `sort file \| uniq -c \| sort -nr` | Linux / macOS | [sort](https://man7.org/linux/man-pages/man1/sort.1.html) · [uniq](https://man7.org/linux/man-pages/man1/uniq.1.html) |
| `tail -f` | Follow a file live as new lines are added (Ctrl+C to stop) | `tail -f /var/log/auth.log \| grep root` (live, root logins only)| Linux / macOS | [man page](https://man7.org/linux/man-pages/man1/tail.1.html) |
| Pipes & redirection | `\|` sends output to the next command; `>` overwrite, `>>` append, `2>` errors, `2>&1` merge errors with output | `grep root /etc/passwd > out.txt` | Bash / PowerShell | [Bash manual](https://www.gnu.org/software/bash/manual/html_node/Redirections.html) |
| `Get-ChildItem` / `Select-Object` | List files as objects and pick the properties you want | `Get-ChildItem -Recurse \| Select-Object Name, Length` | Windows (PowerShell) | [Microsoft docs](https://learn.microsoft.com/powershell/module/microsoft.powershell.management/get-childitem) |




## Vulnerability Scanning & Assessment

| Name | Purpose | Syntax / Example | OS | Documentation |
|---|---|---|---|---|
| `nmap` | Find live hosts, open ports and running services/versions (`-sS` SYN scan, `-sV` versions, `-p-` all ports, `-A` OS + scripts) | `nmap -sV -p- <target>` | Linux / macOS / Windows | [Nmap reference guide](https://nmap.org/book/man.html) |
| `gobuster` | Brute-force hidden web directories and files (also DNS subdomains) using a wordlist | `gobuster dir -u http://<target> -w wordlist.txt` | Linux / macOS / Windows | [GitHub README](https://github.com/OJ/gobuster) |
| `nikto` | Scan a web server for known vulnerabilities, outdated software and misconfigurations | `nikto -h http://<target>` | Linux / macOS | [Nikto docs](https://github.com/sullo/nikto/wiki) |

## Network Reconnaissance & Analysis

| Name | Purpose | Syntax / Example | OS | Documentation |
|---|---|---|---|---|

## Hardening & Access Control

| Name | Purpose | Syntax / Example | OS | Documentation |
|---|---|---|---|---|

## Detection & Monitoring

| Name | Purpose | Syntax / Example | OS | Documentation |
|---|---|---|---|---|

## Privilege Escalation

| Name | Purpose | Syntax / Example | OS | Documentation |
|---|---|---|---|---|

## Web Exploitation

| Name | Purpose | Syntax / Example | OS | Documentation |
|---|---|---|---|---|

## Binary Exploitation

| Name | Purpose | Syntax / Example | OS | Documentation |
|---|---|---|---|---|

## Forensics & Incident Response

| Name | Purpose | Syntax / Example | OS | Documentation |
|---|---|---|---|---|
