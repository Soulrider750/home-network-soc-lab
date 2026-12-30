# Progress and Validation — December 28–30, 2026

**Home Network and SOC Lab · Operational validation and recovery checkpoint**

I completed a targeted review of the existing network segmentation, public-service transport, SOC operations, virtual-machine startup configuration, and interim backup integrity. The objective was to validate the controls I had already deployed, correct configuration gaps where justified, and establish a defensible backlog before expanding the environment.

This is a sanitized portfolio record. Testing was confined to my own systems and authorized traffic, with non-disruptive checks used wherever possible. I distinguish a configuration inspection from a successful runtime test, and do not treat a connection timeout as proof of firewall enforcement without corroborating evidence. Raw screenshots, addressing, wireless names, public hostnames, precise firewall exceptions, credentials, identifiers, and recovery secrets are deliberately excluded.

## 1. Validation summary

| Area | Result | Evidence boundary |
|---|---|---|
| Service health | Pass | Public projects, private file service, and SOC were operational during the checks. Media services remain intentionally paused. |
| Network segmentation | Pass for selected flows | Expected access outcomes and selected firewall events confirmed. Negative tests without matching firewall events are recorded as connectivity results only. |
| Dedicated VPN access | Pass for tested routes | Intended private service accessible through the VPN; sampled unrelated destinations remained inaccessible. This is not a complete VPN policy audit. |
| IPv6 | Partial | Tested internal wireless connections and active VMs showed link-local IPv6 only. External IPv6 connectivity was demonstrated, but firewall WAN exposure awaits a conclusive independent target and firewall-log correlation. |
| Media network | Configuration reviewed; runtime deferred | Intended segmentation and internet policy reviewed. Media playback and IPv4 permitted/denied application paths were not tested in this checkpoint. |
| Public transport | Pass with follow-up | HTTP-to-HTTPS redirects and TLS negotiation validated; the full connector-to-application transport boundary and edge hardening have outstanding items. |
| Wazuh health and vulnerability intelligence | Pass with caveats | Core components were active and vulnerability-feed refreshes completed. The single-node replica allocation condition and a separate scheduled update failure require tracked follow-up. |
| Index retention | Planning complete | Existing alert indices reviewed; automatic lifecycle management was not enabled or changed. |
| VM startup | Configuration implemented and verified | Automatic startup and ordering set for operational VMs. A real reboot and measured service recovery remain untested. |
| Interim backups | Integrity and archive-readability verification passed | Five off-host encrypted artifacts passed checksum and decryption/archive checks. Successful end-to-end restoration has not been demonstrated. |
| Disaster recovery | Planning complete | Recovery objectives, backup rotation, independent backup storage, and isolated restore testing remain proposed or scheduled work. |

## 2. Segmentation and administrative access

I checked service availability first and confirmed that the production public-projects VM, private file service VM, and Wazuh VM were active. The media VM was intentionally stopped pending NAS deployment. Temporary transfer access used for the preceding portfolio deployment had been removed, and the public-projects guest did not expose the temporary SSH service. I did not enable additional guest administration services or add new inter-zone permits during this validation.

The routed-path tests focused on functional trust boundaries rather than broad network scans:

| Source or boundary | Validated behavior | Limitation |
|---|---|---|
| Approved administrative workstation | Expected management and SOC interfaces accessible. | Access result applies to that approved workstation and tested services. |
| Non-administrative Trusted client | Tested management and SOC interfaces inaccessible; intended private file-service access successful. | Selected denial events were corroborated by firewall telemetry; results are not an exhaustive policy audit. |
| Public-projects zone | Scoped SOC log-ingestion connectivity succeeded; selected unrelated private and infrastructure services were inaccessible. | Positive SOC traffic was corroborated. Some negative tests lacked matching firewall-log evidence, so enforcement attribution remains limited. |
| Private file-service zone | Selected management, SOC, and unrelated internal paths were blocked and firewall logs supported the denials. | Only the intended sampled paths were tested. |
| IoT and Guest wireless networks | Internet access worked and sampled internal destinations remained inaccessible. | IoT denial telemetry supported the expected separation; Guest evidence was not sufficient to attribute every denial to a particular enforcement layer. Guest peer isolation still needs its own controlled test. |
| Dedicated private-service VPN | Intended service was inaccessible before VPN connection and reachable during the VPN session. Routing inspection showed a destination-specific tunnel route; sampled unrelated internal services remained inaccessible. | A timeout is not evidence of the exact blocking rule. Full peer-isolation and broader route-policy tests remain open. |

I preserved default-deny segmentation, the separate public/private workload boundaries, and the scope of authorized administrative access. I will review the previously used administrative exceptions separately so that obsolete permissions do not persist. Traffic within a single VLAN or host-local container network may bypass the routed firewall and requires its own controls.

### IPv6 and media network

The tested wireless clients and active Linux VMs had link-local IPv6 addresses, with no globally routable IPv6 addressing or routed IPv6 default gateway on the inspected LAN interfaces. Router advertisements were not enabled for the reviewed internal interfaces. Tunnel-interface route entries on a wireless client did not establish LAN IPv6 routing, and the external network provided working IPv6 internet connectivity.

The initial IPv6 connection command did not run as intended due to its local client syntax. I reported that subsequent targeted attempts timed out, but the recorded target and firewall-log evidence did not conclusively validate the WAN-facing firewall's globally reachable IPv6 exposure. I therefore retain independent, externally sourced IPv6 exposure validation and firewall-log reconciliation as open work. These results do not support a claim that all IPv6 paths are blocked.

For the Media network, I reviewed the ordered IPv4 policy for DNS, infrastructure isolation, internal-network isolation, and internet access. The wireless network assignment was observed, but the intended IPv4 allowed and denied application flows were not exercised in this checkpoint. Jellyfin playback, approved-client connectivity, service isolation, and performance testing remain deferred until the media VM and NAS are available.

## 3. Public-service transport validation

The public portfolio and CISA KEV dashboard use separate outbound Cloudflare tunnels. Both connectors were reported healthy in the Cloudflare dashboard. I checked all published application endpoints, including the alternate public route to the KEV dashboard.

- HTTP requests redirected to HTTPS. The alternate public address redirected to the canonical HTTPS route.
- HTTPS requests negotiated both TLS 1.2 and TLS 1.3 successfully. The configured minimum was reported as TLS 1.2, with TLS 1.3 enabled. The positive negotiation tests do not independently validate rejection of every legacy TLS version.
- The tested HTTPS response headers did not show Strict-Transport-Security. I will review HSTS compatibility and use a staged implementation if appropriate.
- The public ingress path uses encrypted transport to Cloudflare and an encrypted connector tunnel. My container and tunnel configuration review confirmed that the connector-to-application hop uses HTTP on local container networks; that final hop is not end-to-end HTTPS. The zone-level encryption mode alone does not establish protection or certificate validation at every origin hop.
- Public application service ports are not directly published as general external host listeners in the reviewed container configuration. One application has a loopback-only binding; the other has a dedicated internal application network and separate tunnel egress. Those are configuration observations rather than a new external port-scan result.

I kept working public routes unchanged. Follow-up includes evaluating certificate-validated HTTPS between each connector and its origin, reviewing edge header and certificate-policy hardening, and checking container network isolation where warranted. Changes will be tested incrementally and rolled back if they disrupt legitimate public traffic.

## 4. SOC operating health and retention

### Vulnerability intelligence and controlled egress

The Wazuh vulnerability scanner logs showed several successful feed refresh and rescan cycles on December 28. This is an important improvement over the previously investigated feed timeouts. I also observed repeated firmware-management metadata refresh failures and blocked outbound HTTPS events from the SOC zone.

The timing and available DNS evidence support investigating these as ancillary update traffic rather than treating them as proof that Wazuh's vulnerability feed is broken. The exact blocked endpoint-to-process attribution was not conclusively established. I did not broaden SOC internet access simply to eliminate default-deny events. The next step is to identify the exact process and destination, determine whether the ancillary task should run in this guest, and retain only required vendor egress.

### Indexer and alert retention

| Indicator | December 22 baseline | December 28–29 review |
|---|---:|---:|
| Indexer cluster state | Yellow | Yellow |
| Active primary shards | 74 | 97 |
| Unassigned replicas | 7 | 7 |
| Daily alert indices | 9 | 16 |
| Alert documents in observed indices | About 6,000 | About 14,600 |
| Aggregate alert-index storage | About 17 MB | About 31 MB |
| Total indexed storage | About 35 MB | About 52 MB |
| Indexer filesystem utilization | About 31% | About 32% |

All reviewed alert indices were green, with three primaries and zero replicas per daily index. The single-node indexer still reports yellow at cluster level; a sampled unassigned replica was explained by the same-shard allocation restriction. No primary-shard loss was reported in the health output. This supports a stable observed allocation condition, not a claim that the cluster has replica redundancy or that every unassigned replica was individually investigated.

I recorded an increase in alert volume on December 24, consistent with public-site scanning and allowed connections during an authorized SOC demonstration. I did not classify every alert in that period as authorized or benign. The observed data growth and remaining disk capacity do not indicate immediate storage exhaustion, but they are only an operational sample and not a peak-load or long-term sizing guarantee.

No configured Index State Management policy or managed alert indices were returned in the policy checks. I plan to maintain approximately 90 days of readily searchable alerts and preserve important investigation evidence for a longer period (provisionally one year), subject to recovery requirements, observed growth, and storage capacity. A retention policy that deletes data must follow a verified independent index export/snapshot and restore test. I will assess future index template and shard sizing separately rather than deleting existing indices or modifying replica settings solely to make the health indicator green.

The previously validated Suricata pilot and the synthetic rule positive/negative controls remain part of the monitoring baseline. I did not repeat those already completed tests solely to generate alerts. The first genuine feed-generated event correlation and expanded telemetry coverage remain pending.

## 5. Startup configuration and storage protection

I reviewed startup configuration at the hypervisor, operating-system service, container, and storage dependency layers.

| Layer | Validated configuration |
|---|---|
| Wazuh | Indexer, manager, dashboard, and Filebeat enabled to start automatically. |
| Public projects | Docker enabled; the public applications and their tunnel containers use the restart policy that respects intentional stops. |
| Private file service | Docker enabled; reverse proxy, application, database, and cache containers use the same restart policy. |
| Private file data | Dedicated external filesystem mounted correctly; application data mapped to the mounted filesystem. The Docker systemd unit has a persistent RequiresMountsFor dependency on that data mount and is ordered after it. |
| Hypervisor | All three operational service VMs configured to start automatically, with an explicit order and startup delays. Media VM remains outside the automatic sequence. |

Previously, only the public-projects guest was configured for host boot. I enabled automatic startup for the other two operational guests, established startup ordering for all three, and retained the media VM's intentional stopped state. Startup now prioritizes the SOC, followed by public projects and private file services, with staggered guest-launch delays.

The private file-service guest permits the OS to boot without its external disk for administrative recovery if the hypervisor can start the VM, while Docker requires the relevant mount before it can start under the inspected systemd configuration. I verified that this mount dependency already existed in a persistent unit override and did not add a redundant override. This is a fail-safe design at the configured startup layer, not a demonstrated absent-disk test or a guarantee the VM can start when its physical attachment is missing. It also does not guarantee that an arbitrary subsequent storage failure will be handled without interruption.

These configuration changes were confirmed through the hypervisor and all three operational guests remained running. A real maintenance-window boot sequence, guest service readiness, connector reconnection, application checks, and fresh telemetry ingestion still need to be tested. The configured delays are initial operational estimates, not measured service readiness or recovery time.

## 6. Backup readiness and disaster recovery

On December 23, I created encrypted interim backups outside the hypervisor for the host configuration and the system disks of all four persistent VMs. In this checkpoint I revalidated the original set rather than creating additional production backup jobs.

| Check | December 30 result |
|---|---|
| Encrypted interim backup set | Five artifacts, approximately 22 GiB total, present on independent local storage. |
| SHA-256 manifest | All five original checksums matched. |
| File and directory permissions | Restrictive access permissions observed. |
| Host-configuration archive | Successfully decrypted and traversed as a compressed tar archive. |
| Public projects, private file service, media, and SOC VM archives | All four decrypted successfully and passed compressed-stream integrity checks. |
| Decrypted backup persistence | The checks streamed decrypted data into validation tools and did not intentionally create plaintext backup files. |
| Automated backup infrastructure | No scheduled Proxmox backup jobs or dedicated backup datastore configured; no local VM backup archives recorded. The independent interim copies are not represented by the local Proxmox backup inventory. |
| Recovery testing | Not completed. A checksum and successful stream test do not prove valid VM restoration, guest boot, database consistency, or end-to-end application recovery. |

The system and VM storage pools had ample sampled free capacity (roughly 10% and 14% utilization, respectively). The private file-service data filesystem was also lightly used. I will not use the hypervisor's system partition as a recurring backup target: a VM and its backup on the same physical machine share the same failure domain.

The external file-data disk is deliberately excluded from ordinary VM-level backup. The December 23 quiesced and encrypted application/data archive, embedded in the included VM system disk backup, preserves an interim copy; that does **not** mean that the physical external disk itself was backed up by the VM backup. The earlier Wazuh configuration archive is likewise embedded in its VM backup. I still need to extract and verify these inner archives independently and demonstrate recovery using a consistent application, configuration, database, and data set. The Wazuh index data requires a dedicated, tested index snapshot/export and restoration process.

### Proposed steady-state backup strategy

I plan to adopt a 3-2-1 approach: production data, independently managed backup storage, and a separate encrypted offline or off-site copy. A NAS may be used as backup storage where suitable, but it must not be the only backup for production data hosted on that same NAS. A dedicated backup server is the preferred option when hardware and budget permit.

| Asset | Proposed frequency |
|---|---|
| Network infrastructure and hypervisor configuration | Weekly and after approved configuration changes |
| Operational application and SOC VMs | Daily; additional recovery points before substantial deployments |
| Private file-service application, database, and user data | Daily, coordinated to preserve consistency |
| Wazuh index snapshots | Daily |
| Media services | Weekly after deployment |
| High-value security investigation evidence | Export and retain according to investigation requirements |

Initial retention goals are seven daily recovery points, four weekly recovery points, and six monthly recovery points, with separate handling for critical security evidence. These are proposed targets, not active policies. Storage requirements and recoverability must be validated before enforcing them.

The recovery objectives below are initial planning targets and depend on replacement hardware availability and actual restore performance.

| Service | Target RPO | Target RTO |
|---|---:|---:|
| Network infrastructure | Since last configuration-change backup | 1–2 hours |
| Wazuh | 24 hours | 4–8 hours |
| Private file service | 24 hours | 4–12 hours |
| Public projects | 24 hours | 2–4 hours |
| Media services | 7 days | 24 hours |

The existing December 23 set remains the retained interim recovery point. It should be refreshed following the startup changes without overwriting the older, integrity-verified set. Restoration will be tested on an isolated guest, with no production network attachment or shared physical data disk, and measured against service-specific checks. No production reboot or restore occurred during this checkpoint.

## 7. Next implementation and validation backlog

| Priority | Work item | Acceptance criteria |
|---|---|---|
| High | Refresh interim off-host backups and create independently accessible application/data and Wazuh configuration archives. | Preserve the prior encrypted recovery point; verify new checksums, decryptability, consistent data scope, and independent access to restored content. |
| High | Validate Wazuh index backup/restore before applying any automatic deletion policy. | Independent snapshot or export can be restored; retention objectives and exceptions reviewed before activating a policy. |
| High | Controlled VM and application restoration; planned host boot sequence test. | A recovered, isolated VM starts without production network or data-disk attachment. Service-specific health, consistent private file data and database checks, log ingestion, and measured RPO/RTO are recorded separately. A scheduled production reboot verifies configured startup order and live service recovery. |
| Medium | Complete IPv6 and remaining segmentation acceptance tests. | Independently sourced WAN-facing IPv6 target and matching firewall events; reconcile uncorroborated negative results; verify Guest peer isolation, Media IPv4 policy and runtime separation when operational; review obsolete temporary access and ensure non-personal managed devices remain appropriately segmented. |
| Medium | Public transport hardening review. | Evaluate and validate final-hop HTTPS with certificate verification, HSTS and edge TLS settings; retain service availability and connector isolation. |
| Medium | SOC egress and telemetry follow-up. | Identify ancillary update process/destinations, preserve required feed updates with least-privilege egress; onboard selected hypervisor/private-service and container telemetry, file integrity, alert tuning, and first genuine Suricata feed correlation before any wider IDS deployment. |
| Medium | Resource/availability baseline expansion. | Collect representative per-VM historical and peak utilization, storage growth and shard trends, firewall thermal/drop and host I/O observations; do not infer capacity from a single low-load sample. |
| Future deployment | Independent backup storage, NAS, media and controller consolidation. | Establish scheduled backups, rotation, verification and offline/off-site copy; mount media storage; validate playback and isolation, including performance; plan Omada Controller adoption and repeat affected management, trunk, DHCP and wireless tests. |
| Future validation | Controlled Attack Lab activity and endpoint/control expansion. | Authorized isolated test scenarios with evidence and change review; evaluate future DNS, availability monitoring, endpoint controls, and sensor expansion separately before production deployment. |

## Conclusion

The validation and planning work for this checkpoint is complete at its documented scope. I have stronger evidence for the selected trust boundaries, externally served applications, operational SOC health, and encrypted off-host backup integrity. The startup configuration is now deliberate rather than dependent on manual VM launches. No broad firewall access, invasive scanning, retention deletion, or unapproved public-service changes were introduced.

The environment is still a single-host lab with incomplete recovery automation and no demonstrated full application restore. The next milestone is evidence-backed recovery and selected hardening, not an unsupported claim of enterprise-grade availability or comprehensive security coverage.

### Related records

- [December 23 progress and validation checkpoint](07_Progress_and_Validation_2026-12-23.md)
- [Portfolio deployment and validation](../03_Docker_and_Public_Services/05_Portfolio_Update_and_Validation_2026-12-23.md)
- [WAN attack-surface validation](../06_Hardening_Backup_and_Operations/02_WAN_Attack_Surface_Validation_2026-12-17.md)
- [Infrastructure resource baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md)
- [Interim backup validation](../06_Hardening_Backup_and_Operations/04_Interim_Backup_Validation_2026-12-23.md)
- [Suricata rule validation](../04_SOC_and_Monitoring/02_Suricata_Rule_Validation_2026-12-18.md)
