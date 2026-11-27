
# HTTP to HTTPS Redirect Assessment

## Target
medirozahospital.com

## Tool
curl 8.17.0

## Command
curl -I http://medirozahospital.com

## Observed Results
- HTTP Status: 301 Moved Permanently
- Web Server: LiteSpeed
- Redirect Destination: https://medirozahospital.com/
- Redirect Type: Permanent

## Security Observation
The HTTP endpoint redirects visitors to the HTTPS
endpoint.

This is a positive security configuration observation.
HSTS configuration requires separate verification.

## Conclusion
HTTP-to-HTTPS redirection was observed successfully.

## Evidence
- M1-08-HTTP-Redirect.png
