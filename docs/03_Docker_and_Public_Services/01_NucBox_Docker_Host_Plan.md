# Proxmox Four-VM Host Plan

## Status and scope

**December 30, 2026 checkpoint:** All four planned persistent virtual machines (VMs) are provisioned. Public projects, Nextcloud and Wazuh are operational; the media VM remains stopped pending NAS deployment. Selected guest/application access and SOC telemetry were verified. See the [December 9 deployment record](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md), [December 22 resource assessment](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md) and [December 28–30 validation checkpoint](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md). This document uses logical roles rather than live host identifiers or network assignments.

The host has a multicore processor with hardware virtualization support, 32 GB RAM and approximately 1 TB SSD storage. These resources are shared across the hypervisor and four guests. Measure Wazuh indexing and retention, Nextcloud storage growth, Jellyfin transcoding, backup size, and total host headroom before committing to simultaneous operation. An Omada management container remains planned.

## Host and VM layout

Proxmox VE management is restricted to the management zone. Docker Compose runs inside the Linux application VMs, not directly on the hypervisor.

| Logical guest | Workloads | Purpose and access |
|---|---|---|
| Public projects | CISA KEV dashboard, portfolio, NGINX origins, separate outbound Cloudflare Tunnel connectors | Public sites exposed by outbound tunnels only; application data isolated from private services |
| Private file service | Nextcloud, MariaDB, Redis, Caddy | Private HTTPS from authorized clients or the dedicated private-service VPN |
| Media services | Jellyfin and potential private services | Initial private sign-in verified; stopped until NAS storage is available; playback capacity untested |
| SOC | Wazuh manager, indexer, dashboard and supporting components | Approved administration and narrowly scoped ingestion; selected application and IDS telemetry verified |

The Omada Controller is planned in a dedicated management-zone container, not within an application VM. Capacity and deployment compatibility still need verification. Isolated temporary Attack Lab systems are outside the four persistent guest roles.

### Recorded guest allocation

The December 22 read-only baseline recorded the running guests with a combined 10 vCPUs and 16 GiB of configured RAM. All four configured guests together would allocate 12 vCPUs and 20 GiB. These are allocations, not measured use or guaranteed concurrent capacity. The file-service VM has a separate physical data attachment excluded from ordinary VM-image backup; its independent application-consistent backup and recovery path must be tested.

### December 22 host resource baseline

- CPU usage was generally below 0.5% in the day graph with brief higher spikes; no sustained bottleneck was visible in the captured sample.
- Approximately 13 GiB of usable host RAM was available and no swap was used.
- Host system storage was roughly 10% used and the VM storage pool roughly 14% used. Brief, isolated I/O-pressure peaks were observed without sustained CPU or memory pressure.
- Wazuh reported approximately 4.5 GiB available RAM, low CPU activity and no active swapping during the short sample; four core services were active. This does not establish complete ingestion.
- No immediate capacity upgrade was justified by the measured normal workload. Longer workload histories, peak demand, reactivation of media services and expanded telemetry remain relevant measurement tasks.

See the [detailed resource baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md). Earlier application-level operation after guest-level changes does not demonstrate full-host restart or recovery.

### December 30 startup configuration

All three operational guests now start automatically, with staged startup prioritizing monitoring and separating application launches. The media VM remains manual. The Wazuh service units and application VM Docker services are enabled; the reviewed production containers have restart policies that respect intentional stops. Nextcloud's persistent Docker mount dependency was verified, but boot with the physical data attachment missing and full-host startup/recovery have not been tested.

## Supporting and optional services

| Item | Status |
|---|---|
| NGINX and Cloudflare connectors | Public projects VM |
| Nextcloud database and cache | Private file-service VM |
| Wazuh components | Deployed in SOC VM; [monitoring evidence](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md) |
| Omada Controller | Planned dedicated management container |
| AdGuard DNS, Uptime Kuma, additional blocking/failure detection | Potential later additions; scope, capacity and policy decisions first |
| Suricata/Zeek | Suricata alert-only pilot on one monitored zone; wider sensing and Zeek prospective |

## One-NIC network design

The single hypervisor network link connects to the managed switch. A VLAN-aware bridge presents the application guests with their designated logical zones while keeping hypervisor management separately restricted. OPNsense provides routed enforcement between zones; the hypervisor, switch and Docker host must not bypass that boundary through unauthorized routing or multi-homing.

VLAN and VM isolation reduce cross-service exposure, but all guests share one physical failure domain. Same-host container traffic or traffic on a single local segment may not traverse OPNsense; scope logging, management and application policies separately. Public application workloads should have no private application data mounts. The dedicated file-service VPN is not an administrative path.

## Data and operations boundaries

- Isolate per-guest application configuration, data and credentials.
- Maintain independent, encrypted off-host backups of VM configuration, guest data and application-consistent datasets.
- Checksum-verified archives and December 30 decrypt/readability checks are not demonstrations of full restoration; test isolated restores and public tunnel/application recovery separately.
- Restrict hypervisor, SSH, Docker, Wazuh and application administration to approved management paths.
- Keep telemetry paths narrowly scoped. Onboarding and end-to-end alerts are verified for selected public-project and firewall/IDS sources; other guest and host sources remain to be validated.
- All four virtual NIC firewall flags were recorded as enabled in the earlier baseline; flags alone do not establish effective filtering. Continue measuring isolation, boot recovery and operational service readiness.

## Later host migration

A second physical machine remains a possible option if capacity measurements or separation requirements warrant it. Keep public workloads portable so they can be migrated while independently revalidating tunnel destinations, firewall isolation, public access, telemetry and backups before retiring the previous deployment.
