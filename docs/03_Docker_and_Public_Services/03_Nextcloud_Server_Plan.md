# Nextcloud Server Plan

**December 30, 2026:** Deployed, with approved LAN and private VPN access and synchronization previously verified. Ordered automatic startup is configured, the persistent data-mount dependency is verified, and encrypted VM-archive readability has passed. Independent application/data recovery and a planned host restart remain open. See the [December 9 deployment record](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) and [December 28–30 validation checkpoint](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md).

## Purpose and placement

Nextcloud provides private cloud storage in a dedicated Linux VM.

| Component | Placement |
|---|---|
| Nextcloud application and configuration | Docker Compose and persistent application storage on guest system disk |
| Database and cache | MariaDB and Redis, separate persistent storage inside the VM |
| Reverse proxy and TLS | Caddy with private HTTPS trust |
| User files | Dedicated externally attached filesystem mapped into the application |
| Logs | Wazuh forwarding planned; not yet evidenced |

The dedicated drive completed a full read scan with zero reported errors and remounted after an earlier guest reboot; a test file retained its checksum. Extended hardware self-test and qualification of other backup media remain separate. A read scan or remount does not establish complete disk health or data recovery.

## Access and security

- Approved LAN HTTPS and remote access with a dedicated, narrowly scoped OpenVPN path were verified. Client tests reached the intended HTTPS endpoint with VPN access and lost access when disconnected. Controlled TCP MSS adjustment resolved a prior observed timeout; the underlying cause remained unconfirmed.
- Restrict administrative interfaces, SSH and Docker management to approved paths.
- Configure trusted domains and applicable explicit proxy trust.
- Two-factor authentication and background maintenance were configured; retain the exact account and schedule details privately.
- Allow only required outbound services and a narrowly scoped telemetry path. Deny Nextcloud-initiated access to unrelated workloads and administrative zones.
- Do not expose this personal-data service through the public website tunnel.

## Backup and validation

A previous restore was owner-reported; its exact application-consistent recovery scope remains to be documented. The physically attached file-data disk is explicitly excluded from ordinary VM-image backup. Independent off-host backup must preserve matching database, application, configuration and data.

**December 23:** A quiesced encrypted archive of application, matched database volume, configuration and external user data was created and passed local integrity checks. It resides within the separately encrypted, off-host VM system disk archive; this is not a physical disk image or independently restored application copy. See the [interim backup validation](../06_Hardening_Backup_and_Operations/04_Interim_Backup_Validation_2026-12-23.md).

**December 30:** Nextcloud now participates in ordered guest startup. The data filesystem was mounted, its application mapping was inspected and a persistent Docker mount dependency and ordering requirement were confirmed. This is intended to prevent Docker startup without the required mount; actual absent-disk and host-reboot recovery remain untested. The encrypted VM archive passed checksum, decryption and compressed-stream readability checks. Independently extract the embedded archive, compare its recorded digest and perform matched recovery with verified database and file content. No new scheduled VM backup automation was configured.

The initial access and sync tests passed: desktop client integration, test-folder synchronization and opening an uploaded file on a second device. These do not establish denial from every unrelated zone. Follow-up includes wider controlled access-denial testing, failed-login telemetry, updates, validating firewall configuration recovery and investigating previously observed incomplete upload errors and a header warning.
