# Attack Lab Plan

**Status as of December 17, 2026: dedicated Attack Lab build and formal scenario execution remain planned.** The unused Attack Lab SSID was removed on September 26; VLAN 90 remains reserved for isolated temporary test systems. Selected live SOC detection pilots are already documented separately.

## Purpose

The proposed Attack Lab VLAN provides a controlled place to test systems you own or are authorized to test. Its temporary test VMs are not part of the four persistent NucBox service VMs; their host and capacity must be decided before deployment.

## Placement

| System | VLAN | Purpose |
|---|---|---|
| Kali Linux VM | VLAN 90 | Nmap, web checks, authentication test simulations |
| Ubuntu test target | VLAN 90 by default | Disposable target for SSH and logging tests; any cross-zone exception requires explicit approval and cleanup |
| OWASP Juice Shop/DVWA | VLAN 90 or isolated Docker network | Web app testing practice |
| Metasploitable-style target | VLAN 90 only | Vulnerable host practice, isolated |

## Rules

- Do not attack systems you do not own.
- Do not run broad public-internet scans or test ISP infrastructure, shared Cloudflare addresses, employer systems, or any unauthorized third-party networks.
- Treat a narrowly scoped external assessment of the operator's own WAN separately from isolated Attack Lab exercises. Follow the [external validation plan](../06_Hardening_Backup_and_Operations/02_WAN_Attack_Surface_Validation_2026-12-17.md); no results are implied.
- Only test against your own lab devices.
- Keep intentionally vulnerable systems isolated.
- Enable firewall rules only when a test requires them, then disable them afterward.

## Recorded detection pilots

| Pilot | Recorded result | Scope |
|---|---|---|
| OPNsense firewall syslog | Approved dashboard HTTPS connection recorded by rule 100100 | Specific approved connection, not blanket ruleset validation |
| Public Projects Linux authentication | Test sudo event recorded by rule 5402 | Specific guest authentication test |
| Portfolio and KEV NGINX access/error events | Wazuh access rule 31101 and error pilots 100101/100102 observed | Specific test responses and markers |
| KEV refresh success | Manual and December 16 scheduled success alerts (100103) | Refresh success only |
| KEV tunnel registration | Rule 100104 observed; public HTTPS checked afterward | Connector registration only |
| OPNsense IoT IDS | Pilot rule 100105 observed, including routed HTTPS test | Alert-only on VLAN 50; not IPS or comprehensive IDS coverage |

See the [SOC monitoring record](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md) for configuration and evidence basis. These live pilots are not evidence that the dedicated Attack Lab or all exercises below have been completed.

## Planned Detection Scenarios

| Scenario | Tool/Test | Expected Evidence |
|---|---|---|
| Failed SSH login attempts | Controlled manual failures against a disposable SSH target | Wazuh auth alerts |
| Port scan | Nmap from Kali to test server | OPNsense logs, Wazuh/IDS event if enabled |
| Blocked IoT-to-Trusted traffic | Attempt connection from IoT VLAN to Trusted device | OPNsense deny logs |
| Nextcloud failed login | Approved, limited attempts using test credentials; prefer isolated replica | Nextcloud logs and Wazuh event if onboarded |
| Jellyfin failed login | Approved limited local test after service restart and onboarding | Jellyfin logs and Wazuh event if onboarded |
| NGINX suspicious request | Benign, approved test requests against an owned origin | NGINX logs and Wazuh event; access/error pilots verified separately |
| File modification | Change monitored config file | Wazuh FIM alert |
| Docker event | Restart container | Docker event/log in Wazuh |
| New Linux user | Create test account on Ubuntu target | Auth/system log alert |
| EICAR test file | Safe test file where AV/FIM applies | Security alert/evidence |

## Test Report Format

Each detection scenario should include:

1. Objective.
2. Target system.
3. Source system.
4. Commands or steps used.
5. Expected result.
6. Actual result.
7. Screenshot of alert/log.
8. Analyst notes.
9. Recommended response.
10. Cleanup steps.
