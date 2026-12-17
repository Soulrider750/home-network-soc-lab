# Firewall Rule Matrix

## Core policy

Use default deny between VLANs. OPNsense is the inter-VLAN gateway. Replace broad zone-to-zone allows with source, destination, protocol, and port rules after each service endpoint is confirmed. No application VM should route between VLANs. The matrices below describe intended policy; no complete current ruleset export or systematic December retest is available.

Direct HTTPS access to Nextcloud worked from the Trusted VLAN. The dedicated OpenVPN instance pushes only the Nextcloud host route (`/32`), and its firewall rule permits TCP 443 to that host. Off-network Mac and Android tests succeeded with the VPN connected and failed with it disconnected. See the [deployment record](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) for the remaining isolation checks.

The owner completed the Jellyfin setup wizard and confirmed administrator login at the private VM endpoint `10.10.30.20` on TCP 8096 from a wired ParrotOS workstation on switch port 7. Approved Trusted and Media playback and denial tests remain open.

## WAN and tunnel policy

| Source | Destination | Planned action | Purpose |
|---|---|---|---|
| Internet | KEV, portfolio, Nextcloud, Jellyfin, Wazuh, hypervisor, or management ports | Block inbound | No direct application or management WAN forwards |
| Internet | OPNsense dedicated Nextcloud VPN endpoint | Permit configured VPN listener only | Authenticated private Nextcloud access; not a general remote-access or administration path |
| Public-projects VM, VLAN 81 | Cloudflare documented tunnel endpoints | Allow outbound UDP/TCP 7844 | QUIC/HTTP2 connector traffic |
| Public-projects VM, VLAN 81 | Approved DNS, CISA feed, and software-update destinations | Narrow outbound allow | Resolve, refresh, and patch public sites |
| Other application VMs | Internet | Narrow outbound allow as needed | Updates and documented dependencies |

Cloudflare's required tunnel destinations can change; verify its current firewall documentation when implementing the rules. Tunnel publication requires no static public IP or inbound WAN port forward for the two public sites.

## Inter-VLAN rules

| Source | Destination | Planned action | Purpose |
|---|---|---|---|
| Approved admin client | Management VLAN 10 | Allow selected admin ports | OPNsense, switch, AP and hypervisor; separate Omada Controller container planned. Any management VPN requires its own documented authorization. |
| Approved admin client | SOC VM, VLAN 70 | Allow selected dashboard/admin ports | Wazuh dashboard reachable via approved management paths; any remote access requires separate approval. |
| Approved Trusted client | Nextcloud VM, VLAN 80 | Allow TCP 443 only | Private local file access |
| Dedicated Nextcloud OpenVPN client | Nextcloud host route (`/32`), VLAN 80 | Allow TCP 443 only | Private remote file access |
| Approved Trusted or Media client | Jellyfin VM, VLAN 30 | Allow TCP 8096 only | Private local playback. Remote access is a separate decision. |
| Media VLAN 40 | Other Server VLAN services and Trusted VLAN | Block | Limit media-client reach |
| Guest and IoT VLANs | Internal zones | Block by default | Prevent lateral access |
| Public-projects VM, VLAN 81 | Nextcloud, Server, Trusted, Management, SOC dashboard | Block | Preserve public/personal boundary |
| Nextcloud VM, VLAN 80 | Public projects, Trusted, Management | Block by default | Prevent lateral access |
| Public-projects VM 100, VLAN 81 | Wazuh VM 103 agent ingestion endpoint, VLAN 70 | Narrow allow | VM 100 agent log forwarding verified; no general SOC or dashboard access. |
| OPNsense | Wazuh VM 103 syslog endpoint, VLAN 70 | Allow TCP 514 | OPNsense filterlog and IoT VLAN 50 Suricata EVE JSON alert forwarding verified. |
| Other monitored hosts/services | Wazuh VM 103 ingestion endpoints, VLAN 70 | Planned: allow specific agent/syslog ports as required | Additional centralized monitoring after source onboarding. |
| Omada Controller container, VLAN 10 | Omada switch/AP management addresses, VLAN 10 | Allow documented management/adoption traffic | Device control within the Management VLAN; no inter-VLAN rule when local |
| Omada Controller container, VLAN 10 | Wazuh ingestion endpoint, VLAN 70 | Optional narrow allow | Controller event forwarding if supported and enabled |
| Attack Lab VLAN 90 | Internal zones | Block by default | Prevent accidental exposure |
| Attack Lab VLAN 90 | Approved test target | Temporary allow | Controlled exercise |
| Any | VLAN 99 | No routed interface | Unused-port parking; switch quarantine, not a routed firewall destination |

Allow response traffic through stateful rules. The verified VM 100 agent-to-Wazuh path is a narrow exception to general public-project isolation, not broad access to VLAN 70. The Suricata syslog path originates at OPNsense, not the IoT clients. A required cross-zone dependency must be documented as an exact exception and tested both ways; a broad public-DMZ-to-Servers rule is not part of this plan. Traffic inside one VLAN or one VM may not traverse OPNsense and needs guest/container controls too.

## Validation status and follow-up

| Control | Evidence through December 17 | Remaining check |
|---|---|---|
| Public web path | Both sites returned HTTPS 200 through separate outbound tunnels on December 9. Direct IPv4 TCP 80 and 443 were filtered from cellular on December 17. | Review automatic mappings and origin access. Check IPv6 separately if applicable. |
| Private Nextcloud access | Direct Trusted HTTPS and off-LAN VPN connect/disconnect tests passed on two clients. | Verify permitted sources and all relevant denied destinations; confirm no access via the dedicated VPN to internal management, public-project origins or media services. |
| Media boundary | Initial private Jellyfin admin login passed; VM then stopped pending NAS. | Test approved playback and blocked paths after VM/media deployment resumes. |
| Management and segmentation | Stage 3 owner-reported tests and selected denial captures exist; a later client slowdown investigation observed firewall-bound denial logs. | Correlate traffic with application symptoms before changing rules; complete the post-cleanup and December service-specific isolation tests. |
| SOC ingestion | VM 100 agent logging and OPNsense filterlog / IoT VLAN 50 IDS pilot forwarding validated; Dec 16 scheduled KEV refresh alert verified. | Validate denial of access to the SOC dashboard from application VLANs; document additional log-source ingests, transport protection, and retention. |
| Externally managed endpoints | Risk of sharing the Trusted segment was discussed on December 9. | Assess restricted placement, required authorized access and same-zone exposure; no new rule or VLAN is claimed. |

The [December 17 WAN assessment](../06_Hardening_Backup_and_Operations/02_WAN_Attack_Surface_Validation_2026-12-17.md) reviewed OPNsense WAN rules and NAT port forwards and identified one inbound allowance for the dedicated OpenVPN UDP listener. OpenVPN and Nextcloud access succeeded over cellular. The test covered the external IPv4 path. See the [SOC monitoring record](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md) and the [December 17 validation checkpoint](../00_Project_Overview/06_Progress_and_Validation_2026-12-17.md).

## Suggested aliases

| Alias | Members |
|---|---|
| ADMIN_HOSTS / ADMIN_DEVICES | Actual September alias: ADMIN_HOSTS; ADMIN_DEVICES is a proposed naming equivalent for approved sources, not a confirmed second alias. |
| OMADA_CONTROLLER | Controller address on Management VLAN 10 |
| PUBLIC_PROJECTS_VM | Public VM address on VLAN 81 |
| NEXTCLOUD_VM | Nextcloud VM address on VLAN 80 |
| MEDIA_SERVICES_VM | Media/internal-services VM address on VLAN 30 |
| WAZUH_INGEST | Wazuh manager ingestion addresses/ports |
| ATTACK_LAB_TEST_TARGETS | Explicitly approved lab targets |
