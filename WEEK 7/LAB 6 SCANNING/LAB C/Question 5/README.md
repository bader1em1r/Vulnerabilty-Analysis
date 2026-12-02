# Question 5: Nessus Analysis (Ghostcat)

## Answers

### 1. What is the affected port number?

**8009**

### 2. What is the affected protocol?

**TCP**. The service is **AJP13** (Apache JServ Protocol), the Apache Tomcat connector.

### 3. What is the CVSS score of the vulnerability?

| Metric | Value |
|---|---|
| CVSS v3.0 Base Score | **9.8 (Critical)** |
| CVSS v3.0 Vector | `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H` |
| CVSS v2.0 Base Score | 7.5 (High) |
| CVSS v2.0 Vector | `AV:N/AC:L/Au:N/C:P/I:P/A:P` |
| VPR Score | 9.6 |
| Nessus Risk Factor | High |

### 4. Can you find any exploit related to this vulnerability?

**Yes.** Nessus reports:

- Exploit available: `true`
- Exploitability ease: "Exploits are available"
- Exploit code maturity: PoC (proof of concept)
- Exploited by Nessus: `true`. Nessus confirmed the issue by sending a crafted AJP request for `/asdf/xxxxx.jsp`.

**How the exploit works:** a remote, unauthenticated attacker can abuse the AJP connector to read files from the web application (for example `WEB-INF/web.xml` and configuration files). If the server also allows file uploads, the attacker can upload JSP code disguised as another file type and achieve **Remote Code Execution (RCE)**.

**Public exploits and tools:**

- Metasploit module: `auxiliary/admin/http/tomcat_ghostcat`
- Public PoC scripts and Exploit-DB entries for "Apache Tomcat AJP File Read / CVE-2020-1938"

### 5. CVE for this vulnerability

- **CVE-2020-1938**: the main Ghostcat CVE (Apache Tomcat AJP)
- **CVE-2020-1745**: the related CVE for the same flaw (Undertow), also listed by Nessus

## Remediation

- Upgrade Apache Tomcat to **7.0.100, 8.5.51, 9.0.31** or later.
- If AJP is not needed, **disable the AJP connector** (port 8009).
- If AJP is needed, configure it to **require authorization** (a `secret`) and restrict it to localhost or trusted hosts using a firewall.

## Reference

- Red Hat: https://access.redhat.com/security/cve/CVE-2020-1745
