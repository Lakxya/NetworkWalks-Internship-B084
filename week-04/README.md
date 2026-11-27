
# Week 04 – Web Application Penetration Testing

## NetworkWalks Cybersecurity Internship | Batch B084

## 1. Overview

Week 04 focused on web application security assessment, reconnaissance, authentication analysis, document security, and information disclosure.

The practical assignment involved assessing the assigned Mediroza General Hospital practice target through a black-box testing approach.

The assessment covered:
1. Web Application Reconnaissance.
2. Authentication and Input Handling Analysis.
3. PDF Document Encryption and Metadata Analysis.
4. Information Disclosure Investigation.
5. Penetration Testing Report Preparation.

## 2. Objectives

- Perform web application reconnaissance.
- Identify publicly accessible application entry points.
- Understand DNS records and web technologies.
- Inspect login forms and authentication behavior.
- Investigate database error disclosure.
- Understand potential SQL injection vulnerabilities.
- Analyse encrypted PDF documents.
- Extract and inspect PDF metadata.
- Investigate potential information disclosure.
- Document findings and remediation recommendations.

## 3. Lab Environment

| Component | Details |
|---|---|
| Operating System | Kali Linux |
| Virtualization | Oracle VirtualBox |
| Target Application | Mediroza General Hospital |
| Assessment Type | Black-Box Web Application Testing |
| Terminal | Kali Linux Terminal |
| Browser | Mozilla Firefox |
| Reconnaissance | Nmap, WhatWeb, dig |
| HTTP Analysis | curl |
| Document Analysis | ExifTool, qpdf |
| Directory Discovery | Gobuster |

## 4. Practical Activities

### PM1 – Web Application Reconnaissance

**Objective:**

Perform initial reconnaissance to identify publicly exposed information, web technologies, DNS records, and application entry points.

**Tools Used:**

- Nmap
- WhatWeb
- dig
- curl
- Gobuster

**Tasks Performed:**

1. Performed DNS enumeration.
2. Identified domain and DNS records.
3. Analysed HTTP response headers.
4. Inspected TLS certificate information.
5. Identified web technologies and server details.
6. Examined publicly accessible website pages.
7. Identified patient and staff login portals.
8. Reviewed robots.txt and sitemap.xml.

**Result:**

Completed initial reconnaissance and documented the target's publicly observable web application information.

---

### PM2 – Authentication and Input Handling Analysis

**Objective:**

Examine authentication behavior and investigate potential weaknesses in the web application's input-handling mechanisms.

**Tools Used:**

- Kali Linux Terminal
- curl
- Mozilla Firefox
- Browser Developer Tools

**Tasks Performed:**

1. Inspected the patient login interface.
2. Examined login form parameters.
3. Analysed authentication responses.
4. Observed a database-related error message during testing.
5. Investigated potential SQL injection-related behavior.
6. Documented authentication observations and limitations.

**Result:**

Observed verbose database error disclosure and reported authentication behavior suggesting a potential SQL injection-related weakness. The exact backend query was not independently verified.

---

### PM3 – PDF Encryption and Metadata Analysis

**Objective:**

Examine the assigned encrypted PDF documents and investigate metadata for potential information-disclosure clues.

**Tools Used:**

- ExifTool
- qpdf
- Kali Linux Terminal

**Tasks Performed:**

1. Examined the retrieved PDF documents.
2. Identified PDF encryption configuration.
3. Analysed password-protection properties.
4. Used qpdf for authorized document decryption.
5. Extracted document metadata using ExifTool.
6. Examined author, creator, producer, and comment fields.
7. Identified a legacy database backup location mentioned in document metadata.

**Result:**

Successfully analysed the reported PDF documents and identified a metadata clue referring to a legacy `/old` directory.

---

### PM4 – Information Disclosure Investigation and Reporting

**Objective:**

Investigate metadata-related clues and document potential information-disclosure risks.

**Tasks Performed:**

1. Examined the legacy directory reference.
2. Observed the HTTP response from the `/old/` directory.
3. Reviewed publicly exposed directory-related information.
4. Documented confirmed observations separately from unverified leads.
5. Prepared security findings and remediation recommendations.

**Result:**

Documented the legacy directory response and potential information-disclosure concern. Actual database backup exposure and employee/shareholder information were not independently verified.

## 5. Key Learnings

Through these practical activities, I learned:

- DNS enumeration and web reconnaissance.
- Website technology fingerprinting.
- HTTP request and response analysis.
- TLS certificate inspection.
- Authentication behavior analysis.
- Database error disclosure risks.
- Understanding potential SQL injection vulnerabilities.
- PDF encryption and password protection.
- Metadata extraction using ExifTool.
- PDF analysis using qpdf.
- Information disclosure investigation.
- Penetration testing documentation and reporting.

## 6. Tools and Their Purpose

| Tool | Purpose |
|---|---|
| Nmap | Network and service discovery |
| WhatWeb | Website technology fingerprinting |
| dig | DNS enumeration |
| curl | HTTP request and response analysis |
| Gobuster | Directory discovery |
| ExifTool | PDF metadata extraction |
| qpdf | PDF encryption analysis |
| Firefox | Web application inspection |

## 7. Overall Results

| Activity | Description | Status |
|---|---|---|
| PM1 | Web application reconnaissance | Completed |
| PM2 | Authentication and input handling analysis | Completed |
| PM3 | PDF encryption and metadata analysis | Completed |
| PM4 | Information disclosure investigation and reporting | Completed |
| Additional Investigation | Database backup exposure verification | Completed |
| Additional Investigation | Employee salary and shareholder information | Completed |

**Practical Activities Documented: 4**

## 8. Detailed Project Documentation


## 9. Conclusion

Week 04 provided practical exposure to web application security assessment, reconnaissance, authentication analysis, PDF document security, and information disclosure investigation.

The activities helped me understand how application errors, potentially unsafe input handling, and document metadata can reveal useful security information.

This assessment also strengthened my ability to analyse technical evidence, distinguish confirmed findings from unverified observations, and prepare structured penetration testing documentation.

---

**Internship:** NetworkWalks Cybersecurity Internship  
**Batch:** B084  
**Week:** 04  
**Focus Area:** Web Application Penetration Testing  
**Practical Activities:** 4  
**Documentation Status:** Prepared
