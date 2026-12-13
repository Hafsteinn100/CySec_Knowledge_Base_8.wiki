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




