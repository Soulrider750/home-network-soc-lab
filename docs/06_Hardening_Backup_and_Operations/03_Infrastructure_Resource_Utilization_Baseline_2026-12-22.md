# Infrastructure Resource Utilization Baseline — December 22, 2026

**Assessment:** Seven-stage, read-only baseline for Proxmox, its VMs, Wazuh guest and indexer, alert-index retention, and OPNsense.

**Result:** Baseline established for sampled normal operation; no immediate capacity upgrade indicated. Follow-up validation remains open.

The operator collected dashboard captures (including hour/day histories), CLI output, and read-only indexer responses during normal operation. This assessment did not perform a stress test, reboot, service restart, firewall/IDS rule change or retention change. The data below are summarized rather than publishing raw captures, addresses, unique device identifiers or log contents.

## Proxmox host

| Metric | Observed result |
|---|---|
| Processor | Multi-core x86-64 processor (14 physical cores / 20 logical CPUs) |
| Platform | Proxmox VE; version and uptime retained in private inventory |
| CPU | 0.09–0.37% at capture; displayed day mostly below 0.5%, isolated peaks around 4–5% |
| Load average (1/5/15 minutes) | 0.01/0.06/0.08 and 0.05/0.06/0.07 |
| RAM | 17.69 of 31.12 GiB used (~56.9%); approximately 13 GiB available |
| Swap | 0 of 8 GiB used |
| Local/root storage | 9.10 of 93.93 GiB used (9.69% in Proxmox; root filesystem 11% in `df`) |
| VM thin pool | 13.8% used |
| I/O delay | 0.00% at capture |

The hour and day histories showed stable RAM use, no visible sustained CPU or memory pressure, and isolated I/O-pressure peaks around 5%, not sustained elevation. Their cause was not established. Proxmox displayed a non-production-ready repository warning; its update strategy was not audited.

### VM allocation and observed runtime

| Guest role | vCPUs | RAM (GiB) | Boot disk (GiB) | State | Automatic start at baseline |
|---|---:|---:|---:|---|---|
| Public projects | 4 | 4 | 64 | Running | Enabled |
| Private cloud | 2 | 4 | 64 | Running | Not enabled |
| Media | 2 | 4 | 32 | Stopped | Not enabled |
| SOC | 4 | 8 | 100 | Running | Not enabled |

Running VMs had 10 vCPUs and 16 GiB RAM configured; all four together account for 12 vCPUs and 20 GiB configured RAM. Allocations do not represent utilization or guaranteed capacity. All VM NIC configurations included their VLAN tag and a firewall-enabled flag, not proof of effective policy enforcement.

The three running VMs' host-side memory footprints were approximately 2.90, 4.05 and 8.06 GiB respectively (~15.01 GiB combined, including virtualization overhead). Reported CPU, I/O and memory pressure fields and failed/invalid disk operation counters were zero at capture. Private cloud and SOC use fixed RAM allocations. Long-duration per-VM CPU utilization and peak workloads were not assessed. Media remained stopped.

Nextcloud also has an external data disk excluded from its VM backup. Independent backup/recovery coverage for that data requires verification, separate from the previously reported restore. **Later update (December 23):** a cold application/database/user-data archive was created and is embedded in an encrypted off-host VM backup. Independent extraction and restoration remain untested; the December 22 resource measurements are unchanged. See the [interim backup validation](04_Interim_Backup_Validation_2026-12-23.md).

## Wazuh guest and services

| Metric | Observed result |
|---|---|
| VM allocation | 4 vCPUs, 8 GiB RAM, 100 GiB virtual boot disk |
| Guest uptime | Approximately 4 days |
| Load average / CPU | 0.00/0.00/0.00; 99–100% idle in a short `vmstat` sample |
| Memory | 7.8 GiB usable, 3.3 GiB used, 4.5 GiB available |
| Swap | 12 KiB of 4 GiB used; no active swap-in/out in sample |
| Root filesystem | 26 of 98 GiB used; 68 GiB available; 28% reported |
| I/O wait | 0% during sample |
| Service state | Manager, indexer, dashboard and Filebeat all active |

The largest resident process was Java (~1.67 GiB). The guest did not show resource pressure at the sampled load. Active services establish process state, not completeness of event delivery for every source. Guest uptime differed from the host-reported VM uptime; the reason was not verified.

### Indexer health and storage

| Metric | Observed result |
|---|---|
| Nodes | One data/cluster-manager node |
| Cluster health | Yellow; 74 active primary shards (74 active in total), seven unassigned replica shards (91.36% active) |
| Pending tasks / relocating / initializing shards | 0 / 0 / 0 |
| JVM heap | 56% |
| System RAM reported by indexer | 95%; consistent with Linux caching when compared with 4.5 GiB guest available RAM |
| CPU / load average | 0%; 0.02/0.03/0.00 |
| All index data | 35 MB (allocation API) |
| Indexer filesystem | 30.5 GB used, 67.3 GB available, 97.8 GB total (31%) |
| Observed alert indices | Nine green, open daily indices; three primaries and zero replicas per index |

All primary shards were available. Yellow health is consistent with an unassigned replica condition in a single-node deployment; specific allocation reasons and affected indices were not queried. Green alert indices have no replica redundancy. No replica setting was changed.

### Alert indices and retention

| Index date (2026) | Documents | Approx. store size |
|---|---:|---:|
| Dec 14 | 435 | 1.2 MB |
| Dec 15 | 1,372 | 3.2 MB |
| Dec 16 | 1,081 | 2.4 MB |
| Dec 17 | 723 | 2.1 MB |
| Dec 18 | 823 | 1.8 MB |
| Dec 19 | 486 | 1.6 MB |
| Dec 20 | 382 | 1.8 MB |
| Dec 21 | 314 | 1.6 MB |
| Dec 22 (partial) | 417 | 1.5 MB |
| **Observed total** | **6,033** | **~17.2 MB** |

The eight preceding index dates (excluding the partial current day; the earliest date may also be partial) averaged 702 documents and approximately 1.96 MB per date. At a comparable rate, 30 and 90 days of alert indices would occupy approximately 59 MB and 177 MB, respectively. These illustrative estimates exclude archives, other index types, merges, backups, filesystem overhead and future telemetry growth; document counts do not measure all events or specifically IDS detections.

Read-only `GET _plugins/_ism/policies` returned zero policies. The ISM explain query for `wazuh-alerts-4.x-*` returned zero managed indices and no assigned policy IDs for the nine observed indices. No automated alert-index retention through ISM was evident; external/manual cleanup was not assessed. December 14 is the oldest observed index, not a guaranteed retention period. Define an evidence retention and recovery requirement before configuring deletion; validate policy application to existing and future indices.

## OPNsense

| Metric | Observed result |
|---|---|
| Processor | Four-core x86-64 processor |
| Platform | OPNsense; version and uptime retained in private inventory |
| Load average (1/5/15 minutes) | 0.33/0.23/0.18 |
| Dashboard memory | 672 of 7,921 MB (8.48%); historical free memory around 79% (different metric) |
| Disk | ~1.4 of 114.1 GB (~1% displayed) |
| Gateways | IPv4 and IPv6 WAN gateways active |
| Historical CPU | Typically ~11–13% user plus ~2–4% system (~13–17% combined) |
| Mbuf clusters (representative sample) | 15,748 total including cache, of 492,666 maximum (~3.2%) |
| CPU temperature | Graph reported a fixed, implausible 0.1°C; unusable as thermal evidence |

The displayed history from December 21–22 showed stable CPU and memory utilization, with mbufs well below the displayed maximum. Firewall state counts fluctuated; the configured state limit was not captured. No sustained resource bottleneck was established. Firewall swap, thermal health and Suricata packet-drop statistics were not independently validated. The dashboard showed a configuration change earlier that day; its scope and cause were not established by this assessment.

## Operational follow-up

The following are proposed monitoring priorities, not completed remediations or vendor-mandated thresholds.

| Finding | Follow-up |
|---|---|
| No verified ISM alert retention | Define retention/evidence requirements; verify recovery before deletion and validate existing/future policy coverage. |
| Wazuh and Nextcloud automatic start disabled at baseline | December 30: ordered startup configured and mount requirement verified; actual recovery remains a maintenance-window test. |
| Nextcloud external disk excluded from VM backups | Verify independent copies and a recovery test of the data. |
| Single-node yellow cluster | December 29: sampled replica allocation explained by same-shard restriction; additional replica/recovery assessment remains open. |
| Unusable CPU temperature metric | Verify the firewall sensor/reporting and collect swap and packet-drop evidence separately. |
| Brief I/O-pressure spikes | Correlate repeat or sustained peaks with workload and backup activity. |
| Limited workload coverage | Collect per-VM CPU histories; repeat baseline after service onboarding and during representative peaks. |
| Repository warning | Review repository configuration and patching strategy separately. |

Provisional lab monitoring targets: sustained CPU below 70%, available RAM at least 20%, storage below 75%, minimal sustained swap activity, low/stable I/O delay, and indexer health consistent with the chosen topology and resilience requirements. Reassess after planned expansion. No immediate CPU, RAM or storage upgrade is indicated for the current sampled workload.

## IDS evidence boundary

Resource utilization and detection efficacy are separate validations. The existing [ET Open/botcc observation review](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md#et-openbotcc-observation-review) records completion, no genuine botcc detections, and an expansion-test alert matching the existing scoped expansion rule. The first genuine feed correlation remains pending. The baseline does not independently confirm IDS alert completeness, packet handling, or that the general alert rule proposed December 18 was deployed.

**Disposition:** Normal-operation baseline completed for now. Peak capacity, retention enforcement, startup/recovery, IDS efficacy and temperature accuracy are not signed off by this assessment.

## December 30 follow-up

The historical metrics above remain unchanged. The later review recorded 97 active primaries, seven unassigned replicas, 16 green daily alert indices and no observed ISM policy. Operational startup is now configured, and the original encrypted archives passed integrity/readability checks; neither a reboot nor isolated restoration occurred. See the [latest checkpoint](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md).

## Reference links

- [Proxmox VM configuration reference](https://pve.proxmox.com/pve-docs/qm.1.html)
- [OpenSearch cluster health](https://docs.opensearch.org/latest/api-reference/cluster-api/cluster-health/)
- [OpenSearch Index State Management API](https://docs.opensearch.org/latest/im-plugin/ism/api/)
- [OPNsense system health](https://docs.opnsense.org/manual/systemhealth.html)
