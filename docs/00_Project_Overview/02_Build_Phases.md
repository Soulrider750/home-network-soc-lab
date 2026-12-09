# Build Phases and Step-by-Step Plan

The four-VM architecture is the target. The [December 9 deployment checkpoint](05_NucBox_and_Service_Deployment_2026-12-09.md) records which parts of the plan have been delivered and tested. The implementation stages in the history use separate numbering for preparation and cutover.

## Phase 1: Confirm the design

- Record the exact NucBox SKU and verify the stated Intel Core i9-13900HK, 32 GB DDR5 RAM, 1 TB SSD, virtualization support, usable storage, backup capacity, and headroom for Wazuh indexing, Jellyfin transcoding, and the Omada Controller container.
- Confirm the OPNsense, Omada switch, AP, trunk port, domain, and DNS inventory.
- Reserve VLAN 81 (`10.10.81.0/24`) for public projects; retain VLANs 80, 30, 70, and 10 for Nextcloud, internal services, SOC, and management.
- Save the current topology and firewall plan. A static public IP is not required for the planned public-project tunnel.

## Phase 2: OPNsense and switching

The [Stage 3 record](04_Stage_3_Completion_2026-09-23.md) documents the VLAN and SSID cutover, configuration backups, and outstanding cleanup checks.

- Configure OPNsense WAN, trunk, VLAN gateways, DHCP/DNS, VPN, and default-deny inter-VLAN rules, including VLAN 81.
- Configure Omada switch Port 3 as the NucBox trunk for VLANs 10, 30, 70, 80, and 81; map SSIDs and access ports. Reserve a Management VLAN address for the Omada Controller container.
- Validate each zone's addressing, allowed traffic, denied traffic, and OPNsense logs before hosting services.
- Export OPNsense and Omada configuration backups.

## Phase 3: NucBox hypervisor and VMs

Proxmox, the VLAN-aware bridge, and the Public Projects and Nextcloud VMs are in service. The Media/internal-services VM has been provisioned on VLAN 30 and is stopped pending NAS storage. Host restart behavior, capacity for remaining workloads, and Omada Controller adoption are open.

- Install and harden a virtualization platform such as Proxmox VE; keep management on VLAN 10 only.
- Configure a VLAN-aware virtual bridge on the single NucBox Ethernet trunk. Give each application VM only its assigned VLAN.
- Create the Public-projects, Nextcloud, Media/internal-services, and SOC VMs in stages. Size each from measured use and available host capacity.
- Install and harden guest operating systems, then Docker Compose inside the VMs as needed. Keep per-VM credentials, data, and configuration separate.
- Deploy the Omada Controller in a dedicated NucBox management container on VLAN 10 after validating resource headroom; restrict its UI to approved admin/VPN paths. Back up switch/AP settings, adopt one device at a time, and revalidate trunks, SSIDs, DHCP, and management reachability.

## Phase 4: Private applications and SOC

Nextcloud is deployed with its database and cache in VM 101. Trusted HTTPS and dedicated OpenVPN access passed the initial client tests. Jellyfin is installed in VM 102, and the owner verified the setup wizard and admin sign-in from ParrotOS.

- Mount the NAS share for VM 102, add the Jellyfin libraries, and test local playback for approved Trusted and Media clients. Evaluate VPN playback separately.
- Deploy Wazuh in the SOC VM and onboard OPNsense, the hypervisor, guests, NGINX, applications, and Docker events through narrow log-ingestion rules.
- Test private access, blocked public access, guest boundaries, and backup/restore for each workload.

## Phase 5: Public projects

The portfolio and KEV dashboard moved to VM 100 during the hypervisor rollout. Both public HTTPS sites passed checks through their separate outbound Cloudflare Tunnel connectors. The KEV manual refresh passed and the timer was enabled.

- Confirm scheduled refresh execution, origin and application logs, recovery coverage, and blocked access from VLAN 81 into personal-data and management zones.

## Phase 6: Security validation and portfolio evidence

- Verify off-LAN VPN-only access and allowed local paths for private applications. Verify management-only paths for Wazuh, infrastructure, and the Omada Controller. Test controller backup/restore and device adoption recovery.
- Run authorized, controlled Attack Lab tests against approved targets, with temporary test resources separate from the four service VMs.
- Capture sanitized firewall, tunnel, VM, application, Wazuh, and restore evidence.
- Document deviations, measured capacity, recovery limits, and lessons learned.

## Later option

Consider a second host such as a ThinkCentre when measured capacity, independent maintenance, or stronger physical separation warrants it. Keep the Public-projects VM and its VLAN policy portable so its host can change without redesigning the public URLs.
