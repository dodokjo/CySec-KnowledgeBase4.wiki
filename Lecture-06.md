


# OSINT

## Definition:
Open source Intelligence

The practice of collecting, analyzing and deciding on information that is publicly available
Does NOT Involve hacking or spyware, relies entierly on public data

## Data vectors
The whole internet
Government and public records
Gray literature (Technical reports,whitepapers,)
Mass Media

## Applications in CySec
### Red Team
Reconnosence phase: Gathering information before touching a server
Mapping network infrastructure through public DNS networks
Identifying people

### Blue Team
Monitoring paste sites for leaked credentials
Tracking threat actors on dark web forums
Scanning for accidental code leaks









## Advanced search techniques (Dorking)

## Search operators (google)
*site:linkedin.com "project manager*
Search only inside linkedin
*filetype:pdf "confidential*
find specific filetypes

## Not only google

Engines are biased, so cross check with other search engines.
***Duck duck go, says it keeps no search history, but there is no way to verify that***


## Tools
* find accounts by username or email: Sherlock, epieos
* Reverse Image Search: Yandex images, google lens, TinEye
* Image metadata(EXIF): camera model, time, date, GPS coordinates
* Whois: domain registration
* DNSDumpster: finds (hidden) subdomains
* The Wayback Machine: deleted or older versions of pages
* Google earth


## Certificate Transparency

Every CA that is public must publish every certificate it issues, so the logs can be searched without sending any packet to the target

* crt.sh: search %.target.is for every name a certificate was issued to.
* finds subdomains, internal and staging hostnames, and when each one first appeared
* 
# DNS records as intelligence

* MX: who handles the mail (Google, microsoft or their own host)
* TXT/SPF: which senders may use the domain
* TXT/DMARC: the policy for mail that fails, and where they go
* NS: who runs DNS (A,AAAA,CNAME): Hosting and SaaS endpoints

# Document metadata
* PDF: author, version, creation and modification dates.
* Office:docProps/core.xml: who last modified the file, whole history
* Repos: git author and commit dates
Worth in a report:
who wrote what and when in a report and with what, and wether it was sanitized before


## technology stack fingerpriting
What a site already serves tells you what it runs, before anything is tested
* Response headers: Server, X-powered-by, cookie names
* HTML: the *generator* meta tag, script and asset paths
* *Wappalyzer* names the stack and the version it can see; an outdated version is the finding
* Job ads: an "expert in AWS" posting is the company stating its own stack


# OPSEC
Definition:
OPSEC(Operational security) is the process of protecting individual pieces of data that could be grouped together to give away critical information(identity and location ex)

Risks: 
* Every website logs your IP address, device type and "Referrer"
* Reciprocal Surveillance: If you investigate someone who knows what they are doing they will read their logs and see who is looking and from where

## Protecting Hardware and Software
Isolating the research environment to protect the host machine from malware and trackers
* VM's
* Tails OS and one example of the next step up, the Os lives on a USB stick and all traffic goes through Tor

## Hiding Location and identity
* Location
* Fingerprinting
* Identity(Sock puppet)
## Human factors OPSEC
Avoid Cross-contamination: dont log into personal account inside investigation vm

Physical seperation: Do not conduct investigations on you personal machine
Copy/Paste disicpline: dont paste stuff thats personal



# Definitions

**Open source Intelligence - OSINT**

The practice of collecting, analyzing and deciding on information that is publicly available
Does NOT Involve hacking or spyware, relies entierly on public data

**Operational security - OPSEC** 
The process of protecting individual pieces of data that could be grouped together to give away critical information(identity and location ex)

# Tools and Commands
* find accounts by username or email: Sherlock, epieos
* Reverse Image Search: Yandex images, google lens, TinEye
* Image metadata(EXIF): camera model, time, date, GPS coordinates
* Whois: domain registration
* DNSDumpster: finds (hidden) subdomains
* The Wayback Machine: deleted or older versions of pages
* Google earth



# Summary
OSINT: filter the noise of the internet to find what you need (signal)
OSPEC in OSINT: mask your trail to evade identification