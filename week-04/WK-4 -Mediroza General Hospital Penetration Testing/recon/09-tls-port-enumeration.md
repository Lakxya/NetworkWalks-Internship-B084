# TLS Port Enumeration

## Objective
To inspect the HTTPS service on TCP port 443.

## Target
medirozahospital.com (199.188.201.16)

## Command Used
nmap -sV -p 443 --script ssl-enum-ciphers medirozahospital.com

## Observed Results

- Host status: Up
- Port: 443/tcp
- Port state: Filtered
- Associated service: HTTPS
- Service version: Not identified

## Analysis

Nmap reported TCP port 443 as filtered.
This indicates that the scan could not determine
whether the port was open or closed because
packet filtering prevented a clear response.

Previous HTTPS and OpenSSL checks successfully
communicated with the target.

## Conclusion

The TLS cipher enumeration did not produce
cipher-suite information because Nmap could not
complete its port-level enumeration.

No TLS vulnerability was confirmed by this check.