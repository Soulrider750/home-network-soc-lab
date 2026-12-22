# Implementation Progress: Core Network and Pre-VLAN Preparation

> Dated implementation updates below preserve the original September 22 snapshot. See the [December 17 progress and validation checkpoint](06_Progress_and_Validation_2026-12-17.md) for consolidated service and security validation and the [December 22 infrastructure resource baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md) for measured normal-operation capacity.

> Historical snapshot from September 22. For the later completed stage and reviewed Parrot evidence, see the [September 23 Stage 3 completion record](04_Stage_3_Completion_2026-09-23.md).

**Updated:** September 22, 2026

**Current stage:** Stage 3 — VLAN segmentation and new SSIDs

**Stage status:** In progress; Step 1 complete

## Deployment status

| Milestone | Status |
|---|---|
| OPNsense preparation and initial configuration | Complete |
| Initial OPNsense backup and restoration test | Validated |
| Core network cutover | Complete |
| Household migration to the Omada AP | Validated |
| Pre-VLAN backups and inventory | Complete |
| Direct recovery access | Tested |
| VLAN segmentation and firewall isolation | Planned |
| New SSIDs and device migration | Planned |
| Omada Controller migration | Planned |
| NucBox virtual machines and application services | Planned |
| SOC monitoring and detection validation | Planned |

Implementation and test results in this report were recorded by the project owner. Planned capabilities are not presented as deployed.

## Firewall preparation and recovery

OPNsense was installed and configured on the Protectli V1410. The ISP connection uses DHCP. A static public IP address was requested but was not available. Although the assigned WAN address has remained stable, it is treated as dynamic.

Parrot OS is the primary administration device. An initial OPNsense configuration backup was saved to the administration machine and copied to external storage. A full configuration restoration using that backup completed successfully.

The restoration validates the Stage 1 OPNsense recovery procedure. The newer pre-VLAN backups have not been separately restore-tested.

## Core network and wireless cutover

Household devices were migrated to the Omada AP using the previous network’s SSID and password. Multiple devices connected successfully.

The current network remains flat while the segmented replacement networks are prepared. The Omada switch and AP operate in standalone mode. Migration to an Omada Controller is planned as a separate change.

## Performance baseline

**Test date:** September 22, 2026

**Test service:** [Measurement Lab](https://www.measurementlab.net/)

| Connection | Download | Upload | Latency |
|---|---:|---:|---:|
| Wired | 898.45 Mbps | 39.51 Mbps | 14 ms |
| Wireless | 758.75 Mbps | 39.34 Mbps | 15 ms |

The wireless test used the **5 GHz band**, with the client approximately **5 feet from the AP**. Speeds are reported in megabits per second.

These measurements establish an observed internet-performance baseline before VLAN segmentation. They do not measure inter-VLAN throughput or validate firewall isolation.

The test-client model and adapter details were not recorded in this report. Future comparisons should record those details and use comparable test conditions.

## Pre-VLAN preparation

Stage 3, Step 1 is complete. Separate encrypted configuration backups were exported for:

- OPNsense.
- The Omada switch.
- The Omada AP.

Copies are retained privately on the Parrot OS administration device and an external 2 TB Seagate drive.

Current management addresses, firmware versions, physical port roles, performance measurements, and recovery access were recorded before VLAN changes.

Raw configuration exports, encryption passwords, credentials, and public WAN addressing are excluded from this repository.

## Equipment and installed versions

| Component | Role | Installed version |
|---|---|---|
| Protectli V1410 | OPNsense firewall and router | OPNsense `26.7.4-1` |
| Omada SG3210XHP-M2 | Managed switch and AP power | Firmware `3.0.29` |
| Omada EAP723 / BE5000 | Household wireless access | Firmware `1.2.4` |
| Parrot OS device | Primary administration and testing | Not recorded |
| GMKtec NucBox | Planned virtualization and application host | Not recorded |
| External 2 TB Seagate drive | Secondary backup storage | Not applicable |

Versions reflect the recorded state on September 22, 2026.

## Current management addresses

| Device | Management address |
|---|---|
| OPNsense | `10.255.250.1` |
| Omada AP | `10.255.250.181` |
| Omada switch | `10.255.250.153` |

These private addresses describe the current flat network. They will be updated as management services move to the planned Management VLAN.

Network-based management through these addresses is distinct from direct local console access.

## Confirmed physical port roles

### Protectli V1410

| Physical port | Current role | Status |
|---|---|---|
| Port 1 | LAN | In use |
| Port 2 | WAN | In use |
| Port 3 | Direct recovery access | Tested |
| Port 4 | Unused | Proposed VLAN trunk |

OPNsense interface names have not yet been reliably mapped to the physical ports. No `igc` identifier is asserted in this report. The interface corresponding to physical port 4 must be verified before creating the VLAN trunk.

### Omada switch

| Physical port | Confirmed role | Status |
|---|---|---|
| Port 7 | Direct management/recovery access | Tested |

Other switch-port assignments remain defined in the planning documentation until their actual connections are recorded and verified.

The tested recovery ports must be accounted for before applying the proposed VLAN port map.

## Recovery resources and validation

| Resource | Purpose | Recorded result |
|---|---|---|
| Parrot OS device | Administration and primary backup storage | Encrypted backups retained |
| External 2 TB Seagate drive | Additional backup copy | Encrypted backups retained |
| Omada switch port 7 | Direct management/recovery access | Access tested successfully |
| Protectli physical port 3 | Direct management/recovery access | Access tested successfully |
| Monitor | Local console access for OPNsense and NucBox | Available |
| Initial OPNsense backup | Configuration recovery | Full restoration completed successfully |

Successful access through the recovery ports does not constitute a restoration test of the switch or AP backups.

## Wireless migration decision

The segmented networks will use completely new SSIDs. The existing household SSID will remain available temporarily while the new networks are configured and tested.

Devices will move to their assigned networks in groups. The old SSID will be retired after all required devices have migrated and normal connectivity has been verified.

The planned SSID-to-VLAN mappings remain design targets until configuration and isolation testing are complete.

## Validation record

| Check | Result |
|---|---|
| Initial OPNsense configuration restoration | Passed |
| Separate encrypted pre-VLAN exports | Complete for OPNsense, switch, and AP |
| Backup copies on administration device and external drive | Complete |
| Switch port 7 recovery access | Passed |
| Protectli physical port 3 recovery access | Passed |
| Multiple household wireless clients | Connected successfully |
| Wired internet performance | Baseline recorded |
| Wireless internet performance | Baseline recorded |
| VLAN addressing and DHCP | Not yet tested |
| Inter-VLAN isolation | Not yet tested |
| Restricted infrastructure management | Not yet tested |
| Omada Controller adoption | Not yet performed |

## Next implementation checkpoint

The next checkpoint is to identify the OPNsense interface associated with unused physical port 4 and confirm the switch connections while preserving the tested recovery paths.

Subsequent work includes VLAN interfaces, DHCP and DNS configuration, firewall policies, switch VLAN membership, new SSIDs, and device migration. Each network will be tested for correct addressing, internet access, and intended isolation before being marked validated.

After segmentation is complete, updated configuration backups and sanitized validation results will be added to the project record.

## December 16, 2026 implementation update

| Area | Latest recorded progress |
|---|---|
| Core network | The owner reported Stage 3 VLAN and SSID cutover complete. The completion record includes the reviewed configuration and access evidence. [Stage 3 completion](04_Stage_3_Completion_2026-09-23.md) |
| Public Projects · VM 100, VLAN 81 | The portfolio and KEV dashboard run on Proxmox with separate outbound Cloudflare Tunnel connectors. The public KEV metadata endpoint returned HTTP `200` after the KEV connector logging rollout. [NucBox deployment checkpoint](05_NucBox_and_Service_Deployment_2026-12-09.md) · [Wazuh monitoring plan](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md#kev-tunnel-monitoring) |
| Nextcloud · VM 101, VLAN 80 | Private HTTPS worked from Trusted and through the dedicated OpenVPN connection. The owner verified Finder test-folder sync and opened the uploaded file on Android. [Nextcloud deployment record](05_NucBox_and_Service_Deployment_2026-12-09.md#private-nextcloud-deployment) |
| Jellyfin · VM 102, VLAN 30 | Initial setup and a private admin sign-in from wired ParrotOS passed. VM 102 was stopped pending NAS storage and library setup. [Jellyfin setup](../03_Docker_and_Public_Services/04_Jellyfin_Server_Plan.md) |
| Wazuh · VM 103, VLAN 70 | Wazuh 4.14.11 is deployed on the NucBox. Dashboard access worked from the approved wired ParrotOS workstation. New manager-local alerts show the corrected hostname `soc-wazuh`. [Wazuh monitoring plan](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md) |

### Verified Wazuh telemetry

| Source | Verified alert |
|---|---|
| OPNsense `filterlog` | TCP syslog reached VM 103. Rule `100100` recorded the approved dashboard HTTPS connection. |
| OPNsense Suricata · IoT VLAN 50 | A routed HTTPS request to the public KEV endpoint returned HTTP `200`. The owner matched the `IoT IDS pilot test` alert in OPNsense to the Threat Hunting alert for Wazuh rule `100105` at level `3`, then restored the original pilot rule. [IoT IDS pilot](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md#iot-vlan-50-ids-pilot) |
| VM 100 Linux authentication | Agent `public-projects` reported the test `sudo` command under rule `5402`. |
| Portfolio and KEV NGINX | Rule `31101` recorded the portfolio `404` and KEV `403` access tests. The separate NGINX error tests fired `100101` for the portfolio and `100102` for KEV, each at level `3`. |
| KEV refresh | Manual and scheduled success events fired `100103` at level `3`. The scheduled alert was recorded at `05:30:08` on December 16. |
| KEV Cloudflare connector | A live edge registration fired `100104` at level `3` from the `cloudflared-kev` journal stream. |

Keep `/etc/kev-dashboard/compose.logging.yaml` in future KEV `web` and `tunnel` recreations to retain the `nginx-kev` and `cloudflared-kev` journal tags. [KEV deployment instructions](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md#keep-the-kev-journald-override-on-future-deployments)

### Open implementation work

- **IoT IDS.** The [December 17 pilot baseline](#december-17-2026-iot-ids-baseline) and [ET Open/botcc observation review](#iot-ids-et-openbotcc-observation-review) are complete. Follow up on the coverage gap found in the [December 18 rule validation](#december-18-2026-wazuh-suricata-rule-validation), correlate the first genuine feed alert in Wazuh, and evaluate `ET Open/compromised` as the next alert-only feed.
- **SOC operations.** Extend log coverage to Proxmox and the private service VMs, then validate Docker lifecycle events, file integrity monitoring, log retention, and an off-host SOC configuration restore.
- **Jellyfin.** Mount the NAS share, add the media library, and verify playback and isolation for approved Trusted and Media clients. [Jellyfin follow-up](../03_Docker_and_Public_Services/04_Jellyfin_Server_Plan.md)
- **Network and recovery.** Finish the broader cross-zone and Guest peer-isolation tests, Omada Controller adoption and recovery validation, and the Proxmox restart and supplemental peak-workload checks (the sampled resource baseline is recorded below). Record the scope of the reported Nextcloud restore. [Deployment follow-up](05_NucBox_and_Service_Deployment_2026-12-09.md#remaining-work)

## December 17, 2026 IoT IDS baseline

OPNsense recorded five test alerts and zero routine alerts on VLAN 50 from December 16 at 15:00 to December 17 at 15:00, with only `IoT IDS pilot test` enabled. A Threat Hunting search around the OPNsense timestamp confirmed the routed KEV alert under Wazuh rule `100105` at level `3`. [IoT IDS pilot](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md#iot-vlan-50-ids-pilot)

## December 18, 2026 Wazuh Suricata rule validation

The owner confirmed the existing Suricata decoder and pilot rule configuration, the historical pilot match (`100105`, level `3`), and the expected EVE field extraction in Wazuh Ruleset test. A synthetic ET BOTCC-style sample decoded successfully but did not match an alerting rule. No genuine ET detection or live ingestion failure was demonstrated. At the time, deployment of the proposed general Suricata alert rule was deferred until the observation period and prerequisite checks concluded. [Detailed validation record](../04_SOC_and_Monitoring/02_Suricata_Rule_Validation_2026-12-18.md)

## IoT IDS ET Open/botcc observation review

The owner completed the VLAN 50 alert-only review. `ET Open/botcc` was enabled and loaded, Suricata recorded successful rule reloads, and the temporary expansion signature was disabled. OPNsense showed zero genuine botcc detections. The seven-day Threat Hunting review showed only test alerts, including the December 19 expansion test under rule `100106` at level `3`. The first genuine feed alert in Wazuh remains pending. [Wazuh monitoring plan](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md#et-openbotcc-observation-review)

## December 22, 2026 infrastructure resource baseline

The owner supplied read-only Proxmox, Wazuh and OPNsense configuration and utilization evidence during ordinary operation. All seven planned collection stages are represented; no stress tests, restarts or configuration changes were performed as part of the assessment.

| Area | Observed result |
|---|---|
| Proxmox | CPU generally below 0.5% in the day view; host RAM 17.69/31.12 GiB used (approximately 57%) and about 13 GiB available; no swap use. Root storage approximately 10% used; local-lvm 13.8% used. Brief I/O-pressure peaks without sustained pressure. |
| VM allocation | VM 100, VM 101 and VM 103 running (10 vCPUs, 16 GiB RAM allocated in total); VM 102 stopped. Only VM 100 has start-at-boot enabled. |
| Wazuh guest | 99–100% CPU idle during a short sample; 4.5 GiB available RAM; root filesystem 28% used. Manager, indexer, dashboard and Filebeat active. |
| Wazuh indexer | Single-node yellow cluster: all 74 primary shards active, seven replicas unassigned. Nine observed daily alert indices green. No ISM policies or managed alert indices returned. |
| OPNsense | Stable sampled resource use; typical combined CPU utilization roughly 13–17% and representative historical free memory around 79%. Implausible temperature reading requires verification. |

The measured resource headroom is sufficient for the sampled normal workload; no immediate capacity upgrade is indicated. Open operational work includes verified alert-index retention and recovery, VM startup dependencies and restart validation, separate backup coverage for Nextcloud's external data disk, firewall thermal reporting, and longer-duration/peak workload capacity checks. Active Wazuh services and available indices are not proof of complete event ingestion. See the [full resource assessment and follow-up register](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md).

This resource assessment is distinct from the completed IoT IDS observation review above; the first genuine botcc alert and broader Wazuh rule coverage still require validation.
