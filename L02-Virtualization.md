# L02 — Virtualization

## Key concepts
- **Host** = the physical machine, **guest/VM** = an isolated computer running on it, **hypervisor** = the software that creates and runs VMs
- **Type 1** runs directly on the hardware , **Type 2** runs as an app on a host OS 
- Why: isolation, sandboxing (run unknown code and throw it away), multi-tenancy, lower cost

## Methods
| Method | How | Note |
|---|---|---|
| Full | Hypervisor fakes the hardware, guest unmodified | Overhead |
| Hardware-assisted | CPU support| Modern default |
| Paravirtualization | Guest modified, talks to the hypervisor | Replaced by HW-assisted |
| Containers | Shared host kernel, isolated processes | Fast, least isolated |
| Emulation | Simulates another CPU | Slow, not built for security |

**Isolation, best to worst:** separate machines > Type 1 > Type 2 > containers

## Risks and mitigations
- **Escape:** guest takes over the host. **Hypervisor bug:** hits every guest. **Kernel bug:** hits every container.
- **Side channels:** shared CPU caches leak data between tenants by timing, no crash and no log
- **Untrusted images** and an exposed management console
- Fix: patch everything, least privilege, protect and segment the management network, trusted images, monitoring

## Images and snapshots
- **Disk image** = the whole virtual disk as one file, including its own kernel (qcow2, vmdk, vdi), converted with `qemu-img`
- **Container image** = app + libraries, no kernel, built in layers
- **Snapshot** = rollback point, not a backup

## Connections
- [L04](L04-Operating-System-Security): kernel vs user space explains why containers share risk
- [L11](L11-Principles-of-Defense): Meltdown breaks complete mediation and least common mechanism
