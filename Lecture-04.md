## Lecture notes
**Operating Systems**
An operating system (OS) manages hardware, software and system resources. It acts as a bridge between applications and hardware.
* Kernel Mode (Ring 0): Full access to hardware and memory.
* User Mode (Ring 3): Restricted access for normal applications.
* System Calls: Allow applications to request services from the OS.
* Abstraction: Hides complex hardware operations.
* Multiplexing: Shares CPU time, memory and storage.
* Isolation: Prevents processes from interfering with each other.

**Key Functionalities**
* Process Management: Manages running programs and CPU scheduling.
* Context Switching: Saves and restores process states using the PCB.
* Memory Management: Uses virtual memory and the MMU to manage memory access.
* I/O Management: Uses interrupts to handle hardware operations efficiently.
* File Systems: Organizes files, directories and metadata.
* Protection: Prevents unauthorized access to system resources.

**Common Operating Systems**
* Unix/Linux: Everything is a file; monolithic Linux kernel; text-based configuration.
* macOS: Darwin and hybrid XNU kernel (Mach + BSD).
* Windows: Registry, objects and handles.

**Operating Systems and Security**
**Authentication and Access Control**
* TCB: All components responsible for enforcing security policies.
* Authentication: Verifies who you are.
* Authorization: Determines what you can access.
* Complete Mediation: Checks every access request.
* DAC: The resource owner controls access.
* MAC: The system security policy controls access.
* Least Privilege: Gives users and processes only necessary permissions.
* Password Hashing: Stores password hashes instead of plain-text passwords.

**Logging, Auditing and Monitoring**
         Mechanism        **|**                   Purpose                  **|**        Tool

System Logging            **|** Records events, errors and login attempts. **|**     journalctl
System Auditing           **|** Monitors detailed system activities.       **|**     auditctl
File Integrity Monitoring **|** Detects file content and metadata changes. **|**     AIDE

Logs are useful for forensic investigations but can be modified or deleted by privileged users.

**Common Vulnerabilities and Exploits**
* Buffer Overflow: Writing more data than a buffer can hold.
* Race Condition: A vulnerability caused by the timing of operations.
* TOCTOU: A resource changes between checking and using it.
* Command Injection: Unsafe input causes unintended command execution.
* Privilege Escalation: Gaining higher permissions than intended.
* Kernel Exploit: Exploiting a vulnerability in the kernel.
* Rootkit: Malware that hides its presence and maintains access.
* Zero-Day: A vulnerability not yet known to the vendor.

**Security mechanisms:**
* ASLR: Randomizes memory addresses.
* DEP/NX: Prevents execution in certain memory areas.
* Defense in Depth: Uses multiple layers of security.

**System Administration**
**Linux File Permissions**
Permissions are divided between User (u), Group (g) and Others (o).
* Read: symbol (r) and value (4).
* Write: symbol (w) and value (2).
* Execute: symbol (x) and value (1).

Example: 755
**User7**    **Group5**    **Others5**
   rwx          r-x           r-x

**Privileges and Scheduling**
* ACL: Provides detailed permissions for users and groups.
* SUID: Runs a program with its file owner's privileges.
* Sudo: Allows authorized commands to run with elevated privileges.
* Cron: Automatically runs scheduled tasks.
Incorrectly configured SUID, sudo and cron permissions can create security vulnerabilities


**DAC vs MAC**

| Feature | DAC | MAC |
|---|---|---|
| Full name | Discretionary Access Control | Mandatory Access Control |
| Controlled by | Resource owner | System security policy |
| Flexibility | More flexible | More restrictive |
| Example | Linux file permissions | SELinux |
| Security benefit | User-controlled resource sharing | Enforced security restrictions |

**Time and Space Multiplexing**

- **Time Multiplexing:** Multiple processes share CPU time through scheduling and context switching.
- **Space Multiplexing:** Memory and storage are divided between different processes and users.
- **Isolation:** Prevents processes from interfering with each other's protected resources.

### Lab 4: Monitoring, Logging & Reporting
The objective was to use AIDE to detect deleted, modified and created files inside a filesystem.

**Methodology**
1. Prepare the forest  -->  2. Create an AIDE baseline  -->  3. Run the mutation script  -->  4. Compare the filesystem with the baseline  -->   
5. Extract and filter the results  -->  6. Verify and submit

**AIDE Rule**
ForestRule = p+u+g+sha256

p --> Permissions
u --> User ownership
g --> Group ownership
sha256 --> File content hash

A content hash alone cannot detect permission or ownership changes. Therefore, AIDE monitors both content and metadata.

## Terminology Glossary
[View in the central Terminology Glossary](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Terminology-Glossary#lecture-04---operating-systems)

| Term | Definition | Context / Example | Related Concepts | Source |
|---|---|---|---|---|
| Operating System (OS) | System software that manages hardware, software and computing resources. | Linux, Windows and macOS manage applications and hardware. | Kernel, Resource Management | Lecture 04 slides |
| Kernel | The core component of an operating system that manages hardware and system resources. | The Linux kernel manages CPU scheduling and memory. | Operating System, Kernel Mode | [Linux Kernel Documentation](https://docs.kernel.org/) |
| Kernel Mode (Ring 0) | A privileged CPU execution mode that allows direct access to hardware and memory. | The kernel manages memory mappings. | Kernel, User Mode | Lecture 04 slides |
| User Mode (Ring 3) | A restricted CPU execution mode in which ordinary applications run. | A browser cannot directly access protected kernel memory. | Kernel Mode, Isolation | Lecture 04 slides |
| System Call | A mechanism through which a program requests a service from the operating system kernel. | An application requests access to a file. | Kernel, User Mode | [Linux Manual – System Calls](https://man7.org/linux/man-pages/man2/syscalls.2.html) |
| Multiplexing | Sharing computing resources between multiple processes or users. | Multiple processes sharing CPU time. | Resource Management, Scheduling | Lecture 04 slides |
| Process | A program that is currently being executed, together with its execution state. | A running web browser. | Scheduling, PCB | Lecture 04 slides |
| Context Switching | Saving the execution state of one process and restoring the state of another. | The CPU switches between running applications. | Process, PCB, Scheduling | Lecture 04 slides |
| Process Control Block (PCB) | An operating system data structure that stores information about a process and its execution state. | Saving CPU register values during a context switch. | Process, Context Switching | Lecture 04 slides |
| Virtual Memory | A memory management mechanism that provides processes with virtual address spaces mapped to physical memory. | Preventing one process from accessing another process's protected memory. | MMU, Memory Protection | [Linux Memory Management](https://docs.kernel.org/admin-guide/mm/concepts.html) |
| Memory Management Unit (MMU) | A hardware component that translates virtual memory addresses and enforces memory access permissions. | Translating a process's virtual address into a physical RAM address. | Virtual Memory, Memory Protection | [Linux Memory Management](https://docs.kernel.org/admin-guide/mm/concepts.html) |
| Segmentation Fault (Segfault) | An error caused by a process attempting to access memory that it is not permitted to access. | A program crashes after attempting an invalid memory access. | Virtual Memory, Memory Protection | [Linux Manual – Signals](https://man7.org/linux/man-pages/man7/signal.7.html) |
| Interrupt / Interrupt Service Routine (ISR) | An interrupt signals the CPU that an event requires attention. An ISR is the routine that handles the interrupt. | A storage device signals that an I/O operation has completed. | Kernel, I/O Management | Lecture 04 slides |
| Trusted Computing Base (TCB) | All hardware, firmware and software protection mechanisms responsible for enforcing a system's security policy. | The OS kernel enforcing access permissions. | Security Policy, Access Control | [NIST Glossary](https://csrc.nist.gov/glossary/term/trusted_computing_base) |
| Authentication | The process of verifying the claimed identity of a user or system. | Verifying a user's password during login. | Identification, Password Hashing | [NIST Glossary](https://csrc.nist.gov/glossary/term/authentication) |
| Authorization | The process of determining which resources and operations an identity is permitted to access. | Allowing a user to read a file but not modify it. | Authentication, Access Control | [NIST Glossary](https://csrc.nist.gov/glossary/term/authorization) |
| Complete Mediation | A security principle requiring every access to a protected resource to be checked against the security policy. | Checking whether a process is permitted to access a protected file. | Authorization, TCB | Lecture 04 slides |
| Discretionary Access Control (DAC) | An access control model in which resource owners can determine access permissions. | A Linux file owner changing file permissions. | File Permissions, Authorization | [NIST Glossary](https://csrc.nist.gov/glossary/term/discretionary_access_control) |
| Mandatory Access Control (MAC) | An access control model in which access is determined by a system-wide security policy that ordinary users cannot override. | SELinux restricting a service's access to protected files. | DAC, Security Policy | [NIST Glossary](https://csrc.nist.gov/glossary/term/mandatory_access_control) |
| Access Control List (ACL) | A list specifying the permissions that particular users or groups have for a resource. | Granting different file permissions to different users. | DAC, Authorization, File Permissions | [Linux Manual – ACL](https://man7.org/linux/man-pages/man5/acl.5.html) |
| System Logging | Recording system events, errors and activities for monitoring and investigation. | Reviewing failed login attempts in system logs. | System Auditing, Digital Forensics | [systemd Journal Documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd-journald.service.html) |
| System Auditing | Recording detailed security-related system activities, including selected system calls and access attempts. | Recording an unsuccessful attempt to access a protected file. | System Logging, Accountability | [Linux Manual – auditctl](https://man7.org/linux/man-pages/man8/auditctl.8.html) |
| File Integrity Monitoring (FIM) | Monitoring files for changes in their contents or selected metadata. | Detecting unexpected changes to critical system files. | AIDE, Baseline, Integrity | [AIDE Documentation](https://aide.github.io/); Lab 4 |
| AIDE (Advanced Intrusion Detection Environment) | A file integrity monitoring tool that compares the current filesystem state against a previously recorded database. | Detecting added, removed and modified files in Lab 4. | FIM, Baseline, Metadata | [AIDE Documentation](https://aide.github.io/); Lab 4 |
| Baseline | A recorded reference state used to identify later changes in a system. | Recording file properties before performing an integrity check. | AIDE, FIM, Integrity | [AIDE Documentation](https://aide.github.io/); Lab 4 |
| File Metadata | Information describing a file rather than its actual contents. | File permissions, ownership, group ownership and timestamps. | File System, FIM, Baseline | [Linux Manual – inode](https://man7.org/linux/man-pages/man7/inode.7.html); Lab 4 |
| Buffer Overflow | A memory safety vulnerability that occurs when a program writes data beyond the allocated boundaries of a buffer. | An application crashes because it writes beyond a fixed-size buffer. | Memory Safety, ASLR, DEP/NX | [MITRE CWE-787](https://cwe.mitre.org/data/definitions/787.html) |
| Race Condition / TOCTOU | A race condition occurs when an outcome depends on the timing of operations. Time-of-Check to Time-of-Use (TOCTOU) is a race condition involving a resource changing between a security check and its use. | A resource changes after its permissions have been checked. | Concurrent Operations, Access Control | [MITRE CWE-362](https://cwe.mitre.org/data/definitions/362.html); [MITRE CWE-367](https://cwe.mitre.org/data/definitions/367.html) |
| Privilege Escalation | Gaining permissions beyond those originally granted or intended. | A software vulnerability allowing an ordinary user to obtain administrative privileges. | Least Privilege, SUID, Authorization | [MITRE ATT&CK](https://attack.mitre.org/tactics/TA0004/) |
| SUID (Set User ID) | A Unix permission mechanism that allows an executable to run with the effective user ID of its file owner. | The passwd program temporarily obtains the privileges needed to update password information. | File Permissions, Privilege Escalation | [Linux Manual – execve](https://man7.org/linux/man-pages/man2/execve.2.html) |


## Tools & Commands

**Linux:**
* `less`: Reads text files.
* `grep`: Searches text.
* `journalctl`: Displays system logs.
* `journalctl -b`: Current boot logs.
* `journalctl -b -1`: Previous boot logs.
* `journalctl -k`: Kernel logs.
* `journalctl -f`: Live logs.
* `journalctl -g PATTERN`: Filters logs.
* `auditctl`: Configures auditing rules.
* `ausearch`: Searches audit logs.
* `aureport`: Generates audit reports.
* `chmod 755 file`: Changes file permissions.
* `chown user file`: Changes file ownership.
* `passwd`: Changes passwords.
* `id`: Shows user and group identity.
* `sudo -l`: Lists allowed sudo commands.
* `getfacl / setfacl`: Reads or changes ACLs.
* `ps aux`: Lists running processes.
* `top / htop`: Monitors processes.
* `systemctl start [svc]`: Starts a service.
* `crontab -e`: Edits scheduled jobs.
* `crontab -l`: Lists scheduled jobs.

**macOS**
* `log show --last 1h`: Shows logs from the last hour.
* `log stream`: Displays live logs.
* `log collect`: Collects logs.
* `sudo audit -s`: Reloads audit configuration.
* `auditreduce`: Filters audit records.
* `praudit`: Displays readable audit records.

**Windows**
* `Get-WinEvent`: Reads event logs.
* `wevtutil`: Manages event logs.
* `auditpol`: Configures auditing.
* `secpol.msc`: Opens security policies.
* `icacls`: Manages file permissions.
* `Get-Acl / Set-Acl`: Reads or changes ACLs.
* `Get-Service`: Lists services.
* `Start-Service / Stop-Service`: Manages running services.
* `Set-Service`: Changes service settings.
* `schtasks`: Manages scheduled tasks.

**Commands from Lab 4**

`wsl --list --verbose`: Lists Linux distributions.
`wsl --install -d Ubuntu`: Installs Ubuntu.
`sudo apt install aide`: Installs AIDE on Ubuntu.
`sudo dnf install aide`: Installs AIDE on Fedora.
`aide --version`: Checks the AIDE version.
`nano aide.conf`: Edits the configuration.
`cat aide.conf`: Reads the configuration.
`aide --init --config aide.conf`: Creates the baseline.
`mv aide.db.new.gz aide.db.gz`: Prepares the baseline database.
`python3 mutate.py`: Simulates filesystem changes.
`awk`: Extracts information from text.
`sed`: Formats file paths.

**Extracting the results**

`pull(){
  awk -v A="$1" 'index($0,A"entries:")==1{p=1;next}
  /entries:$/{p=0} /^Detailed/{p=0}
  p&&/: \//{sub(/^.*: /,"");print}' report.txt
}`

`pull "Removed " | grep -v do_not_include_me > deleted.txt`
`pull "Changed " | grep -v do_not_include_me > changed.txt`
`pull "Added " | grep -v do_not_include_me > created.txt`

## Additional Research

**Sudo and Least Privilege (Slide 46)**

**What is the risk of granting students unrestricted sudo access to find?**

The find command supports more operations than searching for files. Granting unrestricted root access to this utility gives students more privileges than necessary and may allow unauthorized privileged operations.

**What would you grant instead?**

Provide restricted read-only access to the required logs or use a carefully controlled administrative tool that only performs the necessary search operations.

**Does the job need sudo at all?**

Not necessarily. Appropriate group permissions or Access Control Lists (ACLs) can provide access to the required logs without granting root privileges.

**How can SUID privilege escalation be prevented?**

- Remove unnecessary SUID permissions.
- Regularly audit SUID executables.
- Keep privileged programs updated.
- Restrict write access to privileged executables.
- Use the nosuid mount option where appropriate.
- Apply least privilege and use more restricted privilege mechanisms where possible.

Sources:
- [Sudo Documentation](https://www.sudo.ws/docs/man/sudoers.man/)
- [Linux ACL Manual](https://man7.org/linux/man-pages/man5/acl.5.html)
- [Linux Mount Manual](https://man7.org/linux/man-pages/man8/mount.8.html)

**Attacks from Outside the CPU**

DMA (Direct Memory Access) allows hardware devices to access physical memory without requiring the CPU to handle every memory operation.

Thunderspy (2020) demonstrated security weaknesses in Thunderbolt technology that could affect vulnerable computers, including locked computers with disk encryption.

**How does the attack work?**

A DMA attack abuses a peripheral device's ability to access physical memory. Without appropriate hardware-level memory protection, unauthorized memory access may compromise sensitive information or system integrity.

**Why do neither accounts, permissions, nor encryption stop it?**

User accounts and file permissions are enforced by the operating system. DMA attacks operate at a different layer and may bypass these restrictions.

Disk encryption protects stored data, but sensitive information may already be decrypted in memory while the computer is running.

**And what does stop it, short of replacing the machine?**

- Use an IOMMU to restrict the memory regions that peripheral devices can access.
- Enable Kernel DMA Protection where supported.
- Install relevant firmware and security updates.
- Disable unnecessary external interfaces where appropriate.
- Restrict physical access to the computer.
- Fully shut down the computer when leaving it unattended in an untrusted environment.

These protections depend on the hardware and its configuration. Firmware updates alone may not eliminate every hardware vulnerability.

Sources:
- [Thunderspy](https://thunderspy.io/)
- [Microsoft Kernel DMA Protection](https://learn.microsoft.com/en-us/windows/security/hardware-security/kernel-dma-protection-for-thunderbolt)

**Spycheck and DMA Protection**

**Run Spycheck on your own laptop: is it affected, and now what?**

Spycheck is a tool developed to assess whether a computer is affected by Thunderspy vulnerabilities.

If a computer is affected, appropriate hardware-based memory protection, firmware updates, physical security and restrictions on external interfaces should be considered.

The effectiveness of these protections depends on the hardware and its configuration.

Practical test result: Not documented.

Source:
- [Thunderspy](https://thunderspy.io/)

**File Integrity Monitoring and AIDE (Lab 4)**

**Why is a content hash alone insufficient for file integrity monitoring?**

A content hash detects changes to the contents of a file, but it does not detect changes to file permissions, user ownership or group ownership.

In Lab 4, the following AIDE rule was used:

`ForestRule = p+u+g+sha256`

- `p`: File permissions.
- `u`: User ownership.
- `g`: Group ownership.
- `sha256`: File content hash.

This rule allows AIDE to detect changes to both file contents and selected metadata.

**What are the limitations of AIDE?**

AIDE compares the current filesystem state against a previously recorded baseline.

However, AIDE has several limitations:

- It only checks configured files and attributes.
- It does not identify who made a change.
- It may miss temporary changes reversed before the next check.
- It cannot automatically distinguish legitimate changes from malicious changes.
- Its baseline database must be protected against tampering.

**Why should file integrity monitoring be combined with logging and auditing?**

File integrity monitoring detects what has changed. System logging records events, while system auditing can provide information about who performed an operation and when it occurred.

Combining these mechanisms provides better security monitoring and supports forensic investigations. This is an example of defense in depth.

Sources:
- [AIDE Documentation](https://aide.github.io/)
- [Linux Audit Manual](https://man7.org/linux/man-pages/man8/auditctl.8.html)
- Lab 4: Monitoring, Logging & Reporting

## Online Resources

- [AIDE Documentation](https://aide.github.io/) - File integrity monitoring and baseline configuration.
- [Linux Audit Documentation](https://man7.org/linux/man-pages/man8/auditctl.8.html) - System auditing and monitoring.
- [Linux Kernel Documentation](https://docs.kernel.org/) - Kernel architecture and memory protection.
- [Sudo Documentation](https://www.sudo.ws/docs/man/sudoers.man/) - Privilege management and access restrictions.
- [Thunderspy](https://thunderspy.io/) - DMA attacks and hardware security.
- [Microsoft Kernel DMA Protection](https://learn.microsoft.com/en-us/windows/security/hardware-security/kernel-dma-protection-for-thunderbolt) - Protection against unauthorized DMA access.