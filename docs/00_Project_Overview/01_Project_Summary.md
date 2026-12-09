# Project Summary

## Purpose

This project builds a segmented home network and SOC monitoring lab that supports normal home use and public portfolio projects. The network design separates personal devices, media clients, guests, IoT devices, management interfaces, public sites, private applications, SOC tools, and attack-testing systems by trust level.

## Goals

1. Build the network with OPNsense, a managed Omada switch, VLAN-mapped wireless SSIDs, and the Omada Controller on Management VLAN 10.
2. Use default-deny routing between security zones.
3. Run four persistent VMs on the NucBox: Public projects, Nextcloud, Media/internal services, and SOC.
4. Host the CISA KEV dashboard and personal portfolio in the Public-projects VM on VLAN 81, reached through its own outbound Cloudflare Tunnel.
5. Keep Nextcloud on VLAN 80 and Jellyfin on VLAN 30 private to approved local/VPN users.
6. Centralize logs and controlled detection evidence in Wazuh on VLAN 70.
7. Document implementation, validation, backup restoration, and lessons learned without presenting planned work as deployed.

## Planned architecture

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

Docker Compose runs inside the deployed application VMs. The Omada Controller is planned in a separate NucBox management container on VLAN 10, pending resource validation. Attack Lab test VMs are temporary resources outside the four persistent NucBox VM roles.

## Implementation status

The NucBox runs Proxmox with three provisioned guests. Public Projects serves the portfolio and KEV dashboard from VLAN 81. Nextcloud serves Trusted and dedicated VPN clients from VLAN 80. Jellyfin passed initial setup and admin sign-in on VLAN 30. Its VM is stopped until a NAS is available for the media library. Wazuh and the Omada Controller remain planned. See the [December 9 deployment checkpoint](05_NucBox_and_Service_Deployment_2026-12-09.md) for tests and remaining work.
