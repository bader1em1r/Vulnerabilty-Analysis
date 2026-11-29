# Vulnerability Assessment – VulnHub Bluemoon 2021

## 1. Introduction

This project documents the Vulnerability Assessment practical conducted on the **Bluemoon 2021** vulnerable virtual machine from VulnHub.

The main objective of this practical is to identify and exploit security vulnerabilities in the target machine through different penetration testing techniques.

The assessment involves network discovery, port scanning, service enumeration, web enumeration, FTP analysis, password attacks, and privilege escalation.

By following the assessment methodology, I successfully gained root access to the target machine.

---

## 2. Lab Environment

The following environment and tools were used during the practical assessment.

| Component | Description |
|---|---|
| Attacker Machine | Kali Linux |
| Target Machine | Bluemoon 2021 |
| Virtualization Software | Oracle VirtualBox |
| Network Configuration | Host-Only Adapter |
| Network Range | 192.168.56.0/24 |
| Operating System | Linux |
| Assessment Type | Vulnerability Assessment |

### Tools Used

| Tool | Purpose |
|---|---|
| Netdiscover | Discover active devices on the network |
| Nmap | Identify open ports and running services |
| DIRB | Discover hidden directories and files |
| Wget | Download files from the target web server |
| ZBar | Decode QR code information |
| FTP | Enumerate files on the FTP server |
| Hydra | Perform password brute-force testing |
| SSH | Establish remote access to the target machine |
| Docker | Privilege escalation testing |

---

## 3. Network Configuration

Both Kali Linux and the Bluemoon virtual machine were configured using the same Host-Only Adapter in VirtualBox.

This configuration allows both virtual machines to communicate within an isolated virtual network.

### Network Discovery

The Netdiscover tool was used to identify active devices within the network.

**Command:**

```bash
sudo netdiscover -i eth0 -r 192.168.56.0/24
```

The scan identified several active devices within the network.

**Identified Addresses:**

| IP Address | Description |
|---|---|
| 192.168.56.1 | Host-Only Network |
| 192.168.56.100 | Discovered Virtual Machine |
| 192.168.56.101 | Discovered Virtual Machine |

The discovered addresses were investigated further to identify the Bluemoon target machine.

**Target IP Address:** `INSERT_TARGET_IP`

### Evidence

![Network Discovery](screenshots/01_network_discovery.png)

---

## 4. Reconnaissance and Port Scanning

After identifying the target IP address, Nmap was used to perform a comprehensive port scan.

The purpose of this scan was to identify open ports, running services, and their versions.

**Command:**

```bash
sudo nmap -sC -sV -p- -T4 <TARGET_IP> -oN nmap_scan.txt
```

**Scan Options:**

| Option | Description |
|---|---|
| `-sC` | Execute default Nmap scripts |
| `-sV` | Detect service versions |
| `-p-` | Scan all TCP ports |
| `-T4` | Use faster scan timing |
| `-oN` | Save scan results in normal format |

The scan results were used to determine which services were available for further enumeration.

### Evidence

![Nmap Scan](screenshots/02_nmap_scan.png)

---

## 5. Web Enumeration

After identifying the web service, further enumeration was performed using DIRB.

DIRB was used to discover hidden directories and files hosted on the target web server.

**Command:**

```bash
dirb http://<TARGET_IP>/
```

During enumeration, hidden web resources were discovered.

Further investigation revealed a hidden directory:

```text
/hidden_text
```

The web resources also contained a QR code image named:

```text
.QR_C0d3.png
```

This file was investigated as it could contain useful information for accessing other services.

### Evidence

![Web Enumeration](screenshots/03_web_enumeration.png)

---

## 6. QR Code Analysis

The QR code image was downloaded from the target web server using Wget.

**Command:**

```bash
wget http://<TARGET_IP>/.QR_C0d3.png
```

After downloading the image, ZBar was used to decode the QR code.

**Command:**

```bash
zbarimg .QR_C0d3.png
```

The decoded QR code revealed information that was useful for the next stage of the assessment.

This information was used to investigate the FTP service.

### Evidence

![QR Code Analysis](screenshots/04_qr_code_analysis.png)

---

## 7. FTP Enumeration

The FTP service was accessed using the FTP command-line client.

**Command:**

```bash
ftp <TARGET_IP>
```

After successfully connecting to the FTP service, the available files were enumerated.

The following files were identified as relevant:

```text
information.txt
p_lists.txt
```

Both files were downloaded for further investigation.

**Commands:**

```bash
get information.txt
get p_lists.txt
```

After downloading the files, the FTP session was closed.

```bash
bye
```

The downloaded information and password list were used during the next stage of the assessment.

### Evidence

![FTP Enumeration](screenshots/05_ftp_enumeration.png)

---

## 8. Password Brute-Force Attack

Hydra was used to perform a password brute-force attack against the SSH service.

The username identified during the enumeration process was:

```text
robin
```

The previously downloaded `p_lists.txt` file was used as the password list.

**Command:**

```bash
hydra -l robin -P p_lists.txt ssh://<TARGET_IP>
```

Hydra tested the passwords against the SSH service and identified valid login credentials.

The discovered credentials were then used to establish an SSH connection to the target machine.

### SSH Connection

**Command:**

```bash
ssh robin@<TARGET_IP>
```

After successfully authenticating, access to the Robin user account was obtained.

### Evidence

![Hydra Attack](screenshots/06_hydra_attack.png)

---

## 9. Privilege Escalation – Robin to Jerry

After obtaining access to the Robin account, the system was investigated for possible privilege escalation opportunities.

The first step was to check the sudo permissions available to the current user.

**Command:**

```bash
sudo -l
```

Further investigation was performed on the available scripts and files.

The script identified during the investigation was:

```text
/home/robin/project/feedback.sh
```

The script was examined to understand how it handled user input and executed commands.

An insecure implementation in the script provided an opportunity to escalate privileges.

After exploiting the weakness, the current user identity was verified.

**Commands:**

```bash
whoami
id
```

The privilege escalation process successfully provided access to the Jerry account.

### Evidence

![Privilege Escalation Robin to Jerry](screenshots/07_robin_to_jerry.png)

---

## 10. Privilege Escalation – Jerry to Root

After obtaining access to the Jerry account, further enumeration was performed to identify additional privilege escalation opportunities.

The current user's identity and group memberships were checked.

**Commands:**

```bash
id
groups
```

The investigation revealed that the user was a member of the Docker group.

Membership in the Docker group can provide highly privileged access to the host system because Docker containers can be configured to mount the host filesystem.

The following command was used to demonstrate the privilege escalation opportunity:

**Command:**

```bash
docker run -v /:/mnt --rm -it alpine chroot /mnt sh
```

This command starts an Alpine container and mounts the host filesystem at `/mnt`.

The `chroot` command changes the root directory of the container process to the mounted host filesystem.

The current user was then verified.

**Command:**

```bash
whoami
```

The output confirmed successful access to the root account.

### Evidence

![Privilege Escalation Jerry to Root](screenshots/08_jerry_to_root.png)

---

## 11. Root Flag Capture

After successfully obtaining root access, the root directory was accessed to locate the final flag.

**Commands:**

```bash
cd /root
ls -la
cat root.txt
```

The following root flag was successfully obtained:

```text
Fl4g{r00t-H4ckTh3P14n3t0nc34g41n}
```

<details>
<summary><strong>Root Flag – Click to View</strong></summary>

```text
Fl4g{r00t-H4ckTh3P14n3t0nc34g41n}
```

</details>

### Evidence

![Root Flag](screenshots/09_root_flag.png)

---

## 12. Findings and Identified Vulnerabilities

The assessment identified several security weaknesses that could allow an attacker to gain unauthorized access and escalate privileges.

| No. | Finding | Description | Risk |
|---|---|---|---|
| 1 | Information Disclosure | Sensitive information was exposed through web resources and a QR code. | Medium |
| 2 | FTP Information Exposure | Files containing useful information were accessible through FTP. | Medium |
| 3 | Weak Password | A weak password allowed access to the Robin account through SSH. | High |
| 4 | Insecure Script | Improper input handling in a script provided a privilege escalation opportunity. | High |
| 5 | Excessive Docker Privileges | Docker group membership allowed escalation to root privileges. | Critical |

### Security Recommendations

**1. Information Disclosure**
- Avoid storing sensitive information in publicly accessible web directories.
- Restrict access to sensitive files.
- Regularly review web server directory permissions.

**2. FTP Information Exposure**
- Disable anonymous FTP access where unnecessary.
- Restrict access to sensitive files.
- Use SFTP instead of unencrypted FTP.

**3. Weak Password**
- Enforce strong password policies.
- Use complex and unique passwords.
- Implement account lockout or rate-limiting mechanisms.
- Disable password-based SSH authentication where appropriate.

**4. Insecure Script**
- Validate and sanitize all user input.
- Avoid executing user-controlled input through shell commands.
- Review scripts that execute with elevated privileges.
- Apply the principle of least privilege.

**5. Excessive Docker Privileges**
- Restrict Docker group membership to trusted administrators.
- Monitor Docker access and container creation.
- Avoid unnecessary privileged container configurations.
- Treat Docker group membership as highly privileged access.

---

## 13. Assessment Summary

The following table summarizes the overall assessment process.

| Stage | Activity | Result |
|---|---|---|
| 1 | Network Discovery | Active devices identified |
| 2 | Port Scanning | Target services identified |
| 3 | Web Enumeration | Hidden resources discovered |
| 4 | QR Code Analysis | Useful information extracted |
| 5 | FTP Enumeration | Relevant files downloaded |
| 6 | Password Attack | Robin account credentials obtained |
| 7 | Privilege Escalation | Access to Jerry obtained |
| 8 | Privilege Escalation | Root access obtained |
| 9 | Flag Capture | Root flag successfully captured |

### Final Result

**Assessment Status: Successfully Completed**

**Final Access Level: Root**

---

## 14. Conclusion

The Bluemoon 2021 Vulnerability Assessment practical demonstrated how multiple security weaknesses can be chained together to compromise a Linux-based system.

The assessment began with network discovery and port scanning to identify the target machine and its available services.

Further enumeration revealed hidden web resources, QR code information, and accessible FTP files. These findings helped identify credentials that were used to gain initial access to the Robin account through SSH.

After obtaining initial access, privilege escalation techniques were used to gain access to the Jerry account. Further investigation revealed excessive Docker privileges, which ultimately allowed root access to the target machine.

The successful capture of the root flag demonstrated the impact of combining multiple vulnerabilities within a system.

This practical improved my understanding of reconnaissance, enumeration, service exploitation, password attacks, privilege escalation, and Linux security.
