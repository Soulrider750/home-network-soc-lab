# Segmented Home Network and SOC Monitoring Lab

![Project status](https://img.shields.io/badge/status-Proxmox%20%7C%20services%20%7C%20SOC%20pilot-2563eb)
![Focus](https://img.shields.io/badge/focus-network%20security%20%7C%20SOC-0f172a)

> **Deployment checkpoint — December 17, 2026:** All four planned persistent Proxmox VMs have been created. Public portfolio and KEV services are deployed, Nextcloud is private and tested from LAN and VPN clients, and Jellyfin was initialized but remains paused pending NAS storage at the last recorded check. Wazuh 4.14.11 is deployed; verified telemetry includes OPNsense, public-project Linux authentication and NGINX events, KEV refresh and tunnel registration, and an IoT Suricata alert-only pilot. KEV v0.10.0 went live December 11 and a scheduled refresh alert was recorded December 16. The cellular WAN baseline confirmed the dedicated OpenVPN path to Nextcloud, and Wazuh alerted on repeated inbound scan blocks. See the [December 17 progress and validation checkpoint](docs/00_Project_Overview/06_Progress_and_Validation_2026-12-17.md).
>
> **December 18 follow-up:** Isolated Wazuh rule testing confirmed the IoT pilot and EVE parser, but a synthetic non-pilot sample matched no alerting rule. Broader alert coverage was proposed; see the [Suricata rule validation record](docs/04_SOC_and_Monitoring/02_Suricata_Rule_Validation_2026-12-18.md).
>
> **December 22 update:** The VLAN 50 ET Open/botcc observation review is complete; no genuine botcc detections were recorded, and the expansion test matched existing Wazuh rule `100106`. Broader coverage and the first genuine feed correlation remain unverified. The [infrastructure resource baseline](docs/06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md) is established for sampled normal operation. No immediate capacity upgrade is indicated; retention, startup and recovery, and peak-load testing remain open.

> **December 23 update:** Reconciled the historical Suricata test alerts, inspected existing scoped rule `100106`, and confirmed operator-reported synthetic positive and negative controls. Genuine feed-event correlation remains pending. Completed an encrypted, off-host interim backup of the Proxmox host configuration and all four VM system disks, verified archive checksums, removed the temporary backup-access exception, and confirmed expected service health. Embedded application archives and isolated restoration remain to be verified. See the [December 23 validation checkpoint](docs/00_Project_Overview/07_Progress_and_Validation_2026-12-23.md) and [interim backup record](docs/06_Hardening_Backup_and_Operations/04_Interim_Backup_Validation_2026-12-23.md).

> **December 23 portfolio update:** Promoted the updated static portfolio, verified the transfer checksum and pre-change backup, and confirmed the public site was live and navigable. The owner verified removal of the temporary transfer access, including its firewall exception and service, and disabled the pre-existing SSH socket listener. See the [portfolio deployment and validation record](docs/03_Docker_and_Public_Services/05_Portfolio_Update_and_Validation_2026-12-23.md).

## Project summary

![Logical topology and recorded deployment status, December 17, 2026](assets/diagrams/logical_topology_2026-12-17.png)

This project uses a segmented home network for public cybersecurity portfolio services and private home services, with an operational SOC monitoring pilot. OPNsense routes and filters traffic between VLANs. The Omada switch and access point carry the wired and wireless zones. Proxmox on the NucBox uses a VLAN-aware bridge, with all four planned persistent VMs created. Their service readiness and validation differ.

| NucBox VM | Workloads | VLAN | Status and access |
|---|---|---:|---|
| **Public Projects · VM 100** | CISA KEV dashboard, personal portfolio, NGINX, Cloudflare Tunnel connectors | **81** Public-project DMZ | Deployed. Separate outbound tunnels; KEV v0.10.0 on December 11; portfolio content updated and operator-validated December 23; public NGINX logging verified in Wazuh. |
| **Nextcloud · VM 101** | Nextcloud, MariaDB, Redis, and Caddy | **80** Nextcloud app zone | Deployed. HTTPS from Trusted and through the dedicated Nextcloud VPN. |
| **Media/internal services · VM 102** | Jellyfin | **30** Servers | Initial private login tested. VM stopped and media library empty pending NAS storage. |
| **SOC · VM 103** | Wazuh 4.14.11 manager, indexer, and dashboard | **70** SOC | Deployed. Approved dashboard access and selected log sources verified; broader coverage and recovery remain open. |

Docker Compose runs inside the Linux application VMs. Proxmox management stays on VLAN 10. The Omada Controller is planned in a separate management container on VLAN 10, pending controller-specific capacity and adoption validation. Temporary Attack Lab systems are outside the four persistent VM roles. AdGuard DNS, Uptime Kuma, CrowdSec/Fail2Ban-style controls, and additional sensing are later candidates that require separate placement and capacity decisions.

The owner-provided NucBox specifications are an Intel Core i9-13900HK, 32 GB DDR5 RAM, and a 1 TB SSD. The December 22 baseline measured 31.12 GiB usable RAM, approximately 13 GiB available, a 13.8%-used VM thin pool, and low host CPU utilization. VMs 100, 101 and 103 were running (10 vCPUs and 16 GiB RAM allocated); VM 102 remained stopped. Resources are sufficient for the observed workload, not yet validated for all planned services or peak demand.

## Network and trust boundaries

| VLAN | Zone | Planned purpose |
|---:|---|---|
| 10 | Management | OPNsense, Omada switch/AP, NucBox hypervisor, Omada Controller |
| 20 | Trusted | Personal and approved admin devices |
| 30 | Servers | Jellyfin and other private services |
| 40 | Media | TVs, streaming devices, consoles |
| 50 | IoT | Smart-home devices |
| 60 | Guest | Internet-only visitors |
| 70 | SOC | Wazuh |
| 80 | Nextcloud app zone | Private Nextcloud VM |
| 81 | Public-project DMZ | KEV dashboard and portfolio VM |
| 90 | Attack Lab | Temporary controlled test systems |
| 99 | Parking | Unused switch ports; no routed subnet |

The one-NIC NucBox connects to an Omada switch trunk. A VLAN-aware virtual bridge gives each application VM its assigned VLAN, while **OPNsense** remains the router and default-deny firewall between zones. The public-projects VM must not have permitted network access or shared data mounts into Nextcloud, Jellyfin, or Management; scoped SOC ingestion is separate. Traffic between containers in one VM or devices in one VLAN may not cross OPNsense, so guest and container controls still matter.

## Public and private access

```text
Public visitor → Cloudflare HTTPS → site-specific outbound tunnel
               → Public Projects VM, VLAN 81 → KEV or portfolio origin

Trusted client or dedicated Nextcloud VPN → OPNsense → Nextcloud HTTPS, VLAN 80
```

Each public-project connector needs only its own site origin and documented Cloudflare egress, including UDP/TCP 7844. The KEV and portfolio websites need no inbound WAN port forward or static public IP when published through their outbound tunnels. The dedicated Nextcloud VPN permits TCP 443 to the Nextcloud host. Jellyfin's TCP 8096 endpoint passed setup from the wired ParrotOS workstation. Playback for approved Trusted and Media clients remains to be tested after the NAS is attached. Remote playback is a separate decision.

Cloudflare's [public-route guidance](https://developers.cloudflare.com/tunnel/concepts/routing/) calls for a specific paid service to serve video and other large files. VPN access avoids designing Jellyfin streaming or private Nextcloud transfers around the ordinary public tunnel.

## Monitoring and recovery

Wazuh is deployed on VLAN 70. The December 16 implementation record shows end-to-end validation of OPNsense firewall syslog, VM 100 Linux authentication, portfolio and KEV NGINX access/error events, KEV manual and scheduled refresh success, and KEV connector registration. The IoT VLAN 50 Suricata pilot demonstrated routed HTTPS alert delivery through OPNsense to Wazuh in **alert-only IDS mode**; it does not establish IPS blocking or coverage of traffic switched within a VLAN.

The encrypted public tunnels are not a source of HTTP request plaintext at OPNsense; origin and application telemetry provide that visibility. Proxmox and private-service log onboarding, Docker lifecycle events, file-integrity monitoring, retention, alert quality, and off-host SOC recovery remain open. See the [Wazuh monitoring record](docs/04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md).

The deployed VMs share the NucBox's physical failure risk. A December 23 manual backup run produced encrypted off-host copies of the four VM system disks and core hypervisor configuration. Nextcloud application/user-data and Wazuh configuration archives are embedded in their respective VM backups; standalone extraction and recovery remain unverified. The earlier Nextcloud restore was owner-reported at the December 9 checkpoint; current disaster recovery is not fully validated. Automated backups are deferred. The December 22 read-only baseline found no sustained CPU, memory or I/O bottlenecks; Wazuh had approximately 4.5 GiB available RAM and all four core services active. The single-node indexer was yellow with all primary shards active; all nine alert indices were green, but no Index State Management (ISM) retention policy was configured in the returned evidence. Only VM 100 had automatic startup enabled; Nextcloud's externally attached data disk was excluded from VM backups. Validate startup dependencies, independent data recovery, retention, per-workload/peak utilization and Jellyfin transcoding before further expansion. A later ThinkCentre could host the Public Projects VM while retaining its VLAN 81 policy and public hostnames after a verified cutover.

## Stage 3 network cutover

**September 23, 2026 · VLAN segmentation and new SSIDs complete**

The project owner confirmed Stage 3 completion, successful completion of all stage tests, and creation of configuration backups on September 23. The September cleanup captures show authenticated management pages at `10.10.10.1` (OPNsense), `10.10.10.2` (switch), and `10.10.10.3` (AP) from Parrot OS.

During the earlier Step 9 validation, Parrot at `10.10.10.110` could not open the legacy switch and AP management pages. Correcting the firewall rule destination to `LEGACY_INFRA` and enabling the AP's Layer-3 Accessibility restored access. The owner confirmed approximately 10 minutes of troubleshooting with no household connectivity impact. Addresses in that incident describe the intermediate migration state, not an inventory of final management addresses.

The [management-access troubleshooting record](docs/06_Hardening_Backup_and_Operations/incidents/2026-09-23-mgmt-to-legacy-management-access.md) preserves the earlier failure and recovery. The [Stage 3 completion record](docs/00_Project_Overview/04_Stage_3_Completion_2026-09-23.md) records the owner-reported milestone, the new Parrot configuration evidence, and selected earlier process results. The September evidence set was sanitized, including the nine historical incident images; actual wireless names are represented by functional roles. Later logs directly show blocked firewall-access attempts from Trusted, Media, and Guest. They do not individually demonstrate every inter-VLAN or guest peer-isolation test.

The September cleanup captures show removal of both temporary legacy permits and the temporary MGMT firewall-HTTPS permit. The `ADMIN_HOSTS` edit form shows only `10.10.20.110`, and Guest Network is enabled on both Guest bands. The owner later confirmed all three management pages opened, the unused Lab SSID was removed, and normal Wi-Fi still worked. A full post-cleanup segmentation retest is unrecorded. See the [completion record](docs/00_Project_Overview/04_Stage_3_Completion_2026-09-23.md) for evidence and remaining follow-up.

Pre-VLAN internet performance was measured using [Measurement Lab](https://www.measurementlab.net/) on September 22, 2026:

| Connection | Download | Upload | Latency |
|---|---:|---:|---:|
| Wired | 898.45 Mbps | 39.51 Mbps | 14 ms |
| Wireless | 758.75 Mbps | 39.34 Mbps | 15 ms |

The wireless test used the 5 GHz band at approximately 5 feet from the AP.

The initial OPNsense configuration backup was successfully restored. Separate encrypted pre-VLAN backups were recorded on Parrot OS and an external 2 TB Seagate drive. New configuration backups were confirmed after Stage 3; their individual filenames, locations, and a separate restoration test were not supplied in this completion update. Earlier direct recovery access was tested through switch port 7 and Protectli physical port 3.

Versions recorded on September 22 were OPNsense `26.7.4-1`, switch firmware `3.0.29`, and AP firmware `1.2.4`. The supplied Omada captures use standalone management; Controller migration remains planned.

The September 23 completion set includes an internet speed result of **868 Mbps download and 35 Mbps upload**. Its client, VLAN, connection medium, and test conditions are not shown, so it is not a controlled comparison with the earlier wired or wireless baselines.

See the [September 22 progress report](docs/00_Project_Overview/03_Implementation_Progress_2026-09-22.md) for the pre-VLAN baseline and the [September 23 completion record](docs/00_Project_Overview/04_Stage_3_Completion_2026-09-23.md) for Stage 3 evidence and follow-up.

## Status and validation roadmap

### Implemented and tested (recorded evidence)

- [x] Install Proxmox on the NucBox with VLAN 10 management and a VLAN-aware bridge
- [x] Deploy Public Projects VM 100 on VLAN 81 and validate external HTTPS for KEV and the portfolio
- [x] Deploy Nextcloud VM 101 on VLAN 80, validate direct Trusted HTTPS and off-LAN VPN access, and test desktop sync and phone access
- [x] Install Jellyfin in VM 102 on VLAN 30 and verify the initial private admin login
- [x] Deploy Wazuh in VM 103 on VLAN 70; verify dashboard access and initial firewall, Linux authentication and service telemetry
- [x] Deploy KEV v0.10.0 and verify release checks, manual refresh, and the December 16 scheduled refresh alert
- [x] Validate routed IoT HTTPS alert delivery from OPNsense Suricata to Wazuh (alert-only pilot)
- [x] Establish the [normal-operation infrastructure resource baseline](docs/06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md) for Proxmox, Wazuh and OPNsense, including current alert-index retention status
- [x] Complete the VLAN 50 ET Open/botcc observation review and compare available Wazuh evidence; test alerts only, with no genuine feed detection recorded
- [x] Inspect the existing scoped Wazuh rule `100106`, reconcile historical pilot and expansion alerts, and complete the operator-reported synthetic positive/negative controls
- [x] Create encrypted off-host interim host-configuration and four VM disk backups; verify five archive checksums, remove temporary access, and complete post-backup health checks
- [x] Record an [off-network IPv4 WAN baseline](docs/06_Hardening_Backup_and_Operations/02_WAN_Attack_Surface_Validation_2026-12-17.md), reconcile WAN rules and port forwards, and verify VPN access and scan-block alerting

### Still to implement and verify

- [ ] Review and validate VM startup dependencies and recovery after a planned host reboot; collect per-VM historical utilization and representative peak-load measurements before further expansion
- [ ] Adopt switch/AP into the Omada Controller during a separate change and repeat trunk, SSID, DHCP, management, and isolation tests
- [ ] Mount the Jellyfin NAS share, add media libraries, and test approved-client playback and isolation
- [ ] Extend Wazuh onboarding to Proxmox and private VMs; validate additional logs, file integrity, retention, alert tuning and off-host recovery
- [ ] Correlate the first genuine feed alert in OPNsense and Wazuh, measure alert volume, and validate any further sensor or rule expansion before deployment; preserve pilot rule 100105 and scoped rule 100106
- [ ] Complete broader cross-zone denials, Guest peer isolation and post-change logging checks
- [ ] Validate external IPv6 exposure if globally routed addresses are in use
- [ ] Review segmentation for non-personal managed devices; no new zone or policy is confirmed
- [ ] Run authorized Attack Lab tests and capture sanitized evidence
- [ ] Extract and validate embedded application/configuration archives off-host; document the reported Nextcloud restore scope, test matched application/database/user-data recovery and isolated VM restoration, and establish backup rotation and retention
- [ ] Verify firewall thermal telemetry and packet-drop statistics, and monitor brief host I/O-pressure spikes

## Documentation

### Project overview

- [Project Summary](docs/00_Project_Overview/01_Project_Summary.md)
- [Build Phases](docs/00_Project_Overview/02_Build_Phases.md)
- [Implementation Progress — September 22, 2026](docs/00_Project_Overview/03_Implementation_Progress_2026-09-22.md)
- [Stage 3 Completion — September 23, 2026](docs/00_Project_Overview/04_Stage_3_Completion_2026-09-23.md)
- [NucBox and Service Deployment — December 9, 2026](docs/00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md)
- [Progress and Validation — December 17, 2026](docs/00_Project_Overview/06_Progress_and_Validation_2026-12-17.md)
- [Progress and Validation — December 23, 2026](docs/00_Project_Overview/07_Progress_and_Validation_2026-12-23.md)

### Network design

- [Logical Topology — December 17, 2026](docs/01_Network_Design/01_Final_Logical_Topology.md)
- [VLAN and Subnet Plan](docs/01_Network_Design/02_VLAN_and_Subnet_Plan.md)
- [Firewall Rule Matrix](docs/01_Network_Design/03_Firewall_Rule_Matrix.md)

### OPNsense and Omada

- [OPNsense Interface and VLAN Plan](docs/02_OPNsense_and_Omada_Config/01_OPNsense_Interface_and_VLAN_Plan.md)
- [Omada Switch and Access Point Plan](docs/02_OPNsense_and_Omada_Config/02_TP_Link_Omada_Switch_and_AP_Plan.md)
- [Omada Controller Plan](docs/02_OPNsense_and_Omada_Config/03_Omada_Controller_Plan.md)

### NucBox VMs and services

- [NucBox Four-VM Host Plan](docs/03_Docker_and_Public_Services/01_NucBox_Docker_Host_Plan.md)
- [Public Projects and Cloudflare Tunnel](docs/03_Docker_and_Public_Services/02_NGINX_Reverse_Proxy_and_Public_Services.md)
- [Portfolio Deployment and Validation — December 23, 2026](docs/03_Docker_and_Public_Services/05_Portfolio_Update_and_Validation_2026-12-23.md)
- [Nextcloud Server Plan](docs/03_Docker_and_Public_Services/03_Nextcloud_Server_Plan.md)
- [Jellyfin Server Plan](docs/03_Docker_and_Public_Services/04_Jellyfin_Server_Plan.md)

### SOC, testing, and operations

- [Wazuh SOC Monitoring and Validation](docs/04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md)
- [Suricata Rule Validation — December 18, 2026](docs/04_SOC_and_Monitoring/02_Suricata_Rule_Validation_2026-12-18.md)
- [SOC Investigation — Blocked Outbound Firefox Communication (December 24, 2026)](docs/04_SOC_and_Monitoring/03_SOC_Investigation_Firefox_Outbound_Block_2026-12-24.md)
- [Attack Lab Plan](docs/05_Attack_Lab_and_Detections/01_Attack_Lab_Plan.md)
- [Hardening, Backup, and Operations](docs/06_Hardening_Backup_and_Operations/01_Hardening_Backup_and_Operations.md)
- [WAN Attack-Surface Validation — December 17, 2026](docs/06_Hardening_Backup_and_Operations/02_WAN_Attack_Surface_Validation_2026-12-17.md)
- [Infrastructure Resource Utilization Baseline — December 22, 2026](docs/06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md)
- [Interim Backup Validation — December 23, 2026](docs/06_Hardening_Backup_and_Operations/04_Interim_Backup_Validation_2026-12-23.md)
- [Management VLAN Access Troubleshooting — September 23, 2026](docs/06_Hardening_Backup_and_Operations/incidents/2026-09-23-mgmt-to-legacy-management-access.md)
- [Planning Milestone](docs/07_Portfolio_Deliverables/01_Portfolio_Case_Study_Planning_Milestone.md)
- [Implementation Milestone](docs/07_Portfolio_Deliverables/03_Portfolio_Case_Study_Implementation_Milestone.md)
- [Lessons Learned](docs/07_Portfolio_Deliverables/02_Lessons_Learned.md)
- [Sources and Documentation Links](docs/08_References/Sources_and_Documentation_Links.md)

## Responsible use

Testing is limited to systems and networks owned by the operator or explicitly authorized for testing. Intentionally vulnerable targets remain isolated. Planned controls are not treated as verified until implementation evidence is captured.
