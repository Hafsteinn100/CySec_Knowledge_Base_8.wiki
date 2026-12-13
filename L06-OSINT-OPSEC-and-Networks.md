# L06 — OSINT, OPSEC & Computer Networks


## 1. What is OSINT ?

* OSINT = Open Source Intelligence = finding info using only public and legal sources
* No hacking. Like a detective who only uses what's already out there. The skill is putting small pieces together
* Sources: Google, social media, Whois, public records, company reports, news, hidden info in PDFs, GitHub history

## 2. Who uses it ?

* Red team (pentesters): gather info before touching anything, find servers and employees to phish
* Blue team (defenders): look for leaked passwords and leaked code online
* Criminals:
            * Target profiling: Linkedin shows the IT admins and the tech used
            * Spear phishing: personal fake email using social media info
            * Doxing: finding someones real name/adress

## 3. Google Dorking

* special google commands to filter results:

|Command|Does|
|---|---|
|`site:ru.is`|only one website|
|`filetype:pdf`|only one file type|
|`intitle:"index of"`|open server folders|


## 4. Tools

|Tool|Used for|
|---|---|
|Sherlock|accounts from a username|
|Google Lens, TinEye|reverse image search|
|EXIF|info inside photos (date, camera, GPS)|
|Whois|who owns a domain|
|Wayback Machine|old/deleted versions of websites|
|Wappalyzer|what software a site runs, old version = weak spot|



## 5. DNS and certificates

DNS is basically the phone book of the internet. The records show who a company works with:

|Record|Shows|
|---|---|
|MX|who handles their email|
|SPF|who can send email in their name|
|DMARC|what happens to fake emails|

* passive = target doesn't notice (crt.sh), active = target sees it in their logs


## 6. OPSEC

OPSEC = not leaving a trail while investigating.

|Method|Does|
|---|---|
|VM|keeps malware away from the real computer|
|VPN / Tor|hides the IP|
|Sock puppet|fake profile|

* never log into personal accounts in the research VM


## 7. Network basics

* switch = connects devices in the same network
* router = connects different networks

|Address|Example|
|---|---|
|MAC (local)|00:1A:2B:3C:4D:5E|
|IP (internet)|192.168.1.15|
|Domain|canvas.ru.is|
|Port|80 (HTTP), 22 (SSH)|

* open ports = possible way in, Nmap scans for them


## 8. Physical and link layer

* physical layer = cables and signals (attacks: wiretapping, jamming Wi-Fi)
* physical access beats any software protection
* link layer = delivery inside the same network (Ethernet, Wi-Fi, Bluetooth)
* ARP = finds the MAC address for an IP


## 9. Layer 2 attacks

|Attack|What happens|Defence|
|---|---|---|
|ARP poisoning|attacker pretends to be the router (Man-in-the-Middle)|ARP inspection|
|MAC flooding|switch gets overloaded and sends everything everywhere|port security|
|Rogue access point|fake Wi-Fi that steals logins|VPN, avoid open Wi-Fi|
|Deauth|kicks people off the Wi-Fi|WPA3|
|BadUSB|USB stick acts like a keyboard|disable USB ports|

* Bluetooth is insecure by design, best is to turn it off




