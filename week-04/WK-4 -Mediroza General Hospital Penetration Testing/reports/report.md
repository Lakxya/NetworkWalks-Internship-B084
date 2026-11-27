
# NetworkWalks Internship — Week 4
# Web Application Penetration Testing Report

**Target:** Mediroza General Hospital  
**URL:** https://medirozahospital.com  
**Assessment Type:** Black-Box Web Application Penetration Testing  
**Environment:** Kali Linux  
**Batch:** B084  
**Date:** 27 November 2026

---

# 1. Executive Summary

This assessment focused on identifying security weaknesses in the Mediroza General Hospital web application.

The investigation covered:

- Website reconnaissance and technology identification.
- Patient portal authentication testing.
- SQL injection indicators and database error disclosure.
- Retrieval and examination of encrypted PDF reports.
- PDF password recovery and decryption.
- Metadata analysis.
- Investigation of a potentially exposed legacy directory.

The tester reported successfully accessing the patient-report area using specially formatted authentication input and downloading three encrypted PDF reports.

The most interesting discovery occurred during PDF metadata analysis. The third report contained an internal comment referring to a database backup reportedly moved into the `/old/` directory.

The directory returned HTTP 200 during subsequent verification. However, the presence and accessibility of an actual database backup remain unconfirmed.

---

# 2. Assessment Scope

## Target Information

| Parameter | Value |
|---|---|
| Organization | Mediroza General Hospital |
| Main Domain | medirozahospital.com |
| Patient Portal | /patient/login.php |
| Staff Portal | /staff/login.php |
| Legacy Directory | /old/ |
| Assessment Type | Black-Box |
| Operating System | Kali Linux |

## Scope Restrictions

- Testing was limited to the specified target domain.
- No denial-of-service testing.
- No social engineering.
- No testing of unrelated systems.

---

# 3. Reconnaissance

## 3.1 DNS Enumeration

DNS enumeration was performed using dig.

Command:

```bash
dig medirozahospital.com A
```

Result:

```text
199.188.201.16
```

Nameservers:

```text
dns1.namecheaphosting.com
dns2.namecheaphosting.com
```

This identified the target's DNS infrastructure and resolved IP address.

## 3.2 Technology Identification

The website was inspected using WhatWeb and HTTP response analysis.

Observed technologies:

| Component | Observation |
|---|---|
| Web Server | LiteSpeed |
| Backend | PHP 8.2.36 |
| CMS | Mediroza CMS 1.4.2 |
| PDF Generator | Mediroza Lab Reporting Module |

## 3.3 Login Page Inspection

The following endpoints were identified:

```text
/patient/login.php
/staff/login.php
```

The patient login form accepted:

- Username
- Password

The form submitted credentials using HTTP POST.

---

# 4. Authentication Testing and SQL Injection Investigation

## 4.1 Initial Observation

During authentication testing, specially formatted input caused the application to return a MySQL syntax error.

Observed response:

```text
Warning: mysqli_query(): You have an error in your SQL syntax
```

This indicated that database errors were being exposed to the client.

It also suggested that user input might be reaching database query construction without safe handling.

A syntax error alone does not prove successful SQL injection, but it is an important security indicator.

## 4.2 Authentication Input That Worked

The tester reported successful access using:

| Field | Input |
|---|---|
| Username | `admin' --` |
| Password | `admin` |

The tester reported that this resulted in access to the patient-report area.

The following is an illustrative explanation of why this input may work.

## 4.3 Understanding the SQL Injection Mechanism

Consider a vulnerable application that constructs an SQL query by directly joining user input into a query string.

An illustrative vulnerable query might look like:

```sql
SELECT * FROM users
WHERE username = 'USER_INPUT'
AND password = 'PASSWORD_INPUT';
```

Normally, if the user enters:

```text
Username: admin
Password: admin
```

The resulting query would resemble:

```sql
SELECT * FROM users
WHERE username = 'admin'
AND password = 'admin';
```

The database checks whether a matching username and password exist.

### Why the username input was unusual

The reported username was:

```text
admin' --
```

The important characters are:

- `'` — a quotation mark that may terminate a SQL string.
- `--` — a SQL comment marker under the relevant MySQL syntax conditions.

In a vulnerable query, these characters can change how the database parses the statement.

This is the fundamental idea behind SQL injection: user-controlled input is interpreted as part of SQL syntax instead of being treated strictly as data.

**Important:** We do not have the application's actual SQL query, so we cannot conclusively reconstruct the exact query or prove which condition was bypassed.

## 4.4 Security Impact

If the reported authentication behavior is caused by SQL injection, an attacker could potentially:

- Bypass authentication.
- Access restricted application areas.
- Access information belonging to other users.
- Retrieve confidential records.
- Manipulate database queries.

For a hospital application, unauthorized access to patient records represents a serious confidentiality risk.

## 4.5 Root Cause

The likely underlying weakness is unsafe handling of user-controlled input in database queries.

Potential causes include:

- SQL query string concatenation.
- Missing parameterized queries.
- Insufficient server-side input handling.
- Detailed database errors exposed to users.

These are suspected causes pending source-code or server-side verification.

## 4.6 Remediation

Developers should:

1. Use prepared statements.
2. Use parameterized SQL queries.
3. Avoid directly concatenating username and password inputs into SQL statements.
4. Use secure password hashing.
5. Return generic authentication errors.
6. Disable production PHP error display.
7. Log authentication failures securely.

---

# 5. Patient Report Retrieval and PDF Analysis

## 5.1 Retrieved Documents

During the assessment, the tester reported downloading three PDF reports.

Original filenames:

```text
patient_report_1.pdf
patient_report_2.pdf
patient_report_3.pdf
```

The files were initially password-protected.

## 5.2 Encryption Identification

ExifTool was used to inspect the documents.

Command:

```bash
exiftool patient_report_1.pdf
```

Observed result:

```text
PDF Version : 1.4
Encryption  : Standard V2.3 (128-bit)
```

The same encryption characteristics were observed in all three PDFs.

## 5.3 PDF Decryption

The recovered document passwords were used with qpdf to create decrypted working copies.

Example:

```bash
qpdf --password='[REDACTED]' --decrypt \
patient_report_1.pdf report1_unlocked.pdf
```

The same process was performed for the remaining documents.

## 5.4 Metadata Extraction

After decryption, ExifTool was used:

```bash
exiftool -a -u -g1 report1_unlocked.pdf
```

The same command was used for the other two reports.

### Report 1 Metadata

```text
Author    : Mediroza Diagnostics Lab
Creator   : Mediroza CMS 1.4.2
Producer  : Mediroza Lab Reporting Module
Subject   : Full Blood Count
Keywords  : pathology, fbc, patient report
```

### Report 2 Metadata

```text
Author    : Mediroza Diagnostics Lab
Creator   : Mediroza CMS 1.4.2
Producer  : Mediroza Lab Reporting Module
Subject   : Lipid Profile
Keywords  : pathology, lipids, patient report
```

### Report 3 Metadata

```text
Author    : j.malik
Creator   : Mediroza CMS 1.4.2
Producer  : Mediroza Lab Reporting Module
Subject   : Full Blood Count
Keywords  : pathology, patient report
```

---

# 6. Critical Metadata Discovery — Legacy Database Backup

## 6.1 Unusual Metadata Comment

During inspection of the third PDF, the following metadata field was discovered:

```text
Author   : j.malik

Comments : DB backup moved to /old before site migration, do not delete
```

This was an important discovery because it suggested that a database backup might have been moved into a legacy directory.

Unlike the other reports, this document contained an internal operational comment.

## 6.2 Correlation With robots.txt

Previously collected robots.txt information contained:

```text
User-agent: *
Disallow: /patient/
Disallow: /staff/
Disallow: /old/
```

The `/old/` directory appeared in both:

1. The third PDF's metadata.
2. The website's robots.txt file.

This provided two independent indicators pointing toward the same directory.

## 6.3 Directory Response Verification

The directory URL was checked using curl.

Command:

```bash
curl -s -o /dev/null -w \
"HTTP Status: %{http_code}\nContent-Type: %{content_type}\n" \
https://medirozahospital.com/old/
```

Observed output:

```text
HTTP Status: 200
Content-Type: text/html; charset=UTF-8
```

A HEAD request was also performed:

```bash
curl -s -I https://medirozahospital.com/old/
```

Observed response:

```text
HTTP/2 200
content-type: text/html; charset=UTF-8
server: LiteSpeed
```

The response size was also measured:

```text
Downloaded bytes: 1610
HTTP: 200
```

## 6.4 Interpretation

The HTTP response confirmed that the `/old/` URL was reachable.

However, HTTP 200 does not establish that the database backup exists or is accessible.

The metadata comment therefore remains an important lead rather than proof of database exposure.

## 6.5 Potential Impact

If sensitive database backups are stored inside a publicly accessible web directory, an attacker may obtain:

- User account information.
- Application database records.
- Patient information.
- Internal application configuration.
- Other confidential organizational information.

## 6.6 Remediation

- Store database backups outside the public web root.
- Remove obsolete backup files.
- Restrict access to legacy directories.
- Review old deployment and migration artifacts.
- Sanitize PDF metadata before distribution.
- Implement appropriate server-side access controls.

---

# 7. Additional Security Observations

## 7.1 robots.txt Information Disclosure

The website disclosed patient, staff, and legacy paths in robots.txt.

robots.txt is not an authentication or authorization mechanism.

Sensitive resources must be protected by server-side controls.

## 7.2 PHP Error Disclosure

Detailed MySQL warnings were returned to the browser.

This can reveal backend implementation details.

## 7.3 Session Cookie Configuration

The inspected patient login response included a Secure session cookie.

HttpOnly and SameSite were not visible in the observed cookie response.

These settings should be reviewed and verified across the application.

## 7.4 Security Headers

Common security headers such as CSP and X-Frame-Options were not visible in the inspected response.

Their absence should be validated across relevant endpoints before finalizing a site-wide finding.

---

# 8. Risk Assessment

| Finding | Severity | Validation |
|---|---|---|
| Suspected SQL Injection / Authentication Bypass | High (Provisional) | Tester-reported success |
| Database Error Disclosure | Medium | Observed |
| PDF Metadata Disclosure | Low–Medium | Confirmed |
| Potential Legacy Backup Exposure | Medium | Unconfirmed |
| robots.txt Information Disclosure | Informational | Confirmed |
| Security Header Configuration | Low–Medium | Requires validation |

---

# 9. Evidence Collection

The following evidence was collected:

## Evidence Collection

### 1. Hash of Patient 3
![Hash of Patient 3](<../screenshots/M1/hash of Patient 3.png>)

### 2. Hash of Patient Report 2
![Hash of Patient Report 2](<../screenshots/M1/hash of Patient report 2.png>)

### 3. M1 Found Password
![M1 Found Password](<../screenshots/M1/m1-found password.png>)

### 4. M2 Patient Report 1 Hash
![M2 Patient Report 1 Hash](<../screenshots/M1/m2 -01 -Patient report 1 hash.png>)

### 5. Metadata
![Metadata](<../screenshots/M1/metadata.png>)

### 6. Metadata 0.5
![Metadata 0.5](<../screenshots/M1/metadata0.5.png>)

### 7. Password Not Found
![Password Not Found](<../screenshots/M1/password not found.png>)

### 8. Password of Patient Report 2
![Password of Patient Report 2](<../screenshots/M1/password of Patient report 2.png>)

### 9. Patient Report 1 Password
![Patient Report 1 Password](<../screenshots/M1/Patient report 1 password.png>)

### 10. Patient Report 3 Password
![Patient Report 3 Password](<../screenshots/M1/Patient report 3 password.png>)

### 11. Report of Patient 1
![Report of Patient 1](<../screenshots/M1/report of Patient 1.png>)

### 12. Report of Patient 2
![Report of Patient 2](<../screenshots/M1/report of Patient 2.png>)

### 13. Report of Patient 3
![Report of Patient 3](<../screenshots/M1/report of Patient 3.png>)

### 14. Unlocked Metadata 2
![Unlocked Metadata 2](<../screenshots/M1/unlocked metadata 2.png>)

### 15. Unlocked Metadata 3
![Unlocked Metadata 3](<../screenshots/M1/unlocked metadata 3.png>)

### 16. Unlocked Metadata
![Unlocked Metadata](<../screenshots/M1/unlocked metadata.png>)

### 17. Response Verification
![Response Verification](<../screenshots/M1/Response Verification.png>)

---

# 10. M3 — Employee Salary and Shareholder Investigation

The internship exercise also required investigation of employee salary and shareholder information.

The third PDF metadata provided a potential lead toward a legacy database backup.

However, the database backup was not retrieved or verified.

Therefore:

- Employee salary exposure: Not verified.
- Shareholder information exposure: Not verified.
- Database backup exposure: Not verified.

No unverified sensitive information is presented as a confirmed finding.

---

# 11. Overall Conclusion

The Week 4 assessment demonstrated how multiple security weaknesses and information sources can be correlated during a black-box penetration test.

The authentication investigation identified a potential SQL injection vulnerability and verbose database error disclosure.

The PDF investigation demonstrated how document metadata can contain information that is not immediately visible when reading a document.

The third PDF revealed an internal comment referring to a possible database backup location under `/old/`.

Subsequent HTTP inspection confirmed that the directory URL returned HTTP 200, although the existence of an accessible backup was not established.

The assessment highlights the importance of:

- Secure database query handling.
- Strong authentication and authorization.
- Safe document generation.
- Metadata sanitization.
- Secure backup storage.
- Proper server configuration.
- Careful handling of sensitive patient information.

---

# 12. Final Assessment Status

| Milestone | Status |
|---|---|
| M1 — Initial Access | Reported completed |
| M2 — Data Extraction and PDF Decryption | Reported completed |
| M3 — Metadata and Legacy Directory Investigation | Partially completed |
| M3 — Salary and Shareholder Verification | Not verified |
| M4 — Final Reporting | Documentation prepared |

---

**Project:** NetworkWalks Internship — Week 4  
**Target:** Mediroza General Hospital  
**Environment:** Kali Linux  
**Report Format:** Markdown
