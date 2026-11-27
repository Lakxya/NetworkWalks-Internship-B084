# Staff vs Patient Login Session Comparison

## Targets
- /staff/login.php
- /patient/login.php

## Common observations
- Both endpoints returned HTTP 200.
- Both disclosed PHP/8.2.36.
- Both are served by LiteSpeed.

## Differences
- Patient login returned a PHPSESSID cookie.
- Staff login did not return a session cookie in the observed response.
- Patient login included Secure on its cookie.
- Patient login included no-store, no-cache and Pragma: no-cache.

## Security Considerations
The difference may indicate different session initialization
behaviour. Further testing with authorized test accounts is needed.

## Conclusion
A difference in session handling was observed. No vulnerability
has been confirmed from these responses alone.
