# Tools & Commands Compendium

A categorised list of the security tools and commands used across all lectures. For each entry: **Name**, **Purpose**, **Basic Syntax / Usage Example**, **Operating System(s)**, and **Link to Documentation**. The lecture each entry comes from is noted in the Name column.

> Note: running some of these tools (scanners, proxies, packet capture) against systems you do not own or have explicit permission to test can be **illegal**.

## Contents
- [System Inventory & Patch Management](#system-inventory--patch-management)
- [Command-Line / Text Processing (Linux)](#command-line--text-processing-linux)
- [Command-Line / Text Processing (PowerShell)](#command-line--text-processing-powershell)
- [System Administration, Logging & Auditing](#system-administration-logging--auditing)
- [File Integrity & Hardening](#file-integrity--hardening)
- [Virtualization](#virtualization)
- [Cryptography & Key Management](#cryptography--key-management)
- [Linux Privilege Escalation & Security Auditing](#linux-privilege-escalation--security-auditing)
- [OSINT / Reconnaissance](#osint--reconnaissance)
- [Networking & Diagnostics](#networking--diagnostics)
- [Vulnerability Scanning / Assessment](#vulnerability-scanning--assessment)
- [Web Application Testing](#web-application-testing)
- [AI Security & LLM Testing](#ai-security--llm-testing)
- [Reverse Engineering & Binary Exploitation](#reverse-engineering--binary-exploitation)
- [Secure Remote Access & Connectivity](#secure-remote-access--connectivity)
- [Defensive Maintenance & Service Recovery](#defensive-maintenance--service-recovery)
- [Threat Modelling & Security Controls](#threat-modelling--security-controls)
- [AI Agents & Agent Security](#ai-agents--agent-security)
- [Phishing Detection & Analysis](#phishing-detection--analysis)
---

## System Inventory & Patch Management
<!-- Lecture 01 -->

| Name | Purpose | Basic Syntax / Usage | OS | Documentation |
|---|---|---|---|---|
| winget (L01) | List installed software. | `winget list` | Windows | [WinGet docs](https://learn.microsoft.com/en-us/windows/package-manager/winget/) |
| winget (L01) | Show available upgrades. | `winget upgrade` | Windows | [WinGet docs](https://learn.microsoft.com/en-us/windows/package-manager/winget/) |
| system_profiler (L01) | List applications and their versions. | `system_profiler SPApplicationsDataType` | macOS | `man system_profiler` |
| Homebrew (L01) | List installed packages with versions. | `brew list --versions` | macOS | [Homebrew](https://brew.sh/) |
| Homebrew (L01) | List outdated packages. | `brew outdated` | macOS | [Homebrew](https://brew.sh/) |
| Homebrew (L01) | Refresh package information. | `brew update` | macOS | [Homebrew](https://brew.sh/) |
| Homebrew (L01) | Upgrade outdated packages. | `brew upgrade` | macOS | [Homebrew](https://brew.sh/) |
| Homebrew (L01) | Remove old versions / stale downloads. | `brew cleanup` | macOS | [Homebrew](https://brew.sh/) |
| softwareupdate (L01) | Check for available macOS updates. | `softwareupdate --list` | macOS | `man softwareupdate` |

## Command-Line / Text Processing (Linux)
<!-- Lecture 03 -->
Context: Bash/Zsh on Linux, macOS, and WSL unless noted.

| Name | Purpose | Basic Syntax / Usage | OS | Documentation |
|---|---|---|---|---|
| pwd (L03) | Print current working directory. | `pwd` | Linux/macOS/WSL | `man pwd` |
| ls (L03) | List directory contents (`-a` hidden, `-l` detailed). | `ls -la` | Linux/macOS/WSL | `man ls` |
| cd (L03) | Change directory. | `cd directory` | Linux/macOS/WSL | `man cd` |
| touch (L03) | Create a file or update its timestamp. | `touch file.txt` | Linux/macOS/WSL | `man touch` |
| cp (L03) | Copy a file. | `cp source destination` | Linux/macOS/WSL | `man cp` |
| mv (L03) | Move or rename a file. | `mv source destination` | Linux/macOS/WSL | `man mv` |
| rm (L03) | Delete a file (`-rf` force recursive). | `rm file.txt` | Linux/macOS/WSL | `man rm` |
| man (L03) | Display a command's manual. | `man command` | Linux/macOS/WSL | `man man` |
| history (L03) | Display command history (`Ctrl+R` reverse search). | `history` | Linux/macOS/WSL | `man history` |
| cat (L03) | Output file contents. | `cat file.txt` | Linux/macOS/WSL | `man cat` |
| less (L03) | View file contents interactively. | `less file.txt` | Linux/macOS/WSL | `man less` |
| head (L03) | Output first N lines. | `head -n 10 file.txt` | Linux/macOS/WSL | `man head` |
| tail (L03) | Output last N lines (`-f` follow). | `tail -f log.txt` | Linux/macOS/WSL | `man tail` |
| tee (L03) | Write to a file while passing output through. | `command \| tee log.txt` | Linux/macOS/WSL | `man tee` |
| chmod (L03) | Change file permissions / make executable. | `chmod +x file.sh` | Linux/macOS/WSL | `man chmod` |
| sudo (L03) | Run a command with elevated privileges. | `sudo command` | Linux/macOS/WSL | `man sudo` |
| echo (L03) | Output text (`-n` no newline, `$?` exit status). | `echo "text"` | Linux/macOS/WSL | `man echo` |
| nano (L03) | Modeless text editor. | `nano file.txt` | Linux/macOS/WSL | [nano](https://www.nano-editor.org/docs.php) |
| vim (L03) | Modal text editor. | `vim file.txt` | Linux/macOS/WSL | [Vim docs](https://www.vim.org/docs.php) |
| find (L03) | Recursively search a directory tree. | `find . -name '*.tmp' -type f` | Linux/macOS/WSL | `man find` |
| grep (L03) | Search for lines matching a pattern. | `grep -R 'pattern' .` | Linux/macOS/WSL | `man grep` |
| tr (L03) | Translate or delete individual characters. | `echo "hi" \| tr 'a-z' 'A-Z'` | Linux/macOS/WSL | `man tr` |
| sed (L03) | Transform text via pattern matching/substitution. | `sed 's/find/replace/g' file.txt` | Linux/macOS/WSL | `man sed` |
| cut (L03) | Extract fields by a fixed delimiter. | `cut -d ',' -f1 data.csv` | Linux/macOS/WSL | `man cut` |
| awk (L03) | Extract/process fields (extended regex). | `awk '{print $2}' file.txt` | Linux/macOS/WSL | `man awk` |
| sort (L03) | Sort lines (`-n` numeric, `-k` field, `-t` sep). | `sort -t, -k2 -n data.csv` | Linux/macOS/WSL | `man sort` |
| uniq (L03) | Collapse/identify adjacent duplicate lines. | `sort list.txt \| uniq -d` | Linux/macOS/WSL | `man uniq` |
| comm (L03) | Compare two sorted files column-by-column. | `comm -23 a.txt b.txt` | Linux/macOS/WSL | `man comm` |
| jq (L03) | Query and manipulate JSON data. | `jq -r '.items[].name' example.json` | Linux/macOS/WSL | [jq manual](https://jqlang.github.io/jq/manual/) |
| sha256sum (L03) | Compute a SHA-256 hash of input data. | `sha256sum file.txt` | Linux/WSL | `man sha256sum` |

## Command-Line / Text Processing (PowerShell)
<!-- Lecture 03 -->
Context: Windows administration and scripting.

| Name | Purpose | Basic Syntax / Usage | OS | Documentation |
|---|---|---|---|---|
| Get-Alias (L03) | Identify the cmdlet behind an alias. | `Get-Alias ls` | Windows | [PowerShell docs](https://learn.microsoft.com/en-us/powershell/) |
| Get-ChildItem (L03) | List directory contents (`ls -Force` hidden). | `Get-ChildItem` | Windows | [PowerShell docs](https://learn.microsoft.com/en-us/powershell/) |
| Select-Object (L03) | Select object properties. | `Select-Object Name, Id` | Windows | [PowerShell docs](https://learn.microsoft.com/en-us/powershell/) |
| Where-Object (L03) | Filter pipeline objects by property. | `ls \| Where-Object Extension -eq ".txt"` | Windows | [PowerShell docs](https://learn.microsoft.com/en-us/powershell/) |
| ForEach-Object (L03) | Process individual pipeline objects. | `... \| ForEach-Object { ... }` | Windows | [PowerShell docs](https://learn.microsoft.com/en-us/powershell/) |
| Import-Csv (L03) | Read CSV data as objects. | `(Import-Csv f.csv).Email` | Windows | [PowerShell docs](https://learn.microsoft.com/en-us/powershell/) |
| ConvertFrom-Json / ConvertTo-Json (L03) | Convert between JSON and PS objects. | `... \| ConvertFrom-Json` | Windows | [PowerShell docs](https://learn.microsoft.com/en-us/powershell/) |
| Script execution (L03) | Run a PowerShell script. | `.\file.ps1` | Windows | [PowerShell docs](https://learn.microsoft.com/en-us/powershell/) |

## System Administration, Logging & Auditing
<!-- Lecture 04 -->

| Name | Purpose | Basic Syntax / Usage | OS | Documentation |
|---|---|---|---|---|
| journalctl (L04) | View systemd logs (`-b` boot, `-k` kernel, `-f` live, `-g` filter). | `journalctl -f` | Linux | `man journalctl` |
| auditctl (L04) | Configure kernel auditing rules. | `auditctl -l` | Linux | `man auditctl` |
| ausearch (L04) | Search the audit logs. | `ausearch -k mykey` | Linux | `man ausearch` |
| aureport (L04) | Generate reports from audit logs. | `aureport` | Linux | `man aureport` |
| chmod / chown (L04) | Change file permissions / ownership. | `chmod 755 file` · `chown user file` | Linux/macOS | `man chmod` |
| passwd (L04) | Change a user password. | `passwd` | Linux/macOS | `man passwd` |
| id (L04) | Show user and group identity. | `id` | Linux/macOS | `man id` |
| sudo -l (L04) | List allowed sudo commands for the user. | `sudo -l` | Linux/macOS | `man sudo` |
| getfacl / setfacl (L04) | Read or change file ACLs. | `getfacl file` · `setfacl -m u:user:rw file` | Linux | `man setfacl` |
| ps (L04) | List running processes. | `ps aux` | Linux/macOS | `man ps` |
| top / htop (L04) | Monitor processes interactively. | `top` · `htop` | Linux/macOS | `man top` |
| systemctl (L04) | Manage system services. | `systemctl start [svc]` | Linux | `man systemctl` |
| crontab (L04) | Edit/list scheduled jobs. | `crontab -e` · `crontab -l` | Linux/macOS | `man crontab` |
| log (L04) | Show/stream/collect unified logs. | `log show --last 1h` · `log stream` | macOS | `man log` |
| audit / auditreduce / praudit (L04) | Reload audit config; filter/print audit records. | `sudo audit -s` · `praudit` | macOS | `man audit` |
| Get-WinEvent (L04) | Read Windows event logs. | `Get-WinEvent` | Windows | [docs](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent) |
| wevtutil (L04) | Manage Windows event logs. | `wevtutil` | Windows | [docs](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/wevtutil) |
| auditpol (L04) | Configure Windows auditing. | `auditpol /get /category:*` | Windows | [docs](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/auditpol) |
| secpol.msc (L04) | Open local security policy editor. | `secpol.msc` | Windows | [docs](https://learn.microsoft.com/en-us/windows/security/) |
| icacls (L04) | Manage file permissions. | `icacls file` | Windows | [docs](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/icacls) |
| Get-Acl / Set-Acl (L04) | Read or change ACLs. | `Get-Acl file` | Windows | [docs](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-acl) |
| Get-Service / Start-Service / Stop-Service / Set-Service (L04) | Manage Windows services. | `Get-Service` | Windows | [docs](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/get-service) |
| schtasks (L04) | Manage scheduled tasks. | `schtasks` | Windows | [docs](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/schtasks) |
| wsl (L04) | Manage the Windows Subsystem for Linux. | `wsl --list --verbose` · `wsl --install -d Ubuntu` | Windows | [WSL docs](https://learn.microsoft.com/en-us/windows/wsl/) |

## File Integrity & Hardening
<!-- Lecture 04 (Lab 4) -->

| Name | Purpose | Basic Syntax / Usage | OS | Documentation |
|---|---|---|---|---|
| AIDE (L04) | File integrity monitoring — compare filesystem state against a baseline database. | `aide --init --config aide.conf` → `mv aide.db.new.gz aide.db.gz` → `aide --check` | Linux | [AIDE](https://aide.github.io/) |
| apt / dnf (L04) | Install packages (e.g. AIDE) on Debian/Fedora families. | `sudo apt install aide` · `sudo dnf install aide` | Linux | `man apt` · `man dnf` |

## Virtualization
<!-- Lecture 02 -->

| Name | Purpose | Basic Syntax / Usage | OS | Documentation |
|---|---|---|---|---|
| qemu-img (L02) | Convert a VM disk image between formats (e.g. qcow2 → vdi). | `qemu-img convert -O vdi input.qcow2 output.vdi` | Linux/macOS/Windows | [QEMU qemu-img](https://www.qemu.org/docs/master/tools/qemu-img.html) |

## Cryptography & Key Management
<!-- Lecture 05 -->

| Name | Purpose | Basic Syntax / Usage | OS | Documentation |
|---|---|---|---|---|
| /dev/urandom (L05) | Provides cryptographically secure random bytes from the operating system. | Read random bytes from `/dev/urandom`. | Linux/macOS | `man urandom` |
| getrandom() (L05) | Obtain secure random bytes directly from the Linux kernel. | Use the `getrandom()` system call. | Linux | `man getrandom` |
| OpenSSL (L05) | Cryptographic toolkit supporting encryption, hashing, certificates and key management. | `openssl version` | Linux/macOS/Windows | [OpenSSL](https://docs.openssl.org/) |
| Argon2id (L05) | Memory-hard password hashing function recommended for secure password storage. | Use a trusted implementation with a unique salt and appropriate work factor. | Cross-platform | [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) |
| scrypt (L05) | Memory-hard password hashing and key derivation function. | Use a trusted cryptographic library for password hashing. | Cross-platform | [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) |
| bcrypt (L05) | Password hashing function with a configurable work factor. | Use a trusted bcrypt implementation for password hashing. | Cross-platform | [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) |
| PBKDF2 (L05) | Derives cryptographic keys from passwords using a salt and iteration count. | Use a trusted library with an appropriate iteration count. | Cross-platform | [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) |

Argon2id, scrypt, bcrypt and PBKDF2 are cryptographic functions rather than standalone terminal commands.

**Related command from an earlier lecture:** `sha256sum`, documented in [Command-Line / Text Processing (Linux) — Lecture 03](#command-line--text-processing-linux), is relevant to the hashing concepts discussed in Lecture 05.

## Linux Privilege Escalation & Security Auditing
<!-- Lecture 05 (Lab 5) -->

Context: Linux security auditing and the identification of privilege-management misconfigurations in an authorised, isolated virtual machine.

| Name | Purpose | Basic Syntax / Usage | OS | Documentation |
|---|---|---|---|---|
| LinPEAS (L05) | Identify potential Linux security misconfigurations during authorised security assessments. | Review security audit findings in an isolated lab environment. | Linux | [PEASS-ng](https://github.com/peass-ng/PEASS-ng) |

**Commands reused from earlier lectures:**

- **Lecture 02:** `qemu-img` — see [Virtualization](#virtualization).
- **Lecture 03:** `ls`, `cp`, `man`, `cat`, `tee`, `chmod`, `sudo`, `nano`, `find` and `awk` — see [Command-Line / Text Processing (Linux)](#command-line--text-processing-linux).
- **Lecture 04:** `sudo -l` and file permission and ownership management — see [System Administration, Logging & Auditing](#system-administration-logging--auditing).

The commands are documented in their original sections to avoid duplication.


## OSINT / Reconnaissance
<!-- Lecture 06 -->
Mostly services/sites rather than installed commands.

| Name | Purpose | Basic Syntax / Usage | OS | Documentation |
|---|---|---|---|---|
| Sherlock (L06) | Find accounts by username across sites. | `sherlock username` | Linux/macOS/Windows | [Sherlock](https://github.com/sherlock-project/sherlock) |
| epieos (L06) | Find accounts/info tied to an email or phone. | Web service | Web | [epieos.com](https://epieos.com/) |
| Reverse image search (L06) | Trace an image's origin/copies. | Yandex Images, Google Lens, TinEye | Web | [TinEye](https://tineye.com/) |
| EXIF metadata (L06) | Read camera, time, date, GPS from an image. | — | Web/CLI | [ExifTool](https://exiftool.org/) |
| whois (L06) | Domain registration lookup. | `whois example.com` | Linux/macOS/Web | `man whois` |
| DNSDumpster (L06) | Discover (hidden) subdomains. | Web service | Web | [dnsdumpster.com](https://dnsdumpster.com/) |
| Wayback Machine (L06) | View deleted/older versions of pages. | Web service | Web | [web.archive.org](https://web.archive.org/) |
| Google Earth (L06) | Geolocation / imagery. | Web / app | Web | [earth.google.com](https://earth.google.com/) |
| crt.sh (L06) | Search Certificate Transparency logs for a domain's names/subdomains without touching the target. | `%.target.is` on the site | Web | [crt.sh](https://crt.sh/) |

## Networking & Diagnostics
<!-- Lecture 07 -->

| Name | Purpose | Basic Syntax / Usage | OS | Documentation |
|---|---|---|---|---|
| ping (L07) | Check if a host is online and measure latency (RTT). | `ping ru.is` | Linux/macOS/Windows | `man ping` |
| traceroute / tracert (L07) | Map the path packets take; reveal where a connection dies. | `traceroute ru.is` (Win: `tracert`) | Linux/macOS/Windows | `man traceroute` |
| ip addr (L07) | Show addresses, masks, MACs per interface (replaces ifconfig). | `ip addr show` | Linux | `man ip` |
| ip route (L07) | Show kernel routing table and default gateway. | `ip route` | Linux | `man ip` |
| ip neigh (L07) | Show the ARP cache / neighbour table. | `ip neigh` | Linux | `man ip` |
| ss (L07) | Dump socket statistics; see listening ports (replaces netstat). | `ss -tunlp` | Linux | `man ss` |
| dig (L07) | Detailed DNS lookup (TTL, flags, answer section). | `dig ru.is MX` · `dig @1.1.1.1 ru.is` | Linux/macOS | `man dig` |
| nslookup (L07) | Simple name resolution. | `nslookup ru.is` | Linux/macOS/Windows | `man nslookup` |
| curl (L07) | Make HTTP requests from the shell. | `curl -i https://ru.is` | Linux/macOS/Windows | [curl docs](https://curl.se/docs/) |
| ftp (L07) | File transfer. | `ftp 10.137.0.5` | Linux/macOS/Windows | `man ftp` |
| smbclient (L07) | List and fetch from SMB shares. | `smbclient -L //10.137.0.5 -N` | Linux | `man smbclient` |
| telnet / nc (L07) | Talk to raw services (SMTP, MQTT, etc.). | `nc -v 10.137.0.5 1883` | Linux/macOS | `man nc` |
| mosquitto_sub (L07) | Subscribe to MQTT topics. | `mosquitto_sub -h 10.137.0.5 -t '#' -v` | Linux/macOS | [Mosquitto](https://mosquitto.org/man/mosquitto_sub-1.html) |

## Vulnerability Scanning / Assessment
<!-- Lecture 07, 08 -->

| Name | Purpose | Basic Syntax / Usage | OS | Documentation |
|---|---|---|---|---|
| nmap (L07, L08) | Network exploration: which hosts answer, which ports are open, what runs on them; `--script vuln` for known CVEs. | `nmap -sn 10.137.0.0/28` · `nmap -sV -p- 10.137.0.5` · `nmap --script vuln host` | Linux/macOS/Windows | [Nmap docs](https://nmap.org/book/man.html) |
| Gobuster / dirb (L08) | Brute-force paths/directories from a wordlist. | `gobuster dir -u http://host -w wordlist` | Linux/macOS/Windows | [Gobuster](https://github.com/OJ/gobuster) |
| Nikto (L08) | Scan web servers for versions, default files, header issues. | `nikto -h http://host` | Linux/macOS | [Nikto](https://github.com/sullo/nikto) |
| SQLMap (L08) | Automate SQL injection exploitation once a point is found. | `sqlmap -u "http://host/page?id=1"` | Linux/macOS/Windows | [sqlmap](https://sqlmap.org/) |
| Wireshark / tcpdump / tshark (L07) | Packet capture and analysis (GUI or CLI). | `tcpdump -i eth0 port 80` · `tshark -Y "http.request.method == POST"` | Linux/macOS/Windows | [Wireshark](https://www.wireshark.org/docs/) |

## Web Application Testing
<!-- Lecture 08 -->

| Name | Purpose | Basic Syntax / Usage | OS | Documentation |
|---|---|---|---|---|
| Browser DevTools (L08) | Inspect hidden API requests (Network tab) and stored data (Storage tab). | `F12` → Network / Storage | Any (browser) | [Chrome DevTools](https://developer.chrome.com/docs/devtools) |
| curl (by hand) (L08) | Replay a real request with one thing changed (e.g. another user's ID). | `curl -i 'http://127.0.0.1:8080/grades?id=10051' -H 'Cookie: session=...'` | Linux/macOS/Windows | [curl docs](https://curl.se/docs/) |
| Burp Suite (Community) (L08) | Intercepting proxy (man-in-the-middle); Repeater to tweak and resend requests. | GUI | Linux/macOS/Windows | [Burp Suite](https://portswigger.net/burp/documentation) |
| OWASP ZAP (L08) | Open-source interception proxy with automated scanning. | GUI | Linux/macOS/Windows | [OWASP ZAP](https://www.zaproxy.org/docs/) |

## AI Security & LLM Testing
<!-- Lecture 09 (Lab 9) -->

Context: Evaluation of Large Language Model (LLM) behaviour, security controls and potential vulnerabilities within authorised testing environments.

| Name | Purpose | Basic Syntax / Usage | OS | Documentation |
|---|---|---|---|---|
| ChatGPT (L09) | Evaluate LLM behaviour and safety controls. | Test harmless prompts and document model responses. | Web | [ChatGPT](https://chatgpt.com/) |
| Gemini (L09) | Evaluate model behaviour and compare safety controls. | Compare responses to benign test cases. | Web | [Gemini](https://gemini.google.com/) |
| Claude (L09) | Evaluate LLM behaviour and instruction handling. | Observe and document responses during authorised testing. | Web | [Claude](https://claude.ai/) |
| Qwen (L09) | Compare LLM behaviour and safety mechanisms. | Evaluate responses using harmless test cases. | Web | [Qwen](https://chat.qwen.ai/) |
| DeepSeek (L09) | Evaluate and compare LLM responses. | Document model behaviour during controlled testing. | Web | [DeepSeek](https://chat.deepseek.com/) |
| Ollama (L09) | Run language models locally in a controlled environment. | Run a supported local model for authorised evaluation. | Linux/macOS/Windows | [Ollama](https://ollama.com/) |
| Lakera Agent Breaker (L09) | Educational environment for studying AI agent security. | Study AI security risks within the provided training environment. | Web | [Lakera Agent Breaker](https://play.lakera.ai/agent-breaker) |
| LLM Guardrails (L09) | Monitor model inputs and outputs for potentially unsafe content. | Apply input and output validation before processing model responses. | Cross-platform | Lecture 09 slides |
| Agent Harness (L09) | Control model interactions, tool permissions and execution limits. | Restrict tool permissions and require approval for sensitive actions. | Cross-platform | Lecture 09 slides |

LLM guardrails and agent harnesses are security mechanisms rather than standalone terminal commands.

**Related tools and concepts from earlier lectures:**

- **Lecture 02:** Virtualization and isolation — see [Virtualization](#virtualization).
- **Lecture 04:** System logging and auditing — see [System Administration, Logging & Auditing](#system-administration-logging--auditing).

These earlier topics are relevant to AI sandboxing, monitoring and secure agent execution.


## Reverse Engineering & Binary Exploitation
<!-- Lecture 10 -->

| Name | Purpose | Basic Syntax / Usage | OS | Documentation |
|---|---|---|---|---|
| objdump (L10) | Disassemble and examine a binary's assembly. | `objdump -d ./program` · `objdump -d program \| grep ">:"` | Linux | [objdump](https://sourceware.org/binutils/docs/binutils/objdump.html) |
| ROPGadget (L10) | Extract `ret` / ROP gadgets from a binary. | `ROPGadget --binary ./program` | Linux/macOS | [ROPgadget](https://github.com/JonathanSalwan/ROPgadget) |
| Pwntools (L10) | Python exploit library: address conversion, payloads, process/remote I/O. | `from pwn import *` | Linux (macOS/WSL) | [Pwntools docs](https://docs.pwntools.com) |
| Checksec (L10) | Show a binary's protections (NX, PIE, canary, RELRO). | `checksec --file=./program` | Linux | [checksec.sh](https://github.com/slimm609/checksec.sh) |
| GDB (L10) | GNU Debugger — step through a program, inspect stack/registers/crashes. | `gdb ./program` | Linux | [GDB docs](https://sourceware.org/gdb/documentation/) |
| gcc (L10) | Compile the demo binary with protections off for the exploit lab. | `gcc program.c -o program -fno-stack-protector -no-pie -g` | Linux | [GCC docs](https://gcc.gnu.org/onlinedocs/) |

## Secure Remote Access & Connectivity
<!-- Lecture 11 (Lab 11) -->

Context: Secure access to authorised virtual machines and protected network environments.

| Name | Purpose | Basic Syntax / Usage | OS | Documentation |
|---|---|---|---|---|
| SSH (L11) | Establish an encrypted remote connection to a system. | Connect to an authorised remote machine using an SSH client. | Linux/macOS/Windows | [OpenSSH](https://www.openssh.com/manual.html) |
| scp (L11) | Securely transfer files between local and remote systems using SSH. | Transfer authorised files through an encrypted connection. | Linux/macOS/Windows | `man scp` |
| WireGuard (L11) | Establish an encrypted VPN connection to a protected network. | Import and activate an authorised VPN profile. | Linux/macOS/Windows | [WireGuard](https://www.wireguard.com/) |
| unzip (L11) | Extract files from a ZIP archive. | `unzip archive.zip` | Linux/macOS/WSL | `man unzip` |

## Defensive Maintenance & Service Recovery
<!-- Lecture 11 (Lab 11) -->

Context: System hardening, secure configuration, maintenance, monitoring, backups and service recovery in authorised environments.

| Name | Purpose | Basic Syntax / Usage | OS | Documentation |
|---|---|---|---|---|
| git (L11) | Track source code changes and support version control during security maintenance. | `git status` | Linux/macOS/Windows | [Git documentation](https://git-scm.com/docs) |
| patch (L11) | Apply documented changes to source code or configuration files. | Review and apply an approved patch. | Linux/macOS/WSL | `man patch` |
| sqlite3 (L11) | Manage and inspect SQLite databases. | `sqlite3 example.db` | Linux/macOS/Windows | [SQLite CLI](https://www.sqlite.org/cli.html) |
| python3 (L11) | Execute Python programs and validate Python source code syntax. | `python3 -m py_compile example.py` | Linux/macOS/Windows | [Python documentation](https://docs.python.org/3/) |
| lsof (L11) | List open files and resources associated with running processes. | `lsof` | Linux/macOS | `man lsof` |
| visudo (L11) | Safely edit and validate sudoers configuration. | `visudo -c` | Linux/macOS | `man visudo` |
| iptables (L11) | Manage Linux firewall rules and network traffic filtering. | Review firewall policies while maintaining required service availability. | Linux | `man iptables` |
| tar (L11) | Create and extract archives for backups and recovery. | `tar -czf backup.tar.gz directory/` | Linux/macOS/WSL | `man tar` |

**Commands and tools reused from earlier lectures:**

- **Lecture 01:** Software inventory and patch management — see [System Inventory & Patch Management](#system-inventory--patch-management).
- **Lecture 03:** `ls`, `cp`, `cat`, `chmod`, `sudo`, `nano`, `vim`, `find`, `grep`, `sed`, `jq` and `tail` — see [Command-Line / Text Processing (Linux)](#command-line--text-processing-linux).
- **Lecture 04:** `journalctl`, `systemctl`, `chmod`, `chown`, `sudo -l`, `crontab` and `ps` — see [System Administration, Logging & Auditing](#system-administration-logging--auditing).
- **Lecture 05:** Secure password hashing and privilege-management auditing — see [Cryptography & Key Management](#cryptography--key-management) and [Linux Privilege Escalation & Security Auditing](#linux-privilege-escalation--security-auditing).
- **Lecture 07:** `curl`, `ftp`, `smbclient`, `ping`, `traceroute`, `ss` and `nc` — see [Networking & Diagnostics](#networking--diagnostics).
- **Lecture 08:** Burp Suite and Browser DevTools — see [Web Application Testing](#web-application-testing).

These tools support vulnerability mitigation, system hardening, log monitoring, incident response and service availability. Commands already documented in earlier sections are cross-referenced to avoid unnecessary duplication.

Before applying security changes, maintain recoverable backups, coordinate configuration changes, verify service functionality and document modifications in the war log.

**Sources:** Lecture 11 notes; Lab 11 – Defend the Flag; Lab 11 Playbook and War Log.


## Threat Modelling & Security Controls
<!-- Lecture 12 -->

During Lecture 12, we worked in pairs, answered questions about security habits using the STRIDE model, and presented our answers to the class in 2–3 minutes.

Afterwards, we continued working on **Lab 11, Day 2 – The Mending**.

No new tools or commands were introduced. Existing tools are documented under Lecture 11:

- [Secure Remote Access & Connectivity](#secure-remote-access--connectivity)
- [Defensive Maintenance & Service Recovery](#defensive-maintenance--service-recovery)

**Sources:** Lecture 12 slides; Classroom activity; Lab 11.


## AI Agents & Agent Security
<!-- Lecture 13 -->

## AI Agents & Agent Security
<!-- Lecture 13 -->

Lecture 13 discussed AI agents, coding agents, agent harnesses, training data and cybersecurity benchmarks, including SWE-agent, CyberGym, Freehand and ARTEX.

| Name | Purpose | Basic Syntax / Usage | OS | Documentation |
|---|---|---|---|---|
| Hugging Face Datasets (L13) | Browse and inspect AI training datasets. | Use the dataset viewer to inspect individual training examples. | Web | [Hugging Face Datasets](https://huggingface.co/datasets) |
| YARA (L13) | Identify files using pattern-matching rules for malware analysis. | `yara rules.yar sample.bin` | Linux/macOS/Windows | [YARA documentation](https://yara.readthedocs.io/) |

These tools were discussed during the lecture rather than used during the lab.

After the lecture, we continued working on **Lab 11, Day 3 – The Melee**, focusing on defence, log monitoring, vulnerability mitigation and service recovery.

Existing tools and commands are documented under:

- [AI Security & LLM Testing](#ai-security--llm-testing)
- [System Administration, Logging & Auditing](#system-administration-logging--auditing)
- [Defensive Maintenance & Service Recovery](#defensive-maintenance--service-recovery)

**Sources:** Lecture 13 slides; Lecture 13 notes; Quiz 13; Lab 11; Playbook and War Log.

## Phishing Detection & Analysis
<!-- Lecture 14 -->

Context: Phishing website detection, machine learning-based detectors, their limitations and the human factor in cybersecurity.

| Name | Purpose | Basic Syntax / Usage | OS | Documentation |
|---|---|---|---|---|
| PhishTank (L14) | Maintain a database of reported phishing URLs. | Check whether a suspicious URL has been reported as phishing. | Web | [PhishTank](https://www.phishtank.org/) |
| UCI Phishing Websites Dataset (L14) | Provide data for machine learning-based phishing detection research. | Examine dataset features used to classify websites. | Web | [UCI Dataset](https://archive.ics.uci.edu/dataset/327/phishing+websites) |

SpacePhish was also presented as a research demonstration illustrating the limitations of machine learning-based phishing detectors.

**Sources:** Lecture 14 slides; Lecture 14 notes; Quiz 14.