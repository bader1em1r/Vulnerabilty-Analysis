# Lab A: Nmap Scanning

## 1. Introduction

This lab focuses on using **Nmap (Network Mapper)** to perform network scanning and identify open ports, running services, and service versions.

Nmap is a network scanning tool commonly used in cybersecurity to discover hosts, identify open ports, detect services, and gather information about target systems.

For this practical exercise, Kali Linux was used to create a local HTTP server on port `8000`. Nmap was then used to scan localhost (`127.0.0.1`) and examine the results using different scanning options.

## 2. Objectives

- Understand the basic usage of Nmap.
- Identify open and closed TCP ports.
- Detect running services and their versions.
- Understand the differences between Nmap scanning options.
- Perform port range scanning.
- Attempt operating system detection.

## 3. Lab Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Scanning Tool | Nmap 7.99 |
| Target | Localhost (127.0.0.1) |
| HTTP Server | Python SimpleHTTPServer |
| Target Port | TCP 8000 |
| Python Version | Python 3.13.12 |

## 4. Lab Setup

### Step 1: Update Kali Linux

First, the package repository was updated using:

```bash
sudo apt update
```

### Step 2: Create the Lab Directory

The following commands were used to create the working directory:

```bash
mkdir lab
cd lab
mkdir http-server
cd http-server
```

### Step 3: Create an HTML File

An HTML file was created to provide content for the local HTTP server.

```bash
echo "<html><body><h1>Welcome to the Nmap Lab</h1></body></html>" > index.html
```

### Step 4: Start the HTTP Server

The Python HTTP server was started on port 8000:

```bash
python3 -m http.server 8000
```

The terminal displayed:

```text
Serving HTTP on 0.0.0.0 port 8000
```

This confirmed that the local HTTP server was running successfully.

## 5. Nmap Scanning Activities

### 5.1 Basic Port Scan

**Command:**

```bash
nmap -p 8000 localhost
```

**Result:**

```text
PORT     STATE SERVICE
8000/tcp open  http-alt
```

**Analysis:**

Nmap successfully detected port 8000 as open. The service was initially identified as `http-alt`, indicating that the port was associated with an alternative HTTP service.

**Screenshot:**

![Basic Port Scan](03_Basic_Port_Scan.png)

### 5.2 Service Version Detection (-sV)

**Command:**

```bash
nmap -sV -p 8000 localhost
```

**Result:**

```text
PORT     STATE SERVICE VERSION
8000/tcp open  http    SimpleHTTPServer 0.6 (Python 3.13.12)
```

**Analysis:**

The `-sV` option performs service version detection. Nmap identified the HTTP service as SimpleHTTPServer 0.6 running on Python 3.13.12.

Compared with the basic scan, this scan provided more detailed information about the service and its version.

**Screenshot:**

![Service Version Detection](04_Service_Version.png)

### 5.3 Verbose Scan (-v)

**Command:**

```bash
nmap -v -p 8000 localhost
```

**Result:**

```text
Initiating SYN Stealth Scan
Scanning localhost (127.0.0.1) [1 port]
Discovered open port 8000/tcp on 127.0.0.1
Completed SYN Stealth Scan
```

**Analysis:**

The `-v` option enables verbose output. It displays additional information about the scanning process, including scan initiation, target scanning, port discovery, and scan completion.

The scan confirmed that port 8000 was open.

**Screenshot:**

![Verbose Scan](05_Verbose_Scan.png)

### 5.4 TCP Connect Scan (-sT)

**Command:**

```bash
nmap -sT -p 8000 localhost
```

**Result:**

```text
PORT     STATE SERVICE
8000/tcp open  http-alt
```

**Analysis:**

The `-sT` option performs a TCP Connect scan. It attempts to establish a full TCP connection with the target port.

The result showed that port 8000 was open. This was consistent with the previous SYN scan.

The main difference is that a TCP Connect scan completes the TCP handshake, whereas a SYN scan does not complete the full connection.

**Screenshot:**

![TCP Connect Scan](06_TCP_Connect_Scan.png)

### 5.5 Scan the First 100 Ports

**Command:**

```bash
nmap -p 1-100 localhost
```

**Result:**

```text
All 100 scanned ports on localhost (127.0.0.1) are in ignored states.
Not shown: 100 closed tcp ports (reset)
```

**Analysis:**

Nmap scanned TCP ports 1 through 100. All 100 ports were reported as closed.

No open ports were discovered within this range because the HTTP server was running on port 8000, which was outside the scanned range.

**Screenshot:**

![First 100 Ports](07_First_100_Ports.png)

### 5.6 Scan the First 1000 Ports

**Command:**

```bash
nmap -p 1-1000 localhost
```

**Result:**

```text
All 1000 scanned ports on localhost (127.0.0.1) are in ignored states.
Not shown: 1000 closed tcp ports (reset)
```

**Analysis:**

Nmap scanned TCP ports 1 through 1000. All 1000 ports were reported as closed.

This result was expected because the HTTP server was configured to run on port 8000, which was not included in the scanning range.

**Screenshot:**

![First 1000 Ports](08_First_1000_Ports.png)

### 5.7 Operating System and Service Detection (-O -sV)

**Command:**

```bash
sudo nmap -O -sV localhost
```

**Result:**

```text
PORT     STATE SERVICE VERSION
8000/tcp open  http    SimpleHTTPServer 0.6 (Python 3.13.12)

No exact OS matches for host
```

**Analysis:**

The `-O` option attempts to identify the target operating system through TCP/IP fingerprinting, while `-sV` detects running services and their versions.

Nmap successfully identified the HTTP service running on port 8000. However, it could not find an exact operating system match.

Although the operating system could not be identified precisely, Nmap successfully collected TCP/IP fingerprint information.

**Screenshot:**

![OS and Service Detection](09_OS_and_Service_Detection.png)

## 6. Findings and Results Summary

| Scanning Method | Command | Findings |
|---|---|---|
| Basic Scan | `nmap -p 8000 localhost` | Port 8000 was open. |
| Service Detection | `nmap -sV -p 8000 localhost` | Identified SimpleHTTPServer 0.6 and Python 3.13.12. |
| Verbose Scan | `nmap -v -p 8000 localhost` | Displayed detailed scanning progress. |
| TCP Connect | `nmap -sT -p 8000 localhost` | Confirmed port 8000 was open. |
| First 100 Ports | `nmap -p 1-100 localhost` | All 100 ports were closed. |
| First 1000 Ports | `nmap -p 1-1000 localhost` | All 1000 ports were closed. |
| OS and Service Detection | `sudo nmap -O -sV localhost` | Detected the HTTP service but no exact OS match. |

## 7. Overall Conclusion

In conclusion, this lab provided practical experience in using Nmap for network scanning and service identification.

The scans successfully identified port 8000 as open and detected the HTTP service running through Python SimpleHTTPServer 0.6. Different Nmap options provided different levels of information, such as service version detection, verbose scanning details, TCP connection testing, and operating system fingerprinting.

The port range scans also demonstrated that scanning specific port ranges can help identify which services are accessible on a target system.

Overall, this exercise improved my understanding of network scanning techniques and how Nmap can be used as a cybersecurity tool for identifying network services and gathering information about target systems.

---

**Lab:** Lab 6 – Scanning  
**Section:** Lab A – Nmap  
**Platform:** Kali Linux  
**Tool:** Nmap 7.99
