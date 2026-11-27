# 🔴 MEDIROZA // WEB APPLICATION SECURITY ASSESSMENT
### NETWORKWALKS — WEEK 04

<p align="center">
  <img src="https://img.shields.io/badge/NETWORKWALKS-CYBERSECURITY-00A878?style=for-the-badge">
  <img src="https://img.shields.io/badge/KALI_LINUX-SECURITY_LAB-183B56?style=for-the-badge">
  <img src="https://img.shields.io/badge/PROJECT-WEEK_04-red?style=for-the-badge">
  <img src="https://img.shields.io/badge/ASSESSMENT-BLACK_BOX-orange?style=for-the-badge">
</p>

<p align="center">
  <b>MEDIROZA GENERAL HOSPITAL</b><br>
  Penetration Testing & Vulnerability Assessment
</p>

---

> Discover. Analyze. Document. Secure.

# 👨‍💻 01 // ANALYST PROFILE

| Parameter | Details |
|---|---|
| Security Analyst | MOHIT KUMAR |
| Organization | NetworkWalks |
| Project | Week 04 |
| Client | Mediroza General Hospital |
| Assessment Type | Black-Box Pentest |
| Target | https://medirozahospital.com |
| Duration | 5 Days |
| Operating System | Kali Linux |

# 🎯 02 // PROJECT OVERVIEW

This project is part of the NetworkWalks cybersecurity training program.

The objective is to perform a structured black-box penetration testing assessment of the Mediroza General Hospital web application.

The assessment focuses on identifying potential security weaknesses, examining document encryption, investigating sensitive information exposure and preparing a professional penetration testing report.

### Project Objectives

- Perform target reconnaissance.
- Identify exposed application entry points.
- Examine authentication and access-control mechanisms.
- Analyse the security of three assigned PDF documents.
- Investigate the assigned information exposure scenarios.
- Document findings with supporting evidence.

# 🛠️ 03 // SECURITY TOOLKIT

Tools used during the assessment:

| Tool | Purpose |
|---|---|
| Kali Linux | Testing environment |
| WHOIS | Domain registration lookup |
| DIG | DNS enumeration |
| NSLOOKUP | DNS resolution |
| cURL | HTTP header analysis |
| WhatWeb | Website technology fingerprinting |
| Burp Suite | Web application traffic analysis |
| John the Ripper | Document password security assessment |
| PDF Utilities | PDF inspection |

*Tools in later milestones will be documented as they are actually used.*

---

# 🔍 04 // MILESTONE 01 — INITIAL ACCESS & RECONNAISSANCE

<details>
<summary><b>Phase Objective</b></summary>

Perform reconnaissance, identify exposed entry points, analyse authentication mechanisms and investigate the assigned PDF reports.

</details>

## 4.1 — DOMAIN INFORMATION GATHERING

### WHOIS Lookup

**Command:**

```bash
whois $TARGET
```

**Purpose:**

Collect publicly available domain registration information.

**Observations:**
- Registrar: NameCheap, Inc.
- Domain: MEDIROZAHOSPITAL.COM
- Registrar WHOIS Server: whois.namecheap.com
- Nameservers: DNS1 and DNS2 Namecheap Hosting.
- Domain Status: clientTransferProhibited.

**Evidence:**

![WHOIS Lookup](Evidence/01-whois.webp)

---

## 4.2 — DNS ENUMERATION

### DIG Command

**Command:**

```bash
dig $TARGET
```

**Purpose:**

Retrieve DNS information and identify the target's IPv4 address.

**Observations:**
- Query Status: NOERROR
- A Record: `199.188.201.16`
- DNS Nameservers identified.
- DNS query completed successfully.

**Evidence:**

![DIG DNS Enumeration](Evidence/02-dig.webp)

---

## 4.3 — DNS RESOLUTION

### NSLOOKUP Command

**Command:**

```bash
nslookup $TARGET
```

**Purpose:**

Verify the IP address associated with the target domain.

**Observation:**

```text
Name: medirozahospital.com
Address: 199.188.201.16
```

The IP address matched the result obtained through DIG.

**Evidence:**

![NSLOOKUP](Evidence/03-nslookup-curl-whatweb.webp)

---

## 4.4 — HTTP HEADER ANALYSIS

### cURL Command

**Command:**

```bash
curl -I https://$TARGET
```

**Purpose:**

Inspect HTTP response headers and identify publicly disclosed server information.

**Observations:**
- HTTP Status: 200
- Protocol: HTTP/2
- Content-Type: text/html
- Server: LiteSpeed
- X-Turbo-Charged-By: LiteSpeed

**Evidence:**

![CURL HTTP Headers](Evidence/03-nslookup-curl-whatweb.webp)

---

## 4.5 — WEB TECHNOLOGY FINGERPRINTING

### WhatWeb Command

**Command:**

```bash
whatweb https://$TARGET
```

**Purpose:**

Identify technologies and server information exposed by the website.

**Observations:**
- Web Server: LiteSpeed
- HTML5 detected.
- IP Address: `199.188.201.16`
- HTTP Response: 403 Forbidden.

**Additional Observation:**

The cURL request returned HTTP 200, while WhatWeb reported HTTP 403. This difference is recorded for further investigation.

**Evidence:**

![WhatWeb Fingerprinting](Evidence/03-nslookup-curl-whatweb.webp)

---

## 4.6 — RECONNAISSANCE SUMMARY

| Assessment | Result |
|---|---|
| WHOIS | Namecheap Registrar |
| DIG | DNS A Record Identified |
| NSLOOKUP | IP Resolution Successful |
| cURL | HTTP/2 200 |
| WhatWeb | HTTP 403 |
| Identified IP | 199.188.201.16 |
| Web Server | LiteSpeed |

### M1 Progress

Initial domain and web reconnaissance completed. Further activities include authentication analysis, access-control assessment and investigation of the three assigned PDF reports.

---

# 🔐 05 // MILESTONE 02 — DATA EXTRACTION & PDF SECURITY

### Objective

Analyse the encryption and password protection of all three retrieved PDF documents.

### Assessment Activities

- Examine the encryption of each PDF.
- Analyse document security properties.
- Perform authorised document-security testing.
- Validate the results for all three files.
- Record evidence of successful access.

### DIGITAL EVIDENCE

**PDF Document 01**

![PDF 01](Evidence/05-document-01.webp)

**PDF Document 02**

![PDF 02](Evidence/06-document-02.webp)

**PDF Document 03**

![PDF 03](Evidence/07-document-03.webp)

### Deliverable

Documented results for all three PDF documents with appropriate proof of successful validation.

---

# 🗃️ 06 // MILESTONE 03 — CRITICAL DATA EXPOSURE

### Objective

Investigate the assigned critical information exposure on the client server.

### Assessment Activities

- Analyse previously collected evidence.
- Examine document properties and metadata.
- Investigate server-side information exposure.
- Identify the assigned employee salary information exposure.
- Investigate hospital shareholder details.
- Document evidence and potential impact.

### DIGITAL EVIDENCE

**Server Analysis**

![Server Analysis](Evidence/08-server-analysis.webp)

**Metadata Investigation**

![Metadata Analysis](Evidence/09-metadata.webp)

**Employee Information — Redacted**

![Employee Exposure](Evidence/10-employee-exposure.webp)

**Shareholder Information — Redacted**

![Shareholder Exposure](Evidence/11-shareholder-exposure.webp)

### Deliverable

Documented evidence of the exposure and a readable, appropriately redacted summary.

---

# 📊 07 // MILESTONE 04 — PROFESSIONAL PENTEST REPORT

### Objective

Prepare a complete professional penetration testing report.

### Report Structure

| No. | Section |
|---|---|
| 01 | Executive Summary |
| 02 | Scope and Methodology |
| 03 | Findings and Proof of Exploitation |
| 04 | Risk Rating |
| 05 | Recommendations and Remediation |

### Reporting Requirements

- Document identified security weaknesses.
- Include supporting screenshots.
- Explain the potential impact.
- Assign appropriate severity ratings.
- Provide actionable remediation recommendations.

### Deliverable

A complete professional penetration testing report submitted to the instructor.

---

# 🚨 08 // RISK ASSESSMENT MATRIX

| Vulnerability Category | Severity |
|---|---|
| Authentication Weakness | Pending Validation |
| Access Control Issues | Pending Validation |
| PDF Document Protection | Pending Validation |
| Sensitive Information Exposure | Pending Validation |
| Server Misconfiguration | Pending Validation |

### Risk Classification

- 🔴 Critical
- 🟠 High
- 🟡 Medium
- 🟢 Low
- ⚪ Informational

*Final severity ratings will be based on verified findings and their actual impact.*

---

# 🛡️ 09 // SECURITY RECOMMENDATIONS

| Security Area | Recommended Action |
|---|---|
| Authentication | Implement strong authentication |
| Authorization | Apply server-side access controls |
| PDF Security | Use modern encryption |
| Input Validation | Validate user inputs |
| Server Security | Restrict sensitive file access |
| Information Exposure | Prevent unintended data disclosure |
| Monitoring | Enable security logging |

---

# 🧠 10 // KEY LEARNING OUTCOMES

During this project, I am developing practical skills in:

- Black-box penetration testing.
- Domain and DNS reconnaissance.
- HTTP request and response analysis.
- Web technology fingerprinting.
- Authentication and access-control testing.
- PDF encryption analysis.
- Sensitive information exposure assessment.
- Vulnerability classification.
- Professional security reporting.

---

# 📁 11 // PROJECT STRUCTURE

```text
MEDIROZA-PENTEST/
│
├── README.md
│
└── Evidence/
    │
    ├── 01-whois.webp
    ├── 02-dig.webp
    ├── 03-nslookup-curl-whatweb.webp
    │
    ├── 05-document-01.webp
    ├── 06-document-02.webp
    ├── 07-document-03.webp
    │
    ├── 08-server-analysis.webp
    ├── 09-metadata.webp
    ├── 10-employee-exposure.webp
    └── 11-shareholder-exposure.webp
```

---

# ⚖️ 12 // ETHICAL DISCLAIMER

This repository documents an educational penetration testing project assigned by NetworkWalks.

All security testing must remain within the explicitly authorized scope.

No confidential patient information, passwords, personal records or private credentials should be published in this repository.

---

# 👨‍💻 ABOUT ME

### MOHIT KUMAR

Cybersecurity Student | NetworkWalks

**Areas of Interest:**
- Ethical Hacking
- Web Application Security
- Penetration Testing
- Network Security
- Digital Forensics

---

<p align="center">
  <b>NETWORKWALKS // WEEK 04</b><br>
  <i>Learn • Analyze • Secure</i><br><br>
  <b>MOHIT KUMAR</b>
</p>
