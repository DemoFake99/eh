# ETHICAL HACKING COMMANDS FOR LINUX

## PRACTICAL 1: RECONNAISSANCE

**Aim:** To perform passive information gathering, domain and DNS analysis, and identify publicly available information.

### A. Passive Information Gathering

**1. Google Search**
- Search for a company's name on Google.
- Helps find publicly available information about the company.

**2. WHOIS Website**
- Website: https://who.is/
- Displays domain registration information.

**3. WHOIS Command**
```bash
whois youtube.com
```
- Displays domain registration details such as registrar and nameservers.

**4. Company Research (Google / LinkedIn)**
- Search for a company on Google or LinkedIn.
- Helps identify company details, employees, and services.

**5. Company Website**
- Visit the official company website.
- Helps understand the company's services, contact details, and public information.

### B. Domain and DNS Analysis

**1. WHOIS**
```bash
whois youtube.com
```
- Retrieves domain registration information.

**2. Find IPv4 Address (A Record)**
```bash
dig youtube.com A
dig youtube.com A +short
```
- Finds the IPv4 address associated with a domain.
- `+short` displays only the result.

**3. Find IPv6 Address (AAAA Record)**
```bash
dig youtube.com AAAA
dig youtube.com AAAA +short
```
- Finds the IPv6 address associated with a domain.

**4. Find Name Servers (NS Record)**
```bash
dig youtube.com NS
dig youtube.com NS +short
```
- Identifies the DNS name servers responsible for the domain.

**5. Find Mail Servers (MX Record)**
```bash
dig youtube.com MX
```
- Identifies the mail servers responsible for receiving emails.

**6. Find TXT Records**
```bash
dig youtube.com TXT
```
- Displays text-based DNS records used for verification and email security.

**7. Find SOA Record**
```bash
dig youtube.com SOA
```
- Displays administrative information about the DNS zone.

**8. Query Using Cloudflare DNS**
```bash
dig @1.1.1.1 youtube.com A
```
- Queries Cloudflare's DNS server for the domain's IPv4 address.

### C. Identify Publicly Available Data

**1. Google Dorking**
```text
site:google.com filetype:pdf
```
- Searches for publicly indexed PDF files on the specified domain.

**2. Search Organization Documents**
```text
site:example.com filetype:pdf
```
- Finds publicly indexed PDF documents belonging to an organization.

**3. Internet Archive**
Website: https://archive.org/
- Helps find archived websites and historical information.

---

## PRACTICAL 2: SCANNING

**Aim:** To perform network scanning, identify open ports, identify services, and perform basic vulnerability scanning.

### A. Network Scanning

**1. Scan Localhost**
```bash
nmap 127.0.0.1
```
- Scans your own computer to identify open ports.

**2. Display IP Addresses**
```bash
ip -br addr
```
- Displays network interfaces and their IP addresses.

**3. Display Routing Table**
```bash
ip route
```
- Displays network routes and the default gateway.

**4. Discover Active Hosts**
```bash
nmap -sn 192.168.1.0/24
```
- Discovers active devices on the specified authorized network.

### B. Identify Open Ports

**1. Scan Specific Ports**
```bash
nmap -p 22,80,443 127.0.0.1
```
- Checks whether ports 22, 80, and 443 are open.

**2. Scan All TCP Ports**
```bash
nmap -p- 127.0.0.1
```
- Scans all 65,535 TCP ports on the target system.

### C. Service Identification

**1. Identify Running Services**
```bash
nmap -sV 127.0.0.1
```
- Detects running services and their versions.

**2. Identify Services on Specific Ports**
```bash
nmap -sV -p 22,80,443 127.0.0.1
```
- Identifies services running on the specified ports.

**3. Operating System Detection**
```bash
sudo nmap -O 127.0.0.1
```
- Attempts to identify the target computer's operating system.

### D. Vulnerability Scanning

**1. Basic Vulnerability Scan**
```bash
nmap -sV --script "vuln and safe" 127.0.0.1
```
- Runs safe Nmap vulnerability-related scripts against the local system.

---

## PRACTICAL 3: ENUMERATION

**Aim:** To perform user enumeration, service enumeration, and resource discovery.

### A. User Enumeration

**1. Display Current Username**
```bash
whoami
```
- Displays the currently logged-in username.

**2. Display User ID and Group ID**
```bash
id
```
- Displays the user's UID, GID, and group memberships.

**3. Display Logged-in Usernames**
```bash
users
```
- Displays usernames of currently logged-in users.

**4. Display Login History**
```bash
last
```
- Displays previous user login history.

**5. Display Last Login Information**
```bash
lastlog
```
- Displays the last login time of system users.

**6. Display User Groups**
```bash
groups
```
- Displays the groups to which the current user belongs.

**7. Display Logged-in Sessions**
```bash
who
```
- Displays information about currently logged-in users.

**8. Display Hostname**
```bash
hostname
```
- Displays the name of the current computer.

**9. Display User Account Information**
```bash
cat /etc/passwd
```
- Displays system user account information.

### B. Service Enumeration

**1. Display Network Interfaces**
```bash
ip addr
```
- Displays network interfaces and their IP addresses.

**2. Identify Running Services**
```bash
nmap -sV 127.0.0.1
```
- Identifies open ports and running services.

### C. Resource Discovery

**1. Start Python HTTP Server**
```bash
python3 -m http.server 8000
```
- Starts a local HTTP server on port 8000 and generates network traffic.

**2. Verify HTTP Server**
```bash
curl -I http://127.0.0.1:8000/
```
- Checks whether the local HTTP server is responding.

**3. Discover Directories Using Gobuster**
```bash
gobuster dir -u http://127.0.0.1:8000 -w /usr/share/dirb/wordlists/common.txt
```
- Searches for existing directories and files using a wordlist.

---

## PRACTICAL 5: NETWORK TESTING

**Aim:** To perform packet analysis, network monitoring, and understand network sniffing concepts.

### A. Packet Analysis

**1. Display IP Addresses**
```bash
ip addr
```
- Displays network interfaces and their IP addresses.

**2. Test Internet Connectivity (Google DNS)**
```bash
ping -c 4 8.8.8.8
```
- Sends four ICMP packets to test network connectivity.

**3. Display Network Routes**
```bash
ip route
```
- Displays the routing table and default gateway.

**4. Test Internet Connectivity (Cloudflare DNS)**
```bash
ping -c 4 1.1.1.1
```
- Sends four ICMP packets to test connectivity.

**5. Capture ICMP Packets Using tcpdump**
```bash
sudo tcpdump -i any -n icmp
```
- Captures ICMP packets from available network interfaces.

### B. Packet Analysis Using Wireshark

**Steps:**
1. Open Wireshark.
2. Select your active network interface.
3. Click Start Capturing Packets.
4. Generate network traffic using:
```bash
ping -c 4 8.8.8.8
```
5. Stop the packet capture.
6. Select any captured packet.
7. Check the following details:
   - Protocol: Type of network protocol.
   - Source Address: Sender's IP address.
   - Destination Address: Receiver's IP address.
   - Packet Details: Detailed packet information.

### C. View Network Traffic Graph

**Steps:**
1. Open the captured packet file in Wireshark.
2. Click Statistics.
3. Select I/O Graphs.
4. Observe the network traffic graph.

- Displays the amount of network traffic over time.

---

## QUICK REVISION: ALL COMMANDS

### Practical 1 – Reconnaissance
```bash
whois youtube.com
dig youtube.com A
dig youtube.com A +short
dig youtube.com AAAA
dig youtube.com AAAA +short
dig youtube.com NS
dig youtube.com NS +short
dig youtube.com MX
dig youtube.com TXT
dig youtube.com SOA
dig @1.1.1.1 youtube.com A
```

### Practical 2 – Scanning
```bash
nmap 127.0.0.1
ip -br addr
ip route
nmap -sn 192.168.1.0/24
nmap -p 22,80,443 127.0.0.1
nmap -p- 127.0.0.1
nmap -sV 127.0.0.1
nmap -sV -p 22,80,443 127.0.0.1
sudo nmap -O 127.0.0.1
nmap -sV --script "vuln and safe" 127.0.0.1
```

### Practical 3 – Enumeration
```bash
whoami
id
users
last
lastlog
groups
who
hostname
cat /etc/passwd
ip addr
nmap -sV 127.0.0.1
python3 -m http.server 8000
curl -I http://127.0.0.1:8000/
gobuster dir -u http://127.0.0.1:8000 -w /usr/share/dirb/wordlists/common.txt
```

### Practical 5 – Network Testing
```bash
ip addr
ping -c 4 8.8.8.8
ip route
ping -c 4 1.1.1.1
sudo tcpdump -i any -n icmp
```

**IMPORTANT NOTES:**
1. Use `nmap` instead of the incorrect spelling `namp`.
2. Use `127.0.0.1` for localhost.
3. Use `-p` to specify ports in Nmap.
4. Use `192.168.1.0/24` as the typical subnet example; replace it with your actual authorized lab subnet.
5. Practical 4 was not included in the original notes, so the original numbering is retained.
6. Perform scanning and enumeration only on systems and networks where you have permission.
