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
