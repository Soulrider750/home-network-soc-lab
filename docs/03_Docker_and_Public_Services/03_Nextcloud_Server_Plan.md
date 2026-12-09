# Nextcloud Server Plan

## Purpose and placement

Nextcloud provides private cloud storage on Ubuntu Server 24.04 VM 101 at `10.10.80.20` on VLAN 80. The [December 9 deployment checkpoint](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) records the validated access paths and storage tests.

| Component | Placement |
|---|---|
| Nextcloud application and configuration | Docker Compose and persistent application storage on the NucBox SSD |
| Database and cache | MariaDB and Redis on the internal SSD in the same VM |
| Reverse proxy and TLS | Caddy inside VM 101 with a private HTTPS CA |
| User files | Dedicated external Toshiba drive mounted in the guest at `/srv/nextcloud-data`, with files under `data/` |
| Logs | Wazuh forwarding on VLAN 70 is planned |

The external drive remounted after a guest reboot and the test file matched its checksum. The extended SMART self-test remains incomplete. Monitor data and backup capacity as file use grows.

## Access and security

- Direct HTTPS from Trusted VLAN 20 was verified. Off-LAN access uses a dedicated OPNsense OpenVPN split tunnel with a host-only route and TCP 443 access to Nextcloud. The Mac and Android test clients reached it with the VPN connected and lost access after disconnecting. Caddy HTTPS trust and OpenVPN certificate trust were set up separately.
- Restrict its admin interface, SSH, and Docker management to approved administrator paths.
- Configure trusted domains and, only if a proxy is deployed, explicit trusted proxy addresses and forwarded-client settings.
- The administrator group requires 2FA. The separate daily account uses TOTP. Cron background jobs and an overnight maintenance window are configured, and a mimetype repair cleared the corresponding setup warning.
- Permit only the outbound services needed for updates and notifications, and a narrow log path to Wazuh.
- Deny Nextcloud-initiated access to the public-projects VM, Trusted devices, and Management VLAN by default.

## Backup and validation

The owner reported a successful restore test and off-host backup copies on a Mac and removable storage. Document whether the recoverable copy contains the matching database, configuration, and user files. Automated network backups are deferred.

The initial access and sync tests are complete. Follow-up includes broader WAN and cross-zone denial tests, failed-login logging, and an update review. A December maintenance check surfaced a missing HSTS warning and incomplete upload errors. The cause of the upload errors remains open.
