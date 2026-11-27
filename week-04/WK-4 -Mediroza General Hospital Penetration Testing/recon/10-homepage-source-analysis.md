# Homepage Source Code Analysis

## Objective
To inspect publicly accessible homepage HTML and identify
website technologies and linked application entry points.

## Target
https://medirozahospital.com/

## Command Used
curl -s https://medirozahospital.com/ | head -n 40

## Observations

1. Page title:
   Mediroza General Hospital | Compassionate Care, Advanced Medicine

2. CMS Generator:
   Mediroza CMS 1.4.2

3. Author Metadata:
   Mediroza IT Department

4. Publicly Linked Pages:
   - /index.html
   - /about.html
   - /doctors.html
   - /contact.html

5. Login Entry Points:
   - /staff/login.php
   - /patient/login.php

6. Stylesheet:
   /styles.css

## Security Analysis

The homepage publicly references staff and patient
authentication pages.

These URLs are application entry points that may be
included in further authorized security assessment.

Their presence alone does not establish a vulnerability.

No authentication bypass or restricted information
access was attempted.

## Conclusion

Homepage HTML inspection successfully identified
application metadata, website navigation, and
authentication entry points.