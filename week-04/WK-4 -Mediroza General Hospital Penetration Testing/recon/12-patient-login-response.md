# Patient Login Endpoint Inspection

## Objective
To inspect the HTTP response and session-cookie
behaviour of the publicly linked patient login page.

## Target
https://medirozahospital.com/patient/login.php

## Command Used
curl -sSI https://medirozahospital.com/patient/login.php

## Observed Results

- HTTP Status: 200 OK
- Server: LiteSpeed
- PHP Version Disclosure: PHP/8.2.36
- Content-Type: text/html; charset=UTF-8
- Session Cookie: PHPSESSID
- Cookie Path: /
- Secure Attribute: Present
- HttpOnly Attribute: Not observed
- SameSite Attribute: Not observed

## Cache-Control Headers

- Cache-Control: no-store, no-cache, must-revalidate
- Pragma: no-cache

## Security Analysis

The endpoint creates a PHP session cookie.

The Secure attribute is present. HttpOnly and
SameSite were not observed in this response.

These attributes should be reviewed as part of
a complete session-security assessment.

The session identifier is excluded from this report.

## Conclusion

The patient login endpoint is publicly accessible
and establishes a PHP session.

Further assessment is required before classifying
any session-management weakness as a vulnerability.