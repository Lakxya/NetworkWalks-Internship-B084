# Patient Login Page - Remaining HTML Analysis

## Objective
Inspect the remaining HTML source of the patient login page.

## Command
curl -s https://medirozahospital.com/patient/login.php | tail -n 30

## Observations

1. Authentication container:
   auth-wrap

2. Login form container:
   auth-card

3. Form submission:
   POST to login.php

4. Authentication fields:
   username and password

5. Submit button:
   Sign in

6. JavaScript functionality:
   Show password checkbox toggles password
   input between password and text types.

7. Footer:
   Copyright 2026 Mediroza General Hospital.
   Powered by Mediroza CMS.

## Security Analysis

The remaining HTML confirms the login interface
and its client-side password visibility feature.

No vulnerability was established through this inspection.

## Conclusion

The publicly accessible patient login page HTML
was inspected successfully.