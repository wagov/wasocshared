# Critical Authentication Bypass Vulnerability in Keycloak - 20261222002

## Overview

The WASOC has been made aware of a critical authentication bypass vulnerability in Keycloak.

The vulnerability affects deployments configured with external identity brokering. A remote attacker with a valid brokered account could exploit the flaw to bypass authentication and impersonate arbitrary local users, including realm administrators, without requiring the victim's password or multi-factor authentication (MFA).

Successful exploitation could result in unauthorised access to sensitive information, account takeover and compromise of connected applications.

Public proof-of-concept (PoC) exploit code is available, increasing the potential risk of exploitation.

## What is vulnerable?

| Product(s) Affected | Version(s) | CVE                                                                                                                                      | CVSS         | Severity                                                       |
| ------------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------------ | -------------------------------------------------------------- |
| Keycloak (upstream)<br>Red Hat build of Keycloak <br>Red Hat Single Sign-On     | < 26.8.3<br>< 26.6.10<br> < 7.6.14   | [CVE-2026-127227](https://nvd.nist.gov/vuln/detail/CVE-2026-127227)                                                                        | 9.6          | **Critical**                                   |


## What has been observed?

The WASOC has not received any reports of exploitation of this vulnerability on Western Australian Government networks at the time of writing.

## Recommendation

The WASOC recommends administrators apply the solutions as per vendor instructions to all affected devices within expected timeframes (refer [Patch Management](../guidelines/patch-management.md)):

- Red Hat: <https://access.redhat.com/security/cve/cve-2026-127227>

## Additional References

- Censys: <https://censys.com/advisory/cve-2026-127227>
