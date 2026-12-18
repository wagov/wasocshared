# Cisco Authentication Bypass Vulnerabilities - 20261217004

## Overview

The WASOC has observed newly published updates from Cisco addressing one or more critical vulnerabilities affecting their products. Successful exploitation could allow an unauthenticated, remote attacker to obtain a remote VPN SSL connection with no authentication required. 

This vulnerability is due to a logic error during user authentication. An attacker could exploit this vulnerability by authenticating with a password that could be rejected and leave a stale remote access VPN authentication handle. A successful exploit could allow the attacker to reuse the remote access VPN authentication handle and connect with no authentication.

## What is vulnerable?

| Product(s) Affected | Version(s) | CVE | CVSS | Severity |
| ------------------- | ---------- | --- | ---- | -------- |
| - Cisco Secure Firewall Adaptive Security Appliance (ASA) <br> - Cisco Secure Firewall Threat Defense (FTD) | - [Vendor listed products and versions](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-vpn-rce-r4rHZ4QV) <br> - [Vendor listed products and versions](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-authbypass-h79qD82x) | - [CVE-2026-131524](https://nvd.nist.gov/vuln/detail/cve-2026-131524) <br> - [CVE-2026-131525](https://nvd.nist.gov/vuln/detail/cve-2026-131525) <br> - [CVE-2026-131526](https://nvd.nist.gov/vuln/detail/cve-2026-131526) <br> - [CVE-2026-131527](https://nvd.nist.gov/vuln/detail/cve-2026-131527) | - 10 <br> - 7.4 <br> - 6.8 <br> - 6.8 | - Critical <br> - High <br> - Medium <br> - Medium |

## What has been observed?

CISA has added one or more of the mentioned items to their [Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog).
The WASOC has not received any reports of exploitation of this vulnerability on Western Australian Government networks at the time of writing.

## Recommendation

The WASOC recommends administrators apply the solutions as per vendor instructions to all affected devices within expected timeframes (refer [Patch Management](../guidelines/patch-management.md)):

- Cisco Advisory: <https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-vpn-rce-r4rHZ4QV>
- Cisco Advisory: <https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-asaftd-authbypass-h79qD82x>
