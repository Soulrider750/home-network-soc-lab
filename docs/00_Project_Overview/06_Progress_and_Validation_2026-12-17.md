# Progress and Validation — December 17, 2026

This historical checkpoint consolidates the records available through December 17; it does not represent a new live audit. The [December 30 checkpoint](08_Progress_and_Validation_2026-12-30.md) supersedes current-status claims.

## Architecture and service status at this date

| Component | Recorded state | Evidence |
|---|---|---|
| OPNsense and Omada | Deployed, standalone switching/AP | Segmentation cutover and initial configuration restoration reported; selected denials captured; full isolation matrix open |
| Proxmox | Deployed | VLAN-aware bridge, four persistent roles provisioned; host recovery not tested |
| Public projects | Deployed | Separate outbound tunnels, external HTTPS; KEV December 11 release and selected telemetry verified |
| Private cloud | Deployed | Approved LAN/VPN HTTPS, desktop sync and Android file access passed |
| Jellyfin | Paused | Initial private sign-in passed; media NAS and playback untested |
| Wazuh | Deployed | Approved dashboard access, manager-local identity and selected detections verified |
| Suricata | Alert-only pilot | Routed IoT HTTPS test correlated between gateway and SOC; not IPS or same-zone coverage |
| Controller, Attack Lab and optional services | Planned | No deployment evidence at this checkpoint |

Public sites use outbound tunnels rather than direct inbound website forwards. The dedicated VPN is a separate remote path for the private file service. VMs share physical failure risk. See the [sanitized logical topology](../01_Network_Design/01_Final_Logical_Topology.md).

## Milestones

| Date | Recorded progress |
|---|---|
| September 22 | Initial firewall configuration restore, core switching and wireless cutover, backups and pre-segmentation performance |
| September 23–26 | Owner-reported VLAN and wireless cutover; transitional management access corrected and removed; selected denial evidence; management reachability rechecked; unused Lab WLAN removed |
| October–December 9 | Proxmox rollout, public migration, private Nextcloud deployment and Jellyfin initialization |
| December 11 | KEV release deployed; encrypted pre-upgrade backup verified, with refresh, public/origin health and redirect checks |
| December 15–16 | Wazuh deployment and selected firewall, authentication, origin, connector, scheduled refresh and routed IoT IDS evidence |
| December 17 | Off-network IPv4 baseline, successful dedicated VPN access and Wazuh correlation on repeated firewall blocks |

## Verified SOC evidence

| Source | Recorded test or event | Scope |
|---|---|---|
| OPNsense | Firewall syslog and approved dashboard connection event | Specific delivery and connection |
| Public projects guest | Controlled Linux authentication event | Selected guest pilot |
| Portfolio and KEV NGINX | Controlled 404/403 access events and separate error tests | Both origins; not all error or attack types |
| KEV refresh | Manual and timer-triggered success | One documented scheduled event |
| KEV connector | Live tunnel registration | Registration, not failure coverage |
| Suricata | Routed benign HTTPS test with matching IDS and Wazuh alerts | Alert-only pilot; no blocking claim |

Detailed private rules, matching markers, thresholds, times and deployment paths are omitted. See the [Wazuh monitoring record](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md) for the validation method and limitations. Preserve service-specific logging configuration across deployment updates and retest event delivery.

## Public service security and recovery evidence

The KEV dashboard's [publishing record](https://github.com/Soulrider750/cisa-kev-prioritization-dashboard/blob/main/PUBLISHING_STATUS.md) is the application release source of truth. The December 11 application review covered public functionality, 194 offline tests and passing CI; its findings did not establish comprehensive deployed infrastructure security. Remediation and retesting are separate work, not presumed complete.

Nextcloud backup and restore were owner-reported; exact application consistency and reproducibility were open. Pre-upgrade and pre-cutover archives passed checksum checks, not full restore tests. Automated network backups remained deferred at this date.

The [external IPv4 assessment](../06_Hardening_Backup_and_Operations/02_WAN_Attack_Surface_Validation_2026-12-17.md) found no responsive TCP listener under the tested conditions, confirmed the intended VPN and correlated inbound blocks. UDP ambiguity and WAN IPv6 remained separate checks. A prior connectivity observation on a managed device did not establish a firewall-caused slowdown; separate endpoint trust and path validation were considered without a configuration change.

## Next milestones as of December 17

Further routed-path and Guest validation; broader telemetry, retention and log source onboarding; independent SOC and application recovery; host and peak-capacity assessment; media storage and playback; controller adoption and isolated lab exercises. The later [December 23 report](07_Progress_and_Validation_2026-12-23.md) and [December 30 report](08_Progress_and_Validation_2026-12-30.md) distinguish completed follow-up from work still pending.

## Related records

- [September 22 implementation history](03_Implementation_Progress_2026-09-22.md)
- [September 23 completion evidence](04_Stage_3_Completion_2026-09-23.md)
- [December 9 service rollout](05_NucBox_and_Service_Deployment_2026-12-09.md)
- [Wazuh monitoring](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md)
