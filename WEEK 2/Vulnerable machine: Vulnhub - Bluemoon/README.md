# Vulnerability Assessment – VulnHub Bluemoon 2021

## 1. Introduction

This report documents the vulnerability assessment of the **Bluemoon 2021** intentionally vulnerable virtual machine from VulnHub. The assessment was carried out in an isolated VirtualBox laboratory using Kali Linux as the attacker machine.

The objective was to follow a systematic assessment methodology: discover the target, scan and enumerate its services, investigate the exposed web and FTP information, obtain an initial user account, and escalate privileges until **ROOT access** was achieved.

The assessment was completed successfully. The final root flag is recorded in Section 10.

## 2. Scope and Lab Environment

Testing was limited to the Bluemoon virtual machine running in the local VirtualBox laboratory.

| Component | Configuration |
|---|---|
| Attacker machine | Kali Linux |
| Target machine | VulnHub Bluemoon 2021 |
| Virtualization | Oracle VirtualBox |
| Network mode | Host-Only Adapter |
| Network range | 192.168.56.0/24 |
| Assessment type | Vulnerability assessment / controlled penetration test |

### Tools used

| Tool | Purpose in this assessment |
|---|---|
| Netdiscover | Discover active hosts on the Host-Only network |
| Nmap | Identify target ports and services |
| DIRB | Enumerate web directories and files |
| Wget | Retrieve the QR-code image from the web server |
| ZBar | Decode the QR-code image |
| FTP | Access and retrieve files from the FTP service |
| Hydra | Test the Robin account against the supplied password list |
| SSH | Connect to the target using the discovered account |
| Docker | Demonstrate the privilege-escalation path from Jerry to root |

## 3. Methodology

The assessment followed this sequence:

1. **Reconnaissance:** identify the target VM on the isolated network.
2. **Scanning:** scan the identified target and determine exposed services.
3. **Enumeration:** investigate the web service, hidden resources, QR code, and FTP files.
4. **Initial access:** use the information obtained during enumeration to gain SSH access as Robin.
5. **Privilege escalation:** investigate the Robin account and escalate to Jerry.
6. **Root access:** identify the Docker privilege and obtain a root shell.
7. **Verification:** confirm root privileges and retrieve the root flag.

Each stage below includes the relevant evidence from the folders in this repository, followed by an explanation of what the evidence demonstrates.

## 4. Reconnaissance – Host Discovery

### Objective

Before scanning services, I needed to identify which IP address belonged to the Bluemoon virtual machine. Both virtual machines were placed on the same Host-Only network so they could communicate without exposing the lab target to an external network.

### Command

```bash
sudo netdiscover -i eth0 -r 192.168.56.0/24
```

The discovery output showed active addresses on the Host-Only network, including `192.168.56.100` and `192.168.56.101`. These were treated as candidate virtual-machine addresses and required further checking before identifying the target.

**Important:** the discovery output alone does not prove which candidate is Bluemoon. The target address should be the address confirmed by the subsequent scan.

### Evidence – Reconnaissance

![Reconnaissance evidence 1](Reconnaissance/image.png)

![Reconnaissance evidence 2](Reconnaissance/Image2.png)

**Finding:** Host discovery identified active devices on the lab network. This established the candidates for the next stage, but service scanning was needed to confirm the Bluemoon target.

## 5. Scanning – Port and Service Identification

### Objective

After identifying the target candidate, I used Nmap to determine which TCP ports were open and which services were running. This information was necessary to select the appropriate enumeration techniques.

### Command

```bash
sudo nmap -sC -sV -p- -T4 <TARGET_IP> -oN nmap_scan.txt
```

### Explanation of the options

| Option | Explanation |
|---|---|
| `-sC` | Runs Nmap's default scripts |
| `-sV` | Attempts to identify service versions |
| `-p-` | Scans all TCP ports |
| `-T4` | Uses a faster timing profile |
| `-oN nmap_scan.txt` | Saves the scan output in a text file |

Replace `<TARGET_IP>` with the Bluemoon address confirmed in the lab. The scan output should be used as the source of truth for the open-port and service list; no port numbers or versions are assumed in this report where they are not recorded in the repository text.

### Evidence – Nmap scan

![Nmap scanning evidence](Scanning/image.png)

**Finding and interpretation:** the Nmap output is the evidence used to determine the services exposed by the target. These services guided the following web and FTP enumeration stages. When reviewing the screenshot, record the exact open ports, service names, and versions shown by your own scan rather than copying values from another walkthrough.

## 6. Enumeration – Web Service and QR Code

### Objective

The web service was enumerated to look for directories and files that were not immediately visible from the main page. DIRB was used to discover additional web paths.

### Directory enumeration

```bash
dirb http://<TARGET_IP>/
```

The enumeration identified a hidden path named `/hidden_text`. Further inspection of the web content and page source revealed a QR-code image named `.QR_C0d3.png`.

### QR-code retrieval and decoding

The image was downloaded with Wget:

```bash
wget http://<TARGET_IP>/.QR_C0d3.png
```

The downloaded image was decoded with ZBar:

```bash
zbarimg .QR_C0d3.png
```

The decoded QR-code content provided FTP login information. This was an important finding because it connected the web-enumeration stage to the FTP-enumeration stage.

### Evidence – Web enumeration and QR-code analysis

![Web enumeration evidence 1](Web%20Enumeration/image.png)

![Web enumeration evidence 2](Web%20Enumeration/image2.png)

![Web enumeration evidence 3](Web%20Enumeration/image3.png)

![Web enumeration evidence 4](Web%20Enumeration/image4.png)

![Web enumeration evidence 5](Web%20Enumeration/image5.jpeg)

**Finding and interpretation:** the hidden web resource and QR-code image exposed information that was useful for accessing another service. Sensitive access information should not be stored in publicly retrievable web content. Access controls should be applied to sensitive directories and files.

## 7. Enumeration and Initial Access – FTP to Robin

### Objective

The information decoded from the QR code was used to access the FTP service. I inspected the available files and retrieved the files needed for the next step.

### FTP connection

```bash
ftp <TARGET_IP>
```

After connecting, I listed the available files and retrieved:

```text
information.txt
p_lists.txt
```

The files were downloaded from the FTP session:

```text
get information.txt
get p_lists.txt
bye
```

The `p_lists.txt` file was then used as the password list for testing the Robin SSH account.

### SSH password testing

```bash
hydra -l robin -P p_lists.txt ssh://<TARGET_IP>
```

Hydra identified a working password for the Robin account. I then used SSH to log in:

```bash
ssh robin@<TARGET_IP>
```

Successful SSH authentication provided the initial foothold on the target as **Robin**.

### Evidence – Initial access

![Initial access evidence 1](Initial%20access/image1.png)

![Initial access evidence 2](Initial%20access/image2.png)

![Initial access evidence 3](Initial%20access/image3.png)

![Initial access evidence 4](Initial%20access/image4.png)

**Finding and interpretation:** the FTP files supplied information that enabled password testing against SSH. The successful login demonstrated that the Robin account was accessible using a password contained in the retrieved list. FTP should be restricted to authorized users, sensitive files should not be exposed, and SSH should use strong authentication controls and rate limiting.

## 8. Privilege Escalation – Robin to Jerry

### Objective

After obtaining the Robin account, I enumerated the account's permissions and inspected the files available to it to identify a local privilege-escalation opportunity.

### Check sudo permissions

```bash
sudo -l
```

I then investigated the feedback script located at:

```text
/home/robin/project/feedback.sh
```

The script was examined to understand how it processed input and executed commands. The insecure handling in the script provided the opportunity to move from the Robin account to the Jerry account.

After the escalation, I checked the current account:

```bash
whoami
id
```

The identity check was used to verify that the session had changed to **Jerry** before proceeding to the next privilege-escalation stage.

### Evidence – Robin to Jerry

![Robin to Jerry evidence 1](Robin%20to%20Jerry/image1.png)

![Robin to Jerry evidence 2](Robin%20to%20Jerry/image2.png)

![Robin to Jerry evidence 3](Robin%20to%20Jerry/image3.png)

**Finding and interpretation:** the feedback script presented an unsafe privilege boundary. A script that executes commands with elevated permissions must not allow untrusted input to influence command execution. Input validation, safe command invocation, restrictive permissions, and removal of unnecessary elevated privileges would reduce this risk.

## 9. Privilege Escalation – Jerry to ROOT

### Objective

ROOT access was compulsory for this practical. After obtaining Jerry, I enumerated the account's identity and group membership to look for permissions that could provide access to the host system.

### Check identity and group membership

```bash
id
groups
```

The output showed that Jerry belonged to the Docker group. Membership in this group is highly privileged because a user who can control the Docker daemon may be able to create a container that accesses the host filesystem.

### Docker privilege escalation

I used the following command to mount the host filesystem inside an Alpine container and start a shell using the mounted filesystem as the root directory:

```bash
docker run -v /:/mnt --rm -it alpine chroot /mnt sh
```

I then verified the effective user:

```bash
whoami
```

The output confirmed that the shell had **root** privileges on the target system.

### Evidence – Jerry to ROOT

![Jerry to ROOT evidence](Jerry%20to%20Root/image.png)

**Finding and interpretation:** the Docker group membership provided a route to host-level privileges. Docker daemon access should therefore be treated as administrative access and granted only to trusted users. Users who do not require Docker administration should not be members of the Docker group.

## 10. ROOT Verification and Flag Capture

### Objective

The final stage was to verify that root access had been obtained and retrieve the root flag from the root directory.

### Commands

```bash
whoami
cd /root
ls -la
cat root.txt
```

The `whoami` command confirmed the current account. After confirming root access, I navigated to `/root` and read the flag file.

### Captured ROOT flag

```text
Fl4g{r00t-H4ckTh3P14n3t0nc34g41n}
```

**Result:** ROOT access was successfully obtained and the root flag was captured. This satisfies the requirement to demonstrate full compromise of the intentionally vulnerable lab machine.

## 11. Summary of Findings and Recommendations

| Stage | Finding | Security impact | Recommendation |
|---|---|---|---|
| Web enumeration | Sensitive access information was recoverable from a web-accessible QR code. | Information disclosure may help an attacker access other services. | Do not publish credentials or sensitive operational information in web-accessible files. Restrict access to sensitive resources. |
| FTP enumeration | Useful files, including a password list, were accessible through FTP. | Exposed files can support credential attacks against other services. | Restrict FTP access, remove sensitive files, and use SFTP where possible. |
| SSH initial access | A password from the retrieved list worked for the Robin account. | Weak or reused passwords can permit unauthorized account access. | Enforce unique strong passwords, rate-limit authentication attempts, and consider key-based SSH authentication. |
| Robin to Jerry | The feedback script provided an unsafe privilege-escalation path. | Unsafe privileged script execution can allow a lower-privileged user to gain another account's privileges. | Validate input, avoid unsafe shell execution, audit privileged scripts, and apply least privilege. |
| Jerry to ROOT | Docker group membership allowed access to the host filesystem with root-level privileges. | Docker daemon control can result in full host compromise. | Limit Docker group membership and treat Docker administration as root-equivalent access. |

## 12. Conclusion

The Bluemoon 2021 assessment demonstrated how several weaknesses can be chained together to compromise a Linux system. I began by discovering active devices on the Host-Only network, then used Nmap to identify the target's exposed services. Web enumeration revealed a hidden resource and QR code that provided FTP information. The FTP files supported password testing against SSH, which resulted in initial access as Robin.

I then investigated the Robin account and identified an insecure feedback script that allowed privilege escalation to Jerry. Finally, I found that Jerry's Docker group membership could be used to access the host filesystem and obtain ROOT privileges.

I verified the root account and successfully captured the root flag:

`Fl4g{r00t-H4ckTh3P14n3t0nc34g41n}`

The practical reinforced the importance of following a structured methodology, explaining the significance of each finding, preserving evidence at the relevant stage, and verifying the final impact of an exploit.

## 13. Disclaimer

This assessment was performed in an isolated virtual laboratory using the intentionally vulnerable Bluemoon 2021 machine from VulnHub. The activities were conducted for educational purposes only. The techniques described in this report must only be used on systems for which explicit authorization has been granted.
