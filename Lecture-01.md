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

## Signature-based vs behaviour-based
Detection method | Explanation | Limitation
-- | -- | --
Signature-based | Identifies malware by matching known patterns. | May miss previously unknown malware.
Behaviour-based | Identifies suspicious activity performed by software. | Can incorrectly flag legitimate activity.

## Cyber defence domains
Domain | Purpose
-- | --
Anticipation | Identify vulnerabilities and threats before incidents occur.
Cyber domain | Protect technical systems and infrastructure.
Cognitive domain | Protect people from manipulation, social engineering and disinformation.



Lab 1: 
We worked with software inventory, patch management and vulnerability assessment.
1. Find installed software and versions.
2. Check available updates.
3. Look for known vulnerabilities.

note: Outdated software does not always mean vulnerable software. Check the exact version first.

### **Terminology Glossary**
[View in the central Terminology Glossary](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Terminology-Glossary#lecture-01--introduction-to-cyber-security)

| Term | Definition | Context / Example | Related Concepts | Source |
|---|---|---|---|---|
| CIA Triad | A simplified security model based on confidentiality, integrity and availability. | Protecting information from disclosure, unauthorised modification and disruption. | Security Goals, Authenticity, Privacy | [NIST](https://csrc.nist.gov/glossary) |
| Confidentiality | Protecting information from unauthorised access or disclosure. | Only authorised doctors can access patient records. | Encryption, Access Control | [NIST](https://csrc.nist.gov/glossary/term/confidentiality) |
| Integrity | Protecting information from unauthorised modification, destruction or forgery. | Preventing unauthorised changes to student grades. | Hashing, Authenticity | [NIST](https://csrc.nist.gov/glossary/term/integrity) |
| Availability | Ensuring systems and information are accessible to authorised users when needed. | Keeping a website operational during heavy traffic. | DDoS, Recovery | [NIST](https://csrc.nist.gov/glossary/term/availability) |
| Attack Surface | All potential points through which a system can be attacked, including digital, physical and human surfaces. | Open ports, unprotected USB devices and phishing. | ASR, Vulnerability | [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Attack_Surface_Analysis_Cheat_Sheet.html) |
| Attack Surface Reduction (ASR) | Reducing the number of potential points through which a system can be attacked. | Removing unnecessary software and disabling unused services. | Hardening, Attack Surface | [OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Attack_Surface_Analysis_Cheat_Sheet.html) |
| Least Privilege | Giving users and processes only the permissions they need, for only as long as necessary. | A backup account can read files but cannot modify them. | Authorisation, Access Control | [NIST](https://csrc.nist.gov/glossary/term/least_privilege) |
| Fail-Safe Defaults | Denying access by default and granting it only when explicitly permitted. | A new user account initially has no access permissions. | Least Privilege, Access Control | [Saltzer and Schroeder](https://www.cs.virginia.edu/~evans/cs551/saltzer/) |
| Defence in Depth | Using multiple layers of security so that other controls can provide protection if one fails. | Using a firewall, antivirus and multi-factor authentication. | Security Controls, ASR | [NIST](https://csrc.nist.gov/glossary/term/defense_in_depth) |
| Network Segmentation | Dividing a network into separate sections and controlling communication between them. | Separating employee devices from production servers. | Firewall, Containment | [CIS Controls](https://www.cisecurity.org/controls) |
| Hardening | Improving system security by reducing weaknesses and applying secure configurations. | Disabling unnecessary services and installing security updates. | ASR, Patch Management | [CIS Controls](https://www.cisecurity.org/controls) |
| Vulnerability | A weakness that can be exploited to compromise a system. | A software flaw allowing unauthorised access. | CVE, Exploit, Risk | [NIST](https://csrc.nist.gov/glossary/term/vulnerability) |
| Exploit | Code or a technique that takes advantage of a vulnerability. | EternalBlue exploited a vulnerability in Windows SMB. | Vulnerability, CVE | [NIST](https://csrc.nist.gov/glossary/term/exploit) |
| Risk | The potential for harm, considering the likelihood and impact of an adverse event.| An installed vulnerable software version exposed to the Internet may increase security risk. | Vulnerability, Threat, CVSS | [NIST](https://csrc.nist.gov/glossary/term/risk) |
| CVE (Common Vulnerabilities and Exposures) | A system for identifying and cataloguing publicly disclosed vulnerabilities. A CVE ID uniquely identifies a vulnerability, while a CVE record contains information describing it. | CVE-2017-0144 identifies a known Windows SMB vulnerability. | NVD, CVSS, Vulnerability | [CVE Program](https://www.cve.org/) |
| CVSS (Common Vulnerability Scoring System) |A standardised system for measuring vulnerability severity on a scale from 0 to 10. Severity does not equal actual risk, which also depends on exposure and the affected environment. | A CVSS base score of 9.8 indicates critical severity, but the affected software version must be checked. | CVE, Risk, NVD | [FIRST](https://www.first.org/cvss/) |
| NVD (National Vulnerability Database) | A database maintained by NIST that provides additional information and analysis of CVE records. | Looking up vulnerability severity and affected products. | CVE, CVSS | [NVD](https://nvd.nist.gov/) |
| Vulnerability Assessment | The process of identifying and evaluating security weaknesses in systems. | Comparing installed software versions against known vulnerability records. | CVE, Software Inventory | [NIST](https://csrc.nist.gov/glossary/term/vulnerability_assessment) |
| Software Inventory | A record of installed software and its versions. | Listing installed packages using Homebrew. | Vulnerability Assessment, Patch Management | [CIS Control 2](https://www.cisecurity.org/controls/inventory-and-control-of-software-assets) |
| Patch Management | The process of identifying, prioritising, acquiring, installing and verifying software updates. | Installing security updates and verifying their successful installation. | Hardening, Vulnerability Assessment | [NIST SP 800-40 Rev. 4](https://csrc.nist.gov/pubs/sp/800/40/r4/final) |
| Mitigation | A measure that reduces the likelihood or impact of a security threat or vulnerability. | Disabling a vulnerable service until a patch is available. | Risk, Hardening | [NIST](https://csrc.nist.gov/glossary) |
| Malware | Software intentionally designed to harm, disrupt or compromise systems. | A malicious program encrypting personal files. | Worm, Trojan, Ransomware | [NIST](https://csrc.nist.gov/glossary/term/malware) |
| Worm | Self-replicating malware that spreads between systems without needing to attach itself to another program. | Morris Worm (1988). | Malware, Propagation | [NIST](https://csrc.nist.gov/glossary/term/worm) |
| Trojan | Malware disguised as legitimate or useful software. | A malicious program presented as a trusted software installer. | Malware, Social Engineering | [NIST](https://csrc.nist.gov/glossary/term/trojan_horse) |
| Ransomware | Malware that encrypts data or restricts access to systems and demands payment. | WannaCry (2017). | Malware, Encryption, Availability | [CISA](https://www.cisa.gov/stopransomware) |
| Botnet | A network of compromised devices remotely controlled by an attacker. | Mirai botnet (2016). | C2, DDoS, IoT | [Cloudflare](https://blog.cloudflare.com/inside-mirai-the-infamous-iot-botnet-a-retrospective-analysis/) |
| DDoS (Distributed Denial of Service) | An attack using multiple distributed sources to disrupt a service and make it unavailable to legitimate users. | A botnet flooding a website with traffic. | Botnet, Availability | [NIST](https://csrc.nist.gov/glossary/term/distributed_denial_of_service) |
| Command and Control (C2) | Communication mechanisms used by attackers to remotely control compromised systems. | Infected devices receiving instructions from an attacker-controlled server. | Botnet, Malware | [MITRE ATT&CK](https://attack.mitre.org/tactics/TA0011/) |
| Persistence | Techniques used to maintain access to a compromised system over time, including after restarts. | Malware automatically starting after a system reboot. | Malware, Rootkit, C2 | [MITRE ATT&CK](https://attack.mitre.org/tactics/TA0003/) |
| Incident Response | Organised activities for detecting, responding to, containing and recovering from security incidents. | Detecting malware, isolating an infected computer and restoring files from backups. | Detection, Containment, Recovery | [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) |
| Authenticity | Assurance that information, identities or messages are genuine. | Verifying the sender of a digitally signed email. |Integrity, Authentication | [NIST](https://csrc.nist.gov/glossary/term/authenticity) |
| Non-repudiation | Providing evidence that prevents someone from falsely denying an action they performed. | A digital signature provides evidence that a document was signed. | Digital Signature, Authenticity | [NIST](https://csrc.nist.gov/glossary/term/non_repudiation) |
| Accountability | The ability to trace actions to the responsible individual or entity. | Audit logs identify who modified a file. | Auditing, Logging                         | [NIST](https://csrc.nist.gov/glossary/term/accountability) |
| Privacy | Protecting individuals' personal information and ensuring its appropriate collection, use and disclosure. | Collecting only necessary personal information from customers. | Confidentiality, Data Protection | [NIST Privacy Framework](https://www.nist.gov/privacy-framework) |
| Phishing | A deceptive attempt to obtain sensitive information or persuade someone to perform an unsafe action. | A fraudulent email requesting login credentials. | Social Engineering, Spoofing | [NIST](https://csrc.nist.gov/glossary/term/phishing) |
| Social Engineering | Manipulating people into revealing information or performing actions that compromise security. | Someone impersonating IT support to obtain a password. | Phishing, Human Attack Surface | [NIST](https://csrc.nist.gov/glossary/term/social_engineering) |
| Spoofing | Falsifying an identity or source to appear legitimate. | An email appearing to come from a trusted sender. | Phishing, Authenticity | [NIST](https://csrc.nist.gov/glossary/term/spoofing) |
| Zero-Day Vulnerability | A vulnerability that is unknown to those responsible for fixing it when discovered or exploited. | A previously unknown software flaw exploited before a fix is available. | Vulnerability, Exploit, Patch Management | [NIST Glossary](https://csrc.nist.gov/glossary) |
| Attack Vector | A method or path through which an attacker attempts to compromise a system. | A malicious email attachment used to deliver malware. | Attack Surface, Exploit, Phishing | [NIST Glossary](https://csrc.nist.gov/glossary) |
| Containment | Actions taken to limit the spread and impact of a security incident. | Disconnecting an infected computer from the network. | Incident Response, Network Segmentation | [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) |
| Recovery | Restoring affected systems, data and services to normal and secure operation after an incident. | Restoring encrypted files from clean backups. | Availability, Incident Response, Backups | [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) |
| Bug bounty | Reward offered for responsibly reporting security vulnerabilities. | A researcher receives a reward for reporting a vulnerability through an authorised programme. | Responsible Disclosure, Vulnerability, Ethical Hacking | Lecture 01 slides |
| Honeypot | Decoy system designed to attract and detect malicious activity. | A decoy server alerts security teams when suspicious activity is detected. | Cyber Defence, Threat Detection, Monitoring | Lecture 01 slides |
| Threat intelligence | Information used to understand and defend against cybersecurity threats. | A security team monitors information about emerging threats to improve its defences. | Cyber Defence, Risk Assessment, Vulnerability Assessment | Lecture 01 slides |
| Signature-based detection | Detection using known malware patterns. | Antivirus software identifies malware by matching it against known signatures. | Malware, Antivirus, Threat Detection | Lecture 01 slides |
| Behaviour-based detection | Detection using suspicious software activity. | Security software detects a program unexpectedly encrypting many files. | Malware, Ransomware, Threat Detection | Lecture 01 slides |
| IoT | Internet-connected physical devices. | Smart cameras and sensors connected to a network may become targets of cyberattacks. | Botnet, Mirai, Attack Surface | Lecture 01 slides |
| Zero Trust | Security model based on explicit verification rather than implicit trust. | Users and devices must be verified before accessing organisational resources. | Authentication, Authorisation, Least Privilege | Lecture 01 slides |
| Corporate espionage | Obtaining confidential business information without authorisation. | A company’s confidential research or trade secrets are stolen. | Confidentiality, Insider Threat, Information Disclosure | Lecture 01 slides (related concept: trade secrets) |
| Security awareness | Educating users about security risks and safe practices. | Employees receive training on recognising suspicious emails and reporting phishing attempts. | Social Engineering, Phishing, Human Attack Surface | Lecture 01 slides |
| Forgery | Fraudulent creation or alteration of information. | A financial document is fraudulently modified to contain incorrect payment information. | Integrity, Authenticity, Non-repudiation | Lecture 01 slides |



### **Further Research**

**1. Why is patch management alone insufficient to secure a computer system?**

**Answer:**
Patch management fixes known software vulnerabilities, but it does not protect against every security threat. Weak passwords, phishing, physical access and incorrect configurations can still put a system at risk. Other security measures, such as least privilege, network segmentation and attack surface reduction, are also necessary.

**Example:**
A fully updated computer can still be compromised if a user reveals their password through phishing.

**Connection to the course:**
This question connects patch management in Lab 1 with attack surface reduction and defence in depth from Lecture 01.

**Resources:**
- [OWASP - Attack Surface Analysis Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Attack_Surface_Analysis_Cheat_Sheet.html)
- Lecture 01 slides
- Lab 1 

**2. Why does a high CVSS score not necessarily mean a high security risk?**

**Answer:**
CVSS measures the severity of a vulnerability on a scale from 0 to 10. However, actual security risk also depends on the affected software version, system exposure, potential impact and existing security controls. Therefore, CVSS scores should not be the only factor used when prioritising security updates.

**Example:**
A critical vulnerability in an isolated system may present less immediate risk than a lower-severity vulnerability in an internet-facing system.

**Connection to the course:**
This question connects vulnerability assessment, CVE, CVSS and patch management with the software inventory and vulnerability checks performed in Lab 1.

**Resources:**
- [FIRST - CVSS Specification](https://www.first.org/cvss/)
- [NVD - National Vulnerability Database](https://nvd.nist.gov/)
- [CVE Details](https://www.cvedetails.com/)
- Lecture 01 slides
- Lab 1 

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

