# Robots.txt Content Analysis

## Objective
Inspect publicly available robots.txt directives.

## Target
https://medirozahospital.com/robots.txt

## Command
curl -s https://medirozahospital.com/robots.txt

## Observed Directives

User-agent: *
Disallow: /patient/
Disallow: /staff/
Disallow: /old/

Sitemap:
https://medirozahospital.com/sitemap.xml

## Analysis

The robots.txt file provides crawling instructions
for all compliant web crawlers.

Three path prefixes are listed:

1. /patient/
2. /staff/
3. /old/

The patient and staff paths correspond to authentication
areas identified during homepage inspection.

The sitemap location is also disclosed.

## Security Observation

Robots.txt does not enforce authentication or
authorization. Disallowed paths should not be
considered protected resources.

The disclosed paths are useful for application
mapping but do not independently establish
a security vulnerability.

## Conclusion

Public robots.txt inspection revealed three
disallowed path prefixes and a sitemap location.