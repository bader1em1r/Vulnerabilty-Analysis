
# TryHackMe - Room 404: Byte Lotus

## 1. Introduction

This repository documents my penetration testing walkthrough of the **Room 404 - Byte Lotus** challenge on TryHackMe.

The objective of this practical exercise was to identify security weaknesses in the target web application, investigate an exposed Git repository, recover the application's source code and retrieve the hidden flag.

The assessment was conducted using TryHackMe AttackBox.

## 2. Target Information

| Information | Details |
|---|---|
| Platform | TryHackMe |
| Room Name | Room 404 - Byte Lotus |
| Target IP | 10.48.191.90 |
| Target URL | http://10.48.191.90:8080 |
| Attacking Machine | TryHackMe AttackBox |
| Operating System | Linux |
| Main Vulnerability | Exposed Git Repository |
| Main Objective | Recover source code and capture the flag |

**TryHackMe Room:**  
https://tryhackme.com/room/hh-room404-804573bf

*Note: The target IP address is specific to my lab session and may change when the machine is restarted.*

## 3. Methodology

The following penetration testing methodology was used:

1. **Reconnaissance** - Identify the target machine, open ports and running services using Nmap.
2. **Web Enumeration** - Explore the web application and identify accessible directories.
3. **Vulnerability Identification** - Investigate the exposed `.git` directory.
4. **Information Gathering** - Retrieve publicly accessible Git metadata.
5. **Source Code Analysis** - Download the Git repository and recover deleted files.
6. **Flag Capture** - Examine the recovered files and retrieve the TryHackMe flag.

## 4. Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Network scanning and service detection |
| Firefox | Accessing and examining the target website |
| DIRB | Web directory enumeration |
| cURL | Testing HTTP responses and Git metadata accessibility |
| Wget | Downloading the exposed Git repository |
| Git | Examining repository history and recovering deleted files |
| Grep | Searching recovered files for the flag |

## 5. Step-by-Step Walkthrough

### Step 1: Starting the Lab Environment

First, I launched the TryHackMe AttackBox and started the Room 404 target machine.

The target IP address provided by TryHackMe was:

`10.48.191.90`

The AttackBox was used as the attacking machine throughout the assessment.

### Step 2: Reconnaissance Using Nmap

I performed a full TCP port scan to identify open ports and running services.

**Command:**

```bash
nmap -sC -sV -p- -T4 10.48.191.90
```

**Findings:**

| Port | State | Service | Version |
|---|---|---|---|
| 22/tcp | Open | SSH | OpenSSH 9.6p1 Ubuntu |
| 8080/tcp | Open | HTTP | Werkzeug 3.0.1 / Python 3.12.3 |

During the scan, Nmap also identified an exposed Git repository.

```text
http-git:
10.48.191.90:8080/.git/
Git repository found!

Last commit message:
initial Byte Lotus guest platform
```

This discovery indicated that the target web server was exposing its Git repository.

**Screenshot:**

![Nmap Scan](01_Nmap_Scan.png)

### Step 3: Accessing the Web Application

After identifying port 8080, I accessed the target web application using Firefox.

**URL:**

```text
http://10.48.191.90:8080
```

The website displayed the Byte Lotus application.

The web application was hosted using Werkzeug and Python.

**Screenshot:**

![Byte Lotus Website](02_Byte_Lotus_Website.png)

### Step 4: Web Directory Enumeration

Next, I performed directory enumeration to identify accessible directories and potentially exposed resources.

**Command:**

```bash
dirb http://10.48.191.90:8080/
```

The enumeration process helped identify the exposed `.git` directory.

The `.git` directory contains Git repository metadata, including commit information, references and stored objects.

**Screenshot:**

![Directory Enumeration](03_Directory_Enumeration.png)

### Step 5: Investigating the Exposed Git Repository

After discovering the `.git` directory, I used cURL to investigate whether its contents were publicly accessible.

**Command 1:**

```bash
curl -i http://10.48.191.90:8080/.git/HEAD
```

**Result:**

```text
HTTP/1.1 200 OK

ref: refs/heads/main
```

The response confirmed that the Git HEAD file was accessible.

**Command 2:**

```bash
curl -i http://10.48.191.90:8080/.git/config
```

**Result:**

```text
HTTP/1.1 200 OK

[core]
    repositoryformatversion = 0
    filemode = true
    bare = false
    logallrefupdates = true
```

Both requests returned HTTP 200 OK, confirming that the server exposed internal Git metadata.

**Screenshot:**

![Exposed Git Directory](04_Exposed_Git_Directory.png)

### Step 6: Downloading the Exposed Git Repository

Since the Git repository was publicly accessible, I used Wget to download its contents.

A normal `git clone` attempt was unsuccessful because the web server did not provide the Git smart HTTP functionality required by Git clone.

Therefore, I used recursive downloading instead.

**Command:**

```bash
wget -r -np -R 'index.html*' http://10.48.191.90:8080/.git/
```

The downloaded repository was stored locally in the AttackBox.

**Screenshot:**

![Git Repository Download](05_Git_Repository_Download.png)

### Step 7: Recovering Deleted Source Code

After downloading the repository, I accessed the downloaded directory.

```bash
cd "10.48.191.90:8080"
```

I checked the repository contents:

```bash
ls -la
```

The `.git` directory was present, but the working directory did not initially contain the application's source files.

I then used Git to restore the tracked files from the current commit.

**Command:**

```bash
git checkout HEAD -- .
```

After executing the command, I checked the directory again:

```bash
ls -la
```

The recovered application files included:

- README.md
- app.js
- index.html

I then inspected the recovered README file.

```bash
cat README.md
```

The recovered documentation contained information that helped identify the hidden staging flag.

**Screenshot:**

![Recovered Source Code](06_Recovered_Source_Code.png)

### Step 8: Capturing the Flag

After recovering the source code, I examined the README file to locate the hidden TryHackMe flag.

The flag was successfully retrieved and submitted to the TryHackMe room.

**Screenshot:**

![Flag Captured](07_Flag_Captured.png)

## 6. Findings and Vulnerability Analysis

### Vulnerability: Exposed Git Repository

**Description:**

The target web application allowed unauthenticated access to its `.git` directory.

This exposure allowed an attacker to retrieve Git repository metadata and reconstruct the application's source code.

**Evidence:**

The following resources were publicly accessible:

```text
/.git/HEAD
/.git/config
/.git/refs/heads/main
```

The server returned HTTP 200 OK for the HEAD and configuration requests.

**Security Impact:**

- Exposure of application source code.
- Disclosure of internal development information.
- Recovery of deleted files through Git history.
- Potential exposure of credentials and sensitive configuration.
- Increased opportunities for further attacks against the application.

**Root Cause:**

The Git repository directory was deployed within the publicly accessible web root without appropriate access restrictions.

**Recommended Mitigation:**

1. Remove `.git` directories from production deployment directories.
2. Configure web servers to deny access to hidden directories and files.
3. Use secure deployment pipelines to publish only necessary application files.
4. Review Git commit history for accidentally committed sensitive information.
5. Rotate credentials if any secrets have been exposed.

## 7. Conclusion

The Room 404 challenge demonstrated how an exposed Git repository can create a serious information disclosure vulnerability.

Through reconnaissance, web enumeration and investigation of the exposed `.git` directory, I successfully identified the security weakness and retrieved the application's Git repository.

By examining the recovered repository and restoring deleted source files, I was able to locate the information required to complete the challenge and capture the TryHackMe flag.

This practical exercise improved my understanding of web reconnaissance, directory enumeration, Git repository exposure and source code recovery.

## 8. Evidence Summary

| No. | Screenshot | Description |
|---|---|---|
| 01 | 01_Nmap_Scan.png | Identified open ports and services |
| 02 | 02_Byte_Lotus_Website.png | Accessed the Byte Lotus web application |
| 03 | 03_Directory_Enumeration.png | Discovered the exposed Git directory |
| 04 | 04_Exposed_Git_Directory.png | Verified accessible Git metadata |
| 05 | 05_Git_Repository_Download.png | Downloaded the exposed repository |
| 06 | 06_Recovered_Source_Code.png | Recovered application source files |
| 07 | 07_Flag_Captured.png | Captured and submitted the flag |

Additional network connectivity evidence:

![AttackBox Network Connectivity](AttackBox%20terminal%20showing%20network%20interface%20and%20successful%20ping.png)

---

## 9. References

- [TryHackMe - Room 404](https://tryhackme.com/room/hh-room404-804573bf)
- [Nmap Documentation](https://nmap.org/book/man.html)
- [Git Documentation](https://git-scm.com/docs)
- [Wget Manual](https://www.gnu.org/software/wget/manual/wget.html)
