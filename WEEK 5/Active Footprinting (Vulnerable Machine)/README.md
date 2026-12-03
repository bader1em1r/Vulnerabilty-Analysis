# Lab 4: Active Footprinting

## 1. Student Information

| Details | Information |
|---|---|
| Name | Baderi Emir |
| ID | 52215226061 |
| Lab Activity | Lab 4 – Active Footprinting |
| Target Application | OWASP Juice Shop |
| Attacker System | Kali Linux |
| Virtualization / Deployment | Oracle VirtualBox and Docker |
| Testing Period | 19 November – 3 December 2026 |

---

## 2. Introduction

Active footprinting is the process of collecting information about a target system by directly interacting with it. It involves identifying open ports, available services, web technologies, HTTP response headers, and other publicly accessible information.

In this lab, OWASP Juice Shop was selected as the target application. OWASP Juice Shop is an intentionally insecure web application designed for cybersecurity training and security testing.

The assessment was conducted using Kali Linux, with OWASP Juice Shop deployed inside a Docker container on the same machine.

The main objectives of this activity were:

- Identify accessible network ports and services.
- Examine HTTP response headers.
- Identify web technologies used by the target application.
- Enumerate HTTP methods advertised by the web server.
- Discover publicly accessible robots.txt information.
- Document and analyse the findings obtained from each activity.

A total of five active footprinting activities were performed.

---

## 3. Lab Environment Setup

### 3.1 Attacker System

The attacker environment consists of Kali Linux running in Oracle VirtualBox.

**Tools used:**

- Kali Linux
- Nmap 7.99
- cURL
- WhatWeb
- Mozilla Firefox
- Docker

### 3.2 Target System

The target application used in this assessment is OWASP Juice Shop, deployed inside a Docker container on the same Kali Linux machine.

| Configuration | Details |
|---|---|
| Target Application | OWASP Juice Shop |
| Deployment | Docker Container |
| Target Address | 127.0.0.1 |
| Web Port | 80 |
| Protocol | HTTP |
| Access URL | http://127.0.0.1 |

The application was accessed through the local loopback address, 127.0.0.1.

### 3.3 Docker Container Status

The Docker container status was checked using the following command:

```bash
sudo docker ps
```

This command was used to verify that the OWASP Juice Shop container was running and to inspect its port mapping.

**Evidence:**

![Docker Status](01_JuiceShop_Docker_Status.png)

### 3.4 OWASP Juice Shop Web Interface

The application was accessed through Mozilla Firefox using:

```text
http://127.0.0.1
```

The OWASP Juice Shop homepage confirmed that the target web application was accessible.

**Evidence:**

![Juice Shop Interface](02_JuiceShop_Web_Interface.png)

---

## 4. Attacker Host Information

The Kali Linux network configuration was inspected to identify the available network interfaces, IP address, and routing information.

**Commands executed:**

```bash
ip -br addr
```

```bash
ip route
```

These commands provided information about the attacker's network configuration.

**Evidence:**

![Attacker IP Configuration](03_Attacker_IP_Configuration.png)

**Note:** The target application was accessed through 127.0.0.1, which is the local loopback address of the Kali Linux machine. The attacker and target application were not running on separate machines.

---

## 5. Active Footprinting Activities

Five active footprinting activities were performed against the OWASP Juice Shop application.

### 5.1 Activity 1: Nmap Port and Service Scanning

**Objective:**

To identify the status of the target application's HTTP and HTTPS ports and determine which web services were accessible.

**Command executed:**

```bash
sudo nmap -sV -p 80,443 127.0.0.1
```

**Findings:**

The Nmap scan identified the following results:

| Port | State | Service |
|---|---|---|
| 80/tcp | Open | HTTP |
| 443/tcp | Closed | HTTPS |

The scan showed that TCP port 80 was open, indicating that an HTTP service was listening and accepting connections.

Port 443 was closed, indicating that no HTTPS service was listening on that port during the scan.

Nmap also reported that one service was unrecognized. However, its service fingerprint contained an HTTP response and HTML content identifying the OWASP Juice Shop application.

**Analysis:**

The scan successfully identified the accessible HTTP service running on the target.

The availability of port 80 confirmed that the web application could receive HTTP requests. However, HTTPS was not available through port 443 during the assessment.

This information is useful for understanding the target's exposed web services and identifying areas that may require further security assessment.

The absence of HTTPS on port 443 is an observation about the local lab configuration and does not independently confirm an exploitable vulnerability.

**Evidence:**

![Nmap Web Port Scan](04_Nmap_Web_Port_Scan.png)

---

### 5.2 Activity 2: HTTP Response Header Analysis Using cURL

**Objective:**

To retrieve and examine the HTTP response headers returned by the target web application.

**Command executed:**

```bash
curl -I http://127.0.0.1
```

**Findings:**

The server returned an HTTP 200 OK response with several HTTP headers.

Important headers observed included:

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
```

**Header Analysis:**

| HTTP Header | Observation |
|---|---|
| HTTP/1.1 200 OK | The server successfully processed the request. |
| Access-Control-Allow-Origin: * | Advertises wildcard cross-origin access. |
| X-Content-Type-Options: nosniff | Helps prevent browsers from interpreting files as a different MIME type. |
| X-Frame-Options: SAMEORIGIN | Restricts the page from being framed by other origins. |
| Feature-Policy | Specifies a restriction for the payment feature. |
| Cache-Control | Defines caching behaviour for the response. |
| Content-Type | Identifies the response as HTML using UTF-8 encoding. |

**Analysis:**

The HTTP response confirmed that the OWASP Juice Shop application was accessible and responding successfully.

The `Access-Control-Allow-Origin: *` header was observed and recorded for further investigation because it advertises cross-origin access from any origin.

However, the presence of this header alone does not confirm a CORS vulnerability. Additional testing would be necessary to determine whether sensitive resources or data could be accessed through cross-origin requests.

The `X-Content-Type-Options` and `X-Frame-Options` headers also indicate that certain browser security protections are configured.

**Evidence:**

![HTTP Response Headers](05_HTTP_Response_Headers.png)

---

### 5.3 Activity 3: Web Technology Fingerprinting Using WhatWeb

**Objective:**

To identify the web technologies and characteristics used by the target web application.

**Command executed:**

```bash
whatweb http://127.0.0.1
```

**Findings:**

WhatWeb successfully identified the target application and returned the following results:

```text
http://127.0.0.1 [200 OK] Country[RESERVED][ZZ], HTML5, IP[127.0.0.1], Script[module], Title[OWASP Juice Shop], UncommonHeaders[access-control-allow-origin,x-content-type-options,feature-policy,x-recruiting], X-Frame-Options[SAMEORIGIN]
```

**Technology Fingerprinting Results:**

| Identified Information | Explanation |
|---|---|
| 200 OK | The target web server successfully responded to the request. |
| HTML5 | The webpage uses HTML5. |
| IP[127.0.0.1] | The application is accessed through the local loopback address. |
| Script[module] | JavaScript module functionality was detected. |
| Title[OWASP Juice Shop] | Identifies the web application. |
| UncommonHeaders | Identifies several HTTP response headers. |
| X-Frame-Options[SAMEORIGIN] | Indicates a same-origin framing restriction. |
| Country[RESERVED][ZZ] | Indicates that the address is reserved rather than a public geographic IP address. |

**Analysis:**

WhatWeb successfully identified the OWASP Juice Shop application and collected information about its web technologies and HTTP response characteristics.

The results provided additional information about the target, including its HTML5 content, JavaScript module functionality, application title, and HTTP security-related headers.

This information is useful during reconnaissance because identifying web technologies and application characteristics can help security assessors understand the target before conducting further security testing.

The results do not independently confirm that the identified technologies contain security vulnerabilities.

**Evidence:**

![WhatWeb Web Fingerprinting](06_WhatWeb_Web_Fingerprinting.png)

---

### 5.4 Activity 4: HTTP Methods Enumeration Using cURL

**Objective:**

To identify the HTTP methods advertised by the target web application through its OPTIONS response.

**Command executed:**

```bash
curl -i -X OPTIONS http://127.0.0.1/
```

**Findings:**

The server returned the following response:

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET,HEAD,PUT,PATCH,POST,DELETE
Vary: Access-Control-Request-Headers
Content-Length: 0
```

The `Access-Control-Allow-Methods` header listed the following methods:

- GET
- HEAD
- PUT
- PATCH
- POST
- DELETE

**HTTP Methods Analysis:**

| HTTP Method | General Purpose |
|---|---|
| GET | Retrieves information from a resource. |
| HEAD | Retrieves response headers without the response body. |
| PUT | Creates or replaces a resource. |
| PATCH | Applies partial modifications to a resource. |
| POST | Submits data to the server. |
| DELETE | Deletes a resource. |

**Analysis:**

The server returned HTTP 204 No Content, indicating that the OPTIONS request was successfully processed without returning a response body.

The response disclosed six HTTP methods through the `Access-Control-Allow-Methods` header.

Methods such as PUT, PATCH, and DELETE should receive additional attention because they can be used to modify or delete resources.

However, the presence of these methods in the response header does not prove that unauthorised users can successfully perform those operations.

Further testing would be necessary to determine whether the application properly enforces authentication and authorisation controls for sensitive operations.

**Evidence:**

![HTTP Methods Enumeration](07_HTTP_Methods_Enumeration.png)

---

### 5.5 Activity 5: robots.txt Discovery Using cURL

**Objective:**

To discover publicly accessible crawler instructions that may reveal interesting paths or directories within the target web application.

**Command executed:**

```bash
curl -i http://127.0.0.1/robots.txt
```

**Findings:**

The server returned an HTTP 200 OK response, confirming that the robots.txt file was accessible.

The file contained the following instructions:

```text
User-agent: *
Disallow: /ftp
```

**robots.txt Analysis:**

| Entry | Explanation |
|---|---|
| User-agent: * | The rule applies to all web crawlers. |
| Disallow: /ftp | Instructs crawlers not to visit the /ftp path. |

**Analysis:**

The robots.txt file revealed the existence of a potentially interesting `/ftp` path within the web application.

This information is useful during reconnaissance because publicly accessible crawler instructions may disclose paths that are not immediately visible through normal website navigation.

However, the `Disallow` directive is only an instruction for web crawlers. It does not provide access control or prevent users from accessing the specified path.

The discovery of this path does not independently confirm that the directory is vulnerable or contains sensitive information.

**Evidence:**

![Robots.txt Discovery](08_Robots_Txt_Discovery.png)

---

## 6. Findings Summary

The following table summarises the five active footprinting activities and their observations.

| No. | Activity | Main Finding | Evidence |
|---|---|---|---|
| 1 | Nmap Port and Service Scanning | Port 80 was open and port 443 was closed. | 04_Nmap_Web_Port_Scan.png |
| 2 | HTTP Response Header Analysis | HTTP 200 OK and several response headers were identified, including wildcard CORS. | 05_HTTP_Response_Headers.png |
| 3 | Web Technology Fingerprinting | WhatWeb identified OWASP Juice Shop, HTML5, JavaScript module functionality, and response headers. | 06_WhatWeb_Web_Fingerprinting.png |
| 4 | HTTP Methods Enumeration | Six methods were advertised: GET, HEAD, PUT, PATCH, POST, and DELETE. | 07_HTTP_Methods_Enumeration.png |
| 5 | robots.txt Discovery | The robots.txt file was accessible and contained a Disallow rule for /ftp. | 08_Robots_Txt_Discovery.png |

### Overall Findings

The five active footprinting activities successfully collected information about the OWASP Juice Shop web application.

The main observations were:

1. TCP port 80 was open and provided access to the HTTP service.
2. TCP port 443 was closed during the Nmap scan.
3. The HTTP response contained several security-related headers, including `Access-Control-Allow-Origin: *`.
4. WhatWeb identified the application as OWASP Juice Shop and detected HTML5 and JavaScript module functionality.
5. The OPTIONS response advertised six HTTP methods.
6. The robots.txt file revealed the `/ftp` path through its crawler instructions.

These findings provide useful information about the target application's web service, technologies, HTTP configuration, and publicly accessible resources.

No exploitable vulnerability was confirmed through the five footprinting activities.

---

## 7. Lab Environment Overview

The lab environment consisted of Kali Linux as the attacker system and OWASP Juice Shop running inside a Docker container as the target application.

Both the attacker tools and target application operated on the same Kali Linux machine.

The target application was accessed through the local loopback address `127.0.0.1` using HTTP on port 80.

The environment can be summarised as follows:

| Component | Configuration |
|---|---|
| Attacker Operating System | Kali Linux |
| Target Application | OWASP Juice Shop |
| Deployment Method | Docker |
| Target Address | 127.0.0.1 |
| Target Port | 80 |
| Communication Protocol | HTTP |
| Assessment Tools | Nmap, cURL, WhatWeb |

This configuration provided a local environment for performing basic web service discovery and active footprinting activities.

---

## 8. Limitations

Several limitations were identified during the assessment:

1. **Local Testing Environment:** The attacker tools and target application were running on the same Kali Linux machine rather than separate physical or virtual machines.

2. **Limited Port Scanning:** Only TCP ports 80 and 443 were examined during the Nmap scan. Other ports and services were not included.

3. **Limited Service Identification:** Nmap could not confidently identify the exact service software and version running on port 80.

4. **No Exploitation Performed:** The activity focused on active footprinting, service detection, web technology identification, and HTTP response analysis. No exploitation or destructive testing was conducted.

5. **CORS Verification:** The wildcard CORS header was observed, but further testing would be necessary to determine whether it creates an actual security risk.

6. **HTTP Methods Verification:** The OPTIONS response advertised several HTTP methods, but their actual functionality and access restrictions were not tested.

7. **robots.txt Limitation:** The robots.txt file revealed the `/ftp` path, but the discovery alone does not establish whether the path exposes sensitive information.

8. **Potential False Negatives:** The limited scope of the assessment means that other exposed services or security weaknesses may not have been identified.

---

## 9. Conclusion

This lab provided practical experience in performing active footprinting against an intentionally insecure web application.

Using Kali Linux, Nmap, cURL, and WhatWeb, five active footprinting activities were performed successfully.

The assessment identified an open HTTP service on port 80, confirmed that HTTPS on port 443 was closed, examined HTTP response headers, identified web technologies, enumerated advertised HTTP methods, and discovered crawler instructions through the robots.txt file.

The findings demonstrated how active footprinting can help security assessors collect information about a target application's services, technologies, configurations, and publicly accessible resources.

Although several security-related observations were identified, no exploitable vulnerability was confirmed during this assessment.

Overall, this lab improved practical understanding of active reconnaissance, port scanning, web technology fingerprinting, HTTP response analysis, and security assessment documentation.
