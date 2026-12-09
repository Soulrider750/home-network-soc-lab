# Portfolio Case Study — Revised Planning Milestone

## Project title and status

**Segmented Home Network and SOC Monitoring Lab.** This page records the original four-VM planning milestone. The [December 9 deployment checkpoint](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) records the later Proxmox installation, KEV and portfolio cutover, and private Nextcloud deployment.

## Problem and proposed solution

A flat home network gives unrelated devices and services more access to each other than they need. This design uses OPNsense and Omada VLANs to separate personal devices, public projects, private applications, monitoring, and controlled test systems.

The target includes four persistent NucBox VMs. Public Projects belongs on VLAN 81 and hosts the KEV dashboard and portfolio. Nextcloud belongs on VLAN 80, Media/internal services on VLAN 30, and SOC on VLAN 70. Docker runs inside application VMs. A VLAN-aware bridge and switch trunk connect them, while OPNsense enforces the inter-VLAN policy. Proxmox management stays on VLAN 10.

Each public site uses an outbound Cloudflare Tunnel. Nextcloud uses approved local access and its dedicated VPN. Jellyfin passed private setup and sign-in on VLAN 30. VM 102 is stopped with an empty library while NAS storage is pending. Wazuh and the separate Omada Controller container remain planned, with private administration.

## Planning deliverables

- Four-VM service placement and VLAN 81 public-project zone.
- Revised OPNsense, Omada trunk/controller, firewall, DNS, and access plans.
- Separate public-tunnel, Nextcloud, Jellyfin, and Wazuh plans.
- Build phases, controlled tests, backup and restore requirements.
- Capacity and migration acceptance criteria.

## Key tradeoff and validation

VMs and VLANs give meaningful logical separation, while all four VMs still share a physical NucBox, its storage, and failure risk. The owner-reported Intel Core i9-13900HK, 32 GB DDR5 RAM, and 1 TB SSD are the planning baseline; the exact SKU, usable capacity, and workload headroom remain to be validated. The design does not claim that a VM bridge or Docker network automatically sends same-zone traffic through OPNsense.

The deployment checkpoint records public tunnel responses and Nextcloud VPN results. Further evidence should cover Omada adoption and controller recovery, denied public-to-private traffic, application and Wazuh logs, measured resource use, and off-host recovery scope.

This document describes planning skills. VM deployment, firewall effectiveness, recovery, and detection outcomes become demonstrated skills only after testing and evidence capture.
