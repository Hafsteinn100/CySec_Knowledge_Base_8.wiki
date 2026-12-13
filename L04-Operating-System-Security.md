# L04 — Operating System Security

## 1. What is an OS ?

An event driven Programm that manages the hardware state. It sits between applications and hardware.

||Kernel|User space|
|---|---|---|
|What|Core of the Os|Where apps run|
|Mode|**Kernel mode** (privileged) |User mode (restricted)|
|Acess|Direct acess to hardware and memory|Must ask the kernel|


* Abstraction: hardware is messy, so the OS offers clean APIs, the system calls( printf(), fopen() switch to kernel mode, do the work, return)
* Arbitration : shares CPU,RAM and I/O through time + space multiplexing, with **isolation** so one process cant crash another


## 2.Key functions 

* Program = code on disk · Process = program running in RAM
* Context switch: save registers to the PCB (Process Control Block), load the next process, which gives the illusion of parallelism
* Virtual memory: every process thinks it owns all memory. The MMU maps the virtual to physical addresses, so processes cant touch each others memory of the kernels
* Segfault: access to an address with no mapping
* I/O : request -> process sleeps -> hardware interrupt -> ISR runs -> process back to Ready (no busy-waiting)
* File system: turns disk blocks into files/paths, manages metadata, uses **journaling** to stay consistent after power loss


**Ring 0: Kernel mode**                       **Ring3: User mode**

All instructions, memory maps, interrupts     Restricted, no direct hardware




## 3.Linux/ macOS / Windows

* **Unix:**"everything is a file" (accessed through file descriptors)
* **Linux** = the kernel (1991), **monolithic**:drivers run in kernel space, so a bad driver = a kernel exploit
* **macOS** = Darwin , **XNU** Kernel (Mach + BSD)

||Unix|Windows|
|---|---|---|
|Config|Text files (/etc/)|**Registry** (central database)|
|Resources|Files|Objects through **handles**|



## 4. OS security

* TCB (Trusted Computing Base): all mechanism that enforce security
* The OS is the gatekeeper between subjects (users, processes) and **objects** (files, hardware): **authentication** (who are you?) + **authorisation** (are you allowed ?)

* Complete mediation: check every access, every time
* Passwords are stored as **hashes**, never plain text

| **DAC (Discretionary)** | **MAC (Mandatory)** |
|---|---|
| The **owner** decides (`chmod`) | The **system policy** decides, users can't override |
| Malware running as you can change your files | SELinux, iOS/Android: a web server can't read `/home` even as root |

**Least privilege**: give a process only the rights it needs, to limit the **"blast radius"**.


## 5.Logs, auditing, FIM
|Type|What it records|Example|
|---|---|---|
|**Logs**|High-level events|Logins, sudo,crashes|
|**Auditing**|Kernel-level system **call** tracking|"Process 402 tried open() on /etc/shadow, denied"|
|**FIM**|Hashes critical files, alarm on change| /bin/login replaced by a trojan|

* Logs are **not tamper-proof** (root can edit them), so ship them to another host
* **Linux audit**: /var/log/, journalctl -u ssh -p err (-b boot, -f live, -k kernel)
* **Windows**: auditpol - **macOS**:BSM (auditreduce , praudit)

## 6.Attacks

* **Buffer overflow**: C/C++ has no bounds checking, so the attacker overwrites the return address and jumps to shell code
     * Defense: **ASLR** (random adresses) + **DEP/NX** (non-executable stack)
* **TOCTOU**: OS checks temp.txt -> attacker swaps it for a **symlink to /etc/shadow** -> OS writes to the password file
* **Command injection**: rm $filename with input file.txt; rm -rf /
* **Privilege escalation** (to root): a **grant thats too broad** ( no bug needed) or a **buggy program**. Thirty party **drivers** are the weak link
*  **Rootkit**: hides itself (filters ls/ps output) and keeps access
* **Zero-day** : unknown to the vendor, so rely on **defense in depth**

## 7.Permissions 
|Linux **(POSIX)**|**Windows**(**ACL**)|
|---|---|
|user/group/others - r=4 w=2 x=1 | ACLs only, per user/group|
|755 = rwxr-xr-x|**Inheritance** from parent folders|



- **SUID**: runs with the **file owner's** rights. `passwd` uses it to write `/etc/shadow`
    - Shows as `-rwsr-xr-x`, set with `chmod u+s`
    - A bug in an SUID root binary = **root shell**. Attackers search with `find / -perm -4000`
- **`sudo -l`**: `(root) NOPASSWD: /usr/bin/find` looks harmless, but
    - `sudo find . -exec /bin/sh \; -quit` gives a **root shell** (same with `vim :!sh`, `less !sh`, see **GTFOBins**)
    - The rule names a **program**, not what you may do with it


## 8.Commands

Action | Linux | Windows
-- | -- | --
Run as admin | sudo | Start-Process -Verb RunAs
Permissions | chmod, ls -l | icacls, Get-Acl
Owner | chown | takeown
Processes | ps aux, top, kill -9 PID | Get-Process, Stop-Process
Services | systemctl start svc | Start-Service

## 9. Further studies

- **`NOPASSWD: find` for reading logs**: gives a root shell. Instead add students to the **`adm`** group or give read access with `setfacl`, so no sudo is needed
- **Safer SUID**: fewer SUID binaries, **`nosuid`** mounts, Linux **capabilities**, SELinux/AppArmor
- **DMA / Thunderspy**: Thunderbolt devices read RAM directly, bypassing the kernel, so permissions and encryption don't help (keys are in RAM). Fix: **IOMMU** / Kernel DMA Protection, shut down instead of sleep

## More key concepts
- **Stack canary:** a secret value before the return address; if it's overwritten, the program stops (with ASLR and NX, this is defence in depth)
- **auditctl:** `sudo auditctl -w /etc/shadow -p wa -k pw` logs writes to a file, and `ausearch -k pw` finds them
- **cron:** `30 3 * * * root /path/x.sh` runs at 03:30 every day as root. A root job running a world-writable script is a privilege escalation path

## Connections
- Shell and chmod: [L03](L03-Command-Line)
- Buffer overflow in practice: [L10](L10-Binary-Exploitation)
- Least privilege: [L11](L11-Principles-of-Defense)

## Sources
- L04 slides, Stephan Schiffel, RU 2026
- [GTFOBins](https://gtfobins.github.io/)
- [auditctl man page](https://man7.org/linux/man-pages/man8/auditctl.8.html)