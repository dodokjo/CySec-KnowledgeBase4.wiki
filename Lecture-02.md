# Lecture 2 - Virtualization
<!-- for example: Lecture 2: Virtualization-->

## Lecture Notes
<!-- overview of lecture, observations from the instructor, takeaways etc :)
your notes relevant to the lecture but not general enough to fit in any one chapter or topic, more freeform notes go here, avoid bloat in this section
example: lab discussion, comments made by the instructor-->

**What is Virtualization?**
<!-- example: Virtualization, topic definition would go here somewhere -->
Virtualization means using one physical computer to run multiple virtual machines or containers.

**Why use it?**
* Isolation: Contains crashes and security threats.
* Sandboxing: Tests unknown software safely.
* Multi-tenancy: Different users share hardware.
* Efficiency: Better resource usage and lower costs.
* Flexibility: Easier deployment and management.

### Two types of hypervisors <!-- optional -->

**Type 1 — Bare Metal**

Runs directly on the hardware, without an underlying operating system.

*Examples:* VMware ESXi, Microsoft Hyper-V.

**Type 2 — Hosted**

Runs as an application on top of an operating system.

*Examples:* VirtualBox, VMware Workstation.

### Definitions
Term | Meaning
| --- | --- |
Host| Physical computer running virtual environments
Guest / VM | Virtual computer running on the host
Hypervisor / VMM | Software that creates and manages VMs
Orchestrator | Automates container deployment, scaling and networking
Kubernetes | Example of an orchestrator


**Virtualization Methods**
Method | How it works| Main disadvantage |
| --- | --- | --- |
Full virtualization | Simulates hardware, guest OS unchanged | CPU/RAM overhead |
Hardware-assisted | Uses Intel VT-x or AMD-V | Depends on CPU support |
Paravirtualization | Guest knows it is virtualized and uses hypercalls | Requires modifications or drivers |
Containers | Share host kernel, isolate applications | Weaker isolation |
Emulation | Simulates a different hardware architecture | Very slow compared to native execution |

**VM vs Container**
Virtual Machine | Container |
| --- | --- |
Has its own guest OS/kernel | Shares host kernel |
More isolated | Less isolated |
Higher resource overhead | Lightweight |
Runs whole operating systems | Primarily isolates applications |
Managed by hypervisor | Example: Docker, Podman |


**Security Risks in Virtualization**

| Security risk | Description | Mitigation |
|---|---|---|
| VM / Container Escape | Software breaks out of its isolated environment. | Keep hypervisors and container runtimes updated. |
| Hypervisor Vulnerability | A weakness in the shared virtualization layer. | Patch and harden the hypervisor. |
| Resource Exhaustion | A guest consumes excessive shared resources. | Enforce CPU and memory limits. |
| Side-Channel Attack | Information leaks indirectly through shared hardware. | Apply CPU security updates and restrict hardware sharing where necessary. |
| Insecure Images | Images contain vulnerable or malicious software. | Use trusted sources and scan images. |
| Management Plane Attacks | Unauthorized access to virtualization administration interfaces. | Strong authentication and network segmentation. |


**Components of a Virtual Machine**

- **Disk image:** Contains the guest's partitions, filesystems and stored data.
- **Configuration:** Defines virtual CPUs, RAM and virtual devices.
- **Firmware state:** Stores information such as UEFI variables and boot order.
- **Memory state:** Contains saved RAM and device state when supported by the hypervisor.


**Disk Images**

| Format | Common platform |
|---|---|
| QCOW2 | QEMU / KVM |
| VDI | VirtualBox |
| VMDK | VMware |
| RAW | Raw disk representation |


**Snapshots**

- Disk snapshots preserve a previous disk state.
- Memory snapshots preserve RAM and device state.
- Rollback restores a previous state but does not repair existing vulnerabilities.
- A snapshot is not a replacement for an independent backup.


### Terminology Glossary
[View in the central Terminology Glossary](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Terminology-Glossary#lecture-02--virtualization)

| Term | Definition | Context / Example | Related Concepts | Source |
|---|---|---|---|---|
| Virtualization | Abstracting physical computing resources to create and run virtual computing environments. | Running multiple virtual machines on one physical computer. | Hypervisor, Virtual Machine | [Red Hat](https://www.redhat.com/en/topics/virtualization/what-is-virtualization) |
| Isolation | Separating computing environments to limit interference, failures and security threats between them. | A crash inside one VM does not normally affect another VM. | Virtualization, Sandboxing | Lecture 02 – Virtualization |
| Sandboxing | Running software in a restricted environment to reduce its potential impact on other systems. | Testing unknown software inside an isolated VM. | Isolation, Virtual Machine | Lecture 02 – Virtualization |
| Multi-tenancy | Allowing multiple users or organisations to share computing infrastructure while keeping their environments logically separated. | Different customers running separate VMs on a shared cloud server. | Isolation, Shared Resources | Lecture 02 – Virtualization |
| Host Machine / Host OS | The physical computer providing virtualization resources and the operating system, if any, installed directly on it. | A Windows computer running VirtualBox. | Hypervisor, Guest | [VirtualBox Manual](https://www.virtualbox.org/manual/) |
| Guest / Virtual Machine (VM) | A virtual computer with its own virtual hardware and operating system running on a host. | A Debian VM running on a Windows computer. | Host, Hypervisor | [VirtualBox Manual](https://www.virtualbox.org/manual/) |
| Hypervisor / Virtual Machine Monitor (VMM) | A software layer that creates, runs and manages virtual machines and mediates their access to physical hardware. | VirtualBox managing multiple virtual machines. | Host, Guest, Virtualization | [Red Hat](https://www.redhat.com/en/topics/virtualization/what-is-virtualization) |
| Type 1 Hypervisor (Bare-Metal) | A hypervisor that runs directly on physical hardware rather than on a conventional host operating system. | VMware ESXi or Microsoft Hyper-V. | Hypervisor, Isolation | Lecture 02 – Virtualization |
| Type 2 Hypervisor (Hosted) | A hypervisor that runs on top of a conventional host operating system. | VirtualBox or VMware Workstation. | Host OS, Hypervisor | [VirtualBox Manual](https://www.virtualbox.org/manual/) |
| Orchestration / Orchestrator | Automating the deployment, scaling, networking and management of containers across computing resources. | Kubernetes managing containers across multiple hosts. | Containers, Kubernetes | Lecture 02 – Virtualization |
| Full Virtualization | Providing virtual hardware that allows a guest operating system to run without modification. | Running an unmodified Linux operating system inside a VM. | Hypervisor, Hardware-Assisted Virtualization | Lecture 02 – Virtualization |
| Hardware-Assisted Virtualization | Using special CPU features to improve virtualization performance and reduce hypervisor overhead. | Intel VT-x and AMD-V. | CPU, Full Virtualization | [VirtualBox Manual](https://www.virtualbox.org/manual/) |
| Paravirtualization | A virtualization method in which the guest OS or its drivers are aware of virtualization and cooperate with the hypervisor. | A guest using virtualization-aware drivers. | Hypercall, Hypervisor | Lecture 02 – Virtualization |
| Hypercall | A special request made by a guest operating system to the hypervisor. | A virtualization-aware guest requesting a service directly from the hypervisor. | Paravirtualization, Hypervisor | Lecture 02 – Virtualization |
| Container / Containerization | A container is an isolated application environment that shares the host OS kernel. Containerization is the method used to create these environments. | Running an isolated application using Docker or Podman. | Shared Kernel, Orchestration | Lecture 02 – Virtualization |
| Emulation | Simulating a hardware platform and its instruction set, allowing software to run on different hardware architectures. | Running x86 software on an ARM computer through emulation. | CPU Architecture, Virtualization | Lecture 02 – Virtualization |
| VM / Container Escape | A security breach in which software breaks out of its isolated guest environment and gains unauthorised access outside it. | A container isolation failure exposing host resources. | Isolation, Hypervisor Vulnerability | Lecture 02 – Virtualization |
| Hypervisor Vulnerability | A security weakness in a hypervisor that may compromise the host or its virtual machines. | A hypervisor flaw affecting isolation between guests. | Vulnerability, VM Escape | Lecture 02 – Virtualization |
| Resource Exhaustion | Excessive consumption of computing resources that reduces or prevents their availability to other workloads. | One VM consuming too much shared memory. | Availability, Control Groups | Lecture 02 – Virtualization |
| Management Plane | The administrative interfaces and services used to configure, control and manage virtual infrastructure. | A management console used to administer virtual machines. | Hypervisor, Access Control | Lecture 02 – Virtualization |
| Insecure Images and Templates | Virtual machine or container images containing vulnerabilities, malicious components or insecure configurations. | Deploying a VM from an image containing compromised software. | Supply Chain Security, Image Management | Lecture 02 – Virtualization |
| Side-Channel Attack | An attack that obtains information indirectly by observing physical or operational characteristics of a system. | Information leakage through shared CPU resources. | Shared Hardware, Isolation, Confidentiality | Lecture 02 – Virtualization |
| Disk Image | A file representing the contents of a virtual disk, which may include partitions and filesystems. | A virtual disk containing a guest operating system and its files. | Virtual Machine, Disk Image Formats | [VirtualBox Storage Manual](https://www.virtualbox.org/manual/topics/storage.html) |
| Disk Image Formats | File formats used to represent virtual disks for different virtualization platforms. | QCOW2 for QEMU, VDI for VirtualBox and VMDK for VMware. | Disk Image, qemu-img | [QEMU Documentation](https://www.qemu.org/docs/master/tools/qemu-img.html); Lab 2 |
| Sparse File | A file that can represent a large logical size without allocating physical storage for all empty regions. | A mostly empty 20 GB virtual disk occupying only 2 GB of host storage. | Disk Image, Storage Allocation | [QEMU Documentation](https://www.qemu.org/docs/master/tools/qemu-img.html) |
| Snapshot | A saved point-in-time state of a virtual disk or virtual machine that allows an earlier state to be restored. A snapshot is not a substitute for an independent backup. | Restoring a VM to its state before a software update. | Rollback, Saved State, Backup | [VirtualBox Manual](https://www.virtualbox.org/manual/) |
| Swap Memory | Storage space used by an operating system to hold memory pages moved out of physical RAM. | Guest memory pages being stored inside its virtual disk, or host memory pages being stored in host swap. | RAM, Disk Image | Lecture 02 – Virtualization |
| Control Groups (cgroups) | A Linux kernel mechanism used to organise processes and control their resource usage. | Limiting a container's CPU and memory usage. | Containers, Resource Exhaustion | Lecture 02 – Virtualization |
| Memory Forensics / Memory Dump | Memory forensics is the examination of captured memory to investigate system activity. A memory dump is a captured copy of memory contents. | Examining an authorised VM memory image during a security investigation. | RAM, Digital Forensics | Lecture 02 – Virtualization; Lab 2 |
| SSH (Secure Shell) / SSH Key Pair | SSH is a protocol providing encrypted remote access. An SSH key pair consists of a public key and a corresponding private key used for authentication. | Securely accessing an authorised remote server using key-based authentication. | Public Key, Private Key, Authentication | Lecture 02 – Virtualization; Lab 2 |
| Public Key | The shareable part of a cryptographic key pair that, in SSH authentication, is used to verify signatures created with the corresponding private key. | Registering an SSH public key with an authorised server. | Private Key, SSH, Authentication | Lecture 02 – Virtualization; Lab 2 |
| Private Key | The secret part of a cryptographic key pair that must be protected from unauthorised access and must never be shared. | Keeping an SSH private key securely on a personal computer. | Public Key, SSH, Authentication | Lecture 02 – Virtualization; Lab 2 |
| Rollback | Returning a system to a previously saved state, undoing changes made after that state without necessarily repairing existing problems. | Restoring a VM to an earlier snapshot. | Snapshot, Recovery | [VirtualBox Manual](https://www.virtualbox.org/manual/) |
| Crash Consistency | A storage state comparable to the state following a sudden power failure, without guaranteeing application-level consistency. | Taking a disk snapshot of a running VM without first flushing pending writes. | Snapshot, Filesystem | Lecture 02 – Virtualization |
| Jump Host | An intermediate server used to provide controlled access to other systems or restricted networks. | Connecting through an authorised intermediate server to access a restricted environment. | SSH, Access Control, Network Segmentation | Lab 2 |


### Definitions
<!-- one or two liner definitions, if needed provide context!
example:
**Pipes: **
- A mechanism that connects the output of
one program to the input of another.
- Context: CLI functionality
use dash (-) (bullet point) for multiple lines of plain text-->

### Tools & Commands
<!-- provide the tool if needed for context -> command -> purpose
example: 
**QEMU:**
`qemu-img convert -O vdi input.qcow2 output.vdi`
- Context (if needed): like which operating system
- Purpose: Converting a qcow2 file ext. (VM image) to .vdi ext.
use dash (-) (bullet point) for multiple lines of plain text-->

### Additional research

**1. Compare Meltdown, Spectre, and Downfall. What do they exploit, what can they reveal, and how do they challenge isolation between VMs?**


**Exploit**

- Meltdown: out of order execution: load from kernel memory runs before the user/kernel permission check stops it.
- Spectre: *branch prediction*: the attacker trains the predictor so the victim speculatively runs code that touches secrets
- Downfall: AVX gather instruction speculatively leaks stale data from an internal vector register buffer shared on the core

**Who leaks**

- Meltdown: the attacker reads memory directly
- Spectre: the attacker tricks the victim into leaking its own memory
- Downfall: data left on the same physical core by other processes, the kernel or VMs

**What it can reveal**

- Meltdown: kernel memory, often all physical memory mapped by the kernel (passwords, keys)
- Spectre: any memory in the victim's address space: another process, the kernel, a browser tab, the hypervisor from a guest.
- Downfall: recently used data such as AES keys, across users, kernel, VMs.

**Affected**

- Meltdown: Intel, some ARM and IBM power
- Spectre: Nearly everything: Intel, AMD, ARM
- Downfall: intel 6-11th gen

**Mitigation**

- Meltdown: KPTI (kernel page table isolation): kernel is unmapped from user page tables. Fixed in newer CPU hardware. Costs performance on syscalls.
- Spectre: no single fix: site isolation, coarser timers, index masking.
- Downfall: intel microcode update (up to 50% slowdown on gather heavy code)

**Key idea**

- Meltdown: a bug: permission check happens too late, so it can be patched.
- Spectre: class of attacks built into speculation itself, new variants keep appearing.
- Downfall: MDS family (ZombieLoad/RIDL): leaking from internal buffers, not just cache.

**How they break isolation between VMs**:

1. Isolation assumes architecture is the boundary. These attacks go underneath it. Hypervisor EPT mappings are perfect, data leaks through shared silicon anyway.
2. Co residency in public cloud: your VM can be on a shared physical host, or even same core, as attacker's VM. 
3. Software can only mitigate, not fix:
    - Flush buffers and caches on VM entry/exit
    - Use core scheduling so different tenants never share cores.
    - Dedicated/single-tenant hosts
    - Microcode updates


**2. Can you trust a container image?**

**How could an image be compromised before it runs? What can provenance, signatures, version pinning, and scanning protect against and what might they miss?**

**Overview**

Image = mainfest + config + stacked filesystem layers, passing through a chain before it runs

Base image author --> dockerfile + dependencies --> pipeline (CI) --> registry --> pull --> run

Every link in the chain can be compromised.

**Vulnerabilities**

- Malicious public images. Poisoned upstream (base image or dependency). Compromised build pipeline. Registry or account takeover. Mutable tags. Insecure Transport. 

**Provenance**: Signed attestations of how/where/from what image was built

- **Protects against**: images of unknown origin
- **Misses**: Faithfully records malicious source, only as trustworthy as the build platform.

**Signatures**: Cryptographic proof of publisher and integrity.

- **Protects against**: tampering in the registry or in transit.
- **Misses**: stolen signing keys; legitimate signer signing bad or vuln image; signatures that are never checked.

**Version pinning**: Reference by digest (immutable):

- **Protects against**: silent tag re-pointing, unexpected upstream changes.
- **Misses**: Pinned image might already be bad. Pinning freezes vulns: no patches until you update.

**Scanning**: Check layers against vuln dbs and rules

- **Protects against**: known CVEs in OS/lang packages, leaked secrets, misconfigs.
- **Misses**: zero-days, novel or custom malware, backdoors with no CVE.

**Key points**

- Provenance: where dit it come from
- Signature: has it been changed, who vouches for it
- Pinning: same image as last time?
- Scanning: does it contain known problems?


**Cheatsheet extraction**

Transient execution: speculative work gets rolled back architecturally, but cache/buffer state stays, so secrets leak through timing (Flush+Reload).

Meltdown: out-of-order load ignores the kernel permission check; user reads kernel memory; mostly Intel; fix: KPTI.

Spectre: mistrained branch predictor makes the victim leak its own memory; nearly all CPUs; a class, not a bug; fixes: retpoline, IBRS/IBPB, lfence; guest→host shown.

Downfall (GDS): AVX gather leaks stale vector-buffer data on the same core; Intel Skylake–Ice Lake; steals keys across VMs/SGX; fix: microcode (slow) or disable AVX/SMT.

VM impact: hypervisor isolates architecture, not shared silicon (cache, predictors, SMT). Mitigations: disable SMT, core scheduling, flush on VM exit, dedicated hosts; all cost performance.

Image attack surface: malicious/typosquatted images, poisoned base/dependencies, compromised CI, registry takeover, mutable tags, baked-in secrets, runtime downloads.

Provenance = origin (misses malicious source). Signature = integrity + who (misses stolen key, signed-but-bad, unenforced). Digest pin = immutability (misses already-bad, freezes CVEs). Scan = known CVEs (misses zero-days, novel malware). Layer them, then add runtime hardening.


<!-- questions posed by the teacher, include the question itself and source where applicable -->

### Online Resources
