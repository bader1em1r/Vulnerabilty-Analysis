
# Lab 4: Active Footprinting

## 1. Student Information

| Details | Information |
|---|---|
| Name | Baderi Emir |
| Class | [Enter Your Class] |
| Lab Activity | Lab 4 – Active Footprinting |
| Target Application | OWASP Juice Shop |
| Attacker System | Kali Linux |
| Virtualization / Deployment | Docker |
| Testing Date | 19 November 2026 |

---

## 2. Introduction

Active footprinting is the process of gathering information about a target system by directly interacting with it. This activity involves identifying available services, open ports, and HTTP response information to understand the target's network and web application exposure.

In this lab, OWASP Juice Shop was selected as the target application because it is an intentionally insecure web application designed for cybersecurity testing and educational purposes.

The assessment was conducted in a local lab environment using Kali Linux and Docker. The objective was to identify the accessible web service, examine its HTTP response headers, and document the observations obtained during the assessment.

---

## 3. Lab Environment Setup

### 3.1 Attacker System

The attacker environment consists of Kali Linux running in Oracle VirtualBox.

Tools used:

- Kali Linux
- Nmap 7.99
- cURL
- Mozilla Firefox
- Docker

### 3.2 Target System

The target application is OWASP Juice Shop, deployed inside a Docker container on the same Kali Linux machine.

| Configuration | Details |
|---|---|
| Target Application | OWASP Juice Shop |
| Deployment | Docker Container |
| Target Address | 127.0.0.1 |
| Web Port | 80 |
| Protocol | HTTP |
| Access URL | http://127.0.0.1 |

The application was accessed locally through the loopback address.

### 3.3 Docker Container Status

The Docker container status was checked using:

```bash
sudo docker ps
```

The command was used to verify that the OWASP Juice Shop container was running and to inspect its port mapping.

**Evidence:**

![Docker Status](screenshots/01_JuiceShop_Docker_Status.png)

### 3.4 OWASP Juice Shop Web Interface

The application was opened through a web browser using:

```text
http://127.0.0.1
```

The homepage confirmed that the target application was accessible.

**Evidence:**

![Juice Shop Interface](screenshots/02_JuiceShop_Web_Interface.png)

---

## 4. Attacker Host Information

The Kali Linux network configuration was inspected to identify the attacker's network interface, IP address, and default gateway.

Commands used:

```bash
ip -br addr
```

```bash
ip route
```

These commands were used to identify the available network interfaces and routing information.

**Evidence:**

![Attacker IP Configuration](screenshots/03_Attacker_IP_Configuration.png)

**Note:** The target application was accessed through 127.0.0.1. This is the local loopback address of the Kali Linux machine, not a separate victim machine.

---

## 5. Active Footprinting and Service Detection

### 5.1 Nmap Port and Service Scan

Nmap was used to identify the status of the target's HTTP and HTTPS ports.

Command executed:

```bash
sudo nmap -sV -p 80,443 127.0.0.1
```

Scan results:

| Port | State | Service |
|---|---|---|
| 80/tcp | Open | HTTP |
| 443/tcp | Closed | HTTPS |

The scan identified TCP port 80 as open, indicating that an HTTP service was listening and accepting connections.

Port 443 was closed, indicating that no HTTPS service was listening on that port during the scan.

Nmap also reported that one service was unrecognized. However, its service fingerprint contained an HTTP response and HTML content identifying the OWASP Juice Shop application.

**Interpretation:**

The scan successfully identified the accessible HTTP service. The application was responding to requests, while HTTPS was not available through port 443.

**Evidence:**

![Nmap Web Port Scan](screenshots/04_Nmap_Web_Port_Scan.png)

---

### 5.2 HTTP Response Header Analysis

cURL was used to retrieve the HTTP response headers from the target application.

Command executed:

```bash
curl -I http://127.0.0.1
```

The server returned:

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
Feature-Policy: payment 'self'
Accept-Ranges: bytes
Cache-Control: public, max-age=0
Content-Type: text/html; charset=UTF-8
Content-Length: 9984
Connection: keep-alive
```

#### Header Observations

| HTTP Header | Observation |
|---|---|
| HTTP/1.1 200 OK | The server successfully responded to the request. |
| Access-Control-Allow-Origin: * | The server permits cross-origin access at the CORS header level. |
| X-Content-Type-Options: nosniff | Helps prevent MIME-type sniffing by browsers. |
| X-Frame-Options: SAMEORIGIN | Restricts framing to the same origin. |
| Feature-Policy | Specifies a restriction for the payment feature. |
| Cache-Control | Defines the browser caching behaviour. |
| Content-Type | Identifies the response as HTML using UTF-8 encoding. |

**Interpretation:**

The HTTP response confirmed that the OWASP Juice Shop application was accessible and responding successfully.

The `Access-Control-Allow-Origin: *` header was observed and recorded for further investigation because it allows cross-origin access at the header level. However, this header alone does not confirm a CORS vulnerability.

The presence of `X-Content-Type-Options` and `X-Frame-Options` indicates that certain browser security protections are configured.

**Evidence:**

![HTTP Response Headers](screenshots/05_HTTP_Response_Headers.png)

---

## 6. Findings Summary

The following table summarizes the observations identified during the active footprinting activity.

| No. | Finding | Evidence | Observation |
|---|---|---|---|
| 1 | HTTP service detected | Nmap scan | TCP port 80 is open. |
| 2 | HTTPS service unavailable | Nmap scan | TCP port 443 is closed. |
| 3 | Web application accessible | Nmap and cURL | Server returned HTTP 200 OK. |
| 4 | Wildcard CORS configuration | HTTP headers | Access-Control-Allow-Origin: * was observed. Requires further investigation. |
| 5 | Browser security headers present | HTTP headers | X-Content-Type-Options and X-Frame-Options were identified. |

### Overall Observation

The active footprinting activity successfully identified an accessible OWASP Juice Shop web application running locally on the Kali Linux machine.

The assessment identified an open HTTP port, a closed HTTPS port, and several HTTP response headers. The wildcard CORS configuration was recorded as an observation that may require further security assessment.

No exploitable vulnerability was confirmed through the Nmap and cURL commands performed in this activity.

**Evidence:**

![Findings Summary](screenshots/06_Findings_Summary.png)

---

## 7. Lab Environment Overview

The lab environment consists of Kali Linux as the attacker system and OWASP Juice Shop running inside a Docker container as the target application.

Both the attacker tools and target application operate on the same Kali Linux machine. The target application is accessed through the local loopback address `127.0.0.1` on port 80.

This setup provides an isolated local environment for conducting basic web service discovery and HTTP response analysis.

**Evidence:**

![Lab Environment](screenshots/07_Lab_Environment.png)

---

## 8. Limitations

Several limitations were identified during this activity:

1. **Local Testing Environment:** The attacker and target application were running on the same Kali Linux machine rather than separate physical or virtual machines.

2. **Limited Port Scanning:** Only TCP ports 80 and 443 were examined. Other ports and services were not included in the scan.

3. **Limited Service Identification:** Nmap could not confidently identify the exact service software and version on port 80.

4. **No Exploitation Performed:** The activity focused on active footprinting, service detection, and HTTP header inspection. No exploitation or destructive testing was conducted.

5. **CORS Verification:** The wildcard CORS header was observed, but further testing would be necessary to determine whether it creates an actual security risk.

6. **Potential False Negatives:** The limited scope of the scan means that other exposed services or security weaknesses may not have been identified.

---

## 9. Conclusion

This lab activity provided practical experience in conducting active footprinting against an intentionally insecure web application.

Using Kali Linux, Nmap, and cURL, the assessment successfully identified an open HTTP service on port 80, confirmed that HTTPS on port 443 was closed, and examined the HTTP response headers returned by OWASP Juice Shop.

The findings demonstrated how active footprinting can help identify accessible services and collect useful information about a target web application.

Although several security-related observations were recorded, no exploitable vulnerability was confirmed during this activity.

Overall, the lab improved understanding of service discovery, port scanning, HTTP response analysis, and the importance of documenting findings and assessment limitations.
