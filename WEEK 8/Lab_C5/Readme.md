# Lab Week 8 – Vulnerability Analysis: Chapter 5 Enumeration

## 1. Student Information

| Information | Details |
|---|---|
| Name | Baderi Emir |
| Subject | Vulnerability Analysis |
| Lab | Week 8 – Chapter 5: Enumeration |
| Attacker Machines | Kali Linux, Windows 10 |
| Target Machine | Metasploitable 2 |
| Target IP Address | `192.168.56.103` |
| Kali Linux IP | `192.168.56.102` |
| Windows 10 IP | `192.168.56.104` |
| Network Configuration | VirtualBox Host-only Adapter |

---

## 2. Introduction

Enumeration is an important stage of vulnerability analysis and penetration testing. After identifying a target and discovering its available services, enumeration is performed to collect more detailed information about the target system.

This information may include usernames, hostnames, network services, shared directories, DNS records, operating system details and service versions.

The purpose of this laboratory exercise is to perform different enumeration techniques against a Metasploitable 2 virtual machine using Kali Linux and Windows 10.

A total of 20 challenges were completed or investigated to understand how enumeration tools identify exposed information and potential security weaknesses.

## 3. Lab Environment and Network Setup

### 3.1 Virtual Machines

The laboratory environment consists of three virtual machines.

| Machine | Purpose | IP Address |
|---|---|---|
| Kali Linux | Main attacker machine | `192.168.56.102` |
| Windows 10 | Additional attacker machine | `192.168.56.104` |
| Metasploitable 2 | Vulnerable target machine | `192.168.56.103` |

### 3.2 Network Configuration

All three virtual machines were configured using the same VirtualBox Host-only Adapter.

This configuration allows the attacker machines to communicate with the vulnerable target in an isolated virtual network.

The subnet used was:

- Network: `192.168.56.0/24`
- Kali Linux: `192.168.56.102`
- Windows 10: `192.168.56.104`
- Metasploitable 2: `192.168.56.103`

### 3.3 Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Port scanning, service detection and enumeration |
| NetBIOS / nbtstat | Hostname and workgroup enumeration |
| nslookup | DNS information gathering |
| dig | DNS record and DNSSEC queries |
| snmpwalk | SNMP enumeration |
| ldapsearch | LDAP enumeration |
| Netcat | Service banner and SMTP enumeration |
| ntpq | NTP enumeration |
| FTP client | Anonymous FTP testing |
| Nmap NSE scripts | SMB, SNMP and DNS enumeration |
| enum4linux | SMB user, group and share enumeration |
| showmount | NFS export enumeration |
| dnsrecon | DNS zone transfer testing |
| finger | User information enumeration |
| rpcinfo | RPC service enumeration |

---

# 4. Challenge Results and Technical Analysis

## Challenge 1: NetBIOS Enumeration

### Objective
Identify the target's hostname, workgroup and running NetBIOS services.

### Command

Run from Windows 10:

```cmd
nbtstat -a 192.168.56.103
```

### Findings

The NetBIOS enumeration revealed the following information:

- Hostname: `METASPLOITABLE`
- Workgroup: `WORKGROUP`
- File server service (`<20>`) is registered.
- Master browser and domain master browser roles are present.

### Analysis and Security Risk

NetBIOS enumeration allows an attacker to discover information about a Windows-compatible network environment without requiring authentication.

The hostname and workgroup provide useful information about the target's network identity. The registered file server service also indicates that SMB file-sharing functionality is active.

An attacker could use this information to perform further SMB enumeration, identify shared folders and investigate potential weaknesses.

**Risk Level: Medium**

---

## Challenge 2: Fast Nmap Scan

### Objective
Quickly identify open ports and services running on the target.

### Command

```bash
nmap -F 192.168.56.103
```

### Findings

- Target host was active.
- Host response latency was approximately 0.0036 seconds.
- 18 open TCP ports were identified.
- Services included FTP, SSH, Telnet, SMTP, DNS, HTTP, SMB, NFS, MySQL, PostgreSQL, VNC and AJP.
- Several legacy and cleartext services were exposed, including Telnet, rlogin and rsh.

### Analysis and Security Risk

The scan revealed that the target exposes a large attack surface through multiple network services.

Some of these services use outdated protocols or transmit information without encryption. This increases the possibility of information disclosure and unauthorized access.

The `-F` option performs a fast scan of commonly used ports rather than every TCP port. Therefore, additional services may be discovered through a more comprehensive scan.

**Risk Level: High**

---

## Challenge 3: DNS Records Enumeration

### Objective
Enumerate DNS records of `google.com` to identify its IP addresses, mail server and name servers.

### Commands

```bash
nslookup google.com
```

```bash
dig ANY google.com
```

```bash
dig MX google.com
```

### Findings

The DNS queries returned the following information:

**A Records (IPv4):**
- Six IPv4 addresses were returned by `nslookup`, ranging from `173.194.41.100` to `173.194.41.139`.
- `dig` returned `142.250.193.238`.

**AAAA Records (IPv6):**
- `2404:6800:4001:805::200e`
- `2404:6800:4001:804::200e`

**MX Record:**
- Mail server: `smtp.google.com`
- Priority: 10

**NS Records:**
- `ns1.google.com`
- `ns2.google.com`
- `ns3.google.com`
- `ns4.google.com`

**SOA Record:**
- Primary server: `ns1.google.com`
- Administrator contact: `dns-admin.google.com`

**HTTPS Record:**
- Advertises HTTP/2 and HTTP/3 support.

Different A record results between queries can occur because of DNS load balancing.

### Analysis and Security Risk

DNS enumeration provides information about an organization's internet infrastructure.

The discovered IP addresses, mail server and name servers help identify the services used by an organization.

Although DNS records are publicly available by design, attackers can use this information during reconnaissance to identify possible targets and investigate DNS misconfigurations.

**Risk Level: Low**

---

## Challenge 4: SNMPwalk Enumeration

### Objective
Attempt to retrieve system information through SNMP using the default `public` community string.

### Command

```bash
snmpwalk -v1 -c public 192.168.56.103
```

### Findings

The command returned:

```text
Timeout: No Response from 192.168.56.103
```

No SNMP agent responded to the request using the default community string.

The UDP 161 check did not produce a usable SNMP response.

### Analysis and Security Risk

SNMP is commonly used to monitor and manage network devices. If SNMP v1 or v2c is exposed with a default community string, an attacker may retrieve system descriptions, network interfaces, uptime and other system information.

In this test, no SNMP information was successfully retrieved.

The timeout indicates that the SNMP enumeration attempt was unsuccessful. It does not independently establish whether the service is disabled, filtered or configured to reject the request.

**Risk Level: Low on this target**

---

## Challenge 5: TTL OS Fingerprinting

### Objective
Estimate the target operating system by examining the TTL value in ICMP echo replies.

### Commands

From Windows 10:

```cmd
ping 192.168.56.103
```

From Kali Linux:

```bash
ping -c 4 192.168.56.103
```

### Findings

The Windows ping results showed:

- TTL: 64
- Packet loss: 0%
- Average response time: approximately 3 ms.

A TTL value of 64 is commonly associated with Linux/Unix systems.

The Kali results showed TTL=255, which differs from the Windows result.

The two results were inconsistent. However, the Windows result was more consistent with other evidence collected from the target, including Samba, NetBIOS and NFS services.

### Analysis and Security Risk

TTL fingerprinting is a simple technique for estimating an operating system without requiring advanced scanning tools.

However, TTL values are not definitive proof of an operating system. Network paths, routers, firewalls and virtualization can affect the observed values.

Therefore, TTL results should be compared with other techniques such as Nmap OS detection and service version detection.

The combined evidence supports identifying the target as a Linux system.

**Risk Level: Low**

---

## Challenge 6: Anonymous LDAP Query

### Objective
Test whether the target allows anonymous LDAP access and whether directory information can be retrieved without authentication.

### Command

```bash
ldapsearch -x -H ldap://192.168.56.103 -b "dc=example,dc=com"
```

### Additional Port Check

```bash
nmap -sV -p 389 192.168.56.103
```

### Findings

The LDAP enumeration attempt was unsuccessful.

The connection test initially showed:

```text
389/tcp filtered ldap
```

After checking the network configuration, the scan returned:

```text
389/tcp closed ldap
```

The LDAP service was therefore not available on TCP port 389 during the test.

No LDAP directory objects, usernames or group information could be retrieved.

### Analysis and Security Risk

An anonymous LDAP bind can expose directory information without requiring valid credentials if the server is configured insecurely.

However, in this laboratory exercise, the target did not provide an accessible LDAP service on port 389.

It is important to distinguish a connection failure from an anonymous bind rejection. A connection failure does not demonstrate that anonymous authentication was tested successfully.

**Risk Level: Low on this target**

---

## Challenge 7: SMTP VRFY / EXPN Enumeration

### Objective
Test whether the SMTP server can reveal valid usernames through the VRFY and EXPN commands.

### Command

```bash
nc 192.168.56.103 25
```

SMTP commands:

```text
VRFY root
EXPN admin
QUIT
```

### Findings

The SMTP server returned the following banner:

```text
220 metasploitable.localdomain ESMTP Postfix (Ubuntu)
```

The banner disclosed the hostname, Postfix software and Ubuntu operating system family.

The `VRFY root` command returned:

```text
252 2.0.0 root
```

This indicates that the server accepted the verification request for the root address.

The `EXPN admin` command returned:

```text
502 5.5.2 Error: command not recognized
```

This indicates that the EXPN command was not supported.

### Analysis and Security Risk

SMTP enumeration can help attackers identify valid email accounts and usernames.

The VRFY response provides information that can be used to build a list of potential accounts for further password attacks.

The server banner also reveals software information that may help attackers investigate version-specific weaknesses.

**Risk Level: Medium**

---

## Challenge 8: NTP Enumeration

### Objective
Attempt to retrieve the target's NTP peers, stratum level and upstream time server.

### Command

```bash
ntpq -p 192.168.56.103
```

### Findings

The command returned:

```text
***Request timed out
```

No NTP peer information or stratum information was retrieved.

The NTP service did not provide a response on UDP port 123 during the test.

### Analysis and Security Risk

NTP enumeration can reveal time synchronization information, upstream servers and parts of an organization's network infrastructure.

An exposed NTP service may also be abused in certain denial-of-service amplification attacks if improperly configured.

In this test, no NTP information was successfully disclosed.

**Risk Level: Low on this target**

---

## Challenge 9: FTP Banner Enumeration

### Objective
Identify the FTP server software and version through its connection banner.

### Command

```bash
nc 192.168.56.103 21
```

### Findings

The FTP server returned:

```text
220 (vsFTPd 2.3.4)
```

This identifies the FTP service as vsFTPd version 2.3.4.

The service was running on TCP port 21.

The software name and version were disclosed without authentication.

### Analysis and Security Risk

Service banners provide attackers with information about the software running on a target.

The identified vsFTPd 2.3.4 release is associated with a known backdoor vulnerability, CVE-2011-2523.

FTP also transmits credentials without encryption when standard FTP authentication is used.

This makes the service an important security concern.

**Risk Level: High**

---

## Challenge 10: Anonymous FTP Login

### Objective
Determine whether the FTP service permits anonymous login without valid user credentials.

### Command

```bash
ftp 192.168.56.103
```

Login details:

```text
Username: anonymous
Password: [Press Enter]
```

### Findings

The FTP login was successful.

The server returned:

```text
230 Login successful.
```

The server also identified its system type as UNIX.

Anonymous access was therefore permitted without a normal user password.

The directory listing should be documented using the actual `pwd` and `ls` results captured during the practical exercise.

### Analysis and Security Risk

Anonymous FTP access allows users to connect to an FTP server without providing a normal account.

If sensitive files are stored in directories accessible to anonymous users, unauthorized individuals may be able to retrieve them.

If upload permissions are also enabled, attackers may potentially misuse the FTP service to store unwanted files.

Combined with the outdated FTP software identified in Challenge 9, this service represents a significant security concern.

**Risk Level: High**

---

## Challenge 11: SMB NSE Enumeration

### Objective
Identify the operating system, Samba version, workgroup, domain information and user accounts through SMB enumeration.

### Commands

```bash
nmap --script smb-os-discovery -p445 192.168.56.103
```

```bash
nmap --script smb-enum-users -p445 192.168.56.103
```

### Findings

The SMB enumeration returned the following information:

| Information | Result |
|---|---|
| Operating System | Unix |
| Samba Version | Samba 3.0.20-Debian |
| Computer Name | metasploitable |
| Domain | localdomain |
| FQDN | metasploitable.localdomain |

A total of 35 user accounts were enumerated without authentication.

Two enabled accounts were identified:

- `msfadmin` (RID 3000)
- `user` (RID 3002)

Other discovered service accounts included:

- mysql
- postgres
- tomcat55
- proftpd
- telnetd
- distccd
- bind
- postfix

### Analysis and Security Risk

SMB enumeration exposed a considerable amount of information about the target.

The attacker could identify the Samba version, host information and available user accounts without providing authentication credentials.

The service account names also reveal information about software and services installed on the system.

Samba 3.0.20 is an outdated version associated with CVE-2007-2447.

This information can help an attacker plan further security testing.

**Risk Level: High**

---

## Challenge 12: Enum4linux Enumeration

### Objective
Enumerate SMB users, groups, shares and password policy information using enum4linux.

### Command

```bash
enum4linux -a 192.168.56.103
```

### Findings

The enumeration revealed:

**Null Session:**
- Anonymous/null session accepted.
- No username or password was required.

**Workgroup and Host:**
- Workgroup: WORKGROUP
- Hostname: METASPLOITABLE
- Operating System: Samba 3.0.20-Debian

**User Enumeration:**
- 35 users discovered.
- Enabled accounts: `msfadmin` and `user`.

**Domain SID:**

```text
S-1-5-21-1042354039-2475377354-766472396
```

**Groups:**

- Domain Admins
- Domain Users
- Domain Guests
- adm
- tty
- disk
- kmem
- dialout
- fax
- voice
- cdrom

**Shares:**

- print$
- tmp
- opt
- IPC$
- ADMIN$

The `tmp` share could be mapped and listed anonymously.

**Password Policy:**

| Policy | Result |
|---|---|
| Minimum Password Length | 5 |
| Password Complexity | Not required |
| Account Lockout Threshold | None |
| Maximum Password Age | Not configured |

### Analysis and Security Risk

The null session configuration allows an unauthenticated user to retrieve information from the SMB service.

The discovered usernames, groups and shared directories provide useful information for further attacks.

The weak password policy also increases the risk of password guessing, particularly when no account lockout threshold is configured.

The exposed SMB shares may contain sensitive files or allow unauthorized file access, depending on their permissions.

**Risk Level: High**

---

## Challenge 13: NFS Exports Enumeration

### Objective
Identify directories shared through the Network File System (NFS) service and determine which clients can access them.

### Command

```bash
showmount -e 192.168.56.103
```

### Findings

The export list returned:

```text
Export list for 192.168.56.103:
/ *
```

This indicates that the root directory `/` is exported to all hosts through the wildcard `*`.

The NFS service was also identified through port 2049, while RPC portmapper was available on port 111.

### Analysis and Security Risk

Exporting the root filesystem to all hosts creates a serious security weakness.

Any machine permitted by the export configuration may potentially access a large portion of the target filesystem.

This could expose configuration files, system information, application data and other sensitive resources.

If the export is writable, unauthorized users may also be able to modify files.

**Risk Level: Critical / High**

---

## Challenge 14: SNMP NSE Enumeration

### Objective
Use Nmap SNMP scripts to retrieve the target's system description and running processes.

### Commands

```bash
nmap -sU -p161 --script=snmp-sysdescr 192.168.56.103
```

```bash
nmap -sU -p161 --script=snmp-processes 192.168.56.103
```

### Findings

- UDP port 161 was reported as `open|filtered`.
- The `snmp-sysdescr` script did not return system information.
- The `snmp-processes` script did not return process information.
- This result agrees with Challenge 4, where `snmpwalk` returned a timeout.

### Analysis and Security Risk

SNMP can expose valuable system information when a device allows unauthenticated or weakly authenticated queries.

In this test, no system description or process list was successfully retrieved.

The `open|filtered` result is inconclusive because UDP scans cannot always distinguish between an open service that does not respond and a filtered service.

However, both SNMP enumeration methods failed to retrieve information.

**Risk Level: Low on this target**

---

## Challenge 15: DNS Zone Transfer

### Objective
Determine whether the DNS server allows unauthorized DNS zone transfers.

A successful AXFR request may reveal all DNS records within a zone.

### Commands

```bash
dig axfr metasploitable.localdomain @192.168.56.103
```

```bash
dnsrecon -d metasploitable.localdomain -n 192.168.56.103 -t axfr
```

### Findings

The `dig` command returned:

```text
; Transfer failed.
```

The DNSRecon test returned no zone records.

The domain used was `metasploitable.localdomain`, identified through the target's hostname information in earlier challenges.

### Analysis and Security Risk

An unrestricted DNS zone transfer can expose internal hostnames, IP addresses and other DNS records.

This information can help an attacker map an organization's internal network.

In this exercise, the server did not provide the requested zone transfer records.

The result indicates that the transfer was unsuccessful, although it does not independently prove that every DNS zone is securely configured.

**Risk Level: Low on this target**

---

## Challenge 16: Service Version Detection

### Objective
Identify the software and version associated with the open TCP ports on the target.

### Command

```bash
nmap -sV 192.168.56.103
```

### Findings

The scan identified:

- 23 open TCP ports.
- 977 filtered TCP ports.

Important discovered services and versions included:

| Service | Version / Information |
|---|---|
| FTP | vsftpd 2.3.4 |
| SSH | OpenSSH 4.7p1 |
| DNS | ISC BIND 9.4.2 |
| HTTP | Apache 2.2.8 |
| MySQL | 5.0.51a |
| PostgreSQL | 8.3.x |
| ProFTPD | 1.3.1 |
| SMB | Samba 3.x |
| IRC | UnrealIRCd |
| Tomcat | Apache Tomcat / Coyote |

An additional service identified as `Metasploitable root shell` was exposed on port 1524.

The target identified itself as:

```text
metasploitable.localdomain
```

Several services were discovered that were not included in the initial fast scan, including ports 512, 1099, 1524, 6667 and 8180.

### Analysis and Security Risk

Service version detection provides important information about the software running on a target.

Outdated software versions may contain publicly documented vulnerabilities that attackers can investigate.

The presence of legacy services, database services and the exposed root shell increases the target's attack surface.

This demonstrates why service version detection is important after an initial port scan.

**Risk Level: Critical / High**

---

## Challenge 17: Operating System Detection

### Objective
Identify the target operating system using Nmap TCP/IP stack fingerprinting.

### Command

```bash
nmap -O 192.168.56.103
```

### Findings

Nmap reported that it could not find both an open and a closed port, meaning that the operating system detection result might be unreliable.

The scan suggested several possible matches:

- AT&T BGW210 (93%)
- Oracle VirtualBox Slirp NAT bridge (92%)
- QEMU user-mode network gateway (90%)

No exact operating system match was identified.

These results appeared inconsistent with the TTL findings and service information collected earlier.

### Analysis and Security Risk

Nmap OS detection uses TCP/IP stack characteristics to estimate the operating system of a target.

However, virtualization, network address translation and firewalls can affect fingerprinting accuracy.

In this case, the result appeared to identify network or virtualization-related characteristics instead of the actual operating system.

Based on the combined evidence from TTL fingerprinting, Samba and service version detection, the target was identified as a Linux system.

**Risk Level: Low**

---

## Challenge 18: Finger Enumeration

### Objective
Determine whether the Finger service is enabled and whether it reveals logged-in user information.

### Command

```bash
finger @192.168.56.103
```

### Findings

The command returned:

```text
finger: connect: Connection refused
```

The target responded, but the connection to the Finger service was refused.

No user information was retrieved.

Finger was also absent from the open services identified during Challenge 16.

### Analysis and Security Risk

The Finger protocol can expose information about users, including login details and other account information.

If enabled without appropriate restrictions, it may provide attackers with useful information for reconnaissance and social engineering.

In this test, the Finger service was not available, so no user information was disclosed.

**Risk Level: Low on this target**

---

## Challenge 19: RPC Information Enumeration

### Objective
Identify RPC services registered with the target's portmapper and determine the ports used by those services.

### Command

```bash
rpcinfo -p 192.168.56.103
```

### Findings

The enumeration identified the following services:

| RPC Service | Version | Port / Protocol |
|---|---|---|
| Portmapper | v2 | 111 TCP and UDP |
| NFS | v2, v3, v4 | 2049 |
| mountd | v1, v2, v3 | 57292 TCP / 50457 UDP |
| nlockmgr | v1, v3, v4 | 51200 TCP / 33362 UDP |
| status | v1 | 49674 TCP / 54554 UDP |

Several RPC services were running on high dynamic ports that were not visible in the standard fast scan.

### Analysis and Security Risk

RPC enumeration allows an attacker to discover services registered with the target's portmapper.

The results provide a better understanding of the target's network services and their associated ports.

The presence of NFS and mountd also supports the findings from Challenge 13, where the root filesystem was found to be exported.

Exposing unnecessary RPC services increases the attack surface and may allow attackers to investigate additional service vulnerabilities.

**Risk Level: High**

---

## Challenge 20: DNSSEC Enumeration

### Objective
Determine whether the DNS server uses DNSSEC NSEC records that could reveal additional DNS names through NSEC enumeration.

### Commands

Initial attempt:

```bash
nmap --script dns-nsec-enum metasploitable.localdomain 192.168.56.103
```

The corrected scan used the DNSSEC script argument:

```bash
sudo nmap -sU -sT -p53 --script dns-nsec-enum --script-args dns-nsec-enum.domains=metasploitable.localdomain 192.168.56.103
```

Additional DNSSEC queries:

```bash
dig @192.168.56.103 example.com A +dnssec
```

```bash
dig @192.168.56.103 example.com A +dnssec +cdflag
```

```bash
dig @192.168.56.103 example.com DNSKEY +dnssec
```

```bash
dig @192.168.56.103 . DNSKEY +dnssec
```

### Findings

The initial Nmap command failed to resolve the supplied hostname and reported:

```text
Can't determine domain for host 192.168.56.103;
use dns-nsec-enum.domains script arg.
```

The corrected NSEC enumeration identified:

- DNS port 53 open on UDP and TCP.
- No NSEC records found.

The additional `dig` tests returned:

```text
status: SERVFAIL
```

No DNSKEY records were successfully retrieved through these queries.

### Analysis and Security Risk

DNSSEC helps protect DNS information through cryptographic authentication and integrity verification.

NSEC records can reveal information about other names within a signed DNS zone because they identify the next record in the DNS name sequence.

In this exercise, the Nmap NSEC enumeration did not discover any NSEC records.

Therefore, no hidden DNS names were disclosed through the tested NSEC enumeration.

The unsuccessful DNS queries also indicate that the server did not successfully provide the requested DNSSEC records. However, the results alone are insufficient to conclusively prove that DNSSEC is disabled on every zone.

NSEC3 uses hashed names and can reduce the information exposed through traditional NSEC enumeration.

**Risk Level: Low on this target**

---

# 5. Overall Findings and Security Analysis

The laboratory exercises demonstrated that enumeration can reveal significant information about a vulnerable target, including its operating system, services, usernames, network shares and DNS configuration.

Several important security weaknesses were identified.

## 5.1 Summary of Challenge Results

| Challenge | Enumeration Technique | Main Result | Risk |
|---|---|---|---|
| 1 | NetBIOS | Hostname and workgroup discovered | Medium |
| 2 | Fast Nmap | 18 open TCP ports discovered | High |
| 3 | DNS Records | Google DNS records retrieved | Low |
| 4 | SNMPwalk | No SNMP response | Low |
| 5 | TTL Fingerprinting | Linux/Unix indicated by TTL 64 | Low |
| 6 | Anonymous LDAP | LDAP port closed | Low |
| 7 | SMTP VRFY / EXPN | Root account verification accepted | Medium |
| 8 | NTP | Request timed out | Low |
| 9 | FTP Banner | vsFTPd 2.3.4 identified | High |
| 10 | Anonymous FTP | Anonymous login successful | High |
| 11 | SMB NSE | 35 user accounts enumerated | High |
| 12 | Enum4linux | Users, groups, shares and policy discovered | High |
| 13 | NFS | Root filesystem exported to all hosts | Critical |
| 14 | SNMP NSE | No SNMP information retrieved | Low |
| 15 | DNS AXFR | Zone transfer unsuccessful | Low |
| 16 | Version Detection | 23 open TCP ports identified | Critical |
| 17 | OS Detection | No reliable exact OS match | Low |
| 18 | Finger | Connection refused | Low |
| 19 | RPC Info | Multiple RPC services discovered | High |
| 20 | DNSSEC | No NSEC records found | Low |

## 5.2 Major Security Weaknesses Identified

The most important weaknesses discovered during the laboratory exercises were:

1. **Outdated Services:** The target runs old software versions, including vsFTPd 2.3.4, Samba 3.0.20 and OpenSSH 4.7p1.

2. **Anonymous FTP Access:** The FTP server permits anonymous login without normal credentials.

3. **SMB Information Disclosure:** Usernames, groups, shares and password policy information can be enumerated through SMB.

4. **Weak Password Policy:** The discovered password policy does not require complexity and has no account lockout threshold.

5. **NFS Misconfiguration:** The root filesystem is exported to all hosts using a wildcard configuration.

6. **Exposed Network Services:** Multiple legacy and potentially vulnerable services are accessible through the network.

7. **RPC Information Disclosure:** The RPC portmapper reveals multiple services and their associated ports.

## 5.3 Recommended Security Improvements

The following improvements would help reduce the identified security risks:

- Upgrade outdated operating systems and network services.
- Disable unnecessary services and close unused ports.
- Disable anonymous FTP access unless specifically required.
- Restrict SMB enumeration and unauthenticated access.
- Implement strong password requirements and account lockout policies.
- Restrict NFS exports to trusted clients and avoid exporting the entire root filesystem.
- Restrict RPC services to authorized systems.
- Disable unnecessary legacy protocols such as Telnet and rsh.
- Monitor network services and regularly perform vulnerability assessments.
- Configure DNS zone transfers and DNSSEC according to security requirements.

---

# 6. Conclusion

This laboratory exercise provided practical experience with different enumeration techniques using Kali Linux and Windows 10 against a Metasploitable 2 target.

Across the 20 challenges, different tools and protocols were used to investigate network services, DNS information, user accounts, shared resources, operating system characteristics and service configurations.

The results demonstrated that enumeration can reveal valuable information even when an attacker does not have valid login credentials.

The most significant findings were the outdated software versions, anonymous FTP access, SMB information disclosure, weak password policies and unrestricted NFS root directory export.

Not every challenge produced a successful enumeration result. For example, SNMP did not respond, LDAP was unavailable, NTP timed out and DNSSEC NSEC enumeration did not discover any NSEC records. These results were documented as limitations or observations rather than being treated as successful information disclosure.

Overall, the laboratory demonstrated the importance of enumeration in vulnerability analysis. Identifying exposed services and misconfigurations helps security professionals understand the attack surface and recommend appropriate security improvements.

---

# 7. Evidence and Screenshots

Screenshots should be included as supporting evidence for the commands, results and explanations documented in this report.

Suggested screenshot names:

| Challenge | Screenshot Filename |
|---|---|
| 1 | `Challenge01_NetBIOS.png` |
| 2 | `Challenge02_Fast_Nmap.png` |
| 3 | `Challenge03_DNS_Records.png` |
| 4 | `Challenge04_SNMPwalk.png` |
| 5 | `Challenge05_TTL_Fingerprinting.png` |
| 6 | `Challenge06_Anonymous_LDAP.png` |
| 7 | `Challenge07_SMTP_VRFY_EXPN.png` |
| 8 | `Challenge08_NTP.png` |
| 9 | `Challenge09_FTP_Banner.png` |
| 10 | `Challenge10_Anonymous_FTP.png` |
| 11 | `Challenge11_SMB_NSE.png` |
| 12 | `Challenge12_Enum4linux.png` |
| 13 | `Challenge13_NFS_Exports.png` |
| 14 | `Challenge14_SNMP_NSE.png` |
| 15 | `Challenge15_DNS_Zone_Transfer.png` |
| 16 | `Challenge16_Version_Detection.png` |
| 17 | `Challenge17_OS_Detection.png` |
| 18 | `Challenge18_Finger.png` |
| 19 | `Challenge19_RPC_Info.png` |
| 20 | `Challenge20_DNSSEC.png` |

---

**End of Lab Week 8 – Chapter 5 Enumeration Report**
