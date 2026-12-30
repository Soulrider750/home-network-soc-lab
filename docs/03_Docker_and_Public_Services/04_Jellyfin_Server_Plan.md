# Jellyfin Server Plan

**December 30, 2026 status:** Initial private setup and administrator sign-in passed on December 9. The media VM is intentionally stopped and remains outside automatic guest startup while NAS storage is pending. Playback, transcoding and full media-zone IPv4 enforcement have not been validated. See the [December 22 infrastructure resource baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md) and [December 28–30 validation checkpoint](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md).

## Purpose and placement

Jellyfin is installed in a dedicated Linux VM in the private services zone. Earlier guest startup and application health checks passed and private sign-in was verified. The intended application path is restricted to approved Trusted and Media clients. Remote playback will be evaluated separately from the private Nextcloud VPN.

| Component | Placement |
|---|---|
| Jellyfin container | Official container image pulled during setup; installed version/digest still to be recorded privately for reproducible upgrades |
| Configuration, database and cache | Persistent guest system storage |
| Media library | Empty pending deployment of the NAS. Present the intended media share read-only to Jellyfin. |
| Media clients | Initial authorized private sign-in verified; approved local playback remains to be tested. |
| Logs | Forwarding to Wazuh planned; not yet evidenced |

The [deployment checkpoint](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) records the installer, firewall, image pull and login checks.

## Security requirements

- Do not publish the application directly on the WAN or through the public-projects tunnels.
- Evaluate a private VPN path if remote streaming is needed. Restrict administration to approved devices.
- Require authenticated accounts and avoid public guest access.
- Limit media-client access to the application; deny unrelated private-service and Trusted-device access.
- Maintain guest and container updates; monitor authentication and service errors.
- Measure transcoding and cache use before adjusting VM resource allocation.

## Validation and recovery

Before resuming the VM, record the installed image version/digest in private inventory, verify allocations and define the intended NAS and access boundaries. Recheck firewall policy after setup changes. Once the NAS share is mounted, verify authorized read access and library initialization; establish storage-dependent startup before including the guest in automatic boot. Test approved local playback, denied WAN/public-tunnel and cross-zone paths, and any approved private remote-access path. Verify failed-login telemetry after Wazuh onboarding. Back up configuration and metadata separately from replaceable media, and define recovery scope before undertaking a restore.
