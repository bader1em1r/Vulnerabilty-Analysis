# Question 5: Nessus Analysis (Ghostcat)

## Answers

### 1. What is the affected port number?

**8009**

![Affected Port Number](03_Affected_Port_and_Protocol.png)

### 2. What is the affected protocol?

**TCP**. The service is **AJP13** (Apache JServ Protocol), the Apache Tomcat connector.

![Affected Port Number](03_Affected_Port_and_Protocol.png)

### 3. What is the CVSS score of the vulnerability?

| Metric | Value |
|---|---|
| CVSS v3.0 Base Score | **9.8 (Critical)** |
| CVSS v3.0 Vector | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVSS v2.0 Base Score | 7.5 (High) |
| CVSS v2.0 Vector | `AV:N/AC:L/Au:N/C:P/I:P/A:P` |
| VPR Score | 9.6 |
| Nessus Risk Factor | High |

![CVSS Score](04_Risk_Information.png)

### 4. Can you find any exploit related to this vulnerability?

**Yes.** Nessus reports:

- Exploit available: `true`
- Exploitability ease: "Exploits are available"
- Exploit code maturity: PoC (proof of concept)
- Exploited by Nessus: `true`. Nessus confirmed the issue by sending a crafted AJP request for `/asdf/xxxxx.jsp`.

**How the exploit works:** a remote, unauthenticated attacker can abuse the AJP connector to read files from the web application (for example `WEB-INF/web.xml` and configuration files). If the server also allows file uploads, the attacker can upload JSP code disguised as another file type and achieve **Remote Code Execution (RCE)**.

![Related Exploitation](05_Vulnerability_Information.png)

### 5. CVE for this vulnerability

- **CVE-2020-1938**: the main Ghostcat CVE (Apache Tomcat AJP)
- **CVE-2020-1745**: the related CVE for the same flaw (Undertow), also listed by Nessus

![CVE vulnerability](06_Vulnerability_CVE.png)
