# Public Projects and Cloudflare Tunnel

## Purpose

Public Projects VM 100 on VLAN 81 hosts the CISA KEV dashboard and portfolio. Each site has its own Compose project, NGINX origin, and outbound `cloudflared` connector. External HTTPS passed for both sites after cutover and again on December 9. The KEV dashboard was upgraded to v0.10.0 and its canonical hostname changed on December 11. See the [December 9 deployment checkpoint](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) for the migration evidence and the [December 17 validation checkpoint](../00_Project_Overview/06_Progress_and_Validation_2026-12-17.md) for subsequent progress.

## Request path

```text
Visitor → HTTPS at Cloudflare → site-specific outbound Cloudflare Tunnel
        → Public Projects VM, VLAN 81 → that site's NGINX origin
        → KEV dashboard or portfolio site
```

| Service | Exposure | Data boundary |
|---|---|---|
| KEV dashboard | Public hostname through the KEV tunnel | Generated data and configuration stay in the public VM |
| Personal portfolio | Public hostname through the portfolio tunnel | Static site and deployment configuration stay in the public VM |
| Nextcloud | Private Trusted and dedicated OpenVPN access in VLAN 80 | Served over HTTPS from its own VM |
| Jellyfin | Private setup verified in VLAN 30. VM last reported stopped December 9 pending NAS storage. | The planned media library belongs on the NAS. |
| Wazuh and administration | Wazuh deployed in SOC VM 103; administration intended to be private | No public hostname in the design; verify denied paths |

Keep tunnel credentials outside Git and scope each connector to its own public origin. The private service access paths are managed separately through OPNsense.

## KEV deployment and verification — December 11, 2026

The [KEV publishing status](https://github.com/Soulrider750/cisa-kev-prioritization-dashboard/blob/main/PUBLISHING_STATUS.md) is the source of record for application release and production status. The [v0.10.0 source release](https://github.com/Soulrider750/cisa-kev-prioritization-dashboard/releases/tag/v0.10.0) was published November 13 from commit `1110757ed629fa77250bd30d983e1767f16f8148`. The project owner confirmed production promotion on December 11, superseding v0.9.1.

- Source verification: 194 offline tests on each supported Python version, CodeQL and isolated Docker origin checks passed for the release candidate; subsequent release gates are documented in the application repository.
- Upgrade preparation: both production images were built from the verified release commit and checked in an isolated preview. The encrypted pre-upgrade backup passed checksum verification after a read-only remount. Previous images and the deployment lock were retained for rollback.
- Application validation: a controlled production refresh succeeded. Private origin and public checks covered search, its script, catalog and CSV, including a snapshot checksum match. Browser testing confirmed filtering, pagination and catalog details.
- External access: the dashboard moved to its new canonical hostname on the existing tunnel. HTTPS and permanent redirects preserving previous paths and query strings were verified externally.
- Scheduling: the refresh timer was enabled and waiting at closeout. A later timer-triggered success alert on December 16 separately verified scheduled execution; see the monitoring evidence below.

The December 11 application security review independently observed the public dashboard, search, metadata and legacy redirect. Neither that read-only review nor the publishing record is a new full-host audit; current firewall, hypervisor, guest, Docker daemon and Cloudflare configuration and installed image digests are not independently verified by these records. Keep operational evidence, credentials, host inventory and changing snapshot details private.

The application repository records container hardening (non-root runtime identities, read-only root filesystems and data mounts where applicable, dropped capabilities, resource limits and health checks), no dashboard host-port publication, and serialized, validated last-known-good publication. These are application-specific deployment gates, not proof that every service on the home network uses the same controls.

## SOC integration and scheduled refresh — December 16 validation

The [SOC monitoring record](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md) and [December 16 implementation update](../00_Project_Overview/03_Implementation_Progress_2026-09-22.md#december-16-2026-implementation-update) document live Wazuh VM 103 ingestion from the Public Projects agent:

- VM 100 Linux authentication forwarded successfully; a test sudo command triggered rule `5402` for the public-projects agent.
- Both NGINX containers forward access/error output through Docker's journald logging driver. Threat Hunting confirmed HTTP denial/not-found events and each origin's dedicated error pilot.
- The KEV tunnel registration alert (rule `100104`) fired and public metadata remained available after that test.
- KEV manual and scheduled refresh success alerts were verified; timer-triggered rule `100103` appeared on December 16 at 05:30:08 (timezone not recorded in source).

Retain the documented KEV logging override across future deployments for the web and tunnel Compose services, and verify effective configuration and journald tags after recreation. The verified alerts establish the tested log and detection paths, not complete public-application or system telemetry coverage. Continue checking scheduled refresh results and published metadata, and expand monitoring to additional event sources.

## Portfolio content deployment and validation — December 23, 2026

The updated static portfolio was deployed to its existing origin. The owner confirmed a matching transfer checksum, pre-change backup, successful deployment and navigable public site; temporary transfer access and matching firewall states were removed, and the pre-existing SSH socket listener was disabled and checked. The release did not require a different origin, tunnel, Compose configuration, or KEV application update. See the [portfolio deployment and validation record](05_Portfolio_Update_and_Validation_2026-12-23.md) for the scoped procedure, evidence, and remaining limitations.

## Network policy

- No inbound WAN port forward is required for the KEV dashboard or portfolio when served exclusively through the tunnel. A static public IP is not a dependency for these sites.
- Allow the public connectors outbound traffic to Cloudflare's documented tunnel endpoints on UDP 7844 (QUIC) and TCP 7844 (HTTP/2), plus required DNS and update traffic. Recheck the Cloudflare destination list before changing egress policy.
- Permit only the public VM's necessary outbound feed retrieval, updates, and log delivery. Block public-project access to Nextcloud data, Jellyfin, Wazuh administration, and the Management VLAN.
- Preserve the verified NGINX access/error, KEV refresh and KEV tunnel journal ingestion into Wazuh. OPNsense can see the encrypted tunnel connection, not visitors' underlying HTTP requests; broader guest, application and portfolio tunnel telemetry remains to be validated.

## Remaining validation

- Continue validating unattended KEV refreshes using the service/timer logs, Wazuh success alert and matching published metadata. The December 16 timer-triggered detection is already recorded; ongoing monitoring and refresh-failure coverage remain follow-up items.
- Exercise rollback/recovery of both sites and their tunnel paths; verify guest and full host startup after a reboot.
- Retain and retest the verified origin journal delivery after deployment changes; extend monitoring to additional guest/application sources. Document controlled negative tests from the public VM to private and management zones.
- The [December 17 WAN baseline](../06_Hardening_Backup_and_Operations/02_WAN_Attack_Surface_Validation_2026-12-17.md) found direct IPv4 TCP 80 and 443 filtered from a cellular connection. Verify each site's HTTPS behavior through its public hostname separately from direct WAN checks.

Cloudflare's current public-route guidance calls for a specific paid service to serve video and other large files. This plan keeps Jellyfin and private Nextcloud transfers off the ordinary public tunnel.
