# Robots.txt Response Inspection

## Objective
Check whether the website exposes a public robots.txt file.

## Target
https://medirozahospital.com/robots.txt

## Command
curl -sSI https://medirozahospital.com/robots.txt

## Observed Results

- HTTP Status: 200 OK
- Protocol: HTTP/2
- Content-Type: text/plain
- Content-Length: 132 bytes
- Server: LiteSpeed

## Analysis

The robots.txt resource is publicly accessible.
The response confirms that the server provides
a plain-text file of 132 bytes.

The file contents have not yet been inspected.

## Conclusion
The robots.txt endpoint was successfully identified.
No vulnerability was established.