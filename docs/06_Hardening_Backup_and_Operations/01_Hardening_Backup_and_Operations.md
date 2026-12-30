# Hardening, Backup, and Operations Status and Plan

The [December 9 deployment checkpoint](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) records the completed OPNsense exports, checksum-verified pre-migration archives, and the owner-reported Nextcloud restore. The [December 17 historical checkpoint](../00_Project_Overview/06_Progress_and_Validation_2026-12-17.md) adds the December 11 KEV release and the validated SOC/IDS pilots. The [December 22 infrastructure resource baseline](03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md) establishes current normal-operation resource measurements on the Proxmox host, Wazuh VM and indexer, and OPNsense. The [December 23 interim backup validation](04_Interim_Backup_Validation_2026-12-23.md) records manual encrypted off-host storage of core hypervisor configuration and all four VM system disks. Restore tests, standalone extraction of embedded application archives, and backup automation remain open. The [December 28–30 validation checkpoint](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md) updates segmentation and transport evidence, SOC health, operational VM startup, and off-host archive integrity. It does not establish full restoration or automated backup operation.

## Recorded security and recovery milestones

| Milestone | Evidence and limits |
|---|---|
| September 22–23 cutover | Pre-VLAN OPNsense backup restore tested; separate encrypted copies recorded; Stage 3 configuration exports reported. Later complete restore and full post-cleanup isolation retest are not recorded. |
| Public-projects migration | Prior site files, deployment configuration, Docker images, and data archives passed checksum verification; full-host recovery not demonstrated. |
| Nextcloud December 9 checkpoint | Scope-limited local and VPN HTTPS tests passed; owner reports a restore test and separate off-host copies. Exact application-consistent restore scope remains to be documented. |
| KEV December 11 release | The owner-confirmed [publishing record](https://github.com/Soulrider750/cisa-kev-prioritization-dashboard/blob/main/PUBLISHING_STATUS.md) documents deployment of v0.10.0, checksum verification of the encrypted pre-upgrade backup after read-only remount, and retention of prior images and the deployment lock. This verifies archive integrity, not a full rollback or host restore. |
| KEV December 11 application security audit | The retained application audit reported six medium and four low findings; no high or critical issue was established within its assessed scope. Effective firewall, Proxmox, guest/Docker runtime, Cloudflare settings and deployed image digests were not fully validated. Track findings to documented remediation or acceptance; do not infer that the entire network is secure. |
| SOC monitoring | Wazuh VM, OPNsense filterlog, public-projects guest authentication, NGINX access/error pilots, KEV tunnel and refresh success alerts, and alert-only IoT IDS ingestion have recorded live tests. Full onboarding, health/failure alerts, retention and isolated recovery tests remain open. See [SOC monitoring](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md). |
| December 22 resource baseline | Proxmox, the Wazuh VM/indexer, and OPNsense showed headroom during sampled normal operation. All four Wazuh services were active; indexer primary shards were assigned. No peak-load or recovery test was conducted. The nine observed alert indices had no replicas, and no ISM policy was reported. |
| December 23 interim backup | AES-256 encrypted off-host core host-configuration and four VM disk backups; all five SHA-256 checks passed. Individual VMA validation was operator-reported. Temporary SSH access was removed and a block reconfirmed; intended service states verified. The separate Nextcloud and Wazuh application/configuration archives are nested in their VM backups, not standalone recovery copies. Isolated recovery not yet tested. |
| December 30 operations and recovery checkpoint | Scoped routing, VPN and public HTTPS checks; operational VMs configured for ordered start and the Nextcloud data-mount dependency verified. All five December 23 encrypted off-host artifacts passed SHA-256, GPG, and compressed-stream or tar-readability checks. No host reboot, isolated restore, new backup run or backup automation was completed. Independent extraction and consistent application/index restoration remain open. |

## Infrastructure hardening

| Area | Planned control |
|---|---|
| OPNsense | Restrict GUI to approved management clients; any remote administration needs separate authorization; default-deny inter-VLAN rules; export configuration |
| Omada switch/AP | management zone; controlled trunks; disabled/parked unused ports; firmware updates |
| Omada Controller container | Separate hypervisor management container in the management zone only; restricted admin UI; any remote administration needs separate approval; versioned configuration exports; no public hostname |
| Proxmox hypervisor | management zone only; restricted admin access; updates; VLAN-aware bridge; no inter-VLAN routing |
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
| Nextcloud VM | Coordinated app files, user data, configuration, database, and cache rebuild procedure; the attached user-data disk itself is excluded from VM-level backups, so verify a separate data backup and recovery path |
| Media/internal-services VM | Jellyfin config/metadata and chosen media scope |
| SOC VM | Wazuh configuration, rules, and retention/rebuild plan; size log backups deliberately |
| Documentation and sanitized evidence | Versioned repository plus separate recovery copy |

Interim encrypted archives were retained on independently managed off-host storage; the backup run was manual. The intended longer-term storage is a NAS for routine backups and a separate encrypted USB drive for cold copies. Confirm capacity against Nextcloud data, media, and Wazuh retention. Maintain an additional offline/off-site copy for critical data. A VM snapshot alone is not an application-consistent or off-host backup. The December 30 review proposes daily backups for operational workloads and Wazuh snapshots, weekly configuration backups plus post-change captures, seven daily/four weekly/six monthly recovery points, and an independent encrypted offline/off-site copy. These are targets, not active policies; capacity and RPO/RTO must be verified. Refresh the existing encrypted off-host set without overwriting the December 23 point. No scheduled Proxmox backup jobs or dedicated backup datastore were configured; do not describe backups as automated until implemented.

## Restore and acceptance tests

The interim run and December 30 archive-integrity checks do not satisfy these restore tests. Verify extraction of both embedded archives against the privately recorded original digests; retain the originals until independently extracted and tested. The current VM backup does not include the externally attached Nextcloud user-data disk itself; the embedded cold archive is its interim recovery source.

- Restore one guest from off-host backup onto isolated storage and verify its assigned VLAN.
- Restore the Omada Controller configuration and verify switch/AP adoption and management access without changing client VLAN policy.
- Restore Nextcloud database and data as a matched set.
- Restore Jellyfin configuration and selected media.
- Restore KEV data and private serving, then test its public hostname and refresh schedule before retiring the old deployment.
- Rebuild Wazuh configuration and verify agents/log delivery.
- Confirm that restored VMs cannot reach forbidden VLANs.

## Operational routine

Review firewall denials, tunnel health, public HTTP responses, guest/host updates, Wazuh alerts, backup success, free storage, and restore evidence on a schedule chosen during implementation. Use the December 22 baseline as the normal-operation comparison point when measuring new workload, telemetry, and storage growth before deciding whether a second physical host is needed. The baseline is not a demonstration of simultaneous operation of all planned services, peak-load capacity, successful ingestion from every source, or restore readiness.

### December 22 resource and operations findings

| Area | Observation and follow-up |
|---|---|
| Proxmox | 17.69 of 31.12 GiB RAM used (56.85–56.86%), approximately 13 GiB available, no swap used, local storage 9.69% used and thin pool 13.80% used. CPU utilization was generally low; brief I/O pressure peaks approached 5%, with no sustained pressure visible. Correlate any recurring spikes with workload/backup activity. Review the non-production-ready repository warning and patching policy separately. |
| Guest startup | Public projects, Nextcloud and SOC were running; media was stopped. Start-at-boot was enabled only for public projects at that checkpoint. December 30 supersedes this setting: the operational VMs now have ordered automatic startup, with the Nextcloud mount dependency verified. Test actual recovery in an approved maintenance window. |
| Wazuh capacity | Guest reported 4.5 GiB available of 7.8 GiB usable RAM, root filesystem 28% used, and 99–100% CPU idle in a short sample. Manager, indexer, dashboard and Filebeat were all active. No immediate capacity increase is indicated by this sample. |
| Indexer resilience | Single-node cluster was yellow: 74 active primary shards and seven unassigned replicas, with 31% filesystem usage. All nine observed daily alert indices were green (three primary shards and zero replicas each). Determine the affected replica allocations and recovery requirements; do not change replica settings merely to obtain green status. |
| Alert retention | ISM returned zero configured policies and zero managed alert indices. This does not establish whether any external cleanup exists. Define a retention period with evidence, recovery and growth requirements, then verify policy application for both existing and future alert indices before introducing deletion. |
| OPNsense | Dashboard memory 8.48%, disk approximately 1% used; CPU user and system components typically totaled roughly 13–17% over the displayed history. Mbuf use remained far below the displayed limit. The reported CPU-temperature graph remained at 0.1°C and is unusable as thermal evidence. Verify the sensor, swap, configured state limit and Suricata packet-drop statistics separately. |
| Supplemental workload data | Capture the missing per-VM utilization histories and representative peak-workload data (including Jellyfin activation and increased IDS/SOC telemetry) before resizing, adding workloads, or claiming capacity under load. |

Provisional lab monitoring targets for subsequent comparisons are sustained CPU below 70%, available host/guest RAM at least 20%, storage below 75%, minimal sustained swap activity, and low/stable I/O delay. These are proposed operational thresholds, not vendor requirements or validated capacity limits. Schedule and approve any remediation separately; the baseline assessment changed no service, infrastructure, IDS or retention configuration.

## Recent operational observations and next checks

- **December 7 — connectivity troubleshooting.** The owner reported slow SaaS performance on one managed client; contemporaneous personal Wi-Fi download was about 533.5 Mbps and a wired console measured about 659 Mbps. WAN settings were reviewed and trusted-VLAN traffic blocked at the firewall was observed. These observations do not identify the cause of the slowdown or show that the logged blocks were related. No fix was confirmed. Compare DNS, latency, client/VPN behavior, and service-specific timing before making a policy change; redact private system and organization identifiers in any published evidence.
- **December 9 — endpoint isolation review.** The risks of placing externally managed endpoints in Trusted were discussed. Review the endpoint's access needs and consider an isolated internet-access zone with only required exceptions, but no VLAN migration or firewall change was confirmed. Do not test or reconfigure externally managed systems without authorization.
- **December 17 — external IPv4 exposure baseline.** The [WAN attack-surface validation record](02_WAN_Attack_Surface_Validation_2026-12-17.md) documents the cellular TCP and UDP results, the OPNsense rule and port-forward review, successful VPN access to Nextcloud, and Wazuh correlation of repeated inbound blocks.

## Later improvements

A UPS, additional off-host storage, additional IDS coverage or a separately planned IPS trial, uptime monitoring, and a separate public-project host remain possible future work. The IoT alert-only Suricata pilot is an implemented monitoring control, not evidence of blocking or full network IDS coverage. Deploy any new service only after choosing its VM, VLAN, access path, resource budget, and backup/monitoring plan.
