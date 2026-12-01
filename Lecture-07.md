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

