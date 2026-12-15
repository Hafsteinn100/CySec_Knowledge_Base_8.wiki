# Tools and Commands



## Shell & Text Processing

| Name | Purpose | Syntax / Example | OS | Documentation |
|---|---|---|---|---|
| `grep` | Find lines that match a pattern (`-r` recursive, `-h` no filenames, `-i` ignore case, `-v` invert, `-E` extended regex) | `grep -rhi "cron" /var/log \| grep "2025-12-09" \| sort` | Linux / macOS | [man page](https://man7.org/linux/man-pages/man1/grep.1.html) |
| `find` | Search for files by name, type, permissions, etc. | `find / -perm -4000 -type f 2>/dev/null` (SUID files) | Linux / macOS | [man page](https://man7.org/linux/man-pages/man1/find.1.html) |
| `awk` | Split lines into fields (`$1`, `$2` and so on) and print or filter them | `awk -F: '$3==0 {print $1}' /etc/passwd` (root accounts) | Linux / macOS | [GNU manual](https://www.gnu.org/software/gawk/manual/gawk.html) |
| `sort` + `uniq` | Sort lines, then remove or count duplicates (`uniq` needs sorted input) | `sort file \| uniq -c \| sort -nr` | Linux / macOS | [sort](https://man7.org/linux/man-pages/man1/sort.1.html), [uniq](https://man7.org/linux/man-pages/man1/uniq.1.html) |
| `tail -f` | Follow a file live as new lines are added (Ctrl+C to stop) | `tail -f /var/log/auth.log \| grep root` (live, only lines mentioning root) | Linux / macOS | [man page](https://man7.org/linux/man-pages/man1/tail.1.html) |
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
| `ping` | Check whether a host is reachable and measure round-trip time, using ICMP echo (`-c N` sends N packets on Linux/macOS; Windows uses `-n N`) | `ping -c 4 <target>` | Linux / macOS / Windows | [man page](https://man7.org/linux/man-pages/man8/ping.8.html) |
| `ssh -L` | Local port forwarding: tunnel a port on your machine through an SSH server to a host you can't reach directly (e.g. through a jump host) | `ssh -L 8080:<internal-host>:80 user@<jumphost>`, then open `localhost:8080` | Linux / macOS / Windows | [man page](https://man7.org/linux/man-pages/man1/ssh.1.html) |
| `tcpdump` / Wireshark | Capture and inspect network packets. `tcpdump` works on the command line and saves `.pcap` files; Wireshark is the GUI for opening and filtering them | `sudo tcpdump -i eth0 port 80 -w cap.pcap`, then open it in Wireshark and filter `http` | tcpdump: Linux / macOS, Wireshark: all three | [tcpdump](https://www.tcpdump.org/manpages/tcpdump.1.html), [Wireshark](https://www.wireshark.org/docs/wsug_html_chunked/) |


## Hardening & Access Control

| Name | Purpose | Syntax / Example | OS | Documentation |
|---|---|---|---|---|
| `chmod` | Change file permissions: r=4, w=2, x=1 for owner, group and others. `+x` makes a file executable. `777` gives everyone read/write/execute, so any user can change the file. If root runs it (cron, a script), that is privilege escalation | `chmod +x script.sh`, `chmod 750 file` (owner rwx, group r-x, others none) | Linux / macOS | [man page](https://man7.org/linux/man-pages/man1/chmod.1.html) |
| `ls -l` | Show permissions, owner and group. In `-rwsr-xr-x 1 root root` the first `-` means regular file, then owner `rws`, group `r-x`, others `r-x`. The `s` is SUID: the file runs as its owner (root), not as you. If it can be abused, that is privilege escalation | `ls -l /usr/bin/passwd`, find SUID files with `find / -perm -4000 2>/dev/null` | Linux / macOS | [man page](https://man7.org/linux/man-pages/man1/ls.1.html) |
| `apt update && apt upgrade` | `update` refreshes the list of available packages and installs nothing. `upgrade` installs the newer versions. `&&` runs the second command only if the first succeeds. Patching closes known vulnerabilities (CVEs) before they get exploited | `sudo apt update && sudo apt upgrade` | Debian / Ubuntu (Linux) | [man page](https://manpages.debian.org/apt) |

## Detection & Monitoring

| Name | Purpose | Syntax / Example | OS | Documentation |
|---|---|---|---|---|
| `top` | Live view of running processes and how much CPU and memory each uses. Good for spotting a process eating the CPU (e.g. a crypto-miner). Keys: `P` sort by CPU, `M` sort by memory, `k` kill, `q` quit | `top`, then press `P` (macOS: `top -o cpu`) | Linux / macOS | [man page](https://man7.org/linux/man-pages/man1/top.1.html) |
| `journalctl` | Read the systemd journal (logs from services and the kernel). `-u` = one service, `-f` = follow live, `--since` = time filter. On Debian/Ubuntu the same SSH/sudo events also go to `/var/log/auth.log`; on systems without rsyslog, the journal is the only copy | `journalctl -u ssh -f`, `journalctl --since "1 hour ago"` | Linux (systemd) | [man page](https://man7.org/linux/man-pages/man1/journalctl.1.html) |
| AIDE | File integrity monitoring. `--init` builds a baseline database of file attributes (hashes, permissions, owner/group). `--check` compares the current files with that baseline. Detects tampering such as replaced binaries, backdoors or changed configs. **Detective** control: it reports changes, it doesn't stop them | `sudo aide --init`, then `sudo aide --check` | Linux | [AIDE manual](https://aide.github.io/doc/) |

## Privilege Escalation

| Name | Purpose | Syntax / Example | OS | Documentation |
|---|---|---|---|---|
| `sudo -l` | List which commands your user may run with `sudo`. Look for `NOPASSWD` and for binaries that can spawn a shell (check GTFOBins) | `sudo -l` shows `(root) NOPASSWD: /usr/bin/find`, then `sudo find . -exec /bin/sh \; -quit` | Linux / macOS | [man page](https://man7.org/linux/man-pages/man8/sudo.8.html) |
| `find / -perm -4000` | Find SUID files (they run as their owner, often root). `-4000` = SUID bit set, `-2000` = SGID. Compare unusual results with GTFOBins | `find / -perm -4000 -type f 2>/dev/null` | Linux | [man page](https://man7.org/linux/man-pages/man1/find.1.html), [GTFOBins](https://gtfobins.github.io/) |
| `crontab` / `/etc/crontab` | Scheduled jobs. Format: `min hour day month weekday [user] command` (the user field is only in `/etc/crontab` and `/etc/cron.d/` files, not in a user's own crontab). Privesc happens when a root job runs a script you can write to, uses a relative path (PATH hijack), or uses a wildcard (wildcard injection) | `crontab -l` (your jobs), `cat /etc/crontab`, `*/5 * * * * root /opt/backup.sh` | Linux | [crontab(5)](https://man7.org/linux/man-pages/man5/crontab.5.html) |

## Web Exploitation

| Name | Purpose | Syntax / Example | OS | Documentation |
|---|---|---|---|---|
| `curl` | Send HTTP requests from the command line and see the raw response. `-i` show headers, `-X` method, `-d` POST data, `-H` header, `-b` cookie. `curl ... \| bash` runs a remote script unchecked, which is a vulnerability (L03) | `curl -i http://<target>/login -d "user=admin&pass=test"` | Linux / macOS / Windows | [man page](https://curl.se/docs/manpage.html) |
| Browser DevTools (F12) | Inspect and edit the page (HTML, hidden fields), run JavaScript in the Console, and view requests, headers and cookies in the Network tab | Console: `document.cookie` (HttpOnly cookies don't show) | All (Chrome, Firefox, Edge) | [Chrome DevTools](https://developer.chrome.com/docs/devtools), [Firefox DevTools](https://firefox-source-docs.mozilla.org/devtools-user/) |

## Binary Exploitation

| Name | Purpose | Syntax / Example | OS | Documentation |
|---|---|---|---|---|
| `gdb` / pwntools | `gdb` debugs a binary: set breakpoints, step, inspect registers (RIP, RSP) and the stack, e.g. to find the overflow offset. pwntools is a Python library for writing the exploit: it sends the payload and packs addresses. `checksec` shows which protections are on (NX, canary, PIE) | `gdb ./vuln`, then `break main`, `run`, `info registers`. In Python: `p = process('./vuln')`, `p.sendline(b'A'*72 + p64(win_addr))` | Linux | [GDB docs](https://sourceware.org/gdb/documentation/), [pwntools](https://docs.pwntools.com/) |

## OSINT

| Name | Purpose | Syntax / Example | OS | Documentation |
|---|---|---|---|---|
| `whois` | Look up who registered a domain or IP range: registrar, creation/expiry dates, name servers, sometimes contact details (often hidden for privacy/GDPR) | `whois example.com` | Linux / macOS | [man page](https://man7.org/linux/man-pages/man1/whois.1.html) |
| `dig` | Query DNS records: `A` (IPv4), `MX` (mail), `NS` (name servers), `TXT` (e.g. SPF, verification tokens). `+short` gives just the answer, `-x` does a reverse lookup | `dig example.com MX +short`, `dig -x 8.8.8.8` | Linux / macOS | [BIND docs](https://bind9.readthedocs.io/en/latest/manpages.html#dig-dns-lookup-utility) |
| crt.sh | Search Certificate Transparency logs for every TLS certificate issued for a domain. Reveals subdomains (e.g. `dev.`, `vpn.`) without ever touching the target, so it's passive recon | Search `%.example.com` on the site | Web | [crt.sh](https://crt.sh/) |



## Forensics & File Analysis

| Name | Purpose | Syntax / Example | OS | Documentation |
|---|---|---|---|---|
| `strings` | Print readable text inside a binary or memory dump | `strings mem.dump \| grep -i flag` | Linux / macOS | [man page](https://man7.org/linux/man-pages/man1/strings.1.html) |
| `file` | Identify a file's real type from its content | `file suspicious.bin` | Linux / macOS | [man page](https://man7.org/linux/man-pages/man1/file.1.html) |
| `exiftool` | Read metadata (GPS, author, camera, software) in images and documents | `exiftool photo.jpg` | Linux / macOS / Windows | [ExifTool](https://exiftool.org/) |
| `volatility` | Analyse a RAM image (processes, connections, secrets) | `vol -f mem.raw windows.pslist` | Linux / macOS / Windows | [Volatility 3 docs](https://volatility3.readthedocs.io/) |
| `dmesg` | Show kernel messages (devices, drivers, USB plugged in) | `dmesg \| tail` | Linux | [man page](https://man7.org/linux/man-pages/man1/dmesg.1.html) |
| `auditctl` / `ausearch` | Create audit rules and search the records they produce | `auditctl -w /etc/shadow -p wa -k pw` then `ausearch -k pw` | Linux | [man page](https://man7.org/linux/man-pages/man8/auditctl.8.html) |
| `Get-WinEvent` | Read Windows event logs | `Get-WinEvent -LogName Security -MaxEvents 20` | Windows (PowerShell) | [Microsoft docs](https://learn.microsoft.com/powershell/module/microsoft.powershell.diagnostics/get-winevent) |
| `qemu-img` | Convert or inspect virtual disk images | `qemu-img convert -f vmdk -O qcow2 a.vmdk a.qcow2` | Linux / macOS / Windows | [QEMU docs](https://www.qemu.org/docs/master/tools/qemu-img.html) |

## Networking & Remote Access (extra)

| Name | Purpose | Syntax / Example | OS | Documentation |
|---|---|---|---|---|
| `smbclient` | List and access SMB (Windows) shares | `smbclient -L //10.0.0.5 -N` | Linux / macOS | [Samba docs](https://www.samba.org/samba/docs/current/man-html/smbclient.1.html) |
| `nc` (netcat) | Open a raw TCP/UDP connection, test a port | `nc -v <target> <port>` | Linux / macOS | [man page](https://man7.org/linux/man-pages/man1/ncat.1.html) |
| `scp` | Copy files over SSH | `scp file.txt user@host:/tmp/` | Linux / macOS / Windows | [OpenBSD man page](https://man.openbsd.org/scp) |
| `ssh -L` | Local port forwarding through a jump host | `ssh -L 8000:<target>:<port> user@jump -N` | Linux / macOS / Windows | [OpenBSD man page](https://man.openbsd.org/ssh) |
| `ip neigh` / `ss` | Show the ARP table / listening ports | `ip neigh` · `ss -tunlp` | Linux | [ip-neighbour](https://man7.org/linux/man-pages/man8/ip-neighbour.8.html), [ss](https://man7.org/linux/man-pages/man8/ss.8.html) |

## Text & Binary Utilities (extra)

| Name | Purpose | Syntax / Example | OS | Documentation |
|---|---|---|---|---|
| `tr` | Translate or delete single characters | `tr 'a-z' 'A-Z' < f.txt` | Linux / macOS | [man page](https://man7.org/linux/man-pages/man1/tr.1.html) |
| `xargs` | Turn input lines into arguments for a command | `find . -name '*.tmp' \| xargs rm` | Linux / macOS | [man page](https://man7.org/linux/man-pages/man1/xargs.1.html) |
| `objdump -d` | Disassemble a binary (find function addresses) | `objdump -d ./program \| grep reachMe` | Linux | [man page](https://man7.org/linux/man-pages/man1/objdump.1.html) |
| `ROPgadget` | Find ROP gadgets such as `pop rdi; ret` | `ROPgadget --binary ./program \| grep "pop rdi"` | Linux / macOS | [GitHub](https://github.com/JonathanSalwan/ROPgadget) |

