# Patient Login HTML Analysis

## Objective
Inspect the publicly accessible patient login page HTML
to identify its authentication form structure.

## Target
https://medirozahospital.com/patient/login.php

## Command Used
curl -s https://medirozahospital.com/patient/login.php | head -n 50

## Observations

- Page Title: Patient Portal Login
- CMS: Mediroza CMS 1.4.2
- Form Method: POST
- Form Action: login.php
- Username Field: username
- Password Field: password
- Password Input Type: password
- Autocomplete: off
- Show Password: JavaScript checkbox

## Security Analysis

The page exposes a publicly accessible authentication form.

The form submits using POST to login.php.

The HTML does not establish whether authentication,
session management, or server-side validation is secure.

No credentials were submitted.
No authentication bypass was attempted.

## Conclusion

The patient portal authentication form and its
submission endpoint were identified through
public HTML inspection.