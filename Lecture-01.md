## **Introduction to Cyber Security**

### **Lecture Notes**
CIA triad
* Confidentiality → keeping information private.
* Integrity → keeping information correct and unchanged by unauthorised users.
* Availability → being able to access information when needed.

Attack surface = all the possible ways someone could attack a system.

* Digital surface — websites, APIs, open ports and vulnerable software.
* Physical surface — USB devices, hardware and physical access.
* Human surface — phishing, weak passwords and insider threats.

Important security principles:
* Least privilege: only give necessary permissions.
* Defence in depth: more than one layer of security.
* Keep software updated and remove unnecessary services.
* Mirai → default passwords.
* WannaCry → importance of security patches
* Fail-safe defaults →  deny access unless explicitly permitted.
* Attack Surface Reduction (ASR) → Reducing the possible ways an attacker can access a system by removing unnecessary software, services and open ports.
* Network segmentation → Dividing a network into smaller sections to limit the spread of attacks.
* Prevention, detection, response, containment and recovery → Prevent attacks where possible, detect suspicious activity, respond to incidents, limit damage and restore normal operations.
* Common malware mechanisms include worms, which self-replicate across networks, trojans disguised as safe software, and ransomware, which locks data for payment. To maintain access, attackers use persistence techniques to survive reboots and Command and Control (C2) channels to remotely operate infected devices.
* CIA triad limitations: The CIA triad is a simplified security model that does not cover other important concepts, such as authenticity, accountability and privacy.

Lab 1: 
We worked with software inventory, patch management and vulnerability assessment.
1. Find installed software and versions.
2. Check available updates.
3. Look for known vulnerabilities.

note: Outdated software does not always mean vulnerable software. Check the exact version first.
### **Terminology Glossary**
* CVE: ID of a known vulnerability. Example CVE-2017-0144. It's related to NVD.
* CVSS: Vulnerability severity score. Example 9.8/10. It's related to Risk.
* Exploit: Code or a technique that takes advantage of a vulnerability. Example EternalBlue. It's related to Vulnerability, CVE.
* Attack Surface: All potential points through which a system can be attacked. Example Open network ports. It's related to ASR, vulnerabilities.
* Patch Management: The process of identifying, installing and managing software updates. Example Installing a security update for Windows. It's related to Hardening, vulnerabilities.
* Botnet: A network of compromised devices controlled by an attacker. Example Mirai botnet. It's related to C2, DDoS.
* Ransomware: Malware that locks or encrypts data and demands payment. Example WannaCry. It's related to Malware, encryption.
* DDoS: An attack that overwhelms a service with traffic from multiple sources. Example A botnet flooding a website with traffic. It's related to Botnet, availability.
* Least Privilege: Giving users and programs only the permissions they need to perform their tasks. Example: A regular user cannot install system software. It's related to Access control and authorisation.
* Defence in Depth: Using multiple layers of security so that if one fails, another can still protect the system. Example: Using a firewall, antivirus and multi-factor authentication. It's related to security controls.

### **Further Research**
Is severity the same as risk?
No. A vulnerability can have a high CVSS score, but the actual risk also depends on the system and its exposure. 
Source: [FIRST-CVSS](https://www.first.org/cvss/)

How did WannaCry spread, and how could it have been prevented?
WannaCry spread by exploiting a vulnerability in the Windows SMB protocol using EternalBlue. Applying the MS17-010 security patch, disabling SMBv1 where unnecessary and using network segmentation could have helped prevent or limit its spread. 
Source: [Microsoft-MS17-010 Security Bulletin](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010)

### **Online Resources**
* [NVD](https://nvd.nist.gov/): searching for CVEs and affected versions. Tags: CVE, vulnerabilities.
* [FIRST](https://www.first.org/cvss/): understanding CVSS scores. Tags: severity, CVSS.
* [CVE](https://www.cve.org/): Official catalogue of publicly disclosed vulnerabilities. Tags: CVE, vulnerabilities
* [CVEdetailes](https://www.cvedetails.com/): Vulnerability research by product and version; used in Lab 1. Tags: CVSS, assessment
* [Exploit-DB](https://www.exploit-db.com/): Archive of publicly documented exploits. Tags: Exploits, vulnerabilities
* [Homebrew Documentation](https://docs.brew.sh/): Documentation for software inventory and patch management commands. Tags: macOS, commands
* [Cloudflare-Mirai analysis](https://blog.cloudflare.com/inside-mirai-the-infamous-iot-botnet-a-retrospective-analysis/): Research resource for understanding the Mirai botnet. Tags: IoT, DDoS, malware. 


### **Tools & Commands**
Software inventory and updates
* `winget list`: It lists installed software. (OS: Windows, [WinGet documentation](https://learn.microsoft.com/en-us/windows/package-manager/winget/)).
* `winget upgrade`: It shows available upgrades. (OS: Windows, [WinGet documentation](https://learn.microsoft.com/en-us/windows/package-manager/winget/)).
* `system_profiler SPApplicationsDataType`: It lists applications and versions. (OS: macOS, Documentation: man system_profiler).
* `brew list --versions`: List installed Homebrew packages and version. (OS: macOS, Documentation: [Homebrew Manual](https://brew.sh/)).
* `softwareupdate --list`: Check available macOS updates. (OS: macOS, Documentation: `man softwareupdate`).Homebrew Manual
* `brew outdated`: List outdated Homebrew packages. (OS: macOS, Documentation: [Homebrew Manual](https://brew.sh/)).
* `brew update`: Refresh Homebrew package information. (OS: macOS, Documentation: [Homebrew Manual](https://brew.sh/)).
* `brew upgrade`: Upgrade outdated packages. (OS: macOS, Documentation: [Homebrew Manual](https://brew.sh/)).
* `brew cleanup`: Remove old package versions and stale downloads. (OS: macOS, Documentation: [Homebrew Manual](https://brew.sh/)).

