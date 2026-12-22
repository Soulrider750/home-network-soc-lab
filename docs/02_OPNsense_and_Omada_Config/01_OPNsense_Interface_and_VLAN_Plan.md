# OPNsense Interface and VLAN Plan

## Hardware and responsibilities

The Protectli Vault V1410 runs OPNsense for WAN connectivity, VLAN gateways, DHCP/DNS, inter-VLAN firewall policy, and VPN access. OPNsense forwards filterlog firewall events and IoT VLAN 50 Suricata EVE alerts to Wazuh; broader firewall/VPN log coverage remains to be confirmed. OPNsense handles inter-VLAN routing for the NucBox and switch.

| Protectli port | Planned role |
|---|---|
| Port 1 | ISP/WAN |
| Port 2 | Trunk to Omada switch; VLANs 10–90 including new VLAN 81 |
| Port 3 | Optional emergency maintenance path |
| Port 4 | Future use |

## Routed VLANs

| Interface | VLAN | Purpose |
|---|---:|---|
| MGMT | 10 | Infrastructure, hypervisor, and Omada Controller administration |
| TRUSTED | 20 | Personal and approved admin devices |
| SERVERS | 30 | Jellyfin and private services |
| MEDIA | 40 | Media clients |
| IOT | 50 | Smart-home devices |
| GUEST | 60 | Visitors |
| SOC | 70 | Wazuh VM 103 |
| NEXTCLOUD | 80 | Private Nextcloud application zone |
| PUBLIC_PROJECTS | 81 | KEV dashboard and portfolio tunnel origin |
| ATTACKLAB | 90 | Controlled test systems |

The routed-interface table describes the target configuration, including the later VLAN 81 public-project zone. September Stage 3 cutover and subsequent deployment checks establish operation of selected management, client and application paths, not a complete live interface export. VLAN 30 had no active DHCP range during VM 102 installation. Validate live interface definitions, DHCP/reservations, DNS, outbound updates, and default-deny behavior for remaining paths. VLAN 99 remains an unrouted switch parking VLAN.

## WAN and remote access

The KEV dashboard and portfolio each use their own outbound Cloudflare Tunnel from VLAN 81. These tunnels provide the public web path. Nextcloud and Jellyfin use private application endpoints. Keep application and infrastructure management ports off WAN.

The dedicated OpenVPN instance on OPNsense pushes a route to the Nextcloud host only (`/32`). Its client rule permits TCP 443 to that host. Approved Trusted clients use HTTPS directly. During VPN setup, the VPN connected but HTTPS initially timed out; scoped TCP MSS normalization restored the tested HTTPS path. The underlying packet-loss cause is unconfirmed. Off-network macOS and Android connected/disconnected access checks passed; broader denials remain open. See the [deployment record](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) for test results.

Jellyfin is installed on media-services VM 102 in VLAN 30. The owner verified setup and administrator login on TCP 8096 from the wired administration client. The VM remained stopped at the December 22 resource baseline pending the NAS media library. Any later remote playback needs a separate access design that preserves the Nextcloud VPN scope. See the [Jellyfin plan](../03_Docker_and_Public_Services/04_Jellyfin_Server_Plan.md).

## December operational follow-up

- December 7: The owner investigated a managed client's slow SaaS access, compared performance with personal wireless and wired clients, reviewed WAN status and observed inbound Trusted-zone firewall-bound denial logs. These were separate observations; neither a firewall cause nor a resolved issue was established. Do not broaden firewall policy without matching the relevant flow to the affected connection.
- December 9: Potential same-zone exposure from externally managed endpoints was considered; no new VLAN or rule has been confirmed.
- **December 17 WAN baseline.** The [external IPv4 test](../06_Hardening_Backup_and_Operations/02_WAN_Attack_Surface_Validation_2026-12-17.md) observed all tested TCP ports as filtered. The WAN rule and port-forward review found a single UDP allowance for OpenVPN. Cellular access to Nextcloud through the VPN succeeded. OPNsense logged scan blocks that reached Wazuh.

### December 22 OPNsense resource baseline

The read-only [infrastructure resource baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md) recorded an Intel Celeron N5105 (4 cores/4 threads), OPNsense 26.7.11p3, about three days uptime, both WAN gateways active, and a load average of 0.33/0.23/0.18. Dashboard memory usage was 672 of 7,921 MB (8.48%); disk usage was approximately 1.4 of 114.1 GB (1% displayed). Historical free memory remained near 79%; the memory graph and dashboard use different categories. User and system CPU components together typically totaled roughly 13–17% over the displayed history. Sampled mbuf allocation (current plus cache) was approximately 15,748 of 492,666 (3.2% of the displayed maximum).

The observed normal workload indicated resource headroom, not validated maximum routing, VPN or IDS throughput. Firewall state counts varied; the configured state limit, swap, thermal health and Suricata packet-drop statistics were not independently assessed. CPU temperature was reported as a constant 0.1°C and is not credible thermal evidence. Verify sensor/reporting accuracy and monitor firewall resources and IDS statistics under representative load before further IDS expansion or capacity claims. The resource baseline did not alter firewall or IDS configuration and is separate from the detection review documented in the SOC monitoring record.

See the [December 17 validation checkpoint](../00_Project_Overview/06_Progress_and_Validation_2026-12-17.md) and [firewall policy matrix](../01_Network_Design/03_Firewall_Rule_Matrix.md) for planned evidence collection.

## DNS and logging

Use public DNS only for the two approved public-site hostnames mapped to their respective tunnels. Use internal or VPN DNS for private application names. Suricata is deployed in alert-only IDS mode on the OPNsense IoT interface (VLAN 50). EVE JSON alerts from OPNsense are forwarded to Wazuh VM 103 via TCP 514. A live benign pilot alert and routed IoT HTTPS test both produced rule 100105 in Wazuh; the pilot rule was restored afterward. OPNsense filterlog forwarding also produced Wazuh rule 100100. This verifies the tested forwarding paths only, not IPS enforcement, full east-west visibility, or ingestion of all firewall/VPN events. Onboard additional events through a narrowly scoped rule, check the transport and retention controls, and verify each source. See the [SOC monitoring record](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md). Keep Controller, switch, and AP management traffic within VLAN 10 where possible, with cross-VLAN adoption exceptions limited to documented endpoints and ports.

An OPNsense configuration backup was restored at the pre-VLAN baseline; the owner confirmed new Stage 3 backups, and a later export was saved after VPN cleanup. Confirm which subsequent rule changes are included in the latest export and verify off-host recovery on a controlled path. Automated network backups remain deferred.
