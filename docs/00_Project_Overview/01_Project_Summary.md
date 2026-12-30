# Project Summary

## Purpose

Build a segmented home network and SOC monitoring lab that supports ordinary home use and cybersecurity portfolio projects. Separate device and service trust levels, apply least-privilege routed policy, monitor selected security events, and validate recoverability.

## Design and implementation

| Layer | Role and status |
|---|---|
| OPNsense | Routed firewall, VLAN policy, DHCP/DNS, VPN and firewall/IDS logging; deployed |
| Omada switching and wireless | Segmented wired and wireless access; standalone operation verified; centralized controller adoption planned |
| Proxmox | A VLAN-aware virtualized host with dedicated service roles and restricted management; deployed |
| Public projects | Personal portfolio and KEV dashboard with independent outbound Cloudflare Tunnel connectors; deployed |
| Private cloud | Nextcloud, database, cache and private HTTPS proxy; approved local and dedicated VPN access |
| Media | Jellyfin initialized; VM paused pending NAS storage; playback not yet verified |
| SOC | Wazuh manager, indexer and dashboard with selected firewall, Linux, application, refresh, connector and routed IDS events verified |
| Attack Lab | Temporary isolated test systems; reserved role, not a deployed vulnerable service |

The four permanent VMs share one physical host, so logical separation is not independent hardware resilience. Same-zone or local container traffic need not traverse the routed firewall. See the [logical topology](../01_Network_Design/01_Final_Logical_Topology.md) and [policy design](../01_Network_Design/03_Firewall_Rule_Matrix.md).

## Latest operational checkpoint — December 30, 2026

Selected cross-zone and VPN access behavior was validated; some negative-path outcomes lacked matching firewall evidence. Internal IPv6 observations were link-local, but independent WAN-facing IPv6 verification and Media IPv4/Guest peer-isolation tests remain open. Public routes redirected to HTTPS and both TLS 1.2 and 1.3 negotiated successfully; legacy-version rejection, HSTS and certificate-validated origin HTTPS remain to be assessed.

Wazuh vulnerability-feed refreshes succeeded. All 16 observed daily alert indices were green; cluster health remained yellow with 97 active primaries and seven unassigned replicas. One sampled replica allocation was explained by single-node placement. No ISM retention policy or managed alert index was reported. The earlier IDS synthetic positive and negative controls remain verified, not proof of genuine feed detections or general detection efficacy.

Automatic startup was configured for the operational VMs, prioritizing SOC, public projects and Nextcloud, and the existing private-data mount requirement was verified. The media VM remains manual. No host reboot or measured readiness test was performed.

The December 23 encrypted off-host host configuration and four VM system-disk artifacts passed checksum, decryption and archive-readability checks. The separate Nextcloud physical data disk itself remains outside the VM image; the embedded application-data archive needs independent extraction and matching restore verification. Wazuh configuration and index recovery, new backup execution, automation and isolated recovery also remain open.

[December 28–30 evidence and next-stage backlog](08_Progress_and_Validation_2026-12-30.md).

## Capacity and deployment priorities

The December 22 baseline established sampled normal-operation headroom (host RAM approximately 57% used and low typical CPU utilization). This does not establish peak-load capacity or justify unconditional new workload placement. Near-term work is recovery and remaining acceptance tests, rather than expanding the environment prematurely.

See [build phases](02_Build_Phases.md), [resource baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md), and [operations plan](../06_Hardening_Backup_and_Operations/01_Hardening_Backup_and_Operations.md).
