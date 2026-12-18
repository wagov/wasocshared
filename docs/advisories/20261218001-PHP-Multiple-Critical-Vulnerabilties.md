# PHP Multiple Critical Vulnerabilities - 20261218001

## Overview

The WASOC has observed newly published updates from PHP Foundation addressing one or more critical vulnerabilities affecting their products. Successful exploitation could allow an unauthenticated, remote attacker to inject code and execute with no authentication required.

An attacker could exploit these vulnerabilities to perform remote code execution and/or denial of service.

## What is vulnerable?

| Product(s) Affected | Version(s) | CVE | CVSS | Severity |
| ------------------- | ---------- | --- | ---- | -------- |
| PHP | > 8.2.37 <br> > 8.3.38 <br> > 8.4.29 <br> > 8.5.14 <br> > 8.6.1 | - [CVE-2026-151070](https://nvd.nist.gov/vuln/detail/cve-2026-151070) <br> - [CVE-2026-150630](https://nvd.nist.gov/vuln/detail/cve-2026-150630) <br> - [CVE-2026-151113](https://nvd.nist.gov/vuln/detail/cve-2026-151113) <br> - [CVE-2026-150691](https://nvd.nist.gov/vuln/detail/cve-2026-150691) <br> - [CVE-2026-128988](https://nvd.nist.gov/vuln/detail/cve-2026-128988)|  9.3 <br> 9.2 <br> 9.2 <br> 9.2 <br> 9.2 | Critical <br> Critical <br> Critical <br> Critical <br> Critical |

## What has been observed?

CISA has added one or more of the mentioned items to their [Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog).
The WASOC has not received any reports of exploitation of this vulnerability on Western Australian Government networks at the time of writing.

## Recommendation

The WASOC recommends administrators apply the solutions as per vendor instructions to all affected devices within expected timeframes (refer [Patch Management](../guidelines/patch-management.md)):

- PHP Advisory: <https://github.com/php/php-src/security/advisories/GHSA-2pc2-jj6q-5rph>
- PHP Advisory: <https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r>
- PHP Advisory: <https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q>
- PHP Advisory: <https://github.com/php/php-src/security/advisories/GHSA-72xx-jh52-448m>
- PHP Advisory: <https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp>
