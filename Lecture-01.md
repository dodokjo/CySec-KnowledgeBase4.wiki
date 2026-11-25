## **Introduction to Cyber Security**

### **Lecture Notes**
CIA triad
* Confidentiality → keeping information private.
* Integrity → keeping information correct and unchanged by unauthorised users.
* Availability → being able to access information when needed.

* Attack surface = all the possible ways someone could attack a system.

Important security principles:
* Least privilege: only give necessary permissions.
* Defence in depth: more than one layer of security.
* Keep software updated and remove unnecessary services.
* Mirai → default passwords.
* WannaCry → importance of security patches

lab 1: We worked with software inventory, patch management and vulnerability assessment.
1. Find installed software and versions.
2. Check available updates.
3. Look for known vulnerabilities.

note: Outdated software does not always mean vulnerable software. Check the exact version first.
### **Terminology Glossary**
* CVE: ID of a known vulnerability. Example CVE-2017-0144. It's related to NVD.
* CVSS: Vulnerability severity score. Example 9.8/10. It's related to Risk.

### **Further Research**
Is severity the same as risk?
No. A vulnerability can have a high CVSS score, but the actual risk also depends on the system and its exposure.

### **Online Resources**
* [NVD](https://nvd.nist.gov/): searching for CVEs and affected versions. Tags: CVE, vulnerabilities.
* [FIRST](https://www.first.org/cvss/): understanding CVSS scores. Tags: severity, CVSS.

### **Tools & Commands**
Software inventory and updates
* `winget list`: It lists installed software. (OS: Windows, [WinGet documentation](https://learn.microsoft.com/en-us/windows/package-manager/winget/)).
* `winget upgrade`: It shows available upgrades. (OS: Windows, [WinGet documentation](https://learn.microsoft.com/en-us/windows/package-manager/winget/)).
* `system_profiler SPApplicationsDataType`: It lists applications and versions. (OS: macOS, Documentation: man system profiler).
