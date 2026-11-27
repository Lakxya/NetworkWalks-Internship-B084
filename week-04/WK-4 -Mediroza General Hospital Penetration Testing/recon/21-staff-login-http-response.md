# Staff Login HTTP Response Analysis

## Target
https://medirozahospital.com/staff/login.php

## Command
curl -sSI https://medirozahospital.com/staff/login.php

## Observations
- HTTP status: 200 OK
- Web server: LiteSpeed
- PHP version disclosed: 8.2.36
- Content-Type: text/html; charset=UTF-8
- No PHPSESSID cookie observed in this response.
- HSTS and CSP were not observed.

## Comparison
The Patient Login response previously returned a PHPSESSID cookie.
The Staff Login response did not return a session cookie in this check.

## Conclusion
The response exposes server technology information.
Further session-security validation requires an authorized test account.