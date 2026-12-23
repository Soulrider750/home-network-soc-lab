# Nextcloud Server Plan

**Status as of December 22, 2026:** Deployed, with private LAN and off-LAN VPN access and sync verified at the December 9 checkpoint. VM 101 was running during the December 22 resource baseline (2 vCPUs, 4 GiB RAM, 64 GiB boot disk; automatic startup not enabled). This was not a new application-access test. Later validation items below remain open unless separately recorded. See the [December 17 progress and validation checkpoint](../00_Project_Overview/06_Progress_and_Validation_2026-12-17.md).

## Purpose and placement

Nextcloud provides private cloud storage on Ubuntu Server 24.04 VM 101 at `10.10.80.20` on VLAN 80. The [December 9 deployment checkpoint](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) records the validated access paths and storage tests.

| Component | Placement |
|---|---|
| Nextcloud application and configuration | Docker Compose and persistent application storage on the NucBox SSD |
| Database and cache | MariaDB and Redis on the internal SSD in the same VM |
| Reverse proxy and TLS | Caddy inside VM 101 with a private HTTPS CA |
| User files | Dedicated external Toshiba drive mounted in the guest at `/srv/nextcloud-data`, with files under `data/` |
| Logs | Forwarding to deployed Wazuh VM 103 on VLAN 70 is planned for Nextcloud; not yet evidenced |

The dedicated drive completed a full read scan with zero reported errors. It remounted after a guest reboot and the test file matched its checksum. The extended SMART self-test remains incomplete, and the separate Seagate drive's qualification remains unresolved. Monitor data and backup capacity as file use grows; a read scan or remount test is not a full disk-health or backup validation.

## Access and security

- Direct HTTPS from Trusted VLAN 20 was verified. Off-LAN access uses a dedicated OPNsense OpenVPN split tunnel with a host-only route and TCP 443 access to Nextcloud. The Mac and Android test clients reached the HTTPS status endpoint with the VPN connected and lost access after disconnecting. Scoped TCP MSS normalization resolved the observed HTTPS timeout; the underlying cause remains unconfirmed. Caddy HTTPS trust and OpenVPN certificate trust were set up separately.
- Restrict its admin interface, SSH, and Docker management to approved administrator paths.
- Configure trusted domains and, only if a proxy is deployed, explicit trusted proxy addresses and forwarded-client settings.
- The administrator group requires 2FA. The separate daily account uses TOTP. Cron background jobs and an overnight maintenance window are configured, and a mimetype repair cleared the corresponding setup warning.
- Permit only the outbound services needed for updates and notifications, and a narrow log path to Wazuh.
- Deny Nextcloud-initiated access to the public-projects VM, Trusted devices, and Management VLAN by default.

## Backup and validation

The owner reported a successful restore test and off-host backup copies on a Mac and removable storage. Document whether the recoverable copy contains the matching database, configuration, and user files. Automated network backups are deferred. The [December 22 resource baseline](../06_Hardening_Backup_and_Operations/03_Infrastructure_Resource_Utilization_Baseline_2026-12-22.md) records that the approximately 2 TB attached data disk has `backup=0` in the VM configuration and therefore is excluded from Proxmox VM backups. Verify that separate off-host backups cover user data and are recoverable together with the database and configuration. Confirm intended VM startup and dependency behavior before a planned restart test.

**December 23 follow-up:** A quiesced encrypted archive of the application, matched MariaDB volume, deployment configuration and external user data was created and passed local integrity checks. The archive resides within the now-off-host encrypted VM system disk backup, although the raw attached disk remains excluded. Independent extraction, original digest comparison and matched application/user-data restoration are still pending. See the [interim backup validation](../06_Hardening_Backup_and_Operations/04_Interim_Backup_Validation_2026-12-23.md).

The initial access and sync tests are complete: the desktop client integrated with macOS Finder, test-folder sync passed, and a Mac-uploaded file opened on Android. These client-path tests are not a comprehensive proof of denied access from other zones. Follow-up includes broader WAN and cross-zone denial tests, failed-login logging, an update review, and verifying that the OPNsense backup includes the later Trusted-access rule. A December maintenance check surfaced a missing HSTS warning and incomplete upload errors. The cause of the upload errors remains open.
