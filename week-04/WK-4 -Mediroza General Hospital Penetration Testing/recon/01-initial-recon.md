
# Mediroza General Hospital – Initial Reconnaissance

## 1. Project Information
- Project: NetworkWalks Week 4
- Client: Mediroza General Hospital
- Assessment: Black-box penetration testing
- Target: medirozahospital.com
- Milestone: M1 – Initial Access

## 2. Environment
- Operating System: Kali Linux
- User: kali
- Network Interface: eth0
- Private IP: 10.0.0.2/24

## 3. Tools Verified
- Nmap
- curl
- dig
- WhatWeb
- Gobuster

## 4. DNS Enumeration

### A Record
- Domain: medirozahospital.com
- IPv4: 199.188.201.16
- Status: NOERROR

### NS Records
- dns1.namecheaphosting.com
- dns2.namecheaphosting.com

### MX Records
- Priority 5: mx1-hosting.jellyfish.systems
- Priority 10: mx2-hosting.jellyfish.systems
- Priority 20: mx3-hosting.jellyfish.systems

### TXT Record
SPF:
v=spf1 +a +mx +ip4:199.188.201.7 +ip4:199.188.201.38 include:spf.web-hosting.com ~all

## 5. Observations
1. Domain successfully resolves to an IPv4 address.
2. Two nameservers were returned.
3. Three mail exchanger records were identified.
4. SPF policy is configured.
5. No vulnerability confirmed through DNS enumeration.

## 6. Conclusion
Initial DNS reconnaissance completed successfully.
Further assessment is required to establish whether
any security weaknesses exist.

## 7. Evidence
- M![DNS A Record](/week-04/WK-4%20-Mediroza%20General%20Hospital%20Penetration%20Testing/screenshots/M1/M1-01-DNS-A.png)

- ![DNS NS Record](/week-04/WK-4%20-Mediroza%20General%20Hospital%20Penetration%20Testing/screenshots/M1/M1-02-DNS-NS.png)

- ![DNS MX Record](/week-04/WK-4%20-Mediroza%20General%20Hospital%20Penetration%20Testing/screenshots/M1/M1-03-DNS-MX.png)

- ![DNS TXT Record](/week-04/WK-4%20-Mediroza%20General%20Hospital%20Penetration%20Testing/screenshots/M1/M1-04-DNS-TXT.png)

