# Staff Login Endpoint Inspection

## Objective
To inspect the HTTP response of the publicly linked
staff login endpoint.

## Target
https://medirozahospital.com/staff/login.php

## Command Used
curl -sSI https://medirozahospital.com/staff/login.php

## Observed Results

- HTTP Status: 200 OK
- HTTP Protocol: HTTP/2
- Server: LiteSpeed
- Technology: PHP
- Reported PHP Version: 8.2.36
- Content-Type: text/html; charset=UTF-8

## Security Observations

1. The staff login endpoint is publicly reachable.
2. The response discloses the PHP version through
   the X-Powered-By header.
3. The web server identifies itself as LiteSpeed.

## Security Assessment

Technology disclosure is a potential information
exposure and hardening consideration.

No vulnerability was confirmed by this response alone.

No credentials were submitted and no authentication
bypass was attempted.

## Conclusion

The staff login endpoint responded successfully
and disclosed basic server technology information.