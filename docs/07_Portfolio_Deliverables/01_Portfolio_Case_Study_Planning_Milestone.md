# Portfolio Case Study — Planning Milestone

**Project:** Segmented Home Network and SOC Monitoring Lab. This historical case study records the design decisions behind the four-VM architecture; see the [latest operational checkpoint](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md) for implementation status.

## Problem and proposed solution

A flat home network gives unrelated endpoints and workloads more access to each other than they need. The design separates personal devices, public projects, private applications, monitoring, administration and controlled test systems using OPNsense-routed VLANs and managed switching/wireless.

Four persistent Proxmox roles were chosen: public projects, private Nextcloud, media/Jellyfin, and SOC/Wazuh. Docker runs inside application guests. A VLAN-aware virtual bridge and physical trunk carry the segmented roles, with the firewall controlling routing. Public content uses outbound tunnels; private data stays behind authorized local and VPN paths. Centralized network administration was planned separately.

## Planning deliverables

- Logical role placement and trust-boundary matrix.
- Firewall, switch, wireless and controller design.
- Public/private service access and Wazuh monitoring plans.
- Build phases, authorized tests, restoration and capacity criteria.

## Tradeoffs and follow-up

VMs, VLANs and container boundaries offer logical separation, but all workloads share the physical host's storage and outage risk. Same-zone and host-local traffic may bypass the routed firewall. Backup verification, isolated recovery, measured workload capacity and controlled acceptance tests were therefore explicit milestones rather than presumed results.

The design evolved into the [December 9 deployment checkpoint](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) and subsequent [implementation case study](03_Portfolio_Case_Study_Implementation_Milestone.md).
