# Attack Lab Plan

**Status as of December 30, 2026:** Dedicated Attack Lab build and formal scenario execution remain planned. An isolated test zone is reserved for controlled temporary systems; the temporary wireless test network was removed during earlier cleanup. The documented production detection pilots are separate from the dedicated Attack Lab.

## Purpose

Use a segregated test environment for systems owned by the operator or explicitly authorized for testing. Its temporary systems are not part of the four persistent service VMs; hosting and capacity must be decided before deployment.

## Placement

| System | Security boundary | Purpose |
|---|---|---|
| Kali Linux VM | Isolated test zone | Controlled scanning, web checks and authentication simulations |
| Ubuntu test guest | Isolated test zone by default | Disposable target for controlled SSH/logging tests |
| OWASP Juice Shop/DVWA | Isolated test segment or container network | Web application testing practice |
| Vulnerable host | Isolated test segment only | Vulnerable-host practice with no unauthorized exposure |

## Rules

- Test only owned or explicitly authorized systems.
- Do not run broad public-internet scans or target ISP infrastructure, shared Cloudflare addresses, employer systems or any unauthorized third-party network.
- Keep scoped WAN assessments separate from isolated Attack Lab exercises. The [December 17 WAN baseline](../06_Hardening_Backup_and_Operations/02_WAN_Attack_Surface_Validation_2026-12-17.md) records the authorized external IPv4 test.
- Keep intentionally vulnerable systems isolated.
- Approve any cross-zone test exception explicitly, limit scope and duration, and remove it after the test.
- Redact production identifiers, addresses, credentials, raw telemetry and exact matching details before publication.

## Recorded detection pilots

| Pilot | Recorded result | Scope |
|---|---|---|
| OPNsense firewall syslog | Approved dashboard HTTPS event observed | Specific connection, not full policy validation |
| Public projects Linux authentication | Test sudo event observed | Specific guest authentication test |
| Public NGINX access/errors | Standard rules and service-specific custom pilots observed | Specific test responses, not full web anomaly coverage |
| KEV refresh success | Manual and December 16 scheduled alerts | Success path only |
| KEV tunnel registration | Expected alert; public access checked afterward | Registration event only |
| OPNsense IoT IDS | Pilot and historical expansion matches observed; scoped synthetic positive and five negative controls completed | Alert-only monitored zone, not IPS or comprehensive coverage |

See the [SOC monitoring record](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md) and [rule validation record](../04_SOC_and_Monitoring/02_Suricata_Rule_Validation_2026-12-18.md). Genuine threat-feed correlation and the dedicated lab exercise set remain open.

## Planned detection scenarios

| Scenario | Controlled test | Expected evidence |
|---|---|---|
| Failed SSH login | Limited manual failures against disposable target | Auth detection |
| Port scan | Scoped scan against authorized test guest | Firewall logs; IDS event if enabled |
| Blocked inter-zone traffic | Controlled attempt to a designated test endpoint | Deny log and matching SIEM event when available |
| Nextcloud/Jellyfin failed login | Approved limited attempts with test credentials; use an isolated replica where practical | Application log and SIEM event if onboarded |
| NGINX suspicious request | Benign approved test request to owned origin | NGINX event; expected detection if covered |
| File modification | Authorized change to monitored test configuration | FIM alert |
| Docker event | Restart a disposable test container | Lifecycle log/event |
| New Linux user | Create a temporary account on test guest | Auth/system log event |
| EICAR test file | Use a safe test file where AV/FIM applies | Security alert/evidence |

## Test report format

1. Objective and authorization.
2. Source and target logical roles.
3. Commands or steps used on approved isolated systems.
4. Preconditions and expected result.
5. Actual result and correlated evidence.
6. Analyst notes and recommended response.
7. Cleanup steps and confirmation.
8. Separate private raw evidence from sanitized portfolio material.

Use the [detection scenario template](templates/Detection_Scenario_Template.md) and [incident report template](templates/Incident_Report_Template.md) for consistent documentation.
