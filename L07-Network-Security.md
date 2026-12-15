# L07 — Network Security

## Network layer
- IP is best effort, no guarantees, IPv4 = 32 bits, private 10/8, 172.16/12, 192.168/16, localhost 127.0.0.1
- **CIDR:** `192.168.1.18/28` = 16 addresses, 14 hosts (network .16, broadcast .31)
- **NAT:** many hosts behind one address, **not a firewall**
- Routing hop by hop, longest prefix wins, **BGP hijack:** nobody verifies (Pakistan vs YouTube 2008), fix RPKI

## Transport
- TCP: SYN, SYN-ACK, ACK, reliable, UDP: no handshake, fast
- SYN flood: SYN cookies, UDP spoofing/amplification: ingress filtering (BCP 38)

## Protocols
| Protocol | Port | Note |
|---|---|---|
| HTTP / HTTPS | 80 / 443 | HTTPS = HTTP in TLS |
| SSH | 22 | encrypted, use keys |
| Telnet | 23 | cleartext |
| DNS | 53 | cache poisoning |
| DHCP | 67/68 | rogue DHCP |
| FTP | 20/21 | not encrypted |
| SMB | 445 | EternalBlue, WannaCry |

- Email: SMTP sends, IMAP/POP3 fetch, SPF/DKIM/DMARC check the sender
- TLS hides content, not addresses or timing

## Security
Firewall: default deny, VPN: encrypted tunnel, not anonymity, Tor: site sees the exit node, SSH: no passwords, no root login, fail2ban

~~~bash
ss -tunlp                       # listening ports
nmap -sn <subnet>               # who is up
nmap -sV -p- <target>         # all ports + versions
ssh -L 8000:TARGET:<port> user@JUMP -N   # tunnel via jump host
~~~

## Connections
Layers 1–2: [L06](L06-OSINT-OPSEC-and-Networks), certificates: [L05](L05-Cryptography), Zero Trust: [L11](L11-Principles-of-Defense)

## Question (Further Studies)
**How can HTTPS inspection weaken security?** The firewall decrypts traffic with a company root CA installed on all devices, which breaks end-to-end encryption and makes the firewall a high-value target. See [Further Research](Further-Research).

## Sources
L07 slides, Stephan Schiffel, RU 2026, [RFC 4987 (SYN flooding)](https://www.rfc-editor.org/rfc/rfc4987), [Nmap reference](https://nmap.org/book/man.html)