# Portfolio Case Study — Implementation Milestone

**Project:** Segmented Home Network and SOC Monitoring Lab

**Evidence cutoff:** December 17, 2026

**Status:** Core network and four persistent VM roles deployed; initial SOC telemetry validated. Private media playback and broader operational/security validation remain open.

This milestone preserves its December 17 evidence cutoff; the [December 22 resource assessment](#december-22-2026-resource-baseline-addendum) below adds a later operational checkpoint. This milestone builds on the [original planning case study](01_Portfolio_Case_Study_Planning_Milestone.md). It documents implemented systems and specific recorded tests, not an independently verified security certification.

## Problem and approach

A flat home network lets unrelated devices and services share trust. The project replaces that layout with OPNsense-routed VLANs, Omada switching and wireless, dedicated application VMs under Proxmox, and a dedicated SOC VM. Public applications use outbound Cloudflare Tunnel connectors; personal cloud storage uses approved local access and a dedicated VPN rather than public application publishing.

The design separates public projects, private files, media and monitoring into four persistent VM roles while sharing one NucBox. OPNsense controls routed inter-zone paths; same-zone and same-host traffic still require appropriate guest and service controls.

## Demonstrated outcomes

| Workstream | Recorded achievement | Evidence boundary |
|---|---|---|
| Network segmentation and recovery | Stage 3 VLAN/SSID cutover completed; selected unauthorized firewall access attempts logged as blocked; management access restored during migration; initial firewall restore tested and backups recorded | Owner-reported stage completion and selected sanitized captures; comprehensive post-cleanup test matrix and updated backup restores still outstanding |
| Virtualization and service placement | Four application/SOC VM roles created; tagged application network placement and Proxmox management path established | Host restart behavior, usable headroom and whole-host recovery still require validation |
| Public hosting | Portfolio and KEV migrated to VM 100 using separate outbound tunnels; external HTTPS checked. KEV v0.10.0 deployed December 11 and the controlled refresh, origin/public checks and redirect behavior were verified | Application/source validation and owner-reported publishing checks do not independently attest current live firewall, Cloudflare, hypervisor or container-runtime configuration |
| Private applications | Nextcloud local HTTPS, off-LAN VPN HTTPS, desktop sync and Android file access verified; private Jellyfin initial admin sign-in passed | Nextcloud restore scope and broader denial paths need documentation; Jellyfin VM stopped pending NAS storage, with playback not yet tested |
| SOC operations | Wazuh 4.14.11 deployed on VLAN 70; approved dashboard access and manager-local alerts recorded | Full source onboarding, file integrity monitoring, capacity, retention and SOC recovery remain open |
| Detection and telemetry | Firewall syslog, Linux authentication, portfolio/KEV NGINX access/error signals, live tunnel registration, manual and scheduled KEV refresh, and a routed IoT Suricata pilot alert reached Wazuh | Tests establish selected end-to-end alert paths, not blanket coverage or detection efficacy. IDS pilot is alert-only and restricted to IoT coverage |

## Example: end-to-end security monitoring

- **Gateway:** OPNsense sends firewall logs and IoT Suricata pilot EVE alerts to the SOC VM.
- **Application:** The public-projects agent forwards journald events from public NGINX origins, the KEV refresh service, and the KEV connector to Wazuh.
- **Detection:** The owner matched the routed benign IoT pilot alert in OPNsense and Wazuh Threat Hunting, and recorded a scheduled KEV refresh success alert on December 16.
- **Operationalization:** Preserve application logging configuration across deployments and review alert volume before expanding IDS monitoring. Verify more sources and record expected results before claiming broader coverage.

## Evidence and next milestones

- [Stage 3 completion and sanitized captures](../00_Project_Overview/04_Stage_3_Completion_2026-09-23.md)
- [Management-access troubleshooting and recovery](../06_Hardening_Backup_and_Operations/incidents/2026-09-23-mgmt-to-legacy-management-access.md)
- [December 9 NucBox and service checkpoint](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md)
- [KEV production publication status](https://github.com/Soulrider750/cisa-kev-prioritization-dashboard/blob/main/PUBLISHING_STATUS.md)
- [Wazuh monitoring and detection evidence](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md)
- [December 17 progress and remaining validation](../00_Project_Overview/06_Progress_and_Validation_2026-12-17.md)

The [December 17 external IPv4 assessment](../06_Hardening_Backup_and_Operations/02_WAN_Attack_Surface_Validation_2026-12-17.md) found direct WAN web ports filtered, verified OpenVPN access to Nextcloud from cellular, and confirmed that Wazuh alerted on repeated OPNsense scan blocks. Open deliverables include Omada Controller adoption/recovery, complete segmentation and Guest peer-isolation retests, Jellyfin NAS/media setup, further Wazuh log onboarding and retention checks, controlled Attack Lab exercises, and isolated off-host restore testing. Only sanitized lab evidence belongs in the public portfolio.

## December 22, 2026 resource baseline addendum

A subsequent read-only assessment documented infrastructure capacity under observed normal operation rather than a stress test or comprehensive availability benchmark.

| Layer | Measured evidence |
|---|---|
| Virtualization | Proxmox host CPU generally below 0.5% in the day view; approximately 57% host RAM used with 13 GiB available and no swap usage. Three VMs running, with the media VM still stopped pending storage setup. |
| SOC operations | Wazuh guest had approximately 4.5 GiB available RAM and all four core services active. All 74 indexer primary shards were active and the nine observed alert indices were green; seven replicas unassigned in a single-node yellow cluster. |
| Firewall | Sampled OPNsense CPU and memory remained stable, with typical combined CPU utilization about 13–17%. |

The [resource baseline and follow-up register](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md) documents the evidence and limitations. No immediate capacity upgrade was indicated for ordinary sampled use. Alert retention, recovery and VM startup validation are still outstanding; peak capacity and complete event ingestion were not established. No automated remediation or service restart was part of the assessment.

Separately, the [ET Open/botcc observation review](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md#et-openbotcc-observation-review) was completed with zero genuine botcc detections recorded; Wazuh showed test alerts, including the expansion test under `100106`. This does not demonstrate broad signature coverage or live ingestion of a genuine feed event.
