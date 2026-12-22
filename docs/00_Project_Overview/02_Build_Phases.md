# Build Phases and Step-by-Step Plan

All four persistent VMs are now provisioned; service readiness varies. The [December 22 infrastructure resource baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md) records measured normal-operation headroom and open capacity/recovery work. The [December 17 progress checkpoint](06_Progress_and_Validation_2026-12-17.md) summarizes service and security validation evidence, and the [December 9 deployment checkpoint](05_NucBox_and_Service_Deployment_2026-12-09.md) preserves the initial service rollout. The implementation stages in the history use separate numbering for preparation and cutover.

## Phase 1: Confirm the design — resource baseline recorded; expanded-load checks open

- The December 22 baseline confirmed the Intel Core i9-13900HK (14 physical cores, 20 logical CPUs), approximately 31.12 GiB usable host RAM, VT-x support, and low sampled CPU and storage utilization. Record the exact NucBox SKU and verify backup capacity and headroom during expanded Wazuh indexing, Jellyfin transcoding, and Omada Controller workloads before capacity commitments.
- Confirm the OPNsense, Omada switch, AP, trunk port, domain, and DNS inventory.
- Reserve VLAN 81 (`10.10.81.0/24`) for public projects; retain VLANs 80, 30, 70, and 10 for Nextcloud, internal services, SOC, and management.
- Save the current topology and firewall plan. A static public IP is not required for the planned public-project tunnel.

## Phase 2: OPNsense and switching — cutover complete; retesting open

The [Stage 3 record](04_Stage_3_Completion_2026-09-23.md) documents the VLAN and SSID cutover, configuration backups, and outstanding cleanup checks.

- Configure OPNsense WAN, trunk, VLAN gateways, DHCP/DNS, VPN, and default-deny inter-VLAN rules, including VLAN 81.
- Configure Omada switch Port 3 as the NucBox trunk for VLANs 10, 30, 70, 80, and 81; map SSIDs and access ports. Reserve a Management VLAN address for the Omada Controller container.
- Validate each zone's addressing, allowed traffic, denied traffic, and OPNsense logs before hosting services.
- Export OPNsense and Omada configuration backups.

## Phase 3: NucBox hypervisor and VMs — four VMs created

Proxmox, the VLAN-aware bridge, and the Public Projects and Nextcloud VMs are in service. The Media/internal-services VM was stopped pending NAS storage at the last recorded check. Wazuh is running on VM 103, VLAN 70. The December 22 baseline found adequate headroom for the running workloads; VM 100 alone had start-at-boot enabled. Host restart behavior, peak capacity for remaining workloads, and Omada Controller adoption are open.

- Proxmox VE is installed with management on VLAN 10; continue hardening and verify management-only reachability.
- A VLAN-aware virtual bridge is configured on the single NucBox Ethernet trunk; retest each guest’s assigned VLAN and isolation.
- All four VMs are created. On December 22 the three running VMs had 10 vCPUs and 16 GiB RAM allocated in total. Host RAM usage was about 57%, with approximately 13 GiB available and no swap usage. No immediate resizing is indicated for sampled normal use; review longer per-VM CPU histories and peak workload capacity before expansion. [Measured resource baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md)
- Install and harden guest operating systems, then Docker Compose inside the VMs as needed. Keep per-VM credentials, data, and configuration separate.
- Deploy the Omada Controller in a dedicated NucBox management container on VLAN 10 after validating controller-specific resource headroom; restrict its UI to approved administrative paths; any remote administration VPN requires separate authorization and validation. Back up switch/AP settings, adopt one device at a time, and revalidate trunks, SSIDs, DHCP, and management reachability.

## Phase 4: Private applications and SOC — Nextcloud active; Jellyfin paused; SOC alert-only pilot

Nextcloud is deployed with its database and cache in VM 101. Trusted HTTPS and dedicated OpenVPN access passed the initial client tests. Jellyfin is installed in VM 102, and the owner verified the setup wizard and admin sign-in from ParrotOS.

- Mount the NAS share for VM 102, add the Jellyfin libraries, and test local playback for approved Trusted and Media clients. Evaluate VPN playback separately.
- Wazuh 4.14.11 is deployed in the SOC VM. OPNsense firewall syslog, IoT IDS, VM 100 authentication, NGINX, KEV refresh and tunnel registration are verified. The December 22 assessment also confirmed that the manager, indexer, dashboard and Filebeat were active; the nine observed alert indices were green, but no ISM policies were configured in the returned evidence. Define retention and recovery coverage before changes. The separate ET Open/botcc observation review is complete; correlate the first genuine feed event and review the existing `100106` expansion test before generalizing alert coverage. Extend log onboarding and tuning to the hypervisor, private guests, Docker events and other sources through narrow ingestion rules.
- Test private access, blocked public access, guest boundaries, and backup/restore for each workload. Verify separate backup and recovery coverage for the Nextcloud external data disk excluded from VM backup.

## Phase 5: Public projects — deployed; release and refresh checked

The portfolio and KEV dashboard moved to VM 100 during the hypervisor rollout. Both public HTTPS sites passed checks through their separate outbound Cloudflare Tunnel connectors. KEV v0.10.0 went live December 11. The manual refresh and December 16 timer-triggered refresh both generated verified Wazuh success alerts.

- Continue monitoring scheduled refresh and origin/app telemetry; validate failure alerts, recovery coverage, and blocked access from VLAN 81 into personal-data and management zones.

## Phase 6: Security validation and portfolio evidence — partial validation

- Verify off-LAN VPN-only access and allowed local paths for private applications. Verify management-only paths for Wazuh, infrastructure, and the Omada Controller. Test controller backup/restore and device adoption recovery.
- The [December 17 external IPv4 baseline](../06_Hardening_Backup_and_Operations/02_WAN_Attack_Surface_Validation_2026-12-17.md) recorded TCP and UDP outcomes, verified private OpenVPN access, and confirmed alerting on repeated WAN blocks.
- Run controlled Attack Lab tests against approved targets, with temporary test resources separate from the four service VMs.
- Capture sanitized firewall, tunnel, VM, application, Wazuh, and restore evidence.
- Document deviations, measured capacity, recovery limits, and lessons learned. The December 22 normal-operation resource baseline is complete for the sampled scope; confirm capacity under expanded workloads and verify VM restart behavior, retention, recovery and sensor reporting separately.

## Later option

Consider a second host such as a ThinkCentre when measured capacity, independent maintenance, or stronger physical separation warrants it. Keep the Public-projects VM and its VLAN policy portable so its host can change without redesigning the public URLs.
