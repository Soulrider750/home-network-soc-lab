# NucBox Four-VM Host Plan

## Status and scope

As of December 22, 2026, all four planned persistent VMs have been created on Proxmox; VMs 100, 101 and 103 were running, and VM 102 was stopped at the resource baseline capture. Earlier access checks passed for Public Projects and Nextcloud and the initial Jellyfin setup; media services remain stopped pending NAS storage. Wazuh 4.14.11 is operating in the fourth VM, with selected live application and IoT IDS telemetry verified. The [December 9 checkpoint](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) records the host and service cutovers. The KEV dashboard was subsequently upgraded on December 11; see the [December 17 validation checkpoint](../00_Project_Overview/06_Progress_and_Validation_2026-12-17.md). The table distinguishes implemented roles and observed access paths from remaining validation; it is not a live inventory.

The owner-provided host specifications are an Intel Core i9-13900HK, 32 GB DDR5 RAM, and a 1 TB SSD. The December 22 read-only [resource baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md) verified the i9-13900HK (14 physical cores, 20 logical CPUs, VT-x), 31.12 GiB usable host RAM, storage utilization and current VM configuration. The exact NucBox SKU remains to be recorded. The 32 GB RAM and 1 TB SSD are shared across the hypervisor and four VMs, and would also support the planned Omada management container. Measure Wazuh indexing and retention, Nextcloud storage growth, Jellyfin transcoding and media storage, backup size, and total host headroom before committing to simultaneous operation. Measure capacity during phased activation and before expanding services rather than assuming all workloads fit at once.

## Host and VM layout

Proxmox VE management is on VLAN 10. Docker Compose runs inside the Linux application VMs.

| Persistent VM | Workloads and supporting components | VLAN | Access |
|---|---|---:|---|
| Public Projects, VM 100 | CISA KEV dashboard, portfolio, NGINX origins, and separate outbound Cloudflare Tunnel connectors | 81 | Deployed. Public websites through their outbound tunnels; KEV v0.10.0 owner-confirmed in production December 11. |
| Nextcloud, VM 101 | Nextcloud, MariaDB, Redis, and Caddy | 80 | Deployed. HTTPS from Trusted or the dedicated Nextcloud VPN. |
| Media/internal services, VM 102 | Jellyfin and future private services after individual review | 30 | Initial private sign-in verified on TCP 8096. VM remained stopped at the December 22 baseline, pending NAS storage for the media library. |
| SOC, VM 103 | Wazuh 4.14.11 manager, indexer, dashboard, and supporting components | 70 | Deployed. Dashboard use and selected public-projects/IoT IDS ingestion verified; complete management allow/deny testing remains open. |

The Omada Controller is planned in a dedicated management container on the NucBox, with a VLAN 10 interface and no application VM interface. Its resource allocation and container compatibility still need validation against the actual hardware and selected controller version. Do not give an application VM a VLAN 10 interface merely to host the controller.

Attack Lab test VMs are separate, temporary lab resources and are not part of these four persistent NucBox VMs.

### Recorded guest allocation

The following allocations and runtime states were captured from Proxmox on December 22, replacing the earlier installation-time inventory without changing the VM configurations:

| VM | vCPUs | Allocated RAM (GiB) | Virtual boot disk (GiB) | VLAN | Observed state | Start at boot |
|---|---:|---:|---:|---:|---|---|
| 100 — Public Projects | 4 | 4 | 64 | 81 | Running | Enabled |
| 101 — Nextcloud | 2 | 4 | 64 | 80 | Running | Not enabled |
| 102 — Media/internal services | 2 | 4 | 32 | 30 | Stopped | Not enabled |
| 103 — SOC | 4 | 8 | 100 | 70 | Running | Not enabled |

The running guests have 10 vCPUs and 16 GiB of configured RAM in total; all four configured guests would account for 12 vCPUs and 20 GiB. These are resource allocations, not measured CPU use or guaranteed concurrent-workload capacity. VMs 101 and 103 use fixed memory allocation. Nextcloud has an additional approximately 2 TB external USB data disk attached, excluded from Proxmox VM backups (`backup=0`); validate its independent backup and recovery strategy. The December 9 checkpoint records verified guest-agent installation for VMs 100 and 101 and key-only SSH administration for VM 100. VM 102 runs Ubuntu Server 24.04.

### December 22 host resource baseline

- Proxmox VE 9.2.21; approximately 76 days uptime. CPU usage was 0.09–0.37% in the dashboard captures, generally below 0.5% in the day graph with isolated higher spikes.
- Host memory was 17.69 of 31.12 GiB used (56.85–56.86%); approximately 13 GiB was available and no swap was used.
- Proxmox showed local storage 9.69% used and the VM thin pool 13.80% used. I/O delay was 0% at capture; the history showed brief, isolated I/O-pressure peaks approaching 5%, with no sustained CPU or memory pressure visible.
- Wazuh guest had 4.5 GiB available of 7.8 GiB usable RAM, 28% root filesystem use and 99–100% CPU idle in the short sample. Its four core services were active, but this is not a complete ingestion validation.
- No immediate capacity upgrade is justified by the observed normal workload. Instantaneous per-VM CPU percentages, longer guest utilization histories, peak workload, resource use after reactivating media services, and expanded telemetry/onboarding capacity are unverified. Keep these as measurement follow-ups; no resource or startup configuration was changed by the baseline.

See the [detailed December 22 resource baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md) for measurement scope, indexer findings and remaining checks.

The earlier portfolio health check after a guest reboot and the December 11 KEV upgrade establish application-level operation at those checkpoints; neither establishes full Proxmox host restart and startup-order recovery.

## Supporting and optional services

| Item from the broader plan | Status and placement |
|---|---|
| NGINX and `cloudflared` | Supporting services in the Public-projects VM |
| Nextcloud database and cache | Supporting services inside the Nextcloud VM |
| Wazuh manager, indexer, and dashboard | Deployed inside SOC VM 103; see [SOC monitoring evidence](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md) |
| Omada Controller | Planned dedicated NucBox management container on VLAN 10; validate capacity and compatibility before deployment |
| AdGuard DNS, Uptime Kuma, and CrowdSec/Fail2Ban-style controls | Possible later additions; choose a VM/zone, resource budget, and access policy before deployment |
| Suricata/Zeek sensing | Suricata alert-only IoT VLAN 50 pilot on OPNsense with end-to-end Wazuh alert verified; wider sensing and Zeek remain prospective |

The controller container and these possible later services do not add a fifth persistent NucBox VM to the current plan.

## One-NIC network design

The NucBox's Ethernet link connects to the Omada switch. The target trunk supports VLANs 10, 30, 70, 80, and 81; the December 9 checkpoint records VLAN 10 native/PVID placement and VLAN 81 tagging, plus working application paths for VLANs 30 and 80. The SOC VM now uses VLAN 70; its dashboard and selected ingestion paths have been validated. A VLAN-aware virtual bridge presents the application VMs with their assigned VLANs. Keep the host's management address on VLAN 10 and restrict access to approved administration paths. The dedicated Nextcloud VPN is not an administrative access path; any future management VPN requires separate approval and validation. OPNsense is the gateway and default-deny firewall between VLANs; do not route between security zones on the hypervisor, switch, or Docker host.

VM isolation and separate VLANs reduce cross-service access, but the VMs still share one physical host. Traffic between containers in the **same VM** or devices in the **same VLAN** may never cross OPNsense. Avoid multi-homing the public VM into personal or management VLANs. Use narrowly scoped firewall rules for logging, monitoring, updates, and administration.

## Data and operations boundaries

- Keep each VM's Compose files, data, and credentials separate. Do not mount Nextcloud data into the public-projects VM.
- Keep active application databases and Wazuh index data on appropriately sized local storage; use off-host storage for recoverable, application-consistent backups.
- Back up VM configuration and app data separately. Pre-cutover public project archives and a December 11 KEV pre-upgrade backup passed checksum verification; the owner reported a Nextcloud restore test with scope still to document. Test full restoration of each workload and the public tunnel path rather than treating checksum verification as recovery.
- Restrict hypervisor, SSH, Docker, Wazuh, and application administration to approved management paths.
- Keep log-ingestion rules scoped to the SOC VM. Public Projects Linux authentication, NGINX, KEV refresh and tunnel journal forwarding, an OPNsense filterlog dashboard-access event, and the IoT IDS pilot have been validated; broaden onboarding to the other guests and hypervisor.
- CPU/RAM/boot-disk allocations and guest VLAN tags were recorded December 22; the VM NIC firewall flag was enabled for all four VMs, which alone does not verify effective filtering. Continue validating NIC/bridge behavior, guest isolation, intended startup order, backups, and full recovery on the actual hardware.

## Later host migration

A second machine, such as a ThinkCentre, is a later option if measurements show insufficient capacity or independent maintenance/host-level separation becomes necessary. Keep the public VM portable so it can move to a separate host on VLAN 81. Preserve public hostnames while revalidating the tunnel destination, firewall policy, external site access, logs, and backups before retiring the old deployment.
