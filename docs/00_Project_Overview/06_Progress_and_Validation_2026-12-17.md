# Current Progress and Validation — December 17, 2026

This checkpoint consolidates the project's implementation records through December 17. It does not represent a new live configuration audit. The latest home-lab commit reviewed is December 16; tests and configuration descriptions below come from the dated project records unless otherwise noted.

**Status key:** **Deployed** = implementation recorded; **Verified pilot** = the documented test passed for the stated path or event; **Paused** = provisioned but not in normal service at the last recorded check; **Planned/open** = implementation or validation not yet established.

## Architecture and service status

![Logical topology with implementation and validation status](../../assets/diagrams/logical_topology_2026-12-17.png)

| Component | Recorded state | Validation and boundaries |
|---|---|---|
| Protectli / OPNsense | Deployed | Stage 3 cutover and configuration restoration reported; routed VLAN policies implemented. Full post-change cross-zone and Guest peer isolation matrix remains open. |
| Omada switch and AP | Deployed, standalone | Stage 3 trunk, VLAN and SSID configuration evidence; management reachability retested September 26. Separate Controller adoption remains planned. |
| NucBox / Proxmox | Deployed | VLAN 10 management, VLAN-aware bridge, all four persistent VMs provisioned. Host restart behavior, workload sizing and usable capacity require measurement. |
| VM 100 — Public Projects, VLAN 81 | Deployed | Portfolio and CISA KEV dashboard use separate outbound Cloudflare Tunnel connectors; external HTTPS tested. KEV v0.10.0 deployed December 11. Public NGINX and selected application telemetry reach Wazuh. |
| VM 101 — Nextcloud, VLAN 80 | Deployed | Nextcloud, MariaDB, Redis and Caddy. Trusted LAN HTTPS and off-LAN dedicated OpenVPN path tested; Mac sync and Android file retrieval passed. No broader WAN/cross-zone denial or full recovery matrix confirmed. |
| VM 102 — Jellyfin, VLAN 30 | Paused | Docker/Jellyfin setup and private admin sign-in passed. VM stopped pending NAS media storage at last recorded check. Playback and remote access unverified. |
| VM 103 — SOC, VLAN 70 | Deployed; verified pilot | Wazuh 4.14.11 manager/indexer/dashboard; approved management access, corrected hostname and selected end-to-end detections verified. Full source coverage, retention and recovery remain open. |
| OPNsense Suricata, VLAN 50 | Verified IDS pilot | Alert-only monitoring of routed IoT traffic. Controlled HTTPS test yielded matching OPNsense and Wazuh events; original pilot rule restored. Not IPS enforcement or same-VLAN visibility. |
| Omada Controller, Attack Lab, AdGuard and other optional tooling | Planned/open | No current deployment evidence. Attack Lab VLAN remains reserved. |

The physical path is OPNsense → Omada switch/AP and the VLAN-aware NucBox uplink. Public sites use outbound tunnels rather than direct public site port forwards; Nextcloud remote access uses its dedicated VPN. The four VMs share a physical failure domain. This document describes the recorded design and selected tested paths, not an exhaustive effective-rule or live exposure inventory.

## Milestones

| Date | Progress |
|---|---|
| September 22 | Core firewall and switching installed; household migration and performance baselines recorded. OPNsense backup and restoration tested. Encrypted pre-VLAN backups and direct recovery paths recorded. |
| September 23 | Stage 3 VLAN and SSID cutover declared complete by owner. Sanitized configuration and selected denial evidence captured; legacy management-access issue resolved and temporary permits later removed. |
| September 26 | All three infrastructure management pages opened from approved administration device; unused Lab SSID removed, normal wireless still working. Full post-cleanup isolation retest unrecorded. |
| October – December 9 | Proxmox and initial three application VMs deployed; public sites migrated; private Nextcloud and Jellyfin setup validated. |
| December 11 | KEV v0.10.0 deployed; encrypted pre-upgrade backup checksum verified, prior images and deployment lock preserved. Controlled refresh, origin/public routes, catalog/CSV, checksum, browser behavior and hostname redirects checked; timer enabled and waiting at closeout. |
| December 15–16 | Wazuh deployment and telemetry implementation recorded, including NGINX, KEV refresh and tunnel events, then IoT IDS pilot and actual routed HTTPS correlation. |
| December 17 | External IPv4 WAN baseline recorded. Cellular OpenVPN and Nextcloud access succeeded, and Wazuh alerted on repeated inbound firewall blocks. |

## Verified SOC evidence (December 16 record)

| Source | Recorded test or event | Wazuh rule | Scope |
|---|---|---|---|
| OPNsense firewall | TCP filterlog syslog; approved SOC dashboard HTTPS connection | 100100 | Delivery and a specific connection event, not every firewall rule |
| Public Projects Linux authentication | Test sudo event from enrolled agent | 5402 | VM 100 authentication pilot |
| Portfolio / KEV NGINX access | Portfolio HTTP 404 and KEV HTTP 403 | 31101 | Access log ingestion for both origins |
| Portfolio / KEV NGINX errors | Separate controlled missing-file/directory-index errors | 100101 / 100102 | Level 3 pilot rules, not general error coverage |
| KEV refresh service | Manual success and timer-triggered success; scheduled alert at 05:30:08 on December 16 (timezone not supplied) | 100103 | Level 3; one documented scheduled event, not continuous availability |
| KEV Cloudflare connector | Live tunnel registration | 100104 | Level 3; connector registration, not proof of all tunnel failures being detected |
| OPNsense Suricata — IoT VLAN 50 | Routed HTTPS to public KEV endpoint returned HTTP 200; corresponding benign signature matched at both sources | 100105 | Level 3 alert-only IDS; no blocking claim |

The [Wazuh monitoring record](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md) includes the detailed events, decoders, rule files and rollout procedure. Preserve the KEV Compose journald override for both web and tunnel service recreations; retain the service-specific journal tags and revalidate ingestion after updates.

## Public service security and operational evidence

The KEV dashboard's [production publishing record](https://github.com/Soulrider750/cisa-kev-prioritization-dashboard/blob/main/PUBLISHING_STATUS.md) is the release source of truth. The December 11 application security review observed the public dashboard, search, metadata and legacy redirect; 194 offline tests and passing CI were reported. It identified six medium and four low findings with no high or critical finding established **within the assessed scope**. This is not a certification of the home network: effective OPNsense, Proxmox, Ubuntu, Docker runtime, Cloudflare settings and deployed image digests were not fully verified by that audit. Remediation and retesting must be tracked separately; no findings are marked closed here.

Nextcloud backup and restore were reported by the owner, with separate off-host copies; restore scope and reproducibility still need evidence. Public project archives and the KEV pre-upgrade backup had checksum checks; that is not equivalent to full host recovery. Post-VPN OPNsense export was saved; automated network backups remain deferred.

## Operational follow-up

- **December 7 connectivity observation:** One managed client experienced SaaS slowness while a personal wireless client measured 533.5 Mbps download and a wired console measured 659 Mbps. WAN status and inbound blocks to the firewall were reviewed. The measurements are not a controlled comparison; no network root cause or remediation was established.
- **December 9 trust-boundary review:** Consider isolating non-personal managed endpoints from personal devices, especially same-VLAN traffic that does not traverse OPNsense. No separate zone or policy change is confirmed.
- **December 17 WAN baseline.** The [external IPv4 assessment](../06_Hardening_Backup_and_Operations/02_WAN_Attack_Surface_Validation_2026-12-17.md) found all scanned TCP ports filtered. The WAN rules and port forwards showed one inbound UDP allowance for OpenVPN. The cellular session reached Nextcloud, and Wazuh alerted on OPNsense scan blocks. IPv6 and broader access-boundary checks remain separate tests.

## Next milestones and acceptance criteria

| Priority | Work | Completion evidence |
|---|---|---|
| 1 | Revalidate exposure and trust boundaries | Authorized external and internal tests; expected allowed/denied matrix; timestamped, sanitized firewall evidence; Guest peer tests; recheck public DMZ and private VPN boundaries. |
| 2 | Expand and maintain SOC visibility | Enroll Proxmox and private service VMs; verify authentication, Docker lifecycle and selected FIM; exercise failure alerts; review IoT IDS volume before expansion; measure retention and resource use. |
| 3 | Validate host and recovery operations | Proxmox VM start behavior after controlled reboot; record CPU/RAM/storage headroom; document Nextcloud restore scope; test off-host SOC and public project recovery with isolated restore. |
| 4 | Complete media service | Attach NAS share with least access, add Jellyfin library, validate approved Trusted/Media playback and denied paths; decide remote playback separately. |
| 5 | Adopt centralized management | Back up switch/AP, measure Controller capacity, adopt one device at a time and revalidate SSID, VLAN, DHCP, management, isolation and recovery. |
| 6 | Build controlled detection lab | Isolate temporary test systems; approve scope, verify log ingestion, document detections and incident-report evidence without using public or production services as vulnerable targets. |

## Evidence and change history

- [September 22 implementation report with December 16 update](03_Implementation_Progress_2026-09-22.md#december-16-2026-implementation-update)
- [September 23 Stage 3 completion and screenshot record](04_Stage_3_Completion_2026-09-23.md)
- [December 9 service deployment checkpoint](05_NucBox_and_Service_Deployment_2026-12-09.md)
- [Wazuh SOC monitoring record](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md)
- [KEV production publishing record](https://github.com/Soulrider750/cisa-kev-prioritization-dashboard/blob/main/PUBLISHING_STATUS.md)
- December 11 application security audit (owner-held report; detailed findings not reproduced in this public infrastructure repository).

Retain dated reports as historical records. Capture only sanitized new evidence, with timestamps and test scope, and update this status as work is completed. Do not publish the current WAN address, VPN identities, secrets, raw scan results, employer identifiers or private service data.
