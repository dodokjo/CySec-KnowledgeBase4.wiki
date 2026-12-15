# Lecture 12: Threat Modelling

## Lecture Notes
- **Morning activity:** groups of 3–4, one habit per group drawn at random from the hand-out.
  - The habit is the starting point, not the answer: don't just present what the hand-out says.
  - 4 min presentation + 1 min changeover; each group member owns one of the four questions.
  - Stopped at 11:30.
- **Lab 11, Day 2 – The Mending:** the day is for fixing what we found.
  - Availability is graded: a fix that takes a ward down is not a fix.
  - No resets. Keep a war log, change by change, so a fix that breaks something can be undone.
  - Test the scripts your raiders write against your own setup.
  - Hold today, not tomorrow, when the melee opens.
  - Cellars audit closes at 16:00.
  - Update the playbook with what you found and did.

## Threat Modelling

### Terminology
[View in the central Terminology Glossary](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Terminology-Glossary#lecture-12---threat-modelling)

| Term | Definition | Context / Example | Related Concepts | Source |
| --- | --- | --- | --- | --- |
| Threat Modelling | A structured process of identifying assets, potential threats, adversaries and suitable security controls. | Evaluating what automatic updates protect against and what risks remain. | Risk Management, STRIDE, Security Controls | Lecture 12 slides |
| Asset | Something valuable that needs to be protected. | User accounts, personal files, money or service availability. | Confidentiality, Integrity, Availability | Lecture 12 slides |
| Threat | A potential event or action that could cause harm to an asset. | Unauthorized access to a user's account. | Asset, Risk, Vulnerability | Lecture 12 slides |
| Adversary | A person or group that intentionally attempts to compromise an asset or system. | A cybercriminal attempting to steal login credentials. | Threat Actor, Threat, Attack Surface | Lecture 12 slides |
| Security Control | A measure used to prevent, detect or reduce the impact of security incidents. | Automatic updates, screen locking and backups. | Risk Mitigation, Defense in Depth | Lecture 12 slides |
| Preventive Control | A security measure designed to prevent incidents or reduce their likelihood. | Automatic updates fix known software vulnerabilities. | Patch Management, Risk Mitigation | Lecture 11 and 12 slides |
| Detective Control | A security measure designed to identify suspicious activity or security incidents. | Monitoring logs to identify unauthorized access attempts. | Logging, Monitoring, IDS | Lecture 12 slides |
| Corrective Control | A security measure that reduces damage and supports recovery after an incident. | Restoring a damaged system from a backup. | Recovery, Incident Response, Backups | Lecture 11 and 12 slides |
| Trust Boundary | A point where data or operations cross between environments with different levels of trust. | Installing a software update requires trusting the software provider and the update's integrity. | Trust, Supply Chain Security, Integrity | Lecture 12 slides |
| STRIDE | A threat modelling framework that categorizes threats into six main types. | Using the six categories to identify threats that a security control does not address. | Threat Modelling, Risk Assessment | Lecture 12 slides |
| Spoofing | Pretending to be another user, system or trusted identity. | A phishing message impersonates a legitimate organization. | Authentication, Identity, Phishing | Lecture 12 slides; Quiz 12 |
| Tampering | Unauthorized modification of data, software or system configurations. | A software update is modified before reaching its intended recipient. | Integrity, Digital Signatures | Lecture 12 slides |
| Repudiation | Denying an action when there is insufficient evidence to prove who performed it. | A user denies making a change because no reliable audit record exists. | Non-repudiation, Accountability, Auditing | Lecture 12 slides |
| Information Disclosure | Unauthorized exposure of sensitive or confidential information. | A private key is accidentally committed to a repository. | Confidentiality, Information Exposure | Lecture 12 slides; Quiz 12 |
| Denial of Service (DoS) | Preventing legitimate users from accessing a system or service. | A service becomes unavailable because its resources are exhausted. | Availability, DDoS, Rate Limiting | Lecture 12 slides |
| Elevation of Privilege | Gaining permissions beyond those originally authorized. | A compromised application gains administrative privileges. | Privilege Escalation, Authorization, Least Privilege | Lecture 12 slides |

**Control PreNoRec (Prevent, Notice, Recover)**
Every control does one of three jobs: it prevents (**preventive**), it notices (**detective**) or it lets you recover afterwards (**corrective**). Most only prevent, but a control that only prevents tells you nothing if/when it fails.

### The Four Questions And Answers
- Choose a habit as a starting point.
- Answer using preventive/detective/corrective and what a measure buys vs. what it costs.
- "A habit that protects against everything is one nobody has tested."

Habit: Automatic updates

Type: preventive. It closes known holes, but it doesn't notice an attack or help you recover from one.

Every control/habit is analyzed by answering these, in this order

**1. What does it protect against, and from whom?**
- bugs that someone has already fixed.
- whoever is scanning for the version you are still running.

**2. What does it **not** protect against? (use STRIDE as a checklist)**
- what nobody has fixed yet (zero-days).
- software nobody maintains.
- the machine nobody remembered.
- a malicious update (the update itself is the attack).
  - updates cross a **trust boundary**: what you trust is that somebody else's build arrives unaltered (STRIDE: Tampering).

**3. What does it cost: money, time, convenience, somebody else's work?**
- a reboot at the wrong moment.
- a change nobody tested.
- This is why patching is a process, not a switch.

**4. Who has to do it, and what happens when they don't?**
- you, once (turning it on); then it's the owner's job to keep the process running.
- the machine with no owner stays unpatched.

#### STRIDE
- **S**poofing: pretending to be someone/something else (breaks authentication)
- **T**ampering: modifying data or code (breaks integrity)
- **R**epudiation: denying you did something, with no proof otherwise (breaks non-repudiation)
- **I**nformation disclosure: data exposed to the wrong people (breaks confidentiality)
- **D**enial of service: making the service unavailable (breaks availability)
- **E**levation of privilege: gaining rights you shouldn't have (breaks authorization)

## Definitions
### Threat modelling:
- Systematically working out what you protect, what could happen to it, who would do it, and what your controls do and don't cover.
### Trust boundary:
- A point where data or code passes from something you control to something you don't (or the other way round), so you have to trust the other side.
- Context: automatic updates cross one, because you run code built by someone else.
### STRIDE:
- A threat categorization model: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege.
- Context: used here as a checklist for "what does it not protect against?"
### Preventive / Detective / Corrective control:
- Stops an attack / notices an attack / lets you recover afterwards.

## Terminology Glossary

| Term | Definition | Context / Example | Related Concepts | Source |
|---|---|---|---|---|
| Asset | What you are protecting. | The money, the account, the file, the service being up. | Threat, Control | Lecture 12 slides, p. 3 |
| Threat | What could happen to an asset. | Identifying threats with STRIDE when asking what a control does not protect against. | Asset, Adversary, STRIDE | Lecture 12 slides, p. 3, p. 8 |
| Adversary | Who would carry out a threat. A threat with nobody behind it is an accident, not an attack. | Someone scanning for the software version you still run. | Threat, Asset | Lecture 12 slides, p. 3, p. 4 |
| Control | What you do about a threat. Every control prevents, notices, or lets you recover afterwards. | Every habit on the hand-out is a control, fx. turning on automatic updates. | Preventive Control, Detective Control, Corrective Control | Lecture 12 slides, p. 3 |
| Preventive Control | A control that prevents. Most controls only prevent, and a control that only prevents tells you nothing when it fails. | Automatic updates. | Control, Detective Control, Corrective Control | Lecture 12 slides, p. 3, p. 7 |
| Detective Control | A control that notices. | Without one, a preventive control's failure goes unnoticed. | Control, Preventive Control, Corrective Control | Lecture 12 slides, p. 3, p. 7 |
| Corrective Control | A control that lets you recover afterwards. | Named as Monday's vocabulary for answering the four questions. | Control, Preventive Control, Detective Control | Lecture 12 slides, p. 3, p. 7 |
| Trust Boundary | A point an update crosses; what you trust there is somebody else's build arriving unaltered. | Automatic updates cross one, so the update itself can be the attack. | Tampering, Patching | Lecture 12 slides, p. 4 |
| Patching | Applying updates; a process, not a switch. | Costs: a reboot at the wrong moment, a change nobody tested. The machine with no owner stays unpatched. | Control, Preventive Control | Lecture 12 slides, p. 4 |
| STRIDE | Threat model used to identify computer security threats: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege. | Used as a checklist for question 2, "what does it not protect against?" | Threat, Four Questions | Lecture 12 slides, p. 8; [Wikipedia: STRIDE model](https://en.wikipedia.org/wiki/STRIDE_model) |
| Spoofing | An attacker fakes their identity, by altering data, to gain from the deception. Violates authenticity. | Disguising who you are by altering data. | STRIDE, Authenticity | [Wikipedia: STRIDE model](https://en.wikipedia.org/wiki/STRIDE_model); [Wikipedia: Spoofing attack](https://en.wikipedia.org/wiki/Spoofing_attack) |
| Tampering | Unauthorised changes to data or code. Violates integrity. | A malicious update: what you trust is somebody else's build arriving unaltered. | STRIDE, Integrity, Trust Boundary | [Wikipedia: STRIDE model](https://en.wikipedia.org/wiki/STRIDE_model); [Wikipedia: Data integrity](https://en.wikipedia.org/wiki/Data_integrity); Lecture 12 slides, p. 4 |
| Repudiation | Someone denies having done or said something, and nothing proves otherwise. Violates non-repudiation. | Keeping a war log, change by change, creates a record of who changed what. | STRIDE, Non-repudiation | [Wikipedia: STRIDE model](https://en.wikipedia.org/wiki/STRIDE_model); [Wikipedia: Non-repudiation](https://en.wikipedia.org/wiki/Non-repudiation); Lab 11 |
| Information Disclosure | Information reaches people who shouldn't have it. Violates confidentiality. | Information being shared beyond the people allowed to access it. | STRIDE, Confidentiality | [Wikipedia: STRIDE model](https://en.wikipedia.org/wiki/STRIDE_model); [Wikipedia: Confidentiality](https://en.wikipedia.org/wiki/Confidentiality) |
| Denial of Service (DoS) | An attack that makes a system or network resource unreachable for its legitimate users, temporarily or permanently. Violates availability. | Availability is graded; a fix that takes a ward down is not a fix. | STRIDE, Availability | [Wikipedia: STRIDE model](https://en.wikipedia.org/wiki/STRIDE_model); [Wikipedia: Denial-of-service attack](https://en.wikipedia.org/wiki/Denial-of-service_attack); Lab 11 |
| Elevation of Privilege | Using a flaw or misconfiguration to reach resources the user or program isn't supposed to have. Violates authorization. | Exploiting a misconfiguration to access protected resources. | STRIDE, Authorization | [Wikipedia: STRIDE model](https://en.wikipedia.org/wiki/STRIDE_model); [Wikipedia: Privilege escalation](https://en.wikipedia.org/wiki/Privilege_escalation) |


## Additional Research

### What are the limitations of STRIDE?

STRIDE helps identify and categorize security threats. However, it does not determine their likelihood, impact or priority. It should be combined with risk assessment.

### How can organisations reduce the risks associated with automatic software updates?

Organisations should use trusted software sources, verify update integrity, test updates before deployment and maintain backups and recovery procedures.

### Sources
- [STRIDE Model](https://en.wikipedia.org/wiki/STRIDE_model)
