## Lecture 01 - Introduction to Cyber Security

| Research Question | Main Findings |
|---|---|
| Why is patch management alone insufficient to secure a computer system? | Security updates must be combined with attack surface reduction, least privilege and defence in depth. |
| Why does a high CVSS score not necessarily mean a high security risk? | Vulnerability severity must be considered alongside system exposure, affected software versions and existing security controls. |

[View full research questions, answers, examples and sources in Lecture 01](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Lecture-01#further-research)


## Lecture 02 - Virtualization

| **Research Question** | **Main Findings** |
| --- | --- |
| How do Meltdown, Spectre and Downfall differ, and how do they challenge isolation between virtual machines? | These attacks exploit different CPU mechanisms and demonstrate that software isolation alone cannot prevent information leakage through shared hardware. Mitigations include microcode updates, restricted hardware sharing and dedicated hosts. |
| Can container images be trusted, and what are the limitations of image security controls? | Container images can be compromised throughout the software supply chain. Provenance provides evidence of origin, signatures verify authenticity and integrity, digest pinning prevents unexpected image changes, and scanning identifies known security issues. None of these controls alone guarantees image security. |

[View full research questions, answers, examples and sources in Lecture 02](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Lecture-02#additional-research)

### Downfall and meltdown attacks Additional Resources

- [Downfall](https://downfall.page/)
- [Meltdown and Spectre](https://meltdownattack.com/)


## Lecture 03 - Command Line Interface

| **Research Question** | **Main Findings** |
| --- | --- |
| How can wildcard injection attacks be prevented? | Use the option terminator `--`, quote variables, inspect files before destructive operations and follow least privilege. Quoting alone does not prevent option injection. |
| Why is executing remote scripts dangerous, and how can their integrity be verified? | Compromised remote scripts can execute malicious code. Download and review scripts, verify trusted checksums and digital signatures, and avoid unnecessary root privileges. The 2025 tj-actions/changed-files compromise demonstrates this supply-chain risk. |
| Why is sudo safer than logging in as root directly? | Sudo supports least privilege by allowing controlled elevation of permissions. Its audit logs improve accountability, but overly permissive rules can undermine security. |
| How does PATH hijacking work, and how can it be prevented? | Unsafe executable search paths can cause unintended programs to run. Trusted directories, absolute paths and restrictive permissions reduce this risk. |
| Why can filenames beginning with a dash cause problems? | Programs may interpret filenames beginning with a dash as options. The option terminator `--` or an explicit relative path prevents this ambiguity. |

[View full research questions, answers, examples and sources in Lecture 03](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Lecture-03#additional-research)

### Root vs Sudo Additional Resources

- [Sudo vs Root](https://medium.com/@kshakirat0/demystifying-the-difference-between-sudo-and-root-in-linux-9ac4c4ea3f86)
- [Principle of Least Privilege](https://www.ibm.com/think/topics/principle-of-least-privilege)
- [Sudo Manual](https://www.sudo.ws/docs/man/sudo.man/)
- [GitHub Security Advisory – CVE-2025-30066](https://github.com/advisories/GHSA-MRRH-FWG8-R2C3)
- [GNU Bash Manual](https://www.gnu.org/software/bash/manual/bash.html)


## Lecture 04 - Operating Systems

| **Research Question** | **Main Findings** |
| --- | --- |
| What is the risk of granting students unrestricted sudo access to find, and what should be granted instead? | Unrestricted sudo access violates the principle of least privilege and may allow unauthorized privileged operations. Restricted read-only access, group permissions or ACLs can provide the necessary access without granting root privileges. |
| How can SUID privilege escalation be prevented? | Remove unnecessary SUID permissions, regularly audit privileged executables, restrict write access, keep programs updated and apply least privilege. |
| How do DMA attacks work, and why are traditional operating system security controls insufficient? | DMA attacks abuse hardware access to physical memory. Operating system permissions and disk encryption alone cannot prevent unauthorized access to sensitive information already present in memory. |
| How can computers be protected against DMA attacks and Thunderspy vulnerabilities? | Mitigations include IOMMU-based memory protection, Kernel DMA Protection, firmware updates, physical security and restrictions on external interfaces. Spycheck can assess whether a computer is affected. The effectiveness of protection depends on the hardware and configuration. |
| Why is a content hash alone insufficient for file integrity monitoring? | A content hash detects changes to file contents but not permissions or ownership. AIDE can monitor both content hashes and selected file metadata. |
| What are the limitations of AIDE? | AIDE only monitors configured files and attributes, cannot identify who made changes, may miss temporary changes and requires a protected baseline database. |
| Why should file integrity monitoring be combined with logging and auditing? | File integrity monitoring detects what changed, while logging and auditing provide information about events, users and operations. Combining these mechanisms improves security monitoring and forensic investigations. |

[View full research questions, answers, examples and sources in Lecture 04](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Lecture-04#additional-research)

### Additional Resources

- [Sudo Documentation](https://www.sudo.ws/docs/man/sudoers.man/)
- [Linux ACL Manual](https://man7.org/linux/man-pages/man5/acl.5.html)
- [Linux Mount Manual](https://man7.org/linux/man-pages/man8/mount.8.html)
- [Thunderspy](https://thunderspy.io/)
- [Microsoft Kernel DMA Protection](https://learn.microsoft.com/en-us/windows/security/hardware-security/kernel-dma-protection-for-thunderbolt)
- [AIDE Documentation](https://aide.github.io/)
- [Linux Audit Manual](https://man7.org/linux/man-pages/man8/auditctl.8.html)


## Lecture 05 - Cryptography

| **Research Question** | **Main Findings** |
| --- | --- |
| What check could have detected the weak eMudhra private keys? | Weak-key screening and secure key generation procedures could have detected predictable keys. Normal certificate validation does not guarantee that private keys were generated with sufficient randomness. |
| Why is a password manager's master password not subject to the work-factor argument in the same way? | Password managers can often tolerate a higher key derivation cost because vault unlocking occurs less frequently. However, offline password guessing remains a threat, making strong master passwords and appropriate work factors essential. |
| Which cryptographic mechanisms are threatened by quantum computing? | Traditional RSA, Diffie-Hellman and elliptic-curve cryptography are seriously threatened. Symmetric encryption and hashing are less affected but require appropriate security parameters. |
| What protects previously recorded traffic if the server's private key is compromised later? | Forward Secrecy uses temporary key agreement secrets to establish session keys. Later compromise of a long-term private key does not automatically expose previous sessions. |
| How can SUID, sudo and cron privilege escalation vulnerabilities be prevented? | Remove unnecessary privileged permissions, restrict sudo rules, protect scheduled scripts, audit configurations and apply least privilege. |
| What are the limitations of LinPEAS? | Automated enumeration identifies potential weaknesses but may produce false positives or miss vulnerabilities. Findings require manual verification. |
| How does privilege escalation affect cryptographic security? | Administrative access may expose private keys, application secrets and decrypted information. Strong cryptography must be combined with operating system security and access control. |

[View full research questions, answers and sources in Lecture 05](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Lecture-05#additional-research)

### Additional Resources

- [Red Hat – eMudhra Security Advisory](https://access.redhat.com/security/vulnerabilities/RHSB-2026-012)
- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [RFC 9106 – Argon2](https://www.rfc-editor.org/rfc/rfc9106)
- [NIST Post-Quantum Cryptography](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [RFC 8446 – TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)
- [NIST – Key Management](https://csrc.nist.gov/projects/key-management)
- [PEASS-ng Documentation](https://github.com/peass-ng/PEASS-ng)
- [Sudo Documentation](https://www.sudo.ws/docs/man/sudoers.man/)

## Lecture 06a - Open Source Intelligence (OSINT)

| **Research Question** | **Main Findings** |
|---|---|
| Why can publicly available information become a security risk? | Combining public information can reveal sensitive details and increase the risk of phishing, identity theft and privacy violations. |
| Why should OSINT findings be verified using multiple search engines? | Search engines use different indexes and ranking methods. Cross-checking results improves information reliability. |

[View full research in Lecture 06](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Lecture-06#lecture-06a---open-source-intelligence-osint-1)

## Lecture 06b - Computer Networks (Part 1)

| **Research Question** | **Main Findings** |
|---|---|
| Which security design decisions contribute to Bluetooth vulnerabilities? | BlueBorne relates to economy of mechanism due to protocol complexity. BIAS relates to complete mediation due to insufficient authentication during reconnection. KNOB relates to fail-safe defaults due to weak security parameter negotiation. |
| What is the best protection against Bluetooth attacks? | Disable Bluetooth when not needed, update operating systems and firmware, remove unnecessary paired devices, avoid pairing with unknown devices and use strong authentication. |
| How can individuals and organisations defend against rogue access points? | Individuals should disable automatic Wi-Fi connections, verify network identity and prefer trusted hotspots. Organisations should monitor unauthorised access points, deploy WIDS and use WPA2/WPA3-Enterprise with proper certificate validation. |
| Which security design principles help prevent these vulnerabilities? | Economy of mechanism, complete mediation, fail-safe defaults and least privilege reduce unnecessary exposure and improve security. |

[View full research questions, answers and explanations in Lecture 06](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Lecture-06#additional-research)


## Lecture 07 - Computer Networks (Part 2)

| **Research Question** | **Main Findings** |
|---|---|
| Why is NAT not a firewall, and what happens when UPnP is disabled? | NAT translates addresses rather than enforcing security policies. UPnP allows automatic port forwarding. Disabling it reduces unnecessary exposure but may affect online gaming, P2P applications and remote access. |
| How does HTTPS inspection work, and what security risks does it introduce? | A corporate firewall creates two separate TLS connections to inspect encrypted traffic. This introduces another trusted intermediary, a potential point of failure and a loss of end-to-end confidentiality. |
| How can users be protected against DNS poisoning, and why is DNSSEC not universally deployed? | TLS certificate validation, browser warnings and HSTS help protect users against server impersonation. DNSSEC verifies the authenticity and integrity of DNS records, but deployment is limited by configuration complexity, key management and availability risks. |

[View full research in Lecture 07](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Lecture-07#additional-research)

## Lecture 08 - Web Security

| **Research Question** | **Main Findings** |
|---|---|
| What is CSRF, how does it differ from XSS, and how can it be prevented? | CSRF causes an authenticated user's browser to perform unintended actions, while XSS executes malicious scripts in the browser. Defences include anti-CSRF tokens, SameSite cookies and origin validation. |
| What is SSRF, what are its risks, and how can it be prevented? | SSRF causes a server to make unintended requests, potentially exposing internal resources. Defences include approved destinations, URL validation, outbound network restrictions and network segmentation. |
| What is insecure deserialization, and why can it lead to RCE? | Reconstructing objects from untrusted data can trigger unintended application behaviour, including remote code execution. Defences include avoiding untrusted object deserialization, schema validation, integrity verification and least privilege. |

[View full research in Lecture 08](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Lecture-08#further-studies)


## Lecture 09 - AI Security

| **Research Question** | **Main Findings** |
|---|---|
| What happened in the 2024 Hong Kong deepfake scam? | An Arup employee was deceived by a fraudulent video conference featuring AI-generated versions of senior colleagues. The company lost approximately US$25.6 million. The incident demonstrates how AI can amplify traditional social engineering attacks. |
| How can organisations prevent deepfake-related fraud? | Independent verification, dual authorization, transaction limits, security awareness training and formal approval procedures reduce the risk. Deepfake detection should be used as an additional security measure rather than a guarantee of authenticity. |
| What security risks do deepfakes introduce? | Deepfakes can cause identity theft, impersonation, financial fraud, disclosure of confidential information, reputational damage and reduced trust in digital media. |
| What is the liar's dividend, and how can its impact be reduced? | Genuine evidence may be dismissed by falsely claiming that it was AI-generated. Digital signatures and content provenance standards such as C2PA can help verify the origin and modification history of digital media, but do not guarantee that its content is true. |

[View full research questions, answers, case study and sources in Lecture 09](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Lecture-09#additional-research)

### Additional Resources

- [South China Morning Post – Arup Deepfake Scam](https://www.scmp.com/news/hong-kong/law-and-crime/article/3263151/uk-multinational-arup-confirmed-victim-hk200-million-deepfake-scam-used-digital-version-cfo-dupe)
- [C2PA – Content Provenance and Authenticity](https://c2pa.org/)

## Lecture 10 - Binary Exploitation

| **Research Question** | **Main Findings** |
|---|---|
| Why does the stack offset differ from the buffer size? | The stack frame contains additional information, including saved registers and alignment padding. The offset depends on the architecture, compiler settings and stack organization. |
| How do fflush() and newline characters affect program output? | `fflush(stdout)` forces buffered output to be written. A newline normally flushes line-buffered output but does not guarantee immediate output in fully buffered streams. |
| How does Pwntools support network communication? | Pwntools supports communication with local processes and remote services. Network communication requires handling latency, timeouts, data reception and output buffering. |

[View full research questions, answers and sources in Lecture 10](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Lecture-10#additional-research)


## Lecture 11 - Principles of Defense

| **Research Question** | **Main Findings** |
|---|---|
| What makes a device trusted in Google's BeyondCorp architecture? | Device trust depends on device identity, inventory records, security configuration and patch status. |
| Which security design principle does the access proxy embody? | Complete mediation, because authorization is evaluated for each request to protected applications. |
| Which security design principle might the access proxy violate? | Economy of mechanism, because centralized access control introduces additional architectural complexity. |
| What potential single point of failure does BeyondCorp introduce? | The access proxy and centralized access control infrastructure may become critical dependencies without sufficient redundancy. |
| How could this affect incident response and recovery? | An outage could prevent access to essential resources. Redundancy, failover and independent emergency access procedures reduce this risk. |

[View full research questions, answers and sources in Lecture 11](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Lecture-11#additional-research)


## Lecture 12 - Threat Modelling

| **Research Question** | **Main Findings** |
|---|---|
| What are the limitations of STRIDE? | STRIDE identifies threats but does not assess their likelihood, impact or priority. |
| How can organisations reduce the risks of automatic software updates? | Use trusted sources, verify update integrity, test updates and maintain recovery procedures. |

[View full research in Lecture 12](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Lecture-12#additional-research)


## Lecture 13 - AI Agents

| **Research Question** | **Main Findings** |
|---|---|
| What if expert-provided training data is incorrect? | Independent reviews and quality checks reduce errors and bias. |
| How can AI knowledge be kept up to date? | Updated datasets, retraining and RAG help maintain current information. |
| Why might security tool clones contain backdoors? | Untrusted copies may contain malicious modifications. Software provenance and integrity should be verified. |
| Is agent autonomy compatible with least privilege and HITL? | Yes, when permissions are restricted and sensitive actions require human approval. |

[View full research in Lecture 13](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Lecture-13#additional-research)


## Lecture 14 - AI and Phishing

| **Research Question** | **Main Findings** |
|---|---|
| How are phishing blocklists maintained? | Suspected phishing URLs are reported, verified and added to regularly updated databases. |
| What is the trade-off when minimising false positives? | Fewer legitimate websites are incorrectly blocked, but some malicious websites may remain undetected. |
| Why do real attackers prefer cheap tactics over sophisticated adversarial ML? | Phishing websites are short-lived, and sophisticated methods require more time, resources and expertise. |

[View full research in Lecture 14](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Lecture-14#additional-research)

