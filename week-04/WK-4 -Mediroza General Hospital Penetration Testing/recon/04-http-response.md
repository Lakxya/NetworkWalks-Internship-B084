
# HTTP Response Inspection – Mediroza Hospital

## Target
https://medirozahospital.com

## Tool
curl 8.17.0

## Command
curl -I https://medirozahospital.com

## Observed Results

- HTTP Protocol: HTTP/2
- Status Code: 200
- Content-Type: text/html
- Web Server: LiteSpeed
- Content-Length: 5445 bytes
- Last-Modified: 04 September 2026
- Accept-Ranges: bytes
- Additional Header: X-Turbo-Charged-By: LiteSpeed

## Security Observations

The following security headers were not present
in the captured response:

- Strict-Transport-Security
- Content-Security-Policy
- X-Frame-Options
- X-Content-Type-Options
- Referrer-Policy
- Permissions-Policy

Further validation is required before classifying
any missing header as a vulnerability.

## Conclusion

The target returned HTTP/2 200 OK.
LiteSpeed was identified through the Server header.

No confirmed vulnerability established from this
HTTP response alone.

## Evidence
- M1-07-HTTP-Response.png
