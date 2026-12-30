# Public Projects and Cloudflare Tunnel

## Purpose

The designated public-projects VM hosts the CISA KEV dashboard and portfolio. Each site has its own Compose project, NGINX origin and outbound Cloudflare Tunnel connector. External HTTPS was confirmed during deployment and again on December 28–30. See the [December 9 deployment checkpoint](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) and [December 28–30 validation checkpoint](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md). Exact public route names are not published alongside the internal implementation.

## Request path

```text
Visitor → Cloudflare HTTPS edge → outbound site-specific tunnel
        → designated application origin → public website
```

| Service | Exposure | Data boundary |
|---|---|---|
| KEV dashboard | Public through its own tunnel | Generated data/configuration in the public workload |
| Portfolio | Public through a separate tunnel | Static deployment assets in the public workload |
| Nextcloud | Private via approved LAN or dedicated private-service VPN | Served from separate VM |
| Jellyfin | Private; initialized, VM stopped pending NAS | Planned media library on NAS |
| Wazuh and administration | Private, controlled management and log delivery | Not intended for public exposure |

Keep tunnel credentials outside Git and minimize each connector's origin access. Manage private application access separately through OPNsense.

## KEV deployment and verification — December 11, 2026

The [KEV publishing record](https://github.com/Soulrider750/cisa-kev-prioritization-dashboard/blob/main/PUBLISHING_STATUS.md) is the source of record for application release and production status. The owner confirmed deployment of the new release on December 11. The [v0.10.0 source release](https://github.com/Soulrider750/cisa-kev-prioritization-dashboard/releases/tag/v0.10.0) preserves public source-level evidence.

- Source verification: 194 offline tests on each supported Python version, CodeQL and isolated Docker origin checks passed for the release candidate; subsequent gates are documented in the application repository.
- Upgrade preparation: production images were built from the verified release commit and checked in an isolated preview. The encrypted pre-upgrade backup passed checksum verification after a read-only remount. Previous images and the deployment lock were retained for rollback.
- Application validation: controlled production refresh succeeded. Private origin and public checks covered search, script, catalog and CSV, including a snapshot checksum match. Browser testing confirmed filtering, pagination and catalog details.
- External access: HTTPS and redirects preserving paths and query strings were verified.
- Scheduling: refresh timer was enabled at closeout. A timer-triggered Wazuh success alert on December 16 separately verified scheduled execution.

Neither the December 11 application security review nor its publishing record is a full-host audit. Firewall, hypervisor, guest, Docker daemon and Cloudflare configuration and installed image digests were not all independently verified by these records. Keep host inventory, credentials and production deployment paths private.

The application repository records container hardening measures, including non-root runtime identities, restricted filesystems, dropped capabilities, health checks and validated last-known-good data publication. These are application-specific gates, not proof that every home-network service uses the same controls.

## SOC integration and scheduled refresh — December 16 validation

The [SOC monitoring record](../04_SOC_and_Monitoring/01_Wazuh_SOC_Monitoring_Plan.md) and [December 16 implementation update](../00_Project_Overview/03_Implementation_Progress_2026-09-22.md#december-16-2026-implementation-update) document these scoped results:

- Test Linux authentication telemetry reached Wazuh.
- NGINX access and error events were recorded in Threat Hunting from both public applications.
- A KEV tunnel registration alert fired; public metadata remained available.
- Manual and scheduled KEV refresh-success alerts were verified.

Preserve the container logging configuration across authorized deployments; inspect effective configuration and verify journal delivery after recreation. These are scoped positive tests, not comprehensive detection of every public-application event or failure.

## Portfolio content deployment and validation — December 23, 2026

The static portfolio was deployed to its existing origin. The owner confirmed transfer integrity, a pre-change backup, successful deployment and a navigable public site. Temporary transfer access and related firewall states were removed, and a previously active SSH socket listener was disabled and checked. No tunnel or KEV architecture change was required. See the [deployment and closeout record](05_Portfolio_Update_and_Validation_2026-12-23.md).

## Public transport validation — December 28–30, 2026

Both outbound tunnels were healthy, HTTP redirected to HTTPS (including the alternate KEV route), and all sampled published routes successfully negotiated TLS 1.2 and 1.3. The configured minimum was reported as TLS 1.2, with TLS 1.3 enabled; older-version rejection was not independently tested. Edge HTTPS and an encrypted tunnel do not by themselves establish authenticated encryption across every origin hop. Evaluate origin-link encryption, HSTS compatibility and legacy TLS rejection in separate approved changes. No transport settings were changed during the validation. See the [checkpoint](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md) for the scoped observations.

## Network policy

- A public workload served exclusively through outbound tunnel connections does not require an inbound WAN port forward or static public IP.
- Scope connector traffic to documented vendor destinations and required services. Recheck vendor guidance before modifying egress.
- Permit only necessary data retrieval, update and telemetry paths; deny unauthorized access from public workloads to private guest data and administration.
- OPNsense sees the encrypted WAN tunnel connection, not visitor HTTP request contents. Preserve application, origin and connector logging to Wazuh.

## Remaining validation

- Continue checking unattended KEV refresh, published metadata and success-alert correlation; expand failure detection.
- Exercise application and tunnel recovery after planned guest and host reboots.
- Retest journal delivery after deployments and expand logging across additional guest and application sources.
- Reconcile negative-path results without matching firewall evidence, and complete origin transport and header hardening tests.
- Keep private file transfers and media streaming on their separately authorized private access paths, not the ordinary public tunnel.
