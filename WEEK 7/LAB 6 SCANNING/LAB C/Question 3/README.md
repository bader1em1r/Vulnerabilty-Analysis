
# QUESTION 3: INTERPRET AN NMAP OUTPUT

## Nmap Scan Results

| Port | State | Service | Version |
|---|---|---|---|
| 21/tcp | Open | FTP | vsftpd 2.3.4 |
| 22/tcp | Open | SSH | OpenSSH 5.3p1 |
| 80/tcp | Open | HTTP | Apache 2.2.8 |
| 139/tcp | Open | NetBIOS-SSN | - |
| 445/tcp | Open | Microsoft-DS | Windows 7 Professional 7601 SP1 |

### 1. What can an attacker do with each port?

- **Port 21 (FTP):** An attacker may attempt anonymous login, brute-force attacks, or exploit FTP vulnerabilities to gain unauthorized access to files.
- **Port 22 (SSH):** An attacker may perform brute-force attacks or exploit weaknesses in outdated SSH software to gain remote access.
- **Port 80 (HTTP):** An attacker may exploit web application vulnerabilities, perform directory enumeration, or attack the outdated Apache web server.
- **Port 139 (NetBIOS):** An attacker may enumerate network information, identify shared resources, and gather information about connected computers.
- **Port 445 (SMB):** An attacker may enumerate shared folders, access exposed files, or exploit SMB vulnerabilities to compromise the system.

### 2. What vulnerabilities are likely present based on the version?

- **vsftpd 2.3.4:** Associated with a backdoor vulnerability (CVE-2011-2523) that may allow remote command execution in affected builds.
- **OpenSSH 5.3p1:** An outdated version that may contain known security vulnerabilities and weaknesses in authentication configuration.
- **Apache 2.2.8:** An outdated web server version with multiple known security vulnerabilities.
- **NetBIOS (Port 139):** Misconfiguration may expose sensitive network information and shared resources.
- **Windows 7 Professional SP1 (Port 445):** An unsupported operating system that may be vulnerable to SMB-related attacks, including EternalBlue (MS17-010) if the required security patches are missing.

### 3. Which one is the highest risk and why?

**Answer: Port 21 (FTP - vsftpd 2.3.4).**

The highest risk is the FTP service running vsftpd 2.3.4 because this version is associated with a backdoor vulnerability known as CVE-2011-2523.

If the affected backdoored build is present, an attacker may exploit it to execute commands remotely without normal authentication.

This could allow unauthorized access to the system and potentially lead to further compromise.

Therefore, this service represents a critical security risk.

### 4. What attack path can be built from this?

A possible attack path includes the following steps:

1. **Reconnaissance:** The attacker performs an Nmap scan to identify open ports and running services.
2. **Service Enumeration:** The attacker identifies outdated services, especially vsftpd 2.3.4 on port 21.
3. **Vulnerability Identification:** The attacker researches known vulnerabilities, including CVE-2011-2523.
4. **Initial Access:** If the vulnerable backdoored FTP build is confirmed, the attacker may exploit it to obtain remote command execution.
5. **System Enumeration:** After gaining access, the attacker investigates system information, users, files, and network configurations.
6. **Further Compromise:** The attacker may investigate other weaknesses, including SMB services, to obtain additional access or privileges.

**Attack Path:**

Nmap Scanning → Service Enumeration → Vulnerability Identification → FTP Backdoor Exploitation → Remote Access → Further System Compromise

### 5. What should be the remediation?

The following security measures should be implemented:

- **FTP (Port 21):** Remove or upgrade the affected vsftpd version. Replace FTP with secure alternatives such as SFTP or FTPS.
- **SSH (Port 22):** Upgrade OpenSSH to a supported version, disable weak authentication methods, and enforce strong authentication.
- **HTTP (Port 80):** Upgrade Apache to a supported version and regularly apply security patches.
- **NetBIOS (Port 139):** Disable NetBIOS if unnecessary and restrict access using firewall rules.
- **SMB (Port 445):** Disable SMBv1, apply security updates, and restrict SMB access to trusted networks.
- **Operating System:** Upgrade Windows 7 to a currently supported operating system.
- **Firewall:** Allow only necessary ports and block unauthorized network connections.
- **Monitoring:** Perform regular vulnerability assessments and monitor suspicious network activities.

### Conclusion

The Nmap results reveal several outdated services that may expose the target system to security threats. The vsftpd 2.3.4 backdoor vulnerability is the most critical concern if the affected build is present. Updating software, applying security patches, and restricting unnecessary network services can significantly reduce the attack surface.

TTL values can help identify the possible operating system of a target device through OS fingerprinting.

However, TTL values are not always conclusive because they can be modified, and different operating systems or network devices may use similar initial TTL values.
