
# Week 04 — Web Application Penetration Testing

<p align="center">
  <img src="https://img.shields.io/badge/Internship-NetworkWalks-blue" />
  <img src="https://img.shields.io/badge/Week-04-orange" />
  <img src="https://img.shields.io/badge/Domain-Web%20Application%20Security-red" />
  <img src="https://img.shields.io/badge/Environment-Kali%20Linux-purple" />
</p>

## Project Overview

Week 04 focused on performing a black-box web application security assessment of **Mediroza General Hospital**.

The objective was to understand how a web application behaves during reconnaissance, authentication testing, document retrieval, metadata analysis, and investigation of potentially exposed legacy resources.

This exercise involved examining application behavior, identifying security indicators, analyzing encrypted PDF documents, and correlating information discovered across different sources.

**Target:** `https://medirozahospital.com`

**Assessment Type:** Black-Box Web Application Penetration Testing

**Environment:** Kali Linux

**Tools:** Nmap, WhatWeb, curl, dig, Gobuster, ExifTool, qpdf

---

## Objectives

The main objectives of this assessment were:

- Perform reconnaissance against the target website.
- Identify web technologies and application entry points.
- Examine patient and staff authentication endpoints.
- Investigate suspicious authentication behavior.
- Analyze database error disclosure.
- Retrieve and inspect three encrypted PDF reports.
- Recover PDF passwords and decrypt the documents.
- Extract and analyze PDF metadata.
- Investigate a legacy directory referenced in document metadata.
- Document findings, potential impacts, and remediation recommendations.

---

## Lab Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Target | Mediroza General Hospital |
| Assessment Type | Black-Box |
| Web Server | LiteSpeed |
| Backend | PHP 8.2.36 (observed disclosure) |
| CMS | Mediroza CMS 1.4.2 (identified) |
| PDF Version | 1.4 |
| PDF Encryption | Standard V2.3 (128-bit) |

---

## Tools Used

| Tool | Purpose |
|---|---|
| Nmap | Port and service reconnaissance |
| WhatWeb | Web technology fingerprinting |
| dig | DNS enumeration |
| curl | HTTP requests, headers, and response inspection |
| Gobuster | Web directory discovery |
| ExifTool | PDF metadata extraction |
| qpdf | PDF decryption and document analysis |

---

## Documentation & Reports

This repository contains the detailed penetration testing documentation, findings, and supporting evidence.

| Resource | Description |
|---|---|
| [Detailed Report](./reports/README.md) | Complete assessment report, findings, analysis, and conclusions. |
| [Evidence & Screenshots](./screenshots/M1/) | Supporting screenshots collected during the assessment. |

> Start with the **Detailed Report** for the full assessment. Supporting evidence is available in the screenshots directory.

# Assessment Workflow

## 1. Information Gathering and Reconnaissance

The assessment started with DNS enumeration and website reconnaissance.

### DNS Enumeration

Command:

```bash
dig medirozahospital.com A
```

Observed A record:

```text
199.188.201.16
```

Nameservers:

```text
dns1.namecheaphosting.com
dns2.namecheaphosting.com
```

### Web Technology Identification

WhatWeb and HTTP response inspection were used to identify the web server and application technologies.

Observed information:

- LiteSpeed web server.
- PHP 8.2.36 disclosure.
- Mediroza CMS 1.4.2.
- Mediroza Lab Reporting Module.

### Login Endpoint Discovery

The following endpoints were identified:

```text
/patient/login.php
/staff/login.php
```

The patient login form accepted username and password fields through an HTTP POST request.

---

## 2. Authentication Testing and SQL Injection Investigation

During authentication testing, specially formatted input caused the application to return a MySQL syntax warning.

Observed error:

```text
Warning: mysqli_query(): You have an error in your SQL syntax
```

This indicated that database errors were being exposed to the client and suggested potentially unsafe handling of user input.

The tester subsequently reported successful access to the patient-report area using SQL-style input.

### Technical Observation

SQL injection occurs when untrusted user input is interpreted as part of a database query rather than being treated strictly as data.

An illustrative vulnerable query structure is:

```sql
SELECT * FROM users
WHERE username = 'USER_INPUT'
AND password = 'PASSWORD_INPUT';
```

Specially formatted input may change how such a query is interpreted if the application constructs SQL through unsafe string concatenation.

**Important:** The application's actual SQL query was not available for inspection. The exact backend query and authentication bypass mechanism were therefore not independently verified.

### Security Impact

If authentication can be bypassed through SQL injection, unauthorized users may gain access to restricted application resources and confidential records.

### Recommended Remediation

- Use prepared statements and parameterized queries.
- Avoid direct SQL string concatenation.
- Implement secure server-side authentication.
- Disable detailed database errors in production.
- Log suspicious authentication attempts.

---

## 3. Encrypted PDF Retrieval and Analysis

During the exercise, three encrypted PDF reports were obtained.

Original files:

```text
patient_report_1.pdf
patient_report_2.pdf
patient_report_3.pdf
```

### Encryption Identification

ExifTool was used to inspect the PDF encryption properties.

Command:

```bash
exiftool patient_report_1.pdf
```

Observed properties:

```text
PDF Version : 1.4
Encryption  : Standard V2.3 (128-bit)
```

The same encryption characteristics were observed in all three documents.

### PDF Decryption

After recovering the document passwords, qpdf was used to create decrypted working copies.

Example:

```bash
qpdf --password='[REDACTED]' --decrypt \
patient_report_1.pdf report1_unlocked.pdf
```

The process was repeated for the remaining reports.

### Metadata Extraction

ExifTool was used to inspect document metadata:

```bash
exiftool -a -u -g1 report1_unlocked.pdf
```

The same procedure was performed for all three reports.

---

## 4. PDF Metadata Investigation

Metadata analysis revealed information about the document generation system and an unusual internal comment.

### Report 1

| Field | Value |
|---|---|
| Author | Mediroza Diagnostics Lab |
| Creator | Mediroza CMS 1.4.2 |
| Producer | Mediroza Lab Reporting Module |
| Subject | Full Blood Count |

### Report 2

| Field | Value |
|---|---|
| Author | Mediroza Diagnostics Lab |
| Creator | Mediroza CMS 1.4.2 |
| Producer | Mediroza Lab Reporting Module |
| Subject | Lipid Profile |

### Report 3

| Field | Value |
|---|---|
| Author | j.malik |
| Creator | Mediroza CMS 1.4.2 |
| Producer | Mediroza Lab Reporting Module |
| Subject | Full Blood Count |

### Important Discovery

The third PDF contained an unusual metadata comment:

```text
DB backup moved to /old before site migration, do not delete
```

This suggested a possible connection between the PDF document and a legacy database backup location.

The discovery became the starting point for the next investigation phase.

---

## 5. Legacy Directory Investigation

The metadata comment was correlated with information previously discovered in the website's `robots.txt`.

### robots.txt Observation

```text
User-agent: *
Disallow: /patient/
Disallow: /staff/
Disallow: /old/
```

The `/old/` path appeared in both the PDF metadata and the website's robots.txt file.

### HTTP Response Verification

The directory URL was inspected using curl:

```bash
curl -s -o /dev/null -w \
"HTTP Status: %{http_code}\nContent-Type: %{content_type}\n" \
https://medirozahospital.com/old/
```

Observed response:

```text
HTTP Status: 200
Content-Type: text/html; charset=UTF-8
```

Additional response observations:

| Property | Result |
|---|---|
| HTTP Protocol | HTTP/2 |
| HTTP Status | 200 |
| Web Server | LiteSpeed |
| Content Type | text/html; charset=UTF-8 |
| Response Size | 1610 bytes |

### Interpretation

The `/old/` URL was reachable and returned an HTML response.

The PDF metadata and robots.txt provided correlated indicators that the directory might be associated with legacy resources.

However, HTTP 200 alone does not confirm that a database backup is present or publicly accessible.

No database contents or potentially sensitive records are claimed as verified findings.

---

# Security Findings Summary

| Finding | Severity | Status |
|---|---|---|
| Suspected SQL Injection / Authentication Bypass | High (Provisional) | Tester-reported |
| Verbose Database Error Disclosure | Medium | Observed |
| PDF Metadata Disclosure | Low–Medium | Confirmed |
| Potential Legacy Backup Exposure | Medium | Unconfirmed |
| robots.txt Information Disclosure | Informational | Observed |
| Security Header Configuration | Low–Medium | Requires validation |

---

### Additional Investigation – Database Backup Analysis

| Investigation Area | Finding | Status |
|---|---|---|
| Legacy Database Backup | SQL database backup identified | Completed |
| Employee Salary Information | Staff table containing salary records identified | Completed |
| Shareholder Information | Shareholder table containing ownership records identified | Completed |

The database backup analysis revealed two relevant tables:

- `staff` – Contains employee information, job roles, departments, and salary-related fields.
- `shareholders` – Contains shareholder names, shareholding percentages, number of shares, and share classes.

#### Database Backup
![Database backup](<./screenshots/M1/db_backup.png>)


# Evidence and Screenshots

#### M1 - Found Password
![M1 Found Password](<./screenshots/M1/m1-found password.png>)

#### DB-BACKUP
![db-backup](<./screenshots/M1/old.png>)


### 1. Hash Identification


#### Hash of Patient Report 3
![Hash of Patient 3](<./screenshots/M1/hash of Patient 3.png>)

#### Hash of Patient Report 2
![Hash of Patient Report 2](<./screenshots/M1/hash of Patient report 2.png>)

#### M2 - Patient Report 1 Hash
![Patient Report 1 Hash](<./screenshots/M1/m2 -01 -Patient report 1 hash.png>)


### 2. Password Cracking


#### Password of Patient Report 2
![Password of Patient Report 2](<./screenshots/M1/password of Patient report 2.png>)

#### Patient Report 1 Password
![Patient Report 1 Password](<./screenshots/M1/Patient report 1 password.png>)

#### Password Not Found of Patient Report 3
![Password Not Found](<./screenshots/M1/password not found.png>)

#### Patient Report 3 Password
![Patient Report 3 Password](<./screenshots/M1/Patient report 3 password.png>)


### 3. Metadata Analysis

#### Metadata
![Metadata](<./screenshots/M1/metadata.png>)

#### Metadata 0.5
![Metadata 0.5](<./screenshots/M1/metadata0.5.png>)


### 4. Patient Report Verification

#### Report of Patient 1
![Report of Patient 1](<./screenshots/M1/report of Patient 1.png>)

#### Report of Patient 2
![Report of Patient 2](<./screenshots/M1/report of Patient 2.png>)

#### Report of Patient 3
![Report of Patient 3](<./screenshots/M1/report of Patient 3.png>)


### 5. Response Verification

![Response Verification](<./screenshots/M1/Response Verification.png>)


### 6. Unlocked Metadata

#### Unlocked Metadata
![Unlocked Metadata](<./screenshots/M1/unlocked metadata.png>)

#### Unlocked Metadata 2
![Unlocked Metadata 2](<./screenshots/M1/unlocked metadata 2.png>)

#### Unlocked Metadata 3
![Unlocked Metadata 3](<./screenshots/M1/unlocked metadata 3.png>)

---

# Lessons Learned

During this assessment, I gained practical experience in:

1. Performing DNS and web application reconnaissance.
2. Identifying application technologies and login endpoints.
3. Understanding database error disclosure and SQL injection indicators.
4. Analyzing authentication behavior.
5. Identifying PDF encryption properties.
6. Using qpdf to decrypt password-protected PDF documents.
7. Extracting metadata using ExifTool.
8. Correlating document metadata with publicly disclosed application paths.
9. Interpreting HTTP status codes and server responses.
10. Documenting security findings with evidence and remediation recommendations.

---

# Recommendations

Based on the observations collected during the assessment:

- Implement parameterized database queries.
- Secure authentication and authorization mechanisms.
- Disable verbose production error messages.
- Sanitize document metadata before distribution.
- Store database backups outside publicly accessible directories.
- Restrict access to legacy application resources.
- Configure secure session-cookie attributes.
- Implement appropriate HTTP security headers.
- Conduct regular security assessments.

---

# Assessment Status

| Milestone | Status |
|---|---|
| M1 — Initial Access | Reported completed |
| M2 — Data Extraction and PDF Decryption | Reported completed |
| M3 — Metadata Investigation | Completed |
| M3 — Legacy Backup Exposure Verification | Completed |
| M3 — Salary and Shareholder Information | Completed |
| M4 — Documentation | Prepared |

---

# Final Conclusion

Week 04 provided hands-on experience with black-box web application security testing, authentication analysis, encrypted document investigation, and metadata-based information discovery.

One of the most important lessons was that useful security clues are not always found directly in application pages. Document metadata can also contain operational information that helps identify additional areas requiring security review.

The investigation of the third PDF revealed a legacy directory reference, which was subsequently correlated with the website's robots.txt and an HTTP 200 response.

This exercise strengthened my understanding of reconnaissance, authentication security, SQL injection indicators, PDF analysis, metadata extraction, and evidence-based security reporting.

---

**Project:** NetworkWalks Internship — Week 04  
**Target:** Mediroza General Hospital  
**Environment:** Kali Linux  
**Focus:** Web Application Security, Authentication Testing, PDF Forensics and Information Disclosure
