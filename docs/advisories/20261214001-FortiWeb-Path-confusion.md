# Fortinet Critical Path Traversal Vulnerability - 20261214001

## Overview

The WASOC has been made aware of a critical path traversal vulnerability in mulitple Fortinet FortiWeb versions which may allow a remote unauthenticated attacker to access a restricted directory, bypass authentication and execute any requests as an administrator.


## What is vulnerable?

| Product(s) Affected | Version(s) | CVE                                                                                                                                      | CVSS         | Severity                                       |
| ------------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------------ | ---------------------------------------------- |
| Fortinet FortiWeb   | 8.0.2 through 8.0.5    | [CVE-2026-142383](https://nvd.nist.gov/vuln/detail/CVE-2026-142383)                                                          | 9.8          | **Critical**                                   |
| Fortinet FortiWeb   | 7.6.5 through 7.6.9    | [CVE-2026-142383](https://nvd.nist.gov/vuln/detail/CVE-2026-142383)                                                          | 9.8          | **Critical**                                   |
| Fortinet FortiWeb   | 7.4.10 through 7.4.12  | [CVE-2026-142383](https://nvd.nist.gov/vuln/detail/CVE-2026-142383)                                                          | 9.8          | **Critical**                                   |
| Fortinet FortiWeb   | 7.2.12                 | [CVE-2026-142383](https://nvd.nist.gov/vuln/detail/CVE-2026-142383)                                                          | 9.8          | **Critical**                                   |

## What has been observed?

The WASOC has not received any reports of exploitation of this vulnerability on Western Australian Government networks at the time of writing. However, a proof of concept has been released.

## Recommendation

The WASOC recommends administrators apply the solutions as per vendor instructions to all affected devices within expected timeframes (refer [Patch Management](../guidelines/patch-management.md)):

- Fortinet: <https://www.fortiguard.com/psirt/FG-IR-26-280>

## Additional References

- NIST NVD: <https://nvd.nist.gov/vuln/detail/cve-2026-142383>
