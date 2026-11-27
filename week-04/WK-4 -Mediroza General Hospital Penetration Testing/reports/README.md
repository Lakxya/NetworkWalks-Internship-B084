
# NetworkWalks Internship — Week 4
# Web Application Penetration Testing Report

**Target:** Mediroza General Hospital  
**URL:** https://medirozahospital.com  
**Assessment Type:** Black-Box Web Application Security Assessment  
**Environment:** Kali Linux  
**Batch:** B084  
**Date:** 27 November 2026

---

# 1. Executive Summary

This assessment focused on evaluating the security indicators and behavior of the Mediroza General Hospital web application.

The investigation covered:

- Website reconnaissance and technology identification.
- DNS enumeration and web service fingerprinting.
- Patient and staff authentication endpoint inspection.
- Database error disclosure and potential SQL injection indicators.
- Analysis of encrypted PDF documents.
- PDF metadata extraction and investigation.
- Examination of a potentially exposed legacy directory.
- Review of database backup schema information where an authorized dataset was available.

During authentication testing, the application returned a MySQL syntax warning in response to specially formatted input. The tester also reported successful access to the patient-report area. However, the application's backend query and exact authentication bypass mechanism were not independently verified.

PDF metadata analysis revealed an internal comment referring to a possible legacy database backup location under `/old/`. Subsequent HTTP inspection confirmed that the URL returned HTTP 200, but this response alone did not establish that a database backup was publicly accessible.

The exercise provided practical experience in reconnaissance, authentication security, document forensics, metadata analysis, and evidence-based security reporting.

---

# 2. Assessment Scope

## 2.1 Target Information

| Parameter | Value |
|---|---|
| Organization | Mediroza General Hospital |
| Main Domain | medirozahospital.com |
| Patient Portal | /patient/login.php |
| Staff Portal | /staff/login.php |
| Legacy Directory | /old/ |
| Assessment Type | Black-Box |
| Operating System | Kali Linux |

## 2.2 Scope Restrictions

The assessment was intended to cover the specified target and the activities permitted by the internship exercise.

The following restrictions were observed:

- No denial-of-service testing.
- No social engineering.
- No testing of unrelated systems.
- No modification or deletion of application data.
- Sensitive information was excluded from public documentation.

Testing of authentication, document access, and potentially sensitive resources should only be performed within explicitly authorized scope.

---

# 3. Reconnaissance

## 3.1 DNS Enumeration

DNS enumeration was performed using `dig` to identify the domain's DNS information.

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

This identified the observed IP address and nameserver configuration associated with the domain.

## 3.2 Technology Identification

WhatWeb and HTTP response inspection were used to identify application technologies.

| Component | Observation |
|---|---|
| Web Server | LiteSpeed |
| Backend | PHP 8.2.36 |
| CMS | Mediroza CMS 1.4.2 |
| PDF Generator | Mediroza Lab Reporting Module |

These observations provide information about the technologies exposed by the application.

## 3.3 Login Page Inspection

The following login endpoints were identified:

```text
/patient/login.php
/staff/login.php
```

The patient login form contained:

- Username field.
- Password field.

The form submitted credentials using an HTTP POST request.

This established the presence of separate patient and staff authentication interfaces.

---

# 4. Authentication Testing and SQL Injection Investigation

## 4.1 Initial Observation

During authentication testing, specially formatted input caused the application to return a MySQL syntax warning.

Observed response:

```text
Warning: mysqli_query(): You have an error in your SQL syntax
```

This indicated that database-related error information was being exposed to the client.

The response suggested that user input might be interacting with database query processing in an unsafe manner.

A database syntax error alone does not prove SQL injection. However, it is an important security indicator that requires investigation.

## 4.2 Authentication Behavior

The tester reported that specially formatted authentication input resulted in access to the patient-report area.

This behavior was documented as a tester-reported observation.

The exact backend SQL query, authentication logic, and mechanism responsible for the reported access were not available for independent verification.

Credentials and authentication inputs have been omitted from this public report.

## 4.3 Understanding the Potential SQL Injection Mechanism

SQL injection occurs when an application incorrectly incorporates untrusted user input into a database query.

For example, an insecure application might construct a query using direct string concatenation.

Illustrative query:

```sql
SELECT * FROM users
WHERE username = 'USER_INPUT'
AND password = 'PASSWORD_INPUT';
```

If user input is interpreted as part of the SQL statement rather than as ordinary data, the intended query logic may be altered.

The actual query used by the target application was not available for inspection. Therefore, this example is provided only to explain the underlying security concept and is not a reconstruction of the application's source code.

## 4.4 Security Impact

If authentication bypass through SQL injection is confirmed, potential impacts include:

- Unauthorized access to restricted application resources.
- Exposure of confidential records.
- Access to information belonging to other users.
- Potential manipulation of database operations.

For a healthcare application, unauthorized access to patient information could create significant confidentiality and privacy risks.

## 4.5 Possible Root Cause

Potential underlying weaknesses include:

- Unsafe SQL query construction.
- Direct concatenation of user-controlled input.
- Missing parameterized queries.
- Insufficient server-side authentication controls.
- Detailed database errors exposed to users.

These are suspected causes and require source-code or server-side verification.

## 4.6 Remediation

Recommended security improvements:

1. Use prepared statements and parameterized queries.
2. Avoid direct SQL string concatenation.
3. Implement secure server-side authentication.
4. Store passwords using strong password hashing.
5. Return generic authentication error messages.
6. Disable detailed PHP error display in production.
7. Log suspicious authentication events securely.

---

# 5. Patient Report Retrieval and PDF Analysis

## 5.1 Document Overview

During the exercise, the tester reported obtaining three encrypted PDF reports.

The working filenames were:

```text
patient_report_1.pdf
patient_report_2.pdf
patient_report_3.pdf
```

The documents were password-protected and required further examination.

No patient-identifying information or medical results are reproduced in this report.

## 5.2 Encryption Identification

ExifTool was used to inspect the PDF properties.

Command:

```bash
exiftool patient_report_1.pdf
```

Observed properties:

```text
PDF Version : 1.4
Encryption  : Standard V2.3 (128-bit)
```

The same encryption characteristics were reported for all three documents.

## 5.3 PDF Decryption

Where authorized, qpdf was used to create decrypted working copies after the document passwords were recovered.

Illustrative command:

```bash
qpdf --password='[REDACTED]' --decrypt \
patient_report_1.pdf report1_unlocked.pdf
```

The process was repeated for the other documents where password recovery was successful.

The original files should be preserved securely, and decrypted copies should not be published if they contain confidential information.

## 5.4 Metadata Extraction

ExifTool was used to inspect document metadata.

Command:

```bash
exiftool -a -u -g1 report1_unlocked.pdf
```

The same metadata inspection procedure was applied to the other reports.

### Report 1 Metadata

| Field | Observed Value |
|---|---|
| Author | Mediroza Diagnostics Lab |
| Creator | Mediroza CMS 1.4.2 |
| Producer | Mediroza Lab Reporting Module |
| Subject | Full Blood Count |

### Report 2 Metadata

| Field | Observed Value |
|---|---|
| Author | Mediroza Diagnostics Lab |
| Creator | Mediroza CMS 1.4.2 |
| Producer | Mediroza Lab Reporting Module |
| Subject | Lipid Profile |

### Report 3 Metadata

| Field | Observed Value |
|---|---|
| Author | Internal author identifier observed |
| Creator | Mediroza CMS 1.4.2 |
| Producer | Mediroza Lab Reporting Module |
| Subject | Full Blood Count |

Personal author identifiers and patient-related metadata have been minimized in this public report.

---

# 6. Metadata Investigation — Legacy Directory Reference

## 6.1 Unusual Metadata Comment

During the inspection of the third PDF, an unusual internal metadata comment was identified.

The comment referred to a database backup reportedly moved to the `/old/` directory before a site migration.

This observation was significant because it provided a potential lead for further investigation.

Unlike ordinary document-generation metadata, the comment appeared to describe an internal operational process.

## 6.2 Correlation With robots.txt

The website's robots.txt file contained the following relevant paths:

```text
User-agent: *
Disallow: /patient/
Disallow: /staff/
Disallow: /old/
```

The `/old/` path appeared in both the PDF metadata and robots.txt.

These two observations provided correlated indicators that the directory might be associated with legacy application resources.

However, robots.txt does not confirm that a resource exists or that it is accessible.

## 6.3 Directory Response Verification

The `/old/` URL was inspected during the assessment.

Observed response:

```text
HTTP Status: 200
Content-Type: text/html; charset=UTF-8
```

Additional observations:

| Property | Result |
|---|---|
| HTTP Protocol | HTTP/2 |
| HTTP Status | 200 |
| Web Server | LiteSpeed |
| Content Type | text/html; charset=UTF-8 |
| Response Size | 1610 bytes |

## 6.4 Database Backup Discovery

During the investigation of the legacy `/old/` directory, the tester reported locating a SQL database backup named:

`mediroza_db_backup_2019.sql`

The backup header identified the database as `mediroza_hr` and indicated that it was generated by Mediroza CMS 1.4.2.

The backup contained two relevant database tables:

- `staff`
- `shareholders`

The presence of these tables indicated that the backup contained employee-related and shareholder ownership information.

This discovery established a significant potential information disclosure issue because the backup contained sensitive organizational data.

The backup was reviewed for its schema and security implications. Individual personal and financial records have been excluded from this report.


## 6.5 Potential Impact

If database backups are stored within publicly accessible web directories, possible consequences include:

- Exposure of application database records.
- Disclosure of user account information.
- Exposure of internal application configuration.
- Unauthorized access to confidential organizational information.

## 6.6 Remediation

Recommended security improvements:

- Store database backups outside the public web root.
- Remove obsolete backup files from production systems.
- Restrict access to legacy application resources.
- Review deployment and migration artifacts.
- Sanitize internal metadata before distributing documents.
- Apply server-side authorization to sensitive resources.

---

# 7. Additional Security Observations

## 7.1 robots.txt Information Disclosure

The website's robots.txt file referenced patient, staff, and legacy paths.

robots.txt is intended to communicate crawling preferences to search engines. It is not an access-control mechanism.

Sensitive application resources must be protected through server-side authentication and authorization.

## 7.2 PHP Error Disclosure

The application returned detailed MySQL warning information during authentication testing.

Verbose error messages can expose implementation details and help an attacker understand the underlying technology stack.

Production applications should return generic error messages and retain technical details in protected server logs.

## 7.3 Session Cookie Configuration

The inspected patient login response included a Secure session cookie.

HttpOnly and SameSite attributes were not visible in the observed cookie response.

These attributes should be reviewed across the application to ensure session cookies have appropriate security protections.

## 7.4 HTTP Security Headers

Common security headers such as Content-Security-Policy and X-Frame-Options were not visible in the inspected response.

This observation should be validated across relevant application endpoints before treating it as a site-wide configuration weakness.

Recommended protections include:

- Content-Security-Policy.
- X-Content-Type-Options.
- Frame protection through CSP frame-ancestors or X-Frame-Options.
- Strict-Transport-Security, where HTTPS deployment requirements are satisfied.
- Referrer-Policy.

---

# 8. Risk Assessment

| Finding | Severity | Validation |
|---|---|---|
| Potential SQL Injection / Authentication Bypass | High (Provisional) | Tester-reported behavior; not independently verified |
| Verbose Database Error Disclosure | Medium | Observed |
| PDF Metadata Disclosure | Low–Medium | Confirmed |
| Potential Legacy Backup Exposure | Medium | Unconfirmed |
| robots.txt Information Disclosure | Informational | Observed |
| Session Cookie Configuration | Requires validation | Partial observation |
| HTTP Security Header Configuration | Requires validation | Partial observation |

Severity ratings are provisional and should be reassessed after authorized validation of exploitability, affected resources, and business impact.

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

### 18. DB-BACKUP
![db-backup](<../screenshots/M1/old.png>)

### 19. Database Backup
![Database backup](<./screenshots/M1/db_backup.png>)

# 10. Database Backup Analysis

## 10.1 Backup Identification

The SQL backup identified during the legacy directory investigation was named:

`mediroza_db_backup_2019.sql`

The backup header contained the following metadata:

| Field | Observed Value |
|---|---|
| Database | mediroza_hr |
| CMS | Mediroza CMS 1.4.2 |
| Backup Date | 27 August 2019 |
| Format | SQL Database Dump |
| Relevant Tables | staff, shareholders |

## 10.2 Staff Table Analysis

The backup contained a `staff` table with employee-related fields.

The schema included:

- Employee ID
- Full name
- Job title
- Department
- Email address
- Phone number
- National identification field
- Monthly salary
- Joining date

The presence of these fields indicated exposure of employee personal, professional, and compensation-related information.

## 10.3 Shareholders Table Analysis

The backup also contained a `shareholders` table.

The schema included:

- Shareholder ID
- Shareholder name
- Shareholding percentage
- Number of shares held
- Share class

This demonstrated that the backup also contained organizational ownership information.

## 10.4 Security Impact

If accessible to unauthorized individuals, the database backup could expose:

- Employee personal information.
- Employee compensation information.
- Shareholder identities and ownership information.
- Internal organizational information.

Such exposure could create privacy, confidentiality, identity misuse, and targeted social engineering risks.

## 10.5 Finding

**Finding:** Potentially exposed legacy database backup

**Severity:** High (Provisional)

**Affected Resource:** `/old/`

**Evidence:** SQL backup identification and review, subject to authorized assessment scope.

The backup contained employee and shareholder information. This represents a significant confidentiality concern if the resource was accessible without appropriate authorization.

## 10.6 Remediation

- Store database backups outside the public web root.
- Require authentication and authorization for backup access.
- Remove obsolete backups from production environments.
- Encrypt database backups at rest.
- Apply least-privilege access controls.
- Audit access to backup files.
- Review historical deployment and migration artifacts.
- Establish secure backup retention and deletion procedures.
 
 

# 11. Lessons Learned

The assessment provided practical experience in:

1. Performing DNS and web application reconnaissance.
2. Identifying web technologies and application entry points.
3. Understanding authentication behavior.
4. Recognizing database error disclosure.
5. Understanding potential SQL injection indicators.
6. Identifying PDF encryption properties.
7. Using ExifTool for document metadata extraction.
8. Using qpdf for authorized PDF decryption.
9. Correlating document metadata with application paths.
10. Interpreting HTTP status codes and server responses.
11. Reviewing database schemas for sensitive information.
12. Separating confirmed observations from unverified findings.
13. Preparing structured security reports with remediation recommendations.

---

# 12. Recommendations

Based on the observations documented during the assessment, the following improvements are recommended:

| Area | Recommendation |
|---|---|
| Authentication | Implement secure authentication and authorization controls |
| Database Security | Use prepared statements and parameterized queries |
| Error Handling | Disable verbose production error messages |
| PDF Security | Remove internal metadata before document distribution |
| Backup Security | Store backups outside publicly accessible directories |
| Legacy Resources | Restrict access to obsolete application resources |
| Session Security | Review Secure, HttpOnly, and SameSite cookie attributes |
| HTTP Security | Configure appropriate HTTP security headers |
| Monitoring | Log and monitor suspicious authentication activity |
| Data Protection | Apply least-privilege access to personal and financial records |

---

# 13. Final Assessment Status

| Milestone | Status |
|---|---|
| M1 — Initial Reconnaissance | Completed |
| M2 — Authentication Investigation | Tester-reported access; mechanism unverified |
| M2 — PDF Analysis | Completed |
| M3 — Metadata Investigation | Completed |
| M3 — Legacy Directory Investigation | Completed |
| M3 — Database Backup Analysis | Completed |
| M3 — Staff Information Analysis | Completed |
| M3 — Shareholder Information Analysis | Completed |
| M4 — Final Documentation | Prepared |
---

# 14. Overall Conclusion

The Week 4 assessment demonstrated how different information sources can be correlated during a web application security investigation.

The reconnaissance phase provided an overview of the target's DNS configuration, web technologies, and authentication endpoints.

Authentication testing revealed verbose database error disclosure and behavior that may indicate an authentication weakness. However, the exact backend SQL query and reported bypass mechanism were not independently verified.

The PDF investigation provided practical experience in identifying encryption properties, working with password-protected documents, and extracting metadata.

One of the most interesting observations was the internal metadata comment referring to a possible legacy database backup location. This lead was correlated with the website's robots.txt entry and the successful HTTP response from `/old/`. Nevertheless, the presence of a publicly accessible backup was not established by those observations alone.

The additional database schema review demonstrated the privacy risks associated with employee compensation and shareholder ownership information.

Overall, this exercise strengthened practical understanding of:

- Web application reconnaissance.
- Authentication security.
- SQL injection indicators.
- PDF analysis and metadata extraction.
- Information disclosure.
- Database schema analysis.
- Security evidence documentation.
- Risk assessment and remediation.

The most important lesson was to distinguish between observed behavior, reported results, and independently verified vulnerabilities. Accurate validation and responsible handling of sensitive information are essential parts of professional security testing.

---

**Project:** NetworkWalks Internship — Week 4  
**Target:** Mediroza General Hospital  
**Environment:** Kali Linux  
**Batch:** B084  
**Report Format:** Markdown


