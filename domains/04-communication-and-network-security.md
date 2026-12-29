# Domain 4: Communication and Network Security

[Previous: Security Architecture and Engineering](03-security-architecture-and-engineering.md) | [Home](../README.md) | [Next: Identity and Access Management](05-identity-and-access-management.md)

**Contents:** [OSI and TCP/IP models](#osi-and-tcpip-models) · [IP addressing](#ip-addressing) · [Ports to know](#ports-to-know) · [Transmission basics](#transmission-basics) · [Network devices and segmentation](#network-devices-and-segmentation) · [Firewalls](#firewalls) · [Software-defined networking](#software-defined-networking) · [Routing and WAN technologies](#routing-and-wan-technologies) · [Wireless](#wireless) · [VPNs and tunneling](#vpns-and-tunneling) · [Secure protocols](#secure-protocols) · [Email security](#email-security) · [Network attacks](#network-attacks)

---

## OSI and TCP/IP models

| # | OSI layer | Data unit | What it does | Examples | Common attacks |
|---|---|---|---|---|---|
| 7 | **Application** | Data | Interface for user applications | HTTP, FTP, SMTP, DNS, SNMP, SSH | XSS, SQL injection |
| 6 | **Presentation** | Data | Formats, encodes, encrypts | ASCII, JPEG, MPEG | |
| 5 | **Session** | Data | Opens, maintains, closes sessions | RPC, NetBIOS, NFS, SOCKS | Session hijacking |
| 4 | **Transport** | Segment (TCP), datagram (UDP) | End-to-end delivery, flow control | TCP, UDP | SYN flood, fraggle |
| 3 | **Network** | Packet | Logical addressing and routing | IP, ICMP, IGMP, IPsec, OSPF; routers | Smurf, teardrop, spoofing |
| 2 | **Data link** | Frame | Delivery on the local network | Ethernet, PPP, L2TP, ARP; switches, bridges | MAC flooding, VLAN hopping, ARP poisoning |
| 1 | **Physical** | Bits | Signals over a medium | Cables, hubs, SONET | Sniffing, cable tapping |

Protocols do not always fit neatly into one layer, and study sources differ. SSL/TLS, for example, is placed anywhere from layer 4 to layer 6.

- **Encapsulation:** Moving down the layers. Each adds a header, and the data link layer also adds a trailer.
- **Decapsulation:** Moving up the layers.

| TCP/IP layer | OSI layers |
|---|---|
| Application | Application, Presentation, Session |
| Transport | Transport |
| Internet | Network |
| Link (network access) | Data link, Physical |

## IP addressing

**Private ranges (RFC 1918)**

| CIDR | Start | End |
|---|---|---|
| 10.0.0.0/8 | 10.0.0.0 | 10.255.255.255 |
| 172.16.0.0/12 | 172.16.0.0 | 172.31.255.255 |
| 192.168.0.0/16 | 192.168.0.0 | 192.168.255.255 |

**Address classes (historical, replaced by CIDR)**

| Class | First octet | Use |
|---|---|---|
| A | 1 to 126 | Large networks |
| B | 128 to 191 | Medium networks |
| C | 192 to 223 | Small networks |
| D | 224 to 239 | Multicast |
| E | 240 to 255 | Experimental |

127 is reserved for loopback.

- **NAT:** Translates private addresses to public ones and hides internal addresses.
- **PAT:** NAT that uses port numbers so many hosts can share one public address.
- **ARP:** Resolves an IP address to a MAC address.
- **RARP:** Resolves a MAC address to an IP address. Obsolete.
- **BOOTP:** Gave diskless workstations an address and boot file. Replaced by DHCP.
- **Dual stack:** Runs IPv4 and IPv6 on the same host.
- **IGMP:** Manages multicast group membership.
- **Domain registrar:** Company authorized by ICANN to register domain names.

## Ports to know

| Service | Port |
|---|---|
| FTP data / control | TCP 20 / 21 |
| SSH, SCP, SFTP | TCP 22 |
| Telnet | TCP 23 |
| SMTP | TCP 25 |
| DNS | UDP and TCP 53 |
| TFTP | UDP 69 |
| HTTP / HTTPS | TCP 80 / 443 |
| Kerberos | UDP and TCP 88 |
| LDAP / LDAPS | TCP 389 / 636 |
| IKE (IPsec) | UDP 500, and 4500 with NAT traversal |
| Microsoft SQL Server | TCP 1433, UDP 1434 |
| L2TP | UDP 1701 |

ESP and AH are not ports. They are IP protocol numbers 50 and 51.

## Transmission basics

- **Analog vs. digital:** Continuous signal vs. on-off pulses.
- **Synchronous vs. asynchronous:** Uses a clock and suits high speeds, vs. start and stop bits that suit small amounts of data.
- **Baseband vs. broadband:** One channel vs. many simultaneous channels.
- **Circuit switching:** Dedicated physical path.
- **Packet switching:** Data is split up and shares virtual circuits. More efficient.

**Media access**

| Method | How it works | Used in |
|---|---|---|
| **CSMA** | Checks whether the medium is free before sending | Basis for the two below |
| **CSMA/CD** | Detects collisions, waits a random time, resends | Older half-duplex Ethernet |
| **CSMA/CA** | Tries to avoid collisions before sending | Wi-Fi |
| **Token passing** | Only the device holding the token can send | Token Ring, FDDI |
| **Polling** | A primary device asks each secondary device in turn | SDLC, mainframes |

## Network devices and segmentation

| Device | Layer | Notes |
|---|---|---|
| **Hub / concentrator** | 1 | Combines connections. One collision domain |
| **Bridge** | 2 | Connects segments and filters by MAC address |
| **Switch** | 2 | One collision domain per port. VLANs separate broadcast domains |
| **Router** | 3 | Separates broadcast domains |
| **Gateway** | Up to 7 | Translates between different protocols |
| **Multiplexer** | 1 | Carries several signals over one circuit |
| **CSU/DSU** | 1 | Connects a customer network to a carrier's digital line |

- **Collision domain:** Segment where simultaneous transmissions can collide.
- **Broadcast domain:** Segment where every device receives a broadcast.
- **Intranet:** Private internal network.
- **Extranet:** Part of the network shared with partners or customers.
- **DMZ (perimeter network, screened subnet):** Holds public-facing services, separated from the internal network.
- **Bastion host:** Hardened system exposed to the internet.
- **Network access control (NAC):** Checks devices against policy and can quarantine those that fail.
- **IEEE 802.1X:** Port-based access control that uses EAP.
- **Endpoint detection and response (EDR):** Monitors endpoints to detect and respond to threats.
- **PBX:** Private phone switch for an organization.
- **Content delivery network (CDN):** Geographically distributed servers that improve speed and availability.

**Storage networking**

- **Fibre Channel:** High-speed network for SANs.
- **FCoE:** Fibre Channel over Ethernet.
- **iSCSI:** SCSI commands over TCP/IP.

## Firewalls

| Type | Layer | How it filters |
|---|---|---|
| **Static packet filtering (stateless)** | 3 | Header fields such as addresses and ports. Fast, no awareness of sessions |
| **Circuit-level** | 5 | Whether a session is allowed. *Example: SOCKS* |
| **Stateful inspection** | 3 and up | Context of the connection. Allows replies to internal requests |
| **Application-level (proxy)** | 7 | Content of a specific protocol |
| **Next-generation (NGFW)** | Up to 7 | Deep packet inspection, IPS, and threat intelligence |
| **Web application firewall (WAF)** | 7 | HTTP traffic. Helps against XSS, CSRF, and SQL injection |
| **Unified threat management (UTM)** | Multiple | Firewall plus IDS/IPS, proxy, and more in one device |

**Architectures**

- **Dual-homed host:** One system with two network cards.
- **Screened host:** A packet-filtering router in front of a bastion host.
- **Screened subnet:** A subnet between two firewalls. The most secure of the three.
- **Three-legged firewall:** One firewall with internal, external, and DMZ interfaces.

**Rules**

- **Allow list:** Only listed items are permitted.
- **Deny list:** Listed items are blocked, and everything else is permitted.
- **Explicit deny:** Blocks specific traffic.
- **Implicit deny:** Blocks anything not specifically allowed.

**IDS/IPS placement:** **Inline** devices sit in the traffic path and can block it. **Out-of-band** devices watch a copy.

## Software-defined networking

SDN separates decision-making from forwarding, so the network can be managed centrally and adapt quickly.

| Plane | Role |
|---|---|
| **Application** | Programs that use the network through the controller |
| **Control** | Decides where traffic goes. The SDN controller is here |
| **Data** | Forwards traffic |
| **Management** | Administers devices with SSH, SNMP, and syslog |

**SD-WAN** applies SDN to wide area networks, often to connect sites with cloud services.

## Routing and WAN technologies

- **OSPF:** Link-state protocol. Learns the whole area's topology and uses cost.
- **RIP:** Distance-vector protocol. Uses hop count.
- **BGP:** Path-vector protocol that routes between networks on the internet.
- **MPLS:** Forwards traffic using short labels instead of long network addresses.

**Older WAN technologies**

| Technology | Notes |
|---|---|
| **X.25** | Early packet switching with heavy error correction. Uses LAPB |
| **Frame Relay** | Layer 2 packet switching with virtual circuits. No error correction |
| **ATM** | Cell switching with fixed 53-byte cells |
| **SMDS** | Connectionless packet switching between LANs |
| **SDLC / HDLC** | Synchronous serial protocols. SDLC is for mainframes, and HDLC extends it |
| **HSSI** | High-speed physical interface between DTE and DCE |
| **ISDN** | Digital voice and data over phone lines |
| **DSL** | High-speed data over copper phone lines. Speed drops with distance |
| **SLIP** | Early serial protocol, replaced by PPP |
| **PPP** | Point-to-point links. Supports PAP, CHAP, and EAP |

- **DTE vs. DCE:** Customer equipment vs. carrier equipment.
- **Permanent virtual circuit (PVC):** Always available, like a leased line.
- **Switched virtual circuit (SVC):** Created when needed, like a phone call.
- **Line speeds:** T1 is 1.544 Mbps, T3 is about 44.7 Mbps, and E1 is 2.048 Mbps.

## Wireless

| Standard | Name | Maximum speed | Band |
|---|---|---|---|
| 802.11b | | 11 Mbps | 2.4 GHz |
| 802.11a | | 54 Mbps | 5 GHz |
| 802.11g | | 54 Mbps | 2.4 GHz |
| 802.11n | Wi-Fi 4 | 600 Mbps | 2.4 and 5 GHz |
| 802.11ac | Wi-Fi 5 | 6.9 Gbps | 5 GHz |
| 802.11ax | Wi-Fi 6 / 6E | 9.6 Gbps | 2.4, 5, and 6 GHz |
| 802.11be | Wi-Fi 7 | About 46 Gbps | 2.4, 5, and 6 GHz |

**Other IEEE standards:** 802.3 Ethernet, 802.15.1 Bluetooth, 802.16 WiMAX, 802.1AE MACsec (layer 2 encryption and integrity).

**Wireless security**

| Protocol | Encryption | Status |
|---|---|---|
| **WEP** | RC4 | Broken. Do not use |
| **WPA** | RC4 with TKIP | Deprecated |
| **WPA2** | AES-CCMP | Acceptable |
| **WPA3** | AES with SAE key exchange | Preferred |

TKIP added a message integrity check and a sequence number to address weaknesses in WEP.

**Modes**

- **Infrastructure:** Clients connect through an access point.
- **Ad hoc:** Clients connect directly to each other.
- **Client isolation:** Clients can reach the access point but not each other.
- **Monitor:** Listens to traffic without sending.

**Spread spectrum**

- **FHSS:** Hops between frequencies one at a time.
- **DSSS:** Uses the whole band at once, with a chipping code to rebuild damaged data.
- **OFDM:** Splits data across many closely spaced channels.
- **MIMO:** Uses several antennas to increase speed.
- **CDMA:** Gives each call a unique code so many can share a channel.

**Antennas**

| Type | Pattern |
|---|---|
| Monopole, dipole | Omnidirectional |
| Loop | Often omnidirectional. Used for TV and RFID |
| Panel | Directional from one side |
| Yagi, cantenna | Directional |
| Parabolic | Highly directional, for long distances |

**Bluetooth attacks**

- **Bluejacking:** Sends unsolicited messages.
- **Bluesnarfing:** Steals data.
- **Bluebugging:** Takes control of the device.

**Others:** **Zigbee** is a low-power personal area network for IoT. **Li-Fi** sends data using LED light.

## VPNs and tunneling

**Tunneling** places one packet inside another. A tunnel is only secure if it is also encrypted.

| Protocol | Layer | Notes |
|---|---|---|
| **PPTP** | 2 | Obsolete and insecure |
| **L2F** | 2 | Cisco. No encryption |
| **L2TP** | 2 | No encryption of its own, so it is paired with IPsec (ESP) |
| **IPsec** | 3 | Authenticates and encrypts IP traffic |
| **GRE** | 3 | Carries many protocols, such as IPv6 over IPv4. No encryption |
| **TLS** | 4 and up | Used for browser-based and client VPNs |
| **SSH** | 7 | Secure remote access and port forwarding |

**IPsec**

| Component | Provides |
|---|---|
| **Authentication Header (AH)** | Integrity, origin authentication, replay protection. No confidentiality |
| **Encapsulating Security Payload (ESP)** | Confidentiality, and usually integrity and authentication |
| **Internet Key Exchange (IKE)** | Authenticates peers and negotiates security associations |

- **Transport mode:** Protects the payload and keeps the original IP header.
- **Tunnel mode:** Protects the entire original packet and adds a new header.
- **IKEv1 main mode:** Six messages, and identities are protected.
- **IKEv1 aggressive mode:** Three messages. Faster, but exposes a hash that can be attacked offline. IKEv2 has replaced both.

**Split tunneling** sends only some traffic through the VPN. The rest bypasses its protection.

## Secure protocols

- **TLS:** Uses asymmetric cryptography to set up symmetric session keys. All versions of SSL, along with TLS 1.0 and 1.1, are deprecated.
- **HTTPS:** HTTP over TLS. Protects the entire message, including headers.
- **S-HTTP:** Encrypted individual messages but not headers. Obsolete.
- **SSH:** Encrypted remote access. Replaces Telnet, RSH, and RCP. SCP and SFTP use it to transfer files.
- **SRTP:** Encrypted and authenticated version of RTP, for voice and video.
- **VoIP:** Voice calls over an IP network.
- **SIP:** Sets up, manages, and ends voice and video sessions.
- **DNSSEC:** Signs DNS records so they can be verified. Does not encrypt them.
- **SKIP:** Older session-by-session key exchange protocol.

**Point-to-point authentication**

| Protocol | Notes |
|---|---|
| **PAP** | Sends the password in cleartext |
| **CHAP** | Challenge and response. Never sends the password, and repeats during the session |
| **EAP** | Framework that supports many methods, including certificates and smart cards |
| **PEAP** | Protects EAP inside a TLS tunnel |
| **LEAP** | Cisco proprietary. Broken, so avoid it |

## Email security

| Technology | What it does |
|---|---|
| **S/MIME** | Encrypts and signs email using PKI. Plain MIME has no security |
| **PGP** | Encrypts and signs email, files, and disks. Uses a web of trust instead of a CA |
| **SPF** | Lists which servers may send mail for a domain |
| **DKIM** | Digitally signs messages |
| **DMARC** | Tells receivers what to do when SPF and DKIM checks fail |

**SMTP** sends mail. **POP3** and **IMAP4** retrieve it.

## Network attacks

| Attack | How it works |
|---|---|
| **SYN flood** | Leaves many half-open TCP connections to use up server resources |
| **Smurf** | Sends spoofed ICMP echo requests to a broadcast address, so replies flood the victim |
| **Fraggle** | Like smurf, but uses UDP echo and chargen |
| **Teardrop** | Overlapping IP fragments that crash reassembly |
| **LAND** | Packet with the same source and destination address and port |
| **Ping of death** | Oversized ping packet |
| **Ping flood** | Large volume of echo requests |
| **DNS cache poisoning / pharming** | False DNS data sends users to a fake site |
| **MAC (CAM table) flooding** | Fills a switch's table so it sends traffic out of every port |
| **VLAN hopping** | Switch spoofing or double tagging to reach another VLAN |
| **ARP poisoning** | False ARP replies redirect local traffic |

**VLAN hopping prevention:** Disable automatic trunking and use a dedicated native VLAN.

---

[Previous: Security Architecture and Engineering](03-security-architecture-and-engineering.md) | [Home](../README.md) | [Next: Identity and Access Management](05-identity-and-access-management.md)
