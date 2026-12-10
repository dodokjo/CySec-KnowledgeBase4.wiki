# Lecture 07 Computer Networks (2)

## Lecture notes

## Link Layer

- Node to node delivery on the same network, ethernet/wired LAN/Wifi
- to the identified devices on the link layer we use __MAC__ addresses (hardcoded to the device)
- How do I get the address of the device I need to speak to? On ethernet or wifi you send something to everyone on the LAN and ask "who has this address"
- Why does this not work on the internet? They aren't local, too many devices on the internet to broadcast this information. This only works on a small LAN, the round trip is fast however on a large network the round trip takes up too much info.

## Internet / Network Layer

### What guarantees should a network offer?

- Guaranteed delivery
- In order packet delivery
- Guaranteed delivery within specified time
- Guaranteed bandwidth / data rate
- Security: No eavesdropping. No diversion to different hosts. No undetected modification.

Which guarantees are offered by the IP protocol?

- None of this is guaranteed by the IP protocol, you send something and hope it gets over to the other side, and you won't know if it does.
- There are many routers on the way who drop packets (most common) due to congestion.
- How do we know a receiver got a packet? Via confirmation from the receiver. The sender sends it again if the receiver doesn't confirm.  This could lead to duplicates but calculating the round trip  time can prevent it.

### Network layer functions

- Addressing: each device is assigned a unique IP address.
- Packetization: divide data into manageable packets.
- Routing: direct packets across the network from source to destination.
- (routing) The routers on the way decide the path of the packets, due to the many different routers everywhere the network layer is decentralized.


#### IP datagram

- __consists of a header, then the actual data__
- the header: source/destination ip addresses of the packet, 
- version (4 for ipv4), 
- time to live (if there is a routing issue it could bounce around endlessly, causing congestion)
- protocol: which piece of code is the handler of the data (payload), typically a transport layer protocol

#### IPv4 addresses

- 32 bits, written as four decimal octets (0-255) seperated by dots: 10.137.0.18.
- high end bits are etwork identifier, low end bits are the host address, the boundary is variable.

#### CIDR (Classless inter-domain routing)

- __Subnets__
- Address: 10.137.0.18/28: 28 network + 4 host bits, the first 28 bits identify the network, the remaining bits identify the host in that network.
- 4 host bits = 2^4 (16 addresses) = 14 hosts + network + broadcast. (/31 uses both its addresses, /32 is just one host)

#### IPv4 reserved addresses

- Localhost: 127.0.0.1 (actually the entire 127/8 range)
- Local private networks: 10/8, 172.16/12, 192.168/16, ...
- MUlticast: 224. - 239. (most significant bit pattern of 1110)
- Limited (local) broadcast: 255.2555.255.255/32
- *these are not routable on the internet*

### NAT: one public address, many hosts

- the router has two interfaces, one to the outside, one to the inside
- if you send something from one host out to the internet then the packet contains the source and destination address, the source must not leave the local network, the router replaces it with its own external ip address, then sends it forward. 
- The webserver return signal gives the router IP as the destination, the router keeps a mapping to remember the original sender on the network.

### NAT: Usability vs. security impact

- __What it buys__: many hosts behind one address (ipv4 conservation), and no unsolicited inbound connection - there is no table entry to deliver it to.
- __What it costs__: end-to-end connectivity (p2p, VoIP, self-hosted services), attribution (the world sees the gateway, not the device), and state (a reboot clears the table).
- __What opens holes__: UPnP and NAT-PMP let an application ask the router for a forward, and under CGNAT you share the address with strangers and cannot forward at all.
- __It is not a firewall__: it forwards whatever is solicited, and a phishing click is solicited.

### Routing: one hop at a time

- a router forwards by looking the destination up in a __forwarding table__ and sending the packet to the next hop. It never holds the whole path -- the next router repeats the lookup.
- the table is filled by a routing protocol from its neighbours' updates (algorithms compute the best path) or by hand, as a static route. Learning and forwarding are seperate jobs.
- __Longest prefix match__ chooses: with 10.0.0.0/8 and 10.1.1.0/24 both in the table, 10.1.1.7 follows the /24, because it is the more specific claim.

#### BGP: announcements nobody verifies

- Between autonomous systems BGP is a claim -- "I can reach this prefix" -- and routers believe it.
- Which promise wins is policy, not efficiency: peering and transit agreements, price, politics.
- __Nothing proves ownership__. With longest prefix match, a *more specific* announcement pulls the traffic: a __BGP hijack__. __Fix__:  RPKI signs who may originate a prefix; only partly deployed.
- 2008: Pakistan Telecom announced 208.65.153.0/24, a /24 inside  YouTube's /22, to block YouTube at home. Its upstream passed it on unchecked, and youtube was unreachable world-wide for about two hours.

## Transport Layer

- provides ent-to-end connectivity between processes / programs, identified by port numbers.

- __UDP__ 
1. Connectionless: no handshake, no state kept, no guarantees.
2. Nothing to set up, which is why it is fast.
3. Carries DNS, streaming, VoIP.
- Timing is more important than guarantee = more loss

- __TCP__ 
1. Connection-oriented: a three-way handshake (SYN,SYN-ACK,ACK) before any data moves.
2. Delivery guaranteed; flow and congestion control.
3. Carries HTTP, SMTP, SSH.
- TCP needs a handshake, some packets between the sender/receiver to set up the connection, adds a round trip overhead to the connection at the beginning.

### Where the transport layer is attacked

- __SYN flooding, TCP__
- half-open connections; never completed.
- the state table fills; real clients are refused.
- defence: syn cookies.

- __Source Spoofing__, UDP
- no handshake, so no verification of the sender
- small query, large answer, aimed elsewhere
- defence: ingress filtering (BCP 38), no open resolvers
- __The pattern__: each attack abuses something the protocol needs to do its job.

## Application layer

- Request and response: a method, a status code
- Stateless - cookies carry the state
- URL, headers, cookies, body, all clear text
- Anyone on the path can read it, and rewrite it
- Hidden paths stay accessible even if no link exists.

GET /account HTTP/1.1

Host: bank.example

Cookie: session=hoeut18t013ur018

- That cookie is as good as the password -> use https (port 443) = http inside TLS.

### The web: TLS (transport layer security):

- Between the application and TCP: it wraps HTTP, SMTP, IMAP.
- it buys the confidentiality, integrity and authentication (see the Cryptography lecture).
- it hides the payload, not the connection: addresses, ports, byte counts and timing stay visible.
- authenticity != honesty: a valid certificate is not a safe site.

- Security context: the firewall's blind spot

A firewall cannot see inside an HTTPS stream, but it can see where it goes.

### TLS handshake: setting up the key.

1. The client sends ClientHello: the versions and suites it supports, a random value, the server name (SNI), and its key share.
2. The server sends ServerHello: the suite it chose, its random alue, its certificate and chain, and its key share.
3. The secure connection is established: both sides hold the same key after one round trip, because the client's share was in its first message (older versions needed two).

### Remote Administration: Telnet vs SSH

- __Telnet (Port 23) - the legacy__
- Obsolete, but common in old routers and IoT devices
- Flaw: everything is in cleartext, passwords included.

- __SSH (secure shell, port 22)
- the encrypted replacement for telnet; also the basis of *scp* and *sftp*
- you runt it as *ssh user@host*; authetnication is with a key pair, not a password.

### Hardening SSH

SSH runs on almost every server: guessing passwords and usernames is the cheapest attack there is.

- __Keys, no passwords__: *PasswordAuthentication no* -- a key cannot be guessed.
- __No root login__: *PermitRootLogin no* -- log in as yourself, then escalate deliberately.
- __Only the accounts that need it__: *AllowUsers*, and disable the rest
- __Slow the guessing down__: fail2ban, rate limits, and a firewall rule for the addresses that administer the box.
- __Expose less__: bind to a management network or require a jump host, rather than listening on the public internet.

### DNS (port 53)

 __Names to addresses__
- ru.is  -> 76.76.21.21 today: the name is for people, the address is what routers use.
- A resolver answers from its cache or walks from the root; ask it with *dig ru.is*

__Why it is worth attacking__
- UDP and cleartext by default, no authentication: whoever answers first is believed.
- cache poisoning, tunnelling, amplification, typosquatting.

### DHCP (ports 67/68)

__Assigns addresses__
- Hands a new device its IP address, gateway, DNS servers and netmask - everything it needs to join the network.

__No authentication__
- Rogue DHCP: an attacker races the real server and answers first, handing the victim its own gateway - a man in the middle from the first packet.

### Email

- __SMTP (sending)__: client -> server -> server; TLS *(SMTPS, STARTTLS)* covers the wire today - but the sender is not authenticated, so any message may carry any *From*: address.
- __IMAP and POP3 (retrieval)__: log in and ull the mailbox, over TLS in practice; the credential is what gets stolen.
- __Defence__: SPF, DKIM and DMARC are DNS records saying who may send for a domain, checked by the receiver. The *From*: header proves nothing on its own.

### File sharing

- __FTP (ports 20/21)__: nothing is encrypted, and control (21) and data (20) are separate channels. Use SFTP or FTPS instead.
- __SMB (port 445)__: NTLM authentication can be relayed to another server, and SMBv1 gave remote code execution -- EternalBlue, WannaCry, NotPetya.
- __Defences__: SFTP instead of FTP; SMBv1 off, signing required, 445 blocked at the boundary.

## Security

### Packet Filtering Firewalls:

- Compares packet headers against an Access Control List (ACL).
- Criteria: source and destination Ip and port, protocol, connection state.

### Virtual Private Networks (VPN)

- An encrypted tunnel to a gateway, past that gateway, you are the gateway. Everything coming from you looks like it's coming from the gateway.
- Buys privacy on the path to the gateway and different source address.
- Does *not* buy anonymity: the operator sees every destination.
- Does not fix a compromised laptop.
- "no logs" is a vendor claim.
- Trust moves; it does not disappear.

### Tor

- Buys: the site seex the exit, not you
- Does not buy cover from an observer at both ends or cover from yourself - a login ends it.

## Terminology Glossary
[View in the central Terminology Glossary](https://github.com/dodokjo/CySec-KnowledgeBase4/wiki/Terminology-Glossary#lecture-07---computer-networks-part-2)

| Term | Definition | Context / Example | Related Concepts | Source |
|---|---|---|---|---|
| Internet / Network Layer | The layer responsible for delivering packets across networks through addressing, packetization and routing. IP provides best-effort delivery without guaranteeing delivery, order, timing or security. | Sending packets between devices on different networks. | IP, Routing, Packet Switching | Lecture 07 slides |
| IP Datagram / TTL | An IP datagram consists of a header and a payload. The header contains information such as source and destination IP addresses, protocol and Time to Live (TTL). TTL limits how long a packet can travel through routers. | A packet being discarded when its TTL reaches zero, preventing endless routing loops. | IPv4, Packet Header, Routing | Lecture 07 slides |
| IPv4 Address | A 32-bit logical address written as four decimal octets, each ranging from 0 to 255. It consists of a network part and a host part. | An IPv4 address such as 192.0.2.10. | CIDR, Subnet, Network Layer | Lecture 07 slides |
| CIDR / Subnet | Classless Inter-Domain Routing (CIDR) uses a prefix length to identify the network portion of an IP address. A subnet is a logical subdivision of an IP network. | A /28 subnet contains 16 addresses, normally including 14 usable host addresses, one network address and one broadcast address. | IPv4, Netmask, Network Address | Lecture 07 slides; Lab 7 |
| Reserved IPv4 Addresses | IPv4 address ranges reserved for special purposes, such as private networks, loopback, multicast and local broadcast. | 127.0.0.1 is a loopback address, while 192.168.0.0/16 is a private network range. | IPv4, Localhost, NAT | Lecture 07 slides |
| NAT (Network Address Translation) | A mechanism that translates IP addresses, often together with port numbers, allowing multiple private hosts to share one public IP address. NAT maintains mappings for returning traffic but is not a firewall. | Multiple devices in a home network sharing one public IP address. | Private IP Address, Gateway, UPnP, CGNAT | Lecture 07 slides |
| Routing / Longest Prefix Match | Routing determines how packets reach their destination. Longest prefix match selects the most specific matching network prefix in a forwarding table. | A matching /24 route is preferred over a matching /8 route. | Router, Forwarding Table, CIDR | Lecture 07 slides |
| BGP (Border Gateway Protocol) | A routing protocol used to exchange network reachability information between autonomous systems. Route selection depends on routing policies rather than only distance or speed. | Internet service providers exchanging information about reachable networks. | Autonomous System, Routing, BGP Hijacking | Lecture 07 slides |
| BGP Hijacking / RPKI | BGP hijacking occurs when incorrect or unauthorised routing announcements redirect Internet traffic. Resource Public Key Infrastructure (RPKI) helps verify which autonomous systems are authorised to originate network prefixes. | The YouTube routing incident in 2008 demonstrated the consequences of incorrect BGP announcements. | BGP, Longest Prefix Match, Route Origin Validation | Lecture 07 slides |
| Transport Layer | The layer providing end-to-end communication between processes or applications identified by port numbers. | Allowing different applications on the same computer to communicate over a network. | TCP, UDP, Port Number | Lecture 07 slides |
| TCP (Transmission Control Protocol) | A connection-oriented transport protocol that provides reliable, ordered data delivery using a three-way handshake, acknowledgements, retransmissions, flow control and congestion control. | SSH and traditional HTTP connections using TCP. | SYN, SYN-ACK, ACK, Transport Layer | Lecture 07 slides |
| UDP (User Datagram Protocol) | A connectionless transport protocol that does not require a handshake or guarantee delivery or packet order. Its low overhead makes it useful for time-sensitive communication. | DNS queries, live streaming and Voice over IP (VoIP). | TCP, Transport Layer, Datagram | Lecture 07 slides |
| SYN Flooding / SYN Cookies | SYN flooding is a denial-of-service attack that consumes TCP connection resources through incomplete connections. SYN cookies help protect servers by delaying connection-state allocation until the handshake is completed. | A server becoming unable to accept legitimate connections because its connection resources are exhausted. | TCP, Denial of Service, Availability | Lecture 07 slides |
| Source IP Spoofing / Amplification | Source IP spoofing involves falsifying the source IP address of a packet. Amplification attacks use services that generate responses larger than their requests, increasing unwanted traffic. | Ingress filtering and properly restricted DNS resolvers help reduce these risks. | UDP, BCP 38, DDoS | Lecture 07 slides |
| HTTP / HTTPS | HTTP is a stateless request-response protocol used for web communication, normally on port 80. HTTPS protects HTTP communication using TLS, normally on port 443. | HTTPS protects login information and session cookies while travelling across the network. | TLS, Session Cookie, Application Layer | Lecture 07 slides |
| TLS / TLS Handshake | Transport Layer Security (TLS) provides confidentiality, integrity and authentication for network communication. The TLS handshake negotiates security parameters and establishes shared cryptographic secrets. | A browser establishing an encrypted HTTPS connection with a web server. | HTTPS, Encryption, Certificate, ClientHello, ServerHello | Lecture 07 slides |
| Telnet | A legacy remote administration protocol that normally uses port 23 and transmits information, including passwords, in cleartext. SSH is a more secure replacement. | Replacing Telnet with SSH when administering network devices. | SSH, Cleartext, Remote Administration | Lecture 07 slides; Lab 7 |
| DNS (Domain Name System) / DNS Cache Poisoning | DNS translates domain names into IP addresses and provides other domain-related records. DNS cache poisoning introduces incorrect information into a DNS resolver's cache. | A DNS resolver translating example.com into an IP address. Incorrect cached records may redirect users to unintended destinations. | DNS Resolver, DNSSEC, UDP, Port 53 | Lecture 07 slides |
| DHCP / Rogue DHCP | Dynamic Host Configuration Protocol (DHCP) automatically provides devices with IP addresses, gateways, DNS servers and subnet masks. Rogue DHCP refers to an unauthorised DHCP server providing network configuration. | A newly connected laptop automatically receiving its network settings. An unauthorised DHCP server may provide incorrect settings. | IP Address, Gateway, Man-in-the-Middle, Ports 67/68 | Lecture 07 slides |
| Email Protocols / Email Authentication | SMTP is used to send email, while IMAP and POP3 are used to access or retrieve email. SPF identifies authorised sending servers, DKIM verifies message signatures, and DMARC defines authentication alignment and handling policies. | A receiving mail server checking email authentication to reduce domain impersonation. | SMTP, IMAP, POP3, SPF, DKIM, DMARC | Lecture 07 slides |
| FTP / SFTP / FTPS | File Transfer Protocol (FTP) transfers files using separate control and data connections without encryption. SFTP transfers files over SSH, while FTPS protects FTP using TLS. | Replacing unencrypted FTP with SFTP to protect transferred files and credentials. | SSH, TLS, File Transfer, Ports 20/21 | Lecture 07 slides; Lab 7 |
| SMB (Server Message Block) | A network protocol used for sharing files and other resources, commonly using port 445. Disabling SMBv1, requiring signing and restricting network exposure help improve security. | Employees accessing an authorised shared folder on a file server. | File Sharing, smbclient, SMB Signing, NTLM | Lecture 07 slides; Lab 7; [Samba Documentation](https://www.samba.org/samba/docs/current/man-html/smbclient.1.html) |
| Packet Filtering Firewall / ACL | A firewall that compares packet headers against an Access Control List (ACL) using criteria such as source and destination addresses, ports, protocols and, for stateful filtering, connection state. | A firewall allowing authorised HTTPS traffic while blocking unnecessary incoming connections. | Access Control, Default Deny, Network Security | Lecture 07 slides |
| VPN / Tor | A Virtual Private Network (VPN) creates an encrypted tunnel to a gateway. Tor routes traffic through multiple relays to improve privacy. Neither guarantees complete anonymity or protects a compromised device. | Using a VPN to protect communication on public Wi-Fi or Tor to reduce direct exposure of a user's IP address. | Encryption, Gateway, Privacy, Anonymity | Lecture 07 slides |
| Network Scanning / Service Enumeration | Network scanning identifies reachable hosts and available network ports. Service enumeration gathers information about the services running on those hosts. Both require appropriate authorisation and must remain within the approved scope. | An authorised security audit identifying unnecessary services, default credentials, anonymous access and improperly exposed resources. | Nmap, Host Discovery, Port Scanning, Default Credentials, smbclient, Gobuster | Lecture 07 slides; Lab 7; [Nmap Official Book](https://nmap.org/book/); [TryHackMe Nmap](https://tryhackme.com/module/nmap) |

## Tools & Commands

### Connectivity and path

#### ping

- Sends ICMP echo requests to check if a host is online and measure latency (RTT)
- `ping ru.is`
- `ping 192.168.1.1`

#### traceroute 

- (linux) / tracert (win)
- Maps the path backets take to the destination by inrementing TTL. reveals where a connection dies
- `tracroute ru.is`

### CLI tools: interfaces (l2/3)

#### ip addr

- (replaces ifconfig) addresses, masks and MACs, per interface
- `ip addr show`

#### ip route 
- replaces route
- the kernel routing table and the default gateway
- `ip route`

#### ip neigh
- replaces arp
- the ARP cache (neighbour table) 
- `ip neigh`

### cli tools: sockets & DNS

#### ss
- replaces netstat
- dump socket statistics. Fast way to see listening ports.
- `ss -tunlp` (tcp, udp, numeric, listening, process)

#### dig
- detailed DNS lookup. Shows TTL, flags, and exact answer section.
- `dig ru.is MX`
- `dig @1.1.1.1 ru.is`

#### nslookup
- simple name resolution (windows/linx) 
- `nslookup ru.is`

### CLI tools: security & debugging

#### wireshark / tcpdump / tshark
- packet capture, GUI or or command line: the same traffic, read or filtered
- `tcpdump -i eth0 port 80`
- `tshark -Y` "http.request.method == POST"

#### nmap
- network exploration: which addresses answer, which ports are open, and what runs on them
- `nmap -sn` 10.137.0.0/28

### CLI tools: talking to services

#### curl
- http from the shell
- `curl -i https://ru.is`
- `curl -u admin:pass 10.137.0.5`

#### ftp
- file transfer
- `ftp 10.137.0.5`

#### smbclient
- shares: list, then fetch
- `smbclient -L //10.137.0.5 -N`

#### telnet /nc
- e.g. SMTP, MQTT 
- `smbclient -L //10.137.0.5 -N`
- `nc -v 10.137.0.5 1883`

#### mosquitto_sub 
- MQTT subscribe
- `mosquitto_sub -h 10.137.0.5 -t '#' -v`

Default credentials - admin:admin, the password in the manual, are a vulnerability class

### nmap: three different questions

- `nmap -sn 10.137.0.0/28` who is there: no ports, just which of the fourteen usable addresses answer
- `nmap -sV 10.137.0.5` - which ports are open: on one host, the common ports only
- `nmap -sV -p- 10.137.0.5` every port and what is listening on each (-sV)

Unauthorized scanning can be a criminal offence!

## Additional Research

**Trusting the inside**: UPnP asks the NAT router for a forward and the mapping stays. Why does that make NAT not a firewall? What breaks when you switch UPnP off?

- NAT allows multiple devices on a private network to share a public IP

A side effect NAT is unsolicited incoming connections are usually unable to reach internal devices - no mapping to tell the router where the traffic goes.

- UPnP allows apps and devices inside the network to auto request port forwards from the router.

- This means NAT is an address translation mechanism, not a security policy (firewall)

Untrusted apps inside the network can request port forwards thru UPnP - exposing an internal service without the user's knowledge. The mapping may persist after the app stops using it.

A firewall is designed to enforce rules about which traffic is permitted.

When UPnP is disabled apps that depend on automatically established incoming connections may stop working properly:

- P2P apps, onlines games, remote access.

Key takeaway: NAT provides incidental protection but not be relied upon as a firewall substitute.


**Inspecting HTTPS**: A corporate firewall reads TLS end-to-end encrypted traffic. How can it do that? In what way could this weaken security instead if increasing it?

The firewall acts as a intermediary, creating two separate encrypted connections, decrypting and inspecting traffic between them.

Weaknesses:

- Firewall becomes a point of failure containing sensitive info.
- May perform weaker certif. validation than the browser.
- Compromising the corp. certif. authority could have serious consequences.
- Genuine end to end confidentiality is lost.

Key takeaway: TLS inspection increases visibility for the org at the cost of introducing another trusted intermediary.

**Poisoned names**: A DNS resolver is lied to, so the bank’s domain name gets mapped to the attacker’s IP address. Can they read the session? What protects you against this attack? What do browsers do to protect users that don’t understand the technology? Look up DNSSEC — the fix exists, so why is it not used everywhere?

DNS translates domain names into IP. DNS poison means that this translation has been manipulated.

The attacker cannot read the the session normally, given HTTPS is correctly implemented.

The attacker still needs to prove to your browser they are the bank, they would usually lack a valid TLS certif. and corresponding private key for the bank's domain.

Controlling where the connection goes is != controlling the identity of its destination.

Browsers automatically perform certif. validation, display prominent warnings when validation fails, and use mechanisms suchs as HSTS (HTTP Strict Transport Security) to enforce HTTPS and prevent users from bypassing certain certificate errors.

**DNSSEC** - Adds digital signatures to DNS records, allowing a validating resolver to verify that DNS info is authentic and has not been altered.

DNSSEC = verifies whether the DNS answer is authentic.

TLS certificate = verifies whether the server is authorised to represent the requested domain.

Why isnt DNSSEC used everywhere?

- Additiona config and maintenance complexity.
- Crypto keys need to be managed and periodically replaced.
- Config mistakes can make legit websites completely inaccessible.

**Cheat sheet extraction**

| Topic | Main concept to remember |
| --- | --- |
| NAT and UPnP | NAT translates addresses rather than enforcing security policies. UPnP allows internal devices to request incoming connections. Disabling it affects applications relying on automatic port forwarding. |
| HTTPS inspection | A trusted corporate intermediary establishes two separate TLS connections. This introduces another point of trust and potential compromise. |
| DNS poisoning | Redirects users to an incorrect IP address, but TLS certificate validation can prevent impersonation. |
| Browser protection | Automatic certificate validation, security warnings and HSTS. |
| DNSSEC | Digitally signs DNS information to prevent undetected manipulation. Adoption is limited by complexity, maintenance costs and availability risks. |
