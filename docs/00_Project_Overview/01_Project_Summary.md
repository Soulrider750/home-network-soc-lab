# Project Summary

## Purpose

This project builds a segmented home network and SOC monitoring lab that supports normal home use and public portfolio projects. The network design separates personal devices, media clients, guests, IoT devices, management interfaces, public sites, private applications, SOC tools, and attack-testing systems by trust level.

## Goals

1. Build the network with OPNsense, a managed Omada switch, VLAN-mapped wireless SSIDs, and the Omada Controller on Management VLAN 10.
2. Use default-deny routing between security zones.
3. Run four persistent VMs on the NucBox: Public projects, Nextcloud, Media/internal services, and SOC.
4. Host the CISA KEV dashboard and personal portfolio in the Public-projects VM on VLAN 81, each reached through its own outbound Cloudflare Tunnel.
5. Keep Nextcloud on VLAN 80 private to approved local and dedicated VPN clients; keep Jellyfin on VLAN 30 private to approved local clients, with remote playback a separate decision.
6. Centralize logs and controlled detection evidence in Wazuh on VLAN 70.
7. Document implementation, validation, backup restoration, and lessons learned without presenting planned work as deployed.

## Target architecture and current placement

| Layer | Responsibility |
|---|---|
| OPNsense on Protectli | WAN, VLAN gateways, default-deny inter-VLAN firewall, VPN, DNS/DHCP, and logging |
| Omada switch and AP | Physical VLAN trunk, access ports, PoE, and VLAN-mapped SSIDs |
| Omada Controller container, VLAN 10 | Separate NucBox management container for switch/AP management, restricted admin access, configuration backup and recovery |
| NucBox hypervisor | Intel Core i9-13900HK, 32 GB DDR5 RAM, 1 TB SSD; VLAN-aware bridge, four isolated application VMs, management on VLAN 10 |
| Public-projects VM, VLAN 81 | KEV dashboard and portfolio, each with its own NGINX origin and public tunnel connector |
| Nextcloud VM, VLAN 80 | Nextcloud, database, cache, and private access path |
| Media/internal-services VM, VLAN 30 | Jellyfin and reviewed future private services |
| SOC VM, VLAN 70 | Wazuh manager, indexer, dashboard, and supporting components |

Docker Compose runs inside the deployed application VMs. The Omada Controller is planned in a separate NucBox management container on VLAN 10, pending deployment-specific capacity and adoption validation. Attack Lab test VMs are temporary resources outside the four persistent NucBox VM roles.

## Implementation status

All four persistent VMs have been created. The December 17 documentation review recorded their service rollout; the December 22 read-only resource baseline confirmed that VM 100, VM 101, and VM 103 were running and VM 102 remained stopped. Public Projects (VM 100, VLAN 81) serves the portfolio and KEV dashboard through separate outbound tunnels; KEV v0.10.0 was deployed December 11. Nextcloud (VM 101, VLAN 80) serves tested Trusted and dedicated VPN paths. Jellyfin (VM 102, VLAN 30) passed setup and private admin sign-in; its VM was stopped pending NAS storage at the last recorded check.

Wazuh 4.14.11 (VM 103, VLAN 70) is deployed and initial telemetry is verified from OPNsense and the Public Projects VM, including a scheduled KEV refresh and an alert-only Suricata pilot on IoT VLAN 50. The subsequent alert-only ET Open/botcc observation review found no genuine botcc detections; Wazuh showed test alerts only, including the expansion test under rule `100106`. Correlation of the first genuine ET feed alert and validation of broader rule coverage remain open. Full SOC source coverage, retention, restore, network-wide isolation retesting, and Omada Controller adoption are still open. Attack Lab exercises remain planned.

## December 22 resource baseline

The read-only assessment found substantial headroom under normal observed use: Proxmox host memory was approximately 57% used with about 13 GiB available, CPU utilization was generally below 0.5% in the day view, and local-lvm was 13.8% used. The Wazuh VM had 4.5 GiB available RAM and all four core services were active. All 74 indexer primary shards were active; seven replica shards were unassigned in the single-node cluster, and all nine observed alert indices were green. No alert-index ISM policy was configured in the returned evidence. OPNsense showed stable sampled CPU and memory use.

No immediate capacity upgrade is indicated for the sampled workload. VM startup behavior, Nextcloud's external data-disk backup coverage, alert retention, indexer recovery, firewall thermal reporting, and workload-specific capacity checks remain open. This baseline does not establish peak-load capacity, IDS detection efficacy, or complete live event ingestion. [Detailed resource baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md).

See the [December 17 progress and validation checkpoint](06_Progress_and_Validation_2026-12-17.md), [December 9 deployment checkpoint](05_NucBox_and_Service_Deployment_2026-12-09.md), and [Wazuh monitoring record](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md).
