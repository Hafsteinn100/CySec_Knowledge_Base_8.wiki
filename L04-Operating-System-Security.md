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

|---|---|---|
|**Logs**|High-level events|Logins, sudo,crashes|
|**Auditing**|Kernel-level system **call** tracking|"Process 402 tried open() on /etc/shadow, denied"|
|**FIM**|Hashes critical files, alarm on change| /bin/login replaced by a trojan|




