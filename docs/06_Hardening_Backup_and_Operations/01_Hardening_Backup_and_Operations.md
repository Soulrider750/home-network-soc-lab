# Hardening, Backup, and Operations Status and Plan

The [December 9 deployment checkpoint](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) records the completed OPNsense exports, checksum-verified pre-migration archives, and the owner-reported Nextcloud restore. The [December 17 current progress checkpoint](../00_Project_Overview/06_Progress_and_Validation_2026-12-17.md) adds the December 11 KEV release and the validated SOC/IDS pilots. The restore scope, automated network backups, and full-host recovery remain open.

## Recorded security and recovery milestones

| Milestone | Evidence and limits |
|---|---|
| September 22–23 cutover | Pre-VLAN OPNsense backup restore tested; separate encrypted copies recorded; Stage 3 configuration exports reported. Later complete restore and full post-cleanup isolation retest are not recorded. |
| Public-projects migration | Prior site files, deployment configuration, Docker images, and data archives passed checksum verification; full-host recovery not demonstrated. |
| Nextcloud December 9 checkpoint | Scope-limited local and VPN HTTPS tests passed; owner reports a restore test and separate off-host copies. Exact application-consistent restore scope remains to be documented. |
| KEV December 11 release | The owner-confirmed [publishing record](https://github.com/Soulrider750/cisa-kev-prioritization-dashboard/blob/main/PUBLISHING_STATUS.md) documents deployment of v0.10.0, checksum verification of the encrypted pre-upgrade backup after read-only remount, and retention of prior images and the deployment lock. This verifies archive integrity, not a full rollback or host restore. |
| KEV December 11 application security audit | The retained application audit reported six medium and four low findings; no high or critical issue was established within its assessed scope. Effective firewall, Proxmox, guest/Docker runtime, Cloudflare settings and deployed image digests were not fully validated. Track findings to documented remediation or acceptance; do not infer that the entire network is secure. |
| SOC monitoring | Wazuh VM, OPNsense filterlog, VM 100 sudo, NGINX access/error pilots, KEV tunnel and refresh success alerts, and alert-only IoT IDS ingestion have recorded live tests. Full onboarding, health/failure alerts, retention and isolated recovery tests remain open. See [SOC monitoring](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md). |

## Infrastructure hardening

| Area | Planned control |
|---|---|
| OPNsense | Restrict GUI to approved management clients; any remote administration needs separate authorization; default-deny inter-VLAN rules; export configuration |
| Omada switch/AP | Management VLAN 10; controlled trunks; disabled/parked unused ports; firmware updates |
| Omada Controller container | Separate NucBox management container on VLAN 10 only; restricted admin UI; any remote administration needs separate approval; versioned configuration exports; no public hostname |
| NucBox hypervisor | Management VLAN 10 only; restricted admin access; updates; VLAN-aware bridge; no inter-VLAN routing |
| Four guest VMs | Minimal guest OS; distinct credentials, disks, Compose projects, patching, and guest firewalls |
| Public-projects VM | No personal-data mounts; protected tunnel credential; NGINX/app logs; no inbound WAN forward |
| Nextcloud VM | MFA, trusted domains/proxies when relevant, private access, application-consistent backup |
| Media/internal-services VM | Private Jellyfin access; approved media mounts; restricted admin interface |
| SOC VM | Restrict deployed Wazuh dashboard and ingestion to approved paths; measure and bound log/index storage; test telemetry loss |

The Omada Controller container's resource allocation and compatibility remain to be validated. Keep VPN, hypervisor, Docker, OPNsense, and Wazuh administration off public hostnames.

## Backup plan

| Asset | Planned recovery copy |
|---|---|
| OPNsense configuration | Export after changes and verify import/recovery path |
| Omada Controller and device configuration | Export controller settings and relevant data off-host after adoption/changes; verify restore and device reconnection |
| Hypervisor configuration and VM definitions | Off-host copy sufficient to rebuild VLAN-aware bridge and guests |
| Public-projects VM | Versioned deployment config, KEV data, portfolio files, tunnel configuration/credential held separately, and tested restore |
| Nextcloud VM | Coordinated app files, user data, configuration, database, and cache rebuild procedure |
| Media/internal-services VM | Jellyfin config/metadata and chosen media scope |
| SOC VM | Wazuh configuration, rules, and retention/rebuild plan; size log backups deliberately |
| Documentation and sanitized evidence | Versioned repository plus separate recovery copy |

Use a separate encrypted USB drive or NAS for off-host copies; confirm capacity against Nextcloud data, media, and Wazuh retention. Maintain an additional offline/off-site copy for critical data. A VM snapshot alone is not an application-consistent or off-host backup. Backup frequency, retention, and acceptable data loss are decisions to confirm after measurement; do not describe backups as automated until implemented.

## Restore and acceptance tests

- Restore one guest from off-host backup onto isolated storage and verify its assigned VLAN.
- Restore the Omada Controller configuration and verify switch/AP adoption and management access without changing client VLAN policy.
- Restore Nextcloud database and data as a matched set.
- Restore Jellyfin configuration and selected media.
- Restore KEV data and private serving, then test its public hostname and refresh schedule before retiring the old deployment.
- Rebuild Wazuh configuration and verify agents/log delivery.
- Confirm that restored VMs cannot reach forbidden VLANs.

## Operational routine

Review firewall denials, tunnel health, public HTTP responses, guest/host updates, Wazuh alerts, backup success, free storage, and restore evidence on a schedule chosen during implementation. Record capacity measurements before deciding whether a second physical host is needed.

## Recent operational observations and next checks

- **December 7 — connectivity troubleshooting.** The owner reported slow SaaS performance on one managed client; contemporaneous personal Wi-Fi download was about 533.5 Mbps and a wired console measured about 659 Mbps. WAN settings were reviewed and trusted-VLAN traffic blocked at the firewall was observed. These observations do not identify the cause of the slowdown or show that the logged blocks were related. No fix was confirmed. Compare DNS, latency, client/VPN behavior, and service-specific timing before making a policy change; redact private system and organization identifiers in any published evidence.
- **December 9 — endpoint isolation review.** The risks of placing externally managed endpoints in Trusted were discussed. Review the endpoint's access needs and consider an isolated internet-access zone with only required exceptions, but no VLAN migration or firewall change was confirmed. Do not test or reconfigure externally managed systems without authorization.
- **December 17 — external exposure assessment requested.** A plan to assess the operator's owned public WAN address was requested. Follow the [WAN attack-surface validation plan](02_WAN_Attack_Surface_Validation_2026-12-17.md) from an authorized external vantage point. No scan result, port exposure, remediation, or current WAN address is published in this repository.

## Later improvements

A UPS, additional off-host storage, additional IDS coverage or a separately planned IPS trial, uptime monitoring, and a separate public-project host remain possible future work. The IoT alert-only Suricata pilot is an implemented monitoring control, not evidence of blocking or full network IDS coverage. Deploy any new service only after choosing its VM, VLAN, access path, resource budget, and backup/monitoring plan.
