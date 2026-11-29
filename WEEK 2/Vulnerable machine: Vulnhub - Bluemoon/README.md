# Bluemoon 2021 -- System Hacking Lab

## 1. Project Overview

This repository documents my practical work on the **Bluemoon 2021**
vulnerable virtual machine from VulnHub. The objective is to practise
system-hacking techniques in an isolated virtual lab, identify security
weaknesses, document the evidence, and explain possible mitigations.

**Target machine:** Bluemoon 2021\
**Platform:** VirtualBox\
**Attacker machine:** Kali Linux\
**Lab network:** VirtualBox Host-only Network\
**Target IP address:** To be confirmed

> **Disclaimer:** This walkthrough is for an authorised, isolated
> cybersecurity lab only. Do not use these techniques against systems or
> networks without permission.

## 2. Lab Environment

  Component          Details
  ------------------ -------------------------
  Attacker           Kali Linux
  Target             Bluemoon 2021 (VulnHub)
  Virtualisation     Oracle VirtualBox
  Network mode       Host-only Adapter
  Host-only subnet   `192.168.56.0/24`

Both virtual machines should be connected to the same Host-only network
so that Kali can discover the target.

## 3. Host Discovery

### Command

``` bash
sudo netdiscover -i <interface> -r 192.168.56.0/24
```

Replace `<interface>` with the network interface shown by:

``` bash
ip -br -4 addr
```

### Initial discovery results

The scan identified these hosts:

  -----------------------------------------------------------------------
  IP address              MAC address             Notes
  ----------------------- ----------------------- -----------------------
  `192.168.56.1`          `0a:00:27:00:00:08`     VirtualBox host-only
                                                  network address

  `192.168.56.100`        `08:00:27:72:5a:77`     Virtual machine;
                                                  identity not confirmed

  `192.168.56.101`        `08:00:27:62:ce:2c`     Virtual machine;
                                                  identity not confirmed
  -----------------------------------------------------------------------

At this stage, the Bluemoon target has **not yet been confirmed**. The
two candidate virtual-machine addresses are `192.168.56.100` and
`192.168.56.101`.

## 4. Service and Port Enumeration

After identifying the target IP, run a service/version scan.

``` bash
sudo nmap -sC -sV <TARGET_IP> -oN nmap_scan.txt
```

Record the results below.

**Confirmed target IP:** `PENDING`

**Open ports and services:**

  Port              Service           Version / Details
  ----------------- ----------------- -------------------
  To be completed   To be completed   To be completed

**Evidence:** Add the Nmap output screenshot or the saved
`nmap_scan.txt` file.

## 5. Enumeration and Exploitation

Complete this section only after confirming the target IP and verifying
each result on the lab machine.

### 5.1 Web Enumeration

-   **Commands/tools used:** To be completed
-   **Directories or files discovered:** To be completed
-   **Evidence:** Add screenshot(s)

### 5.2 FTP Enumeration (if available)

-   **FTP service/version:** To be completed
-   **Files or information discovered:** To be completed
-   **Evidence:** Add screenshot(s)

### 5.3 Password Auditing (if applicable)

-   **Account tested:** To be completed
-   **Wordlist used:** To be completed
-   **Result:** To be completed
-   **Evidence:** Add screenshot(s)

### 5.4 Initial Access

-   **Account obtained:** To be completed
-   **Method:** To be completed
-   **Evidence:** Add screenshot showing successful access, with
    sensitive information hidden where appropriate.

### 5.5 Privilege Escalation

Document each privilege-escalation step separately.

  Stage            User / Privilege   Technique or misconfiguration   Evidence
  ---------------- ------------------ ------------------------------- ------------
  Initial access   To be completed    To be completed                 Screenshot
  Further access   To be completed    To be completed                 Screenshot
  Final access     To be completed    To be completed                 Screenshot

## 6. Flags / Proof of Completion

Only enter flags after finding and verifying them on your own Bluemoon
VM.

  Level          Flag
  -------------- -----------------
  User           To be completed
  Intermediate   To be completed
  Root           To be completed

## 7. Findings and Security Recommendations

Summarise the weaknesses that were actually confirmed during the
practical. Possible recommendations should match the findings.

  Finding           Potential security impact   Recommendation
  ----------------- --------------------------- -----------------
  To be completed   To be completed             To be completed

General defensive practices include: - Use strong, unique passwords and
protect password files. - Restrict exposed services and disable services
that are not required. - Apply least-privilege permissions to scripts
and user accounts. - Review `sudo` permissions and group memberships. -
Restrict privileged container access and avoid unsafe host filesystem
mounts. - Keep system packages and services updated. - Monitor
authentication activity and preserve security logs.

## 8. Conclusion

This practical uses Kali Linux to discover and assess the Bluemoon 2021
virtual machine in an isolated VirtualBox network. The host-discovery
stage has identified two candidate virtual machines, but the target IP
and subsequent findings still need to be confirmed. The enumeration,
access, privilege-escalation steps, evidence, and final flags will be
added after they have been successfully reproduced.
-   [ ] Verified flags
-   [ ] Findings and recommendations
