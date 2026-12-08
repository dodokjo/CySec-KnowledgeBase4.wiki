# Lecture 2 - Virtualization
<!-- for example: Lecture 2: Virtualization-->

## Lecture Notes
<!-- overview of lecture, observations from the instructor, takeaways etc :)
your notes relevant to the lecture but not general enough to fit in any one chapter or topic, more freeform notes go here, avoid bloat in this section
example: lab discussion, comments made by the instructor-->

## What is Virtualization?
<!-- example: Virtualization, topic definition would go here somewhere -->
Virtualization means using one physical computer to run multiple virtual machines or containers.

### Why use it
* Isolation: Contains crashes and security threats.
* Sandboxing: Tests unknown software safely.
* Multi-tenancy: Different users share hardware.
* Efficiency: Better resource usage and lower costs.
* Flexibility: Easier deployment and management.

#### Two types of hypervisors <!-- optional -->

**Type 1 — Bare Metal**

Runs directly on the hardware, without an underlying operating system.

*Examples:* VMware ESXi, Microsoft Hyper-V.

**Type 2 — Hosted**

Runs as an application on top of an operating system.

*Examples:* VirtualBox, VMware Workstation.

## Definitions
Term | Meaning
| --- | --- |
Host| Physical computer running virtual environments
Guest / VM | Virtual computer running on the host
Hypervisor / VMM | Software that creates and manages VMs
Orchestrator | Automates container deployment, scaling and networking
Kubernetes | Example of an orchestrator


## Virtualization Methods
Method | How it works| Main disadvantage |
| --- | --- | --- |
Full virtualization | Simulates hardware, guest OS unchanged | CPU/RAM overhead |
Hardware-assisted | Uses Intel VT-x or AMD-V | Depends on CPU support |
Paravirtualization | Guest knows it is virtualized and uses hypercalls | Requires modifications or drivers |
Containers | Share host kernel, isolate applications | Weaker isolation |
Emulation | Simulates a different hardware architecture | Very slow compared to native execution |

### VM vs Container
Virtual Machine | Container |
| --- | --- |
Has its own guest OS/kernel | Shares host kernel |
More isolated | Less isolated |
Higher resource overhead | Lightweight |
Runs whole operating systems | Primarily isolates applications |
Managed by hypervisor | Example: Docker, Podman |

## Chapter
<!-- example: Virtualization, topic definition would go here somewhere -->


### Topic <!-- optional -->
<!-- for layered topics with many definitions :)
example: why virtualize? (see lecture 2 slides)
example2: Virtualization methods, hypervisors, issues concerning security  
add as many as you feel is necessary :)-->

#### Subtopic <!-- optional -->
<!-- if directly relevant to a specific topic but doesn't warrant its own subchapter 
add as many as you feel is necessary :)-->

## Terminology Glossary

## Lecture 02 – Virtualization

| Term | Definition | Context / Example | Related Concepts | Source |
|---|---|---|---|---|
| Virtualization | Abstracting physical computing resources to create virtual computing environments. | Running multiple virtual machines on one physical computer. | Hypervisor, VM | [Red Hat](https://www.redhat.com/en/topics/virtualization/what-is-virtualization) |
| Isolation | Separating computing environments to restrict interference and unauthorised access between them. | A crash inside one VM does not normally affect another VM. | Sandboxing, VM Escape | [NIST SP 800-125](https://csrc.nist.gov/pubs/sp/800/125/final) |
| Sandboxing | Running software in a restricted environment to reduce potential harm to other systems. | Testing an unknown application inside an isolated VM. | Isolation, Malware | [NIST](https://csrc.nist.gov/glossary/term/sandbox) |
| Multi-tenancy | Allowing multiple independent users or organisations to share computing infrastructure while maintaining logical separation. | Different cloud customers running VMs on the same physical server. | Isolation, Virtualization | [NIST SP 800-145](https://csrc.nist.gov/pubs/sp/800/145/final) |
| Host Machine / OS | The physical computer providing virtualization resources and its operating system, if present. | A Windows computer running VirtualBox. | Guest, Hypervisor | [VirtualBox Manual](https://www.virtualbox.org/manual/) |
| Guest / Virtual Machine (VM) | A virtual computer with its own virtual hardware and operating system. | Running a Debian VM on a Windows computer. | Host, Hypervisor | [VirtualBox Manual](https://www.virtualbox.org/manual/) |
| Hypervisor / VMM | A software layer that creates, runs and manages virtual machines and their access to hardware. | VirtualBox managing several VMs. | Host, Guest, Virtualization | [Red Hat](https://www.redhat.com/en/topics/virtualization/what-is-virtualization) |
| Type 1 Hypervisor | A hypervisor that runs directly on physical hardware. | VMware ESXi or Microsoft Hyper-V. | Bare-Metal, Hypervisor | [Red Hat](https://www.redhat.com/en/topics/virtualization/what-is-virtualization) |
| Type 2 Hypervisor | A hypervisor that runs on top of a conventional host operating system. | VirtualBox or VMware Workstation. | Hosted Hypervisor, Host OS | [VirtualBox Manual](https://www.virtualbox.org/manual/) |
| Orchestrator | A system that automates the deployment, scaling, networking and management of containers. | Automatically restarting failed containers. | Kubernetes, Containerization | [Kubernetes Documentation](https://kubernetes.io/docs/concepts/overview/) |
| Kubernetes | An open-source platform for managing and orchestrating containerised applications. | Managing containers across multiple servers. | Orchestration, Containers | [Kubernetes Documentation](https://kubernetes.io/docs/concepts/overview/) |
| Full Virtualization | Providing virtual hardware that allows a guest operating system to run without modification. | Running an unmodified Linux operating system inside a VM. | Hypervisor, Hardware-Assisted Virtualization | [NIST SP 800-125](https://csrc.nist.gov/pubs/sp/800/125/final) |
| Hardware-Assisted Virtualization | Using CPU virtualization features to improve the efficiency of virtual machines. | Intel VT-x or AMD-V. | CPU, Full Virtualization | [VirtualBox Manual](https://www.virtualbox.org/manual/) |
| Paravirtualization | A virtualization method in which the guest OS or its drivers cooperate with the hypervisor. | A guest using special virtualization-aware drivers. | Hypervisor, Hypercall | [VirtualBox Manual](https://www.virtualbox.org/manual/) |
| Hypercall | A request made by a guest operating system to the hypervisor for a service or operation. | A guest requesting an operation through a hypervisor interface. | Paravirtualization, Hypervisor | [Xen Documentation](https://xenbits.xen.org/docs/latest/) |
| Containerization | OS-level virtualization that isolates applications while sharing an operating system kernel. | Running separate applications using Docker or Podman. | Container, Shared Kernel | [NIST SP 800-190](https://csrc.nist.gov/pubs/sp/800/190/final) |
| Emulation | Simulating another hardware platform or instruction set in software. | Running x86 software on an ARM computer using QEMU emulation. | CPU Architecture, Virtualization | [QEMU Documentation](https://www.qemu.org/docs/master/) |
| VM / Container Escape | Breaking out of an isolated virtual environment to access the underlying host. | The public runc vulnerability CVE-2024-21626. | Isolation, Hypervisor Vulnerabilities | [NVD](https://nvd.nist.gov/vuln/detail/CVE-2024-21626) |
| Hypervisor Vulnerability | A security weakness in a hypervisor that may compromise the host or its guests. | A hypervisor flaw allowing unauthorised access to another VM's memory. | VM Escape, Vulnerability | [NIST SP 800-125](https://csrc.nist.gov/pubs/sp/800/125/final) |
| Resource Exhaustion | Excessive consumption of computing resources that reduces availability for other workloads. | One VM consuming most of the available host memory. | Availability, DoS, Cgroups | [MITRE CWE-400](https://cwe.mitre.org/data/definitions/400.html) |
| Management Plane | The administrative interfaces and services used to configure and control virtual infrastructure. | A management console controlling multiple VMs. | Hypervisor, Access Control | [NIST SP 800-125](https://csrc.nist.gov/pubs/sp/800/125/final) |
| Side-Channel Attack | Obtaining information indirectly by observing characteristics such as timing or shared hardware behaviour. | Inferring another workload's activity through shared CPU resources. | Confidentiality, Shared Hardware | [MITRE CWE-1300](https://cwe.mitre.org/data/definitions/1300.html) |
| Disk Image | A file representing the contents of a virtual or physical storage device. | A virtual disk containing a Linux installation. | QCOW2, VDI, VMDK | [VirtualBox Storage Manual](https://www.virtualbox.org/manual/topics/storage.html) |
| Virtual Disk Formats | File formats used to represent virtual storage devices. | QCOW2 for QEMU, VDI for VirtualBox and VMDK for VMware. | Disk Image, Image Conversion | [QEMU qemu-img Documentation](https://www.qemu.org/docs/master/tools/qemu-img.html) |
| Snapshot | A saved point-in-time state of a virtual disk or virtual machine that allows rollback. | Restoring a VM to its state before a software installation. | Rollback, Saved State | [VirtualBox Manual](https://www.virtualbox.org/manual/) |
| Memory Dump | A file containing captured contents of a system's memory. | Capturing the RAM of a running VM for analysis. | RAM, Memory Forensics | [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) |
| Memory Forensics | The acquisition and analysis of computer memory to investigate system activity and recover evidence. | Examining captured VM memory for information not stored on disk. | Memory Dump, Digital Forensics | [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) |
| Control Groups (Cgroups) | A Linux kernel mechanism for organising processes and controlling their resource usage. | Limiting a container's CPU and memory usage. | Containers, Resource Exhaustion | [Linux Kernel Documentation](https://docs.kernel.org/admin-guide/cgroup-v2.html) |
| SSH (Secure Shell) | A protocol that provides secure remote access over an encrypted connection. | Connecting securely to a remote Linux server. | Encryption, Remote Access | [OpenSSH](https://www.openssh.com/) |
| SSH Key Pair | A mathematically related public and private key used for authentication. The public key can be shared, while the private key must remain protected. | Authenticating to a remote server without transmitting a login password. | Public Key, Private Key, Authentication | [OpenBSD ssh-keygen Manual](https://man.openbsd.org/ssh-keygen) |


## Definitions
<!-- one or two liner definitions, if needed provide context!
example:
### Pipes: 
- A mechanism that connects the output of
one program to the input of another.
- Context: CLI functionality
use dash (-) (bullet point) for multiple lines of plain text-->

## Tools & Commands
<!-- provide the tool if needed for context -> command -> purpose
example: 
### QEMU:
`qemu-img convert -O vdi input.qcow2 output.vdi`
- Context (if needed): like which operating system
- Purpose: Converting a qcow2 file ext. (VM image) to .vdi ext.
use dash (-) (bullet point) for multiple lines of plain text-->

## Additional research
<!-- questions posed by the teacher, include the question itself and source where applicable -->

## Online Resources
