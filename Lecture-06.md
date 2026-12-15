
# OSINT

## Definition:
**Open source Intelligence**

The practice of collecting, analyzing and deciding on information that is publicly available
Does NOT Involve hacking or spyware, relies entierly on public data

**Data vectors**
The whole internet
Government and public records
Gray literature (Technical reports,whitepapers,)
Mass Media

**Applications in CySec**
- Red Team
Reconnosence phase: Gathering information before touching a server
Mapping network infrastructure through public DNS networks
Identifying people

- Blue Team
Monitoring paste sites for leaked credentials
Tracking threat actors on dark web forums
Scanning for accidental code leaks


**Advanced search techniques (Dorking)**

- Search operators (google)
*site:linkedin.com "project manager*

- Search only inside linkedin
*filetype:pdf "confidential*
find specific filetypes

**Not only google**

Engines are biased, so cross check with other search engines.
***Duck duck go, says it keeps no search history, but there is no way to verify that***


**Tools**
* find accounts by username or email: Sherlock, epieos
* Reverse Image Search: Yandex images, google lens, TinEye
* Image metadata(EXIF): camera model, time, date, GPS coordinates
* Whois: domain registration
* DNSDumpster: finds (hidden) subdomains
* The Wayback Machine: deleted or older versions of pages
* Google earth


**Certificate Transparency**

Every CA that is public must publish every certificate it issues, so the logs can be searched without sending any packet to the target

* crt.sh: search %.target.is for every name a certificate was issued to.
* finds subdomains, internal and staging hostnames, and when each one first appeared

**DNS records as intelligence**

* MX: who handles the mail (Google, microsoft or their own host)
* TXT/SPF: which senders may use the domain
* TXT/DMARC: the policy for mail that fails, and where they go
* NS: who runs DNS (A,AAAA,CNAME): Hosting and SaaS endpoints

**Document metadata**
* PDF: author, version, creation and modification dates.
* Office:docProps/core.xml: who last modified the file, whole history
* Repos: git author and commit dates
Worth in a report:
who wrote what and when in a report and with what, and wether it was sanitized before


**technology stack fingerpriting**
What a site already serves tells you what it runs, before anything is tested
* Response headers: Server, X-powered-by, cookie names
* HTML: the *generator* meta tag, script and asset paths
* *Wappalyzer* names the stack and the version it can see; an outdated version is the finding
* Job ads: an "expert in AWS" posting is the company stating its own stack


# OPSEC
## Definition:
**OPSEC(Operational security)** is the process of protecting individual pieces of data that could be grouped together to give away critical information(identity and location ex)

**Risks: **
* Every website logs your IP address, device type and "Referrer"
* Reciprocal Surveillance: If you investigate someone who knows what they are doing they will read their logs and see who is looking and from where

**Protecting Hardware and Software**
Isolating the research environment to protect the host machine from malware and trackers
* VM's
* Tails OS and one example of the next step up, the Os lives on a USB stick and all traffic goes through Tor

**Hiding Location and identity**
* Location
* Fingerprinting
* Identity(Sock puppet)

**Human factors OPSEC**
Avoid Cross-contamination: dont log into personal account inside investigation vm

Physical seperation: Do not conduct investigations on you personal machine
Copy/Paste disicpline: dont paste stuff thats personal

## Terminology Glossary
**Lecture 06a - Open Source Intelligence (OSINT)**
[View in the central Terminology Glossary](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Terminology-Glossary#lecture-06a---open-source-intelligence-osint)

| Term | Definition | Context / Example | Related Concepts | Source |
|---|---|---|---|---|
| Open Source Intelligence (OSINT) | Collecting and analysing publicly available and legally accessible information to produce useful intelligence. | Reviewing public reports to understand an organisation's security exposure. | Passive Reconnaissance, Public Records | [OSINT Framework](https://osintframework.com/); Lecture 06a slides |
| Operational Security (OPSEC) | The process of protecting information that could reveal sensitive details when combined with other information. | Avoiding the publication of sensitive system information in a public repository. | Digital Footprint, Information Exposure | Lecture 06a slides |
| Passive Reconnaissance | Gathering information from public sources without actively probing or exploiting systems. | Reviewing publicly available documents during Lab 6. | OSINT, Information Gathering | [OWASP WSTG](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/); Lab 6 |
| Active Reconnaissance | Gathering information by directly probing or testing a system. | Network scanning during an authorised security assessment. This was prohibited in Lab 6. | Passive Reconnaissance, Authorization | Lab 6 |
| Digital Footprint | The information and traces left behind by online activities. | Public posts, published documents and repository history. | OPSEC, Information Exposure | Lecture 06a slides |
| Data Vectors | Different sources or channels from which intelligence can be collected. | Public records, news articles and technical reports. | OSINT, Grey Literature | Lecture 06a slides |
| Grey Literature | Documents published outside traditional academic or commercial publishing channels. | Technical reports, whitepapers and conference materials. | Public Information, Document Metadata | Lecture 06a slides |
| Red Team | An authorised security team that simulates adversarial activities to evaluate security controls. | Evaluating an organisation's security through an approved assessment. | Penetration Testing, Reconnaissance | Lecture 06a slides |
| Blue Team | A security team responsible for protecting, monitoring and defending systems. | Monitoring an organisation's own repositories for accidental information exposure. | Threat Intelligence, Incident Response | Lecture 06a slides |
| Search Operators / Google Dorking | Special search instructions used to narrow search engine results. | Filtering search results to find publicly available educational PDF documents. | Search Engines, OSINT | Lecture 06a slides |
| Source Cross-Checking | Comparing information from multiple independent sources to improve its reliability. | Comparing a published report with an official public record. | Information Verification, Search Engines | [Bellingcat Investigation Toolkit](https://bellingcat.gitbook.io/toolkit); Lecture 06a slides |
| Reverse Image Search | Searching for matching or visually similar images using an existing image. | Checking whether a published news photograph has appeared previously. | Image Verification, OSINT | Lecture 06a slides |
| EXIF (Exchangeable Image File Format) | A format for storing metadata associated with images. | A photograph may contain its creation date and camera model. | Image Metadata, Privacy | Lecture 06a slides |
| WHOIS | A protocol used to retrieve available registration information about domains and internet resources. | Checking the registration date of a domain. | Domain Registration, DNS | Lecture 06a slides |
| DNS (Domain Name System) | A distributed naming system that stores and retrieves information associated with domain names. | Resolving a domain name to an IP address. | Domain Names, DNS Records | Lecture 06a slides |
| MX Record (Mail Exchange) | A DNS record specifying the mail servers responsible for receiving email for a domain. | Identifying the configured mail service for an example domain. | DNS, Email Infrastructure | Lecture 06a slides |
| TXT Record | A DNS record that stores text information associated with a domain. | Publishing domain verification information or email security policies. | DNS, SPF, DMARC | Lecture 06a slides |
| SPF (Sender Policy Framework) | An email authentication mechanism that specifies which mail servers are authorised to send email for a domain's envelope sender identity. | A receiving mail server checking whether a sender is authorised. | TXT Record, Email Authentication | Lecture 06a slides |
| DMARC (Domain-based Message Authentication, Reporting and Conformance) | An email authentication policy and reporting mechanism based on SPF or DKIM alignment. | A domain owner requesting rejection of messages that fail DMARC validation. | SPF, DKIM, Email Security | Lecture 06a slides |
| NS Record (Name Server) | A DNS record identifying authoritative name servers for a domain or delegated DNS zone. | Specifying which name servers provide authoritative DNS information. | DNS, Domain Names | Lecture 06a slides |
| A / AAAA / CNAME Records | DNS records that associate names with IPv4 addresses, IPv6 addresses or another domain name. | An A record associating a website name with an IPv4 address. | DNS, IP Address, Hosting | Lecture 06a slides |
| Subdomain | A domain name that belongs to a larger parent domain. | docs.example.com is a subdomain of example.com. | DNS, Domain Names | [DNSDumpster](https://dnsdumpster.com/); Lecture 06a slides |
| Certificate Transparency (CT) | A system of public, auditable logs used to record TLS certificates and monitor certificate issuance. | A domain owner monitoring certificates issued for its own domain. | Digital Certificate, Certificate Authority | [crt.sh](https://crt.sh/); Lecture 06a slides |
| Document Metadata | Information describing a document, its creation and modification rather than its main contents. | A PDF containing its creation date and producing software. | EXIF, File Metadata, Privacy | Lecture 06a slides |
| Technology Stack Fingerprinting | Identifying technologies used by a system from observable technical characteristics. | Reviewing an organisation's own website to understand what software information it exposes. | HTTP Headers, Information Exposure | Lecture 06a slides |
| Web Archiving | Preserving copies of web pages so that earlier versions can be accessed later. | Using the Wayback Machine to review an older public webpage. | Digital Footprint, Historical Information | Lecture 06a slides |
| Information Exposure | Making information available in a way that may create privacy or security risks. | Accidentally publishing sensitive metadata in a public document. | OPSEC, Digital Footprint | Lab 6 |
| Browser Fingerprinting | Identifying or distinguishing browsers using a combination of observable browser and device characteristics. | A website recognising a browser through its configuration characteristics. | Privacy, Tracking, OPSEC | Lecture 06a slides |
| Cross-Contamination | Unintentionally mixing personal, professional or research information between separate environments. | Accidentally including personal information in a research document. | OPSEC, Isolation, Human Factors | Lecture 06a slides |
| Doxing | Collecting and exposing someone's personal information without consent, often to intimidate or harm them. | Publishing someone's private address without their permission. | Privacy, Digital Footprint, Information Exposure | Lecture 06a slides |

## Lecture 06b - Computer Networks (Part 1)
[View in the central Terminology Glossary](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Terminology-Glossary#lecture-06b---computer-networks-part-1)

| Term | Definition | Context / Example | Related Concepts| Source |
|---|---|---|---|---|
| LAN (Local Area Network) | A network connecting devices within a limited geographical area. | Computers and printers connected within an office. | Switch, Router, Ethernet | Lecture 06b slides |
| Network Switch | A network device that forwards frames to the appropriate ports based on MAC addresses. | Connecting computers within a local network. | LAN, MAC Address, Data Link Layer | Lecture 06b slides |
| Router | A network device that forwards packets between different networks. | Connecting a home network to the Internet. | IP Address, Routing Table, Default Gateway | Lecture 06b slides |
| OSI Model | A seven-layer reference model describing how network communication is organised. | Dividing communication into physical, data link, network, transport, session, presentation and application layers. | TCP/IP Model, Network Protocols | Lecture 06b slides |
| TCP/IP Model | A networking model consisting of application, transport, internet and link layers. | Organising communication between devices over the Internet. | OSI Model, Packet Switching | Lecture 06b slides |
| Packet Switching | A communication method in which data is divided into packets that can travel through different network paths. | Packets travelling through different routers to reach their destination. | Router, Network Layer | Lecture 06b slides |
| MAC Address (Media Access Control Address) | A link-layer address used to identify a network interface on a local network. | A switch using MAC addresses to forward Ethernet frames. | Network Switch, ARP, Data Link Layer | Lecture 06b slides |
| IP Address (Internet Protocol Address) | A logical network address used to identify network interfaces and route packets between networks. | A router using a destination IP address to forward a packet. | Router, DNS, Network Layer | Lecture 06b slides |
| Port / Socket | A port identifies a communication endpoint for an application. A socket address combines an IP address and a port number. | HTTP commonly uses port 80, while SSH commonly uses port 22. | Application Multiplexing, IP Address | Lecture 06b slides |
| Network Protocol | A set of rules defining the format, meaning, order and timing of communication between devices. | Devices following agreed rules when exchanging network messages. | TCP/IP Model, Ethernet, ARP | Lecture 06b slides |
| Physical Layer | The lowest layer of the OSI model, responsible for transmitting and receiving bits through a physical medium. | Transmitting data through electrical signals, light pulses or radio waves. | Data Link Layer, Wiretapping, Jamming | Lecture 06b slides |
| Data Link Layer | The second layer of the OSI model, responsible for local frame delivery, medium access and error detection. | Transferring Ethernet frames between devices on a local network. | Physical Layer, MAC Address, Ethernet | Lecture 06b slides |
| ARP (Address Resolution Protocol) | A protocol that maps an IPv4 address to a MAC address on a local network. | A computer discovering the MAC address associated with its default gateway. | IP Address, MAC Address, ARP Poisoning | Lecture 06b slides |
| ARP Poisoning | An attack that introduces false IP-to-MAC address mappings into ARP caches. | Incorrect address mappings may redirect network traffic to an unauthorised device. | ARP, Man-in-the-Middle, Dynamic ARP Inspection | Lecture 06b slides |
| MAC Flooding | An attack that attempts to exhaust a switch's MAC address table, potentially causing unintended frame flooding. | An overloaded MAC table may prevent a switch from forwarding frames normally. | Network Switch, MAC Address, Port Security | Lecture 06b slides |
| Rogue Access Point | An unauthorised wireless access point that may expose connected users to security risks. | An unapproved wireless network appearing within an organisation. | Wi-Fi, Man-in-the-Middle, Network Security | Lecture 06b slides |
| Deauthentication Attack | An attack that attempts to disconnect wireless clients from their access point using fraudulent management messages. | Wireless users unexpectedly losing their network connection. | Wi-Fi, Denial of Service, Availability | Lecture 06b slides |
| BadUSB | A security threat involving a USB device that behaves as an unexpected or malicious device type. | A device appearing to be a flash drive but behaving as a keyboard. | USB, Physical Security, Device Trust | Lecture 06b slides |
| Port Security | A switch security mechanism that restricts the MAC addresses permitted or learned on a network port. | Limiting the number of MAC addresses associated with a switch port. | MAC Flooding, Network Switch, Access Control | Lecture 06b slides |
| IEEE 802.1X | A port-based network access control standard that requires authentication before granting normal network access. | Requiring authentication before allowing a device to join a corporate wired network. | Authentication, Access Control, Rogue Devices | Lecture 06b slides |

## Tools and Commands
* find accounts by username or email: Sherlock, epieos
* Reverse Image Search: Yandex images, google lens, TinEye
* Image metadata(EXIF): camera model, time, date, GPS coordinates
* Whois: domain registration
* DNSDumpster: finds (hidden) subdomains
* The Wayback Machine: deleted or older versions of pages
* Google earth


## Additional research

### Lecture 06a - Open Source Intelligence (OSINT)

**Why can publicly available information become a security risk? (Slides 9 and 24)**

Individual pieces of public information may appear harmless. However, combining information from different sources can reveal sensitive details about individuals and organisations. This can increase the risk of phishing, identity theft and privacy violations.

Organisations should regularly review their digital footprint and avoid publishing unnecessary sensitive information.

**Why should OSINT findings be verified using multiple search engines? (Slide 12)**

Different search engines use different indexes and ranking methods. No search engine is completely unbiased. Comparing results from multiple sources improves the reliability of the collected information.

Sources:
- Lecture 06a - Open Source Intelligence, slides 9, 12 and 24.
- Lab 6 - The Silent Stakeout.

### Lecture 06b - Computer Networks (Part 1)

**Choose two or three of the Bluetooth attacks named on the slide and explain which design decision makes each one possible.**

- **Blueborne: Economy of mechanism**
- Bluetooth's complex protocol stack and numerous features create a large attack surface.
- **BIAS (BT Impersonation attacks)**: complete mediation
- Bluetooth relies on previously established trust between devices, with insufficient authentication guarantees during reconnect.
- **KNOB (key negotiation of BT)**: fail-safe defaults
- security params are negotiated rather than enforcing sufficiently strong security by default.

**What is the best protection against Bluetooth attacks?**

- Disable BT when not needed. Removing the attack surface while disabled.
- Firmware, OS updating
- Remove unnecessary devices
- Avoid pairing with unknown devices.
- Strong authentic. during pairing

**How to prevent or defend against attacks that use Rogue Access Points? Distinguish between what individuals and what organizations can do.**

**Individuals**: 

- disable auto wifi connects.
- verify network identity before connect.
- use hotspotting instead of random wifis

**Orgs**:

- monitor for unauthorized access points.
- deploy wireless intrustion detection systems (WIDS)
- Use wpa2/wpa3-enterprise with proper certificate validation.

**Security principles**:

- Economy of mechanism: Keep systems simple to reduce opportunities for vulns.
- Complete mediation: verify authorization on every access rather than relying indefinitely on previous decisions.
- Fail-safe defaults: default to denying access or enforcing secure behaviour.
- Least privilege: grant only the permissions necessary to perform a task.

## Summary
OSINT: filter the noise of the internet to find what you need (signal)
OSPEC in OSINT: mask your trail to evade identification