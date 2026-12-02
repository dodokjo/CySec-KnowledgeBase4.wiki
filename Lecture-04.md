### Operating Systems
An operating system (OS) manages hardware, software and system resources. It acts as a bridge between applications and hardware.
* Kernel Mode (Ring 0): Full access to hardware and memory.
* User Mode (Ring 3): Restricted access for normal applications.
* System Calls: Allow applications to request services from the OS.
* Abstraction: Hides complex hardware operations.
* Multiplexing: Shares CPU time, memory and storage.
* Isolation: Prevents processes from interfering with each other.

### Key Functionalities
* Process Management: Manages running programs and CPU scheduling.
* Context Switching: Saves and restores process states using the PCB.
* Memory Management: Uses virtual memory and the MMU to manage memory access.
* I/O Management: Uses interrupts to handle hardware operations efficiently.
* File Systems: Organizes files, directories and metadata.
* Protection: Prevents unauthorized access to system resources.

### Common Operating Systems
* Unix/Linux: Everything is a file; monolithic Linux kernel; text-based configuration.
* macOS: Darwin and hybrid XNU kernel (Mach + BSD).
* Windows: Registry, objects and handles.

### Operating Systems and Security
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

### System Administration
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

**Definitions**
* Kernel: Core of the operating system.
* PCB: Process Control Block.
* MMU: Memory Management Unit.
* ISR: Interrupt Service Routine.
* Segfault: Invalid memory access error.
* TCB: Trusted Computing Base.
* UID: User Identifier.
* DAC: Discretionary Access Control.
* MAC: Mandatory Access Control.
* ACL: Access Control List.
* FIM: File Integrity Monitoring.
* AIDE: Advanced Intrusion Detection Environment.
* Baseline: Record of the original system state.
* Metadata: File information such as permissions and ownership.
* SHA-256: Cryptographic hash algorithm.
* SUID: Set User ID.
* DMA: Direct Memory Access.
* WSL: Windows Subsystem for Linux.

**Tools & Commands**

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

### Additional Research
### Online Resources