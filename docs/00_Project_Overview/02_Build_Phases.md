# Build Phases and Validation Roadmap

**Status as of the December 30, 2026 checkpoint.** These phases describe implementation and remaining acceptance tests; historical work used separate stage numbering. See the [current checkpoint](08_Progress_and_Validation_2026-12-30.md).

| Phase | Status | Evidence or outstanding work |
|---|---|---|
| 1. Design and resource assessment | Baseline established | Documented logical roles and measured normal-operation capacity; peak workload and future service resource requirements still need measurement. |
| 2. OPNsense, switching and wireless | Cutover complete; scoped testing | VLAN/SSID segmentation implemented, selected rules and denial evidence reviewed. Independent WAN IPv6, remaining cross-zone tests, Guest peer isolation and controller adoption open. |
| 3. Proxmox and VMs | Four permanent roles provisioned | Operational guests configured for staggered startup; storage dependency verified; real reboot and readiness untested. |
| 4. Private applications and SOC | Nextcloud and Wazuh operational; media paused | LAN/VPN and selected telemetry paths verified; Jellyfin needs NAS/playback testing. Retention and SOC recovery not established. |
| 5. Public applications | Deployed | Independent tunnels, HTTPS redirects, TLS 1.2/1.3 and scheduled KEV refresh evidence. Final-hop TLS, HSTS and legacy rejection remain follow-up. |
| 6. Security validation and recovery | Partial validation | IPv4 WAN baseline and selected segmentation tests; five encrypted archives passed integrity/readability, but independent restoration remains open. |
| 7. Next-stage hardening and disaster recovery | Planned | Recovery tests, independent snapshots, backup refresh, structured acceptance tests and automation before broader expansion. |

## Workstreams and acceptance criteria

- **Network:** Reconcile the remaining permitted/denied flows with private evidence, and independently validate WAN IPv6, Guest peer isolation and Media IPv4. Review obsolete exceptions and evaluate separate trust zones for managed devices. Back up configurations before adopting the controller and retest affected management, DHCP, wireless and trunk functions.
- **Applications:** Preserve the independent public-tunnel and authorized private VPN models. Validate public health, connector and app recovery, final-hop authenticated HTTPS, edge hardening, and storage-linked application consistency. Complete media playback after NAS deployment.
- **SOC:** Maintain the current alert-only pilot and validated synthetic controls. Correlate the first genuine feed alert, confirm controlled update egress, onboard selected additional sources and validate failure alerts and file-integrity changes. Define retention only after verified independent index recovery.
- **Recovery:** Refresh encrypted copies without overwriting the verified recovery point. Extract and verify embedded application archives; perform isolated VM/application/index restores before production reboot and measure service readiness. Transition to separately managed routine backup storage plus offline/offsite protection.
- **Capacity:** Continue normal-operation measurements and collect representative per-workload histories and peak-use evidence before enabling all planned services or deploying additional sensors. Use the [resource baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md).
- **Attack testing:** Temporary lab resources must be isolated and authorized. Do not deploy intentionally vulnerable targets on production or public paths; stop if unexpected connectivity occurs.

A second physical host is an option only when measured capacity, independent maintenance or reduced shared failure risk warrants it. The [operations plan](../06_Hardening_Backup_and_Operations/01_Hardening_Backup_and_Operations.md) and [latest progress report](08_Progress_and_Validation_2026-12-30.md) define the recovery and hardening backlog in more detail.
