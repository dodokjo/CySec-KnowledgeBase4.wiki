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