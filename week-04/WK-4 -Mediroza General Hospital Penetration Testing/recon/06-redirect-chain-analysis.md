
# HTTP to HTTPS Redirect Chain Analysis

## Target
http://medirozahospital.com

## Tool
curl 8.17.0

## Command
curl -I -L http://medirozahospital.com

## First Response
- Protocol: HTTP/1.1
- Status: 301 Moved Permanently
- Server: LiteSpeed
- Location: https://medirozahospital.com/

## Final Response
- Protocol: HTTP/2
- Status: 200 OK
- Content-Type: text/html
- Server: LiteSpeed
- Content-Length: 5445 bytes

## Observation
The HTTP endpoint redirects to HTTPS.
The HTTPS endpoint successfully returns HTTP/2 200 OK.

## Assessment
Positive HTTP-to-HTTPS redirection behaviour observed.
This does not independently establish HSTS configuration.

## Evidence
- M1-09-HTTP-HTTPS-Full-Redirect.png
