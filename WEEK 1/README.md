# Lab 1: Threats vs Vulnerabilities

## 1. Introduction

Cybersecurity is the practice of protecting computer systems, networks, applications and sensitive information from unauthorized access, damage, theft or disruption.

Two important concepts in cybersecurity are **threats** and **vulnerabilities**. Although these terms are closely related, they have different meanings.

Understanding the difference between threats and vulnerabilities is important because organizations need to identify potential dangers and weaknesses in their systems before attackers can take advantage of them.

The purpose of this lab is to understand the definitions of threats and vulnerabilities, identify their differences through real-world scenarios, and explain how they are related to cybersecurity risks.

---

## 2. Definition of Threats

A **threat** is any potential danger, action or event that could cause harm to a computer system, network, application or organization.

Threats can originate from external sources, such as cybercriminals, or internal sources, such as employees who intentionally or accidentally cause security incidents.

Threats may attempt to steal sensitive information, disrupt services, damage systems or gain unauthorized access to resources.

### Examples of Cybersecurity Threats

1. **Phishing:** Attackers send fraudulent emails or messages to trick users into revealing passwords or personal information.
2. **Malware:** Malicious software designed to damage systems, steal information or gain unauthorized access.
3. **Ransomware:** A type of malware that encrypts files and demands payment to restore access.
4. **Distributed Denial of Service (DDoS):** Attackers use multiple devices to overwhelm a server or website with excessive traffic.
5. **Insider Threat:** An employee or authorized individual misuses their access to steal, expose or damage confidential information.

### Explanation

Threats represent potential sources of harm. However, a threat does not automatically mean that a system will be compromised. The threat must have an opportunity to affect the system, often by exploiting an existing vulnerability or bypassing security controls.

---

## 3. Definition of Vulnerabilities

A **vulnerability** is a weakness or flaw in a computer system, network, application, configuration or security procedure that could be exploited by a threat.

Vulnerabilities can occur because of software bugs, outdated systems, weak passwords, incorrect configurations, poor access controls or insufficient security practices.

If vulnerabilities are not identified and fixed, attackers may use them to gain unauthorized access, steal information or disrupt services.

### Examples of Cybersecurity Vulnerabilities

1. **Outdated Software:** Operating systems or applications that have not received important security updates.
2. **Weak Passwords:** Passwords that are easy to guess, such as "12345" or "password".
3. **Security Misconfiguration:** Firewalls or servers configured with insecure settings.
4. **SQL Injection Vulnerability:** An application that does not properly validate or handle user input, allowing malicious SQL commands to affect database queries.
5. **Exposed Sensitive Information:** API keys, passwords or confidential information accidentally made publicly accessible.

### Explanation

Vulnerabilities are weaknesses that can make systems easier to attack. Unlike threats, vulnerabilities do not cause harm by themselves. They create opportunities for threats to exploit weaknesses in a system.

Organizations should regularly perform security assessments, update software, enforce strong authentication and apply appropriate security controls to reduce vulnerabilities.

---

## 4. Threats vs Vulnerabilities Comparison

Threats and vulnerabilities are related but have different roles in cybersecurity.

- A **threat** is a potential source of danger that may cause harm to a system.
- A **vulnerability** is a weakness that could allow a threat to compromise a system.

The following table provides examples of threats and vulnerabilities in different situations.

| No. | Scenario | Category | Explanation |
|---|---|---|---|
| 1 | Employee receives an email from HR asking to confirm login details via a link. | Threat | Phishing attempt. An attacker attempts to steal employee credentials through a fraudulent email. |
| 2 | Company server runs Windows Server 2012 without updates. | Vulnerability | Outdated operating system. Missing security updates may leave known weaknesses that attackers can exploit. |
| 3 | Developer accidentally uploads API keys to a public GitHub repository. | Vulnerability | Exposure of sensitive credentials. Publicly accessible API keys can allow unauthorized access if they remain valid. |
| 4 | Attacker uses a botnet to overwhelm a website. | Threat | Distributed Denial of Service (DDoS). An attacker attempts to disrupt website availability using excessive traffic. |
| 5 | Firewall configured to allow all inbound traffic. | Vulnerability | Security misconfiguration. Incorrect firewall rules may expose services to unauthorized connections. |
| 6 | Insider copies confidential files onto a personal USB drive. | Threat | Malicious insider activity. An authorized individual misuses their access to steal confidential information. |
| 7 | Password policy permits weak values like "12345". | Vulnerability | Weak authentication controls. Easily guessed passwords increase the possibility of unauthorized access. |
| 8 | Criminals distribute ransomware through email attachments. | Threat | Malware attack. Attackers attempt to infect systems and encrypt important files. |
| 9 | Website fails to validate input, allowing SQL commands. | Vulnerability | Input validation flaw. Improper handling of user input may allow SQL injection attacks. |
| 10 | Fake job postings used to trick users into sharing personal data. | Threat | Social engineering. Attackers use deceptive job advertisements to obtain sensitive personal information. |

### Analysis of the Comparison

Based on the scenarios above, threats generally involve potential harmful activities or events, while vulnerabilities describe weaknesses that make systems susceptible to attacks.

For example, phishing is a threat because attackers attempt to trick employees into revealing their login credentials. If an employee uses a weak password or the organization lacks multi-factor authentication, these weaknesses can increase the chances of a successful attack.

Similarly, a DDoS attack is a threat because it attempts to disrupt a website. If the website does not have sufficient traffic filtering or DDoS protection, its availability may be affected.

Therefore, identifying both threats and vulnerabilities is important for maintaining a secure computing environment.

---

## 5. Real-World Scenarios: How Threats Exploit Vulnerabilities

Threats and vulnerabilities often work together during cybersecurity incidents. A threat may take advantage of a vulnerability to compromise a system.

The following scenarios demonstrate their relationship.

### Scenario 1: Phishing and Weak Passwords

**Threat:** An attacker sends a fake email pretending to be from a legitimate organization to steal an employee's login credentials.

**Vulnerability:** The employee uses a weak password and the organization does not enforce Multi-Factor Authentication (MFA).

**Possible Impact:** The attacker may gain unauthorized access to the employee's account and access confidential company information.

**Prevention:**
- Provide cybersecurity awareness training.
- Enforce strong password policies.
- Implement Multi-Factor Authentication (MFA).
- Use email security filters to detect phishing messages.

### Scenario 2: SQL Injection Attack

**Threat:** A cybercriminal attempts to manipulate a website's database through malicious SQL commands.

**Vulnerability:** The website does not properly validate user input and uses insecure database query construction.

**Possible Impact:** The attacker may access, modify or delete sensitive database information.

**Prevention:**
- Use parameterized SQL queries.
- Apply proper input validation.
- Follow secure coding practices.
- Perform regular application security testing.

### Scenario 3: Ransomware Attack

**Threat:** Cybercriminals distribute ransomware to infect an organization's computers and encrypt important files.

**Vulnerability:** The organization uses outdated software and does not maintain proper security updates or backups.

**Possible Impact:** Important files may become inaccessible, business operations may be disrupted and the organization may experience financial losses.

**Prevention:**
- Regularly update operating systems and applications.
- Use endpoint protection software.
- Maintain secure and regularly tested backups.
- Train employees to recognize suspicious email attachments.

### Scenario 4: Publicly Exposed API Keys

**Threat:** An attacker discovers publicly accessible API credentials and attempts to use them to access an organization's services.

**Vulnerability:** A developer accidentally uploads valid API keys to a public GitHub repository.

**Possible Impact:** The attacker may misuse the credentials to access protected services, retrieve information or consume paid resources.

**Prevention:**
- Never store API keys directly in public repositories.
- Use environment variables and secure secret-management tools.
- Restrict API permissions.
- Revoke and rotate exposed credentials immediately.

---

## 6. Relationship Between Threats, Vulnerabilities and Risks

Threats and vulnerabilities are also connected to another important cybersecurity concept called **risk**.

A **risk** is the possibility of loss or damage when a threat exploits a vulnerability and affects an organization's assets.

In simple terms:

- **Threat:** Something that could cause harm.
- **Vulnerability:** A weakness that could be exploited.
- **Risk:** The potential damage or loss resulting from the threat exploiting the vulnerability.

### Example

Consider a company that stores customer information in an online database.

1. **Threat:** A cybercriminal attempts to gain unauthorized access to the database.
2. **Vulnerability:** The database has weak authentication and allows easily guessed passwords.
3. **Risk:** Customer information may be stolen, resulting in financial losses, privacy violations and damage to the company's reputation.

### Simple Relationship Diagram

```text
       THREAT
          |
          | Exploits
          v
    VULNERABILITY
          |
          | Creates
          v
         RISK
          |
          | May result in
          v
     SECURITY IMPACT
```

**Important:** A vulnerability increases exposure to threats, but not every vulnerability will be exploited. Risk assessment considers factors such as the likelihood of exploitation and the potential impact.

Organizations can reduce risks by identifying threats, fixing vulnerabilities and implementing appropriate security controls.

---

## 7. Recommended Security Measures

Organizations should implement several security measures to reduce threats, vulnerabilities and cybersecurity risks.

| Security Measure | Purpose |
|---|---|
| Regular Software Updates | Fix known security weaknesses and improve system protection. |
| Strong Password Policies | Reduce the possibility of unauthorized access through weak passwords. |
| Multi-Factor Authentication | Add another layer of authentication to protect user accounts. |
| Firewall Configuration | Control incoming and outgoing network traffic. |
| Data Encryption | Protect sensitive information from unauthorized access. |
| Employee Awareness Training | Help employees identify phishing emails and social engineering attacks. |
| Regular Backups | Allow organizations to recover important data after incidents such as ransomware attacks. |
| Vulnerability Assessments | Identify and prioritize weaknesses in systems and applications. |

These measures help organizations improve their security posture and reduce the likelihood and impact of cyberattacks.

---

## 8. Summary and Conclusion

In conclusion, threats and vulnerabilities are two fundamental concepts in cybersecurity that must be understood when protecting computer systems, networks and sensitive information.

A threat is a potential source of harm, such as phishing, malware, ransomware or malicious insider activity. A vulnerability is a weakness in a system, such as outdated software, weak passwords, exposed credentials or security misconfiguration.

The comparison and real-world scenarios in this lab demonstrate that threats and vulnerabilities have different meanings but are closely connected. Threats may exploit vulnerabilities to cause security incidents, which can result in risks such as financial losses, data breaches, service disruptions and reputational damage.

Through this lab, I learned that cybersecurity is not only about identifying potential threats but also about discovering and fixing weaknesses before they can be exploited.

Therefore, organizations should regularly assess their systems, apply security updates, enforce strong authentication, educate employees and implement appropriate security controls to maintain a secure computing environment.

---

## 9. Learning Outcomes

After completing this lab, I have learned to:

1. Understand the definitions and characteristics of cybersecurity threats and vulnerabilities.
2. Differentiate between threats and vulnerabilities using practical examples.
3. Identify common cybersecurity threats, including phishing, malware, ransomware and DDoS attacks.
4. Recognize common vulnerabilities, including weak passwords, outdated software and security misconfigurations.
5. Explain how threats exploit vulnerabilities and how they contribute to cybersecurity risks.
6. Understand the importance of security controls and vulnerability management in protecting information systems.

**End of Lab 1.**
