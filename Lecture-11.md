
# Lecture 11: Principles of Defense

## Lecture Notes

Cybersecurity defense focuses on protecting systems, data and services against potential threats. Defenders must consider multiple attack paths, while attackers only need to find one successful path.

Effective defense requires a balance between security, usability, cost and risk. Security should be integrated into the design of a system rather than added afterwards.

The main objectives of defense are to prevent attacks, detect security incidents, minimize their impact and ensure that systems can recover when defenses fail.

**Economics of Defense**

The main goals of cybersecurity defense are based on the CIA triad:

- **Confidentiality:** Prevent unauthorized access to information.
- **Integrity:** Prevent or detect unauthorized modification of information.
- **Availability:** Ensure that systems and data remain accessible to legitimate users.

**Security vs. Usability**

Security measures should be psychologically acceptable to users. Overly restrictive security policies may encourage users to bypass them, potentially introducing additional vulnerabilities.

For example, requiring users to change their passwords every day may encourage predictable passwords, password reuse or writing passwords down.

Effective security should protect systems without unnecessarily restricting legitimate users.

**Risk Management**

Risk can be expressed as:

**Risk = Likelihood × Impact**

Likelihood depends on the threats facing a system and the vulnerabilities that can be exploited.

Risk can be reduced by lowering either the likelihood or the impact of an incident.

For example, patching vulnerabilities reduces the likelihood of a successful ransomware attack, while maintaining backups reduces the potential impact.

| Strategy | Description | Example |
|---|---|---|
| Mitigate | Reduce likelihood or impact | Patching software or maintaining backups |
| Avoid | Remove the activity causing the risk | Avoid storing customer credit card information |
| Accept | Accept the remaining risk | When mitigation costs outweigh the expected benefit |
| Transfer | Shift some of the risk to a third party | Cybersecurity insurance |

Security decisions should involve a cost-benefit analysis. Purchasing a $5,000 lock to protect a $50 bicycle would generally not be a reasonable investment.

The cost of implementing a security measure should be considered alongside the risk it reduces.

**Security Design Principles**

Security should be considered throughout the design and development of a system.

Saltzer and Schroeder introduced several fundamental security design principles in their 1975 paper, *The Protection of Information in Computer Systems*.

| Principle | Description | Example |
|---|---|---|
| Least Privilege | Grant only the permissions necessary to perform a task | Do not run a web server as root |
| Fail-Safe Defaults | Deny access unless explicitly permitted | Firewall allowlists |
| Economy of Mechanism | Keep systems as simple as possible | Avoid unnecessary implementation complexity |
| Complete Mediation | Verify authorization whenever a resource is accessed | Check permissions on every protected request |
| Open Design | Security should not depend on keeping the implementation secret | Public cryptographic algorithms with secret keys |

These principles reduce either the likelihood or the impact of security incidents.

Least privilege reduces the potential damage caused by a compromised account or application. Fail-safe defaults reduce the likelihood of accidentally granting unauthorized access.

Complex systems are generally more difficult to understand, maintain and secure, making simplicity an important aspect of security design.

**Defense in Depth**

Defense in depth is the practice of implementing multiple layers of security so that the failure of one control does not necessarily compromise the entire system.

No individual security measure is completely reliable. Multiple layers can prevent, detect or limit the impact of an attack.

**Layers of Defense**

| Layer | Examples |
|---|---|
| Physical | Locks and restricted access to server rooms |
| Network | Firewalls, VPNs, IDS and network segmentation |
| Host and Endpoint | Antivirus, monitoring and system hardening |
| Application | Input validation, secure coding and access control |
| Data | Encryption, password hashing and backups |
| Administrative | Security policies, training and risk assessments |

For example, if a laptop is stolen, physical security has failed. However, full-disk encryption can still protect the information stored on the device.

**Types of Security Controls**

Security controls can also be categorized according to their purpose.

| Control | Purpose | Example |
|---|---|---|
| Preventive | Prevent security incidents | Firewalls and access control |
| Detective | Identify suspicious activity or incidents | IDS and log monitoring |
| Corrective | Reduce damage and support recovery | Backups and system restoration |

Collecting logs alone is not sufficient. Logs must also be monitored and reviewed to identify suspicious activity.

**Password Storage**

Passwords should never be stored in plaintext. Instead, applications should use salted hashes and deliberately slow password hashing algorithms.

Suitable password hashing algorithms include:

- Argon2id (recommended)
- scrypt (alternative)
- bcrypt (primarily for legacy systems)

A unique salt prevents identical passwords from producing identical stored hashes and makes precomputed attacks less effective.

Slow password hashing algorithms increase the computational effort required to guess passwords.

Password storage demonstrates defense in depth:

1. Protect the database from unauthorized access.
2. Use salted password hashes to slow down password cracking if the database is compromised.
3. Detect the breach and reset affected passwords before they can be abused.

Password hashing does not make password recovery impossible. Its purpose is to increase the time and effort required to recover passwords.

**Patch Management**

Patch management is the continuous process of identifying, prioritizing, testing and installing software updates.

Important practices include:

- Maintain an inventory of systems and software.
- Assign responsibility for each system.
- Prioritize vulnerabilities based on exposure and exploit availability.
- Test updates before deploying them to production.
- Document exceptions and review them regularly.

A CVSS score alone should not determine patching priority. A vulnerability affecting an internet-facing system may require more immediate attention than a vulnerability affecting an isolated internal system.

Installing updates can also introduce risk, since new software versions may contain bugs or disrupt existing services.

**Standards, Frameworks and Checklists**

Security frameworks and checklists provide structured approaches to cybersecurity.

They help organizations avoid overlooking important security measures while supporting auditing, training and consistent procedures.

| Standard or Framework | Purpose |
|---|---|
| ISO/IEC 27000 Series | Information security management and governance |
| NIST Cybersecurity Framework | Managing cybersecurity risks |
| CIS Controls | Practical cybersecurity safeguards |
| OWASP Top 10 | Awareness of major web application security risks |

The NIST Cybersecurity Framework 2.0 consists of six core functions: Govern, Identify, Protect, Detect, Respond and Recover.

Organizations may also be subject to legal and regulatory requirements depending on their industry and location.

| Regulation | Purpose |
|---|---|
| GDPR | Protection of personal data |
| NIS2 | Cybersecurity requirements for essential and important entities |
| Cyber Resilience Act | Security requirements for products with digital elements |
| DORA | Digital operational resilience in the financial sector |
| HIPAA | Protection of health information in the United States |

**Incident Response and Recovery**

Security incidents can occur even when multiple defensive measures are in place. Organizations should therefore prepare for incidents before they happen.

An Incident Response Plan (IRP) should establish:

- Who is responsible for responding to incidents.
- How affected individuals are contacted.
- Which systems should be isolated or shut down.
- How evidence is collected and preserved.
- How systems are safely restored.

The main priorities during a security incident are:

1. Contain the incident and reduce its impact.
2. Preserve evidence and investigate the cause.
3. Address the underlying vulnerabilities.
4. Restore normal operations.

Logs should be stored off-host, preferably in protected append-only storage, to reduce the risk of an attacker deleting or modifying evidence.

Incident response plans and emergency contact information should remain accessible even when primary systems are unavailable.

For example, if a ransomware attack makes internal systems inaccessible, an organization may also lose access to employee contact information. Maintaining an independent and securely stored copy of this information can support incident response.

**Availability**

Availability can be affected without an attacker gaining access to confidential information.

Common threats to availability include:

- Denial-of-Service (DoS) attacks.
- Distributed Denial-of-Service (DDoS) attacks.
- Resource exhaustion.
- Hardware failure.
- Failure of external dependencies.

| Defensive Measure | Purpose |
|---|---|
| Rate Limiting | Restrict excessive requests |
| Redundancy | Reduce dependence on individual components |
| Spare Capacity | Handle unexpected increases in demand |
| Failover | Switch to an alternative system when the primary system fails |

External dependencies can also introduce availability risks. For example, if an external authentication provider becomes unavailable, users may be unable to access otherwise functional systems.

**Recovery Objectives**

Recovery objectives define how much data loss and downtime an organization can tolerate.

| Term | Definition |
|---|---|
| Recovery Point Objective (RPO) | Maximum acceptable data loss, measured in time |
| Recovery Time Objective (RTO) | Maximum acceptable time to restore a system |

For example, an RPO of 24 hours means that losing more than 24 hours of data is unacceptable.

An RTO of two hours means that the system should be restored within two hours.

These objectives influence backup frequency, infrastructure design and recovery procedures.

**The 3-2-1 Backup Rule**

The 3-2-1 backup rule provides a general approach to protecting data:

- Maintain 3 copies of the data.
- Use 2 different types of storage media.
- Keep 1 copy off-site.

Offline and immutable backups provide additional protection against ransomware.

An off-site backup may still be vulnerable if an attacker gains access to the credentials used to manage it. Offline backups reduce this risk by remaining disconnected from accessible systems.

Backups must also be tested regularly to ensure that the data can actually be restored.

**Ethical Hacking and Responsible Disclosure**

Capture the Flag (CTF):

CTFs provide controlled and authorized environments where participants can develop cybersecurity skills.

Two common formats are:

| Format | Description |
|---|---|
| Jeopardy | Participants solve individual cybersecurity challenges to obtain flags |
| Attack-Defense | Teams defend their own systems while attempting to capture flags from competing teams |

Examples of CTF and cybersecurity training platforms include picoCTF, TryHackMe, Hack The Box and OverTheWire.

Attack-defense competitions demonstrate the importance of balancing security and availability. Disabling a vulnerable service may prevent an attack, but it also makes the service unavailable to legitimate users.

**Bug Bounties**

Bug bounty programs allow independent security researchers to discover and responsibly report vulnerabilities, potentially receiving financial rewards.

Examples of bug bounty platforms include:

- HackerOne
- Bugcrowd
- Intigriti
- Defend Iceland

Participants must follow the rules of engagement and remain within the authorized scope.

Vulnerabilities should be reported through appropriate disclosure channels, such as the system owner or CERT-IS in Iceland.

Security testing must only be performed with appropriate authorization. Discovering a vulnerability does not automatically grant permission to exploit it or access private information.

**Zero Trust**

Zero Trust is a security model based on the principle:

**Never trust, always verify.**

Traditional perimeter-based security focuses on protecting the boundary between internal and external networks.

Zero Trust removes the assumption that a user or device should be trusted simply because it is located inside a protected network.

Access to resources must be authenticated and authorized regardless of network location.

Common mechanisms include:

- Short-lived access tokens.
- Scoped permissions.
- Device verification.
- Strong authentication.
- Encrypted communication.

Zero Trust applies the principle of complete mediation at a network scale.

This approach is particularly relevant to modern environments involving cloud services, remote work and distributed systems.

## Connections to Previous Lectures

| Previous Topic | Connection |
|---|---|
| Operating Systems | Least privilege, user permissions and system hardening |
| Cryptography | Encryption, password hashing and open design |
| Computer Networks | Firewalls, VPNs, IDS and Zero Trust |
| Web Security | Input validation, authorization and complete mediation |
| Vulnerability Assessment | CVEs, CVSS and patch management |
| OSINT | Understanding threats and responsible disclosure |

The principles covered in this lecture are also applicable to the Defend the Flag lab, particularly log monitoring, vulnerability mitigation, backups, incident response and maintaining service availability.


## Terminology Glossary
[View in the central Terminology Glossary](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Terminology-Glossary#lecture-11---principles-of-defense)

| Term | Definition | Context / Example | Related Concepts | Source |
| --- | --- | --- | --- | --- |
| Risk | The combination of the likelihood and impact of a security incident. | An unpatched internet-facing application may have a high risk of compromise. | Threat, Vulnerability, Risk Management | Lecture 11 slides |
| Threat | A potential cause of harm to a system, organization or its data. | Ransomware is a threat to data and service availability. | Risk, Vulnerability, Threat Actor | Lecture 11 slides |
| Vulnerability | A weakness in a system that can be exploited. | An application missing authorization checks may expose private information. | Threat, Exploit, Risk | Lecture 11 slides; Lab 11 |
| Defense in Depth | A security approach that uses multiple complementary layers of protection. | Full-disk encryption protects information even if a laptop is stolen. | Security Controls, Risk Mitigation | Lecture 11 slides |
| Least Privilege | Granting users and programs only the permissions necessary to perform their tasks. | A web application should run under a restricted service account rather than as root. | Authorization, Access Control | Lecture 11 slides; Lab 11; [Saltzer and Schroeder](https://www.cs.virginia.edu/~evans/cs551/saltzer/) |
| Fail-Safe Defaults | Denying access unless permission has been explicitly granted. | A firewall blocks traffic by default and permits only approved connections. | Access Control, Authorization | Lecture 11 slides; [Saltzer and Schroeder](https://www.cs.virginia.edu/~evans/cs551/saltzer/) |
| Economy of Mechanism | Keeping security mechanisms and system designs as simple as possible. | Reducing unnecessary complexity makes security controls easier to review and maintain. | Secure Design, Attack Surface | Lecture 11 slides; [Saltzer and Schroeder](https://www.cs.virginia.edu/~evans/cs551/saltzer/) |
| Complete Mediation | Checking authorization every time a protected resource is accessed. | A web application verifies resource ownership on every protected request. | Authorization, Access Control, Zero Trust | Lecture 11 slides; Lab 11; [Saltzer and Schroeder](https://www.cs.virginia.edu/~evans/cs551/saltzer/) |
| Open Design | A principle stating that security should not depend on keeping the system's design or implementation secret. | Public cryptographic algorithms remain secure when their secret keys are protected. | Cryptography, Secure Design, Security by Obscurity | Lecture 11 slides; [Saltzer and Schroeder](https://www.cs.virginia.edu/~evans/cs551/saltzer/) |
| IDS (Intrusion Detection System) | A system that monitors activity to detect suspicious behaviour or potential security incidents. | An IDS generates an alert when suspicious network activity is detected. | Detective Controls, Monitoring, Network Security | Lecture 11 slides |
| IRP (Incident Response Plan) | A documented plan defining responsibilities and procedures for responding to security incidents. | A team follows predefined procedures to contain an incident, preserve evidence and restore services. | Incident Response, Containment, Recovery | Lecture 11 slides; Lab 11 |
| RPO (Recovery Point Objective) | The maximum acceptable amount of data loss, measured in time. | An RPO of 15 minutes means that losing more than 15 minutes of data is unacceptable. | Backups, Data Recovery, RTO | Lecture 11 slides |
| RTO (Recovery Time Objective) | The target maximum time allowed to restore a system or service after a disruption. | An RTO of two hours means that the service should be restored within two hours. | Availability, Disaster Recovery, RPO | Lecture 11 slides |
| Redundancy | Using additional components or resources to reduce dependence on a single component. | Multiple servers provide the same service so that one server failure does not interrupt availability. | Availability, Failover, Resilience | Lecture 11 slides |
| Failover | Switching to an alternative system or component when the primary one fails. | A standby server takes over when the primary server becomes unavailable. | Redundancy, Availability, Recovery | Lecture 11 slides |
| Rate Limiting | Restricting the number or frequency of requests within a specified period. | A login service limits repeated authentication attempts to reduce abuse. | DoS, Resource Exhaustion, Authentication | Lecture 11 slides; Lab 11 |
| Immutable Backup | A backup that cannot be modified or deleted during a defined retention period. | Protected backups remain unchanged even if an administrator account is compromised. | Ransomware, Offline Backup, Recovery | Lecture 11 slides |
| Zero Trust | A security model that grants no implicit trust based on network location and requires access requests to be verified. | Users and devices must be authenticated and authorized before accessing protected resources. | Complete Mediation, Least Privilege, Authentication | Lecture 11 slides; [BeyondCorp](https://research.google/pubs/pub43231/) |
| Responsible Disclosure | Reporting discovered vulnerabilities through appropriate channels and allowing time for remediation before coordinated publication. | A researcher reports a vulnerability to the system owner or CERT-IS. | Coordinated Disclosure, Bug Bounty, Ethical Hacking | Lecture 11 slides; [CERT-IS](https://cert.is/) |
| Rules of Engagement | Rules defining the authorized scope, limitations and permitted activities of security testing. | Participants in a CTF may only test explicitly authorized systems during permitted periods. | Authorization, Scope, Ethical Hacking, CTF | Lecture 11 slides; Lab 11 |


## Tools & Commands

The following commands are practical examples of tools relevant to defensive security, monitoring, backups and patch management.

| Tool | Command | Purpose | Environment | Documentation |
|---|---|---|---|---|
| tail | `tail -f access.log` | Monitor new log entries in real time. | Linux | [Manual](https://man7.org/linux/man-pages/man1/tail.1.html) |
| grep | `grep "ERROR" application.log` | Find relevant entries in log files. | Linux | [Manual](https://man7.org/linux/man-pages/man1/grep.1.html) |
| sha256sum | `sha256sum backup.tar` | Calculate a checksum for comparison against a trusted reference. | Linux | [Manual](https://man7.org/linux/man-pages/man1/sha256sum.1.html) |
| tar | `tar -czf backup.tar.gz directory/` | Create a compressed archive for backup purposes. | Linux | [Manual](https://man7.org/linux/man-pages/man1/tar.1.html) |
| apt | `apt list --upgradable` | Identify packages with available updates based on local package information. | Debian/Ubuntu | [Manual](https://manpages.debian.org/stable/apt/apt.8.en.html) |


## Additional Research

**Google's BeyondCorp Architecture**

Google's BeyondCorp architecture provides an example of implementing Zero Trust in an enterprise environment.

**What makes a device trusted?**

Device trust is determined through device identity, inventory records, security configuration and patch status. Trust levels can change over time depending on the state of the device.

**Which security design principle does the access proxy embody?**

Complete mediation, because authorization is evaluated for each request to protected applications.

**Which security design principle might the proxy violate?**

Potentially economy of mechanism, because centralized access control introduces additional architectural complexity.

**What potential single point of failure does the architecture introduce?**

The access proxy and centralized access control infrastructure may become critical dependencies if sufficient redundancy is not implemented.

**How could this affect incident response and recovery?**

An outage could prevent legitimate users and incident response teams from accessing essential resources. Redundancy, failover mechanisms and independent emergency access procedures can reduce this risk.

Source: [BeyondCorp: A New Approach to Enterprise Security (2014)](https://research.google/pubs/beyondcorp-a-new-approach-to-enterprise-security/)


## Discussion Questions

- Why can overly restrictive security policies reduce overall security?
- How does least privilege reduce the impact of a compromised application?
- Why is password hashing insufficient without breach detection?
- Why should patching priority not be determined solely by CVSS scores?
- Why are offline backups particularly important against ransomware?
- How can an organization maintain availability while responding to a security incident?
- What are the advantages and limitations of Zero Trust compared to traditional perimeter-based security?

## Online Resources

| Resource | Description |
|---|---|
| [Saltzer and Schroeder (1975)](https://www.cs.virginia.edu/~evans/cs551/saltzer/) | Fundamental security design principles. |
| [BeyondCorp](https://research.google/pubs/beyondcorp-a-new-approach-to-enterprise-security/) | Google's approach to Zero Trust. |
| [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) | Cybersecurity risk management. |
| [CIS Controls](https://www.cisecurity.org/controls) | Practical security safeguards. |
| [OWASP Top 10](https://owasp.org/projects/top-ten) | Common web application security risks. |
| [OWASP Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) | Secure password hashing and storage practices. |
| [CERT-IS](https://cert.is/) | Icelandic computer emergency response team. |
| [Have I Been Pwned](https://haveibeenpwned.com/) | Checking exposure in known data breaches. |


## References

- L11 – Principles of Defense, lecture materials, December 7, 2026.
- Saltzer, J. H. and Schroeder, M. D. (1975). The Protection of Information in Computer Systems.
- Ward, R. and Beyer, B. (2014). BeyondCorp: A New Approach to Enterprise Security.
