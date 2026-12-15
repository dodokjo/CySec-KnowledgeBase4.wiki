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