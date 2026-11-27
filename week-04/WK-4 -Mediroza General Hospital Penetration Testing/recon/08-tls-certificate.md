# TLS Certificate Inspection

## Objective
To inspect the TLS certificate presented by the target domain.

## Target
https://medirozahospital.com

## Command Used
echo | openssl s_client -connect medirozahospital.com:443 -servername medirozahospital.com 2>/dev/null | openssl x509 -noout -subject -issuer -dates

## Observed Results

- Subject: CN=medirozahospital.com
- Issuer: SSL.com TLS Issuing RSA CA R1
- Valid From: 14 August 2026
- Valid Until: 28 February 2027

## Analysis

The target presented a TLS certificate identifying
medirozahospital.com.

The certificate was within its stated validity period
at the time of inspection.

## Security Observation

No certificate expiry issue was observed during this check.
This inspection does not assess all TLS protocol versions,
cipher suites, or certificate-chain validation details.

## Conclusion

The TLS certificate information was successfully retrieved.
No certificate validity issue was identified in this check.