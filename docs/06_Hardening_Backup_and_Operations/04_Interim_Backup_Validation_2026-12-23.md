# Interim Backup Validation — December 23, 2026

**Implementation status:** manual encrypted off-host backups created and integrity checks passed. Recovery validation, routine automation and independent extraction of embedded application archives remain open.

## Objective and initial inventory

The owner confirmed existing OPNsense, Omada switch and AP configuration exports were available. Their current freshness, storage location and tested restoration were not established in this session. The Proxmox backup storage listing returned no available backup archives. Its four provisioned VM boot disks and core host configuration needed an independent backup; Nextcloud's separately attached data disk is excluded from normal VM-level backups.

Independent off-host storage was chosen for the interim encrypted copies, with sufficient sampled free capacity. No NAS or new cold-backup medium was used. No permanent network permit was required.

## Application archive preparation

| Asset | Preparation and local validation | Off-host status |
|---|---|---|
| Nextcloud | Enabled maintenance mode; stopped Compose workloads and confirmed clean database exit. Archived deployment configuration, application data, MariaDB and Caddy volumes and user data on the attached disk. Redis cache was not separately archived. Encrypted the archive, checked archive readability and recorded private digest. Restarted the containers and disabled maintenance mode.  | Staged on the included VM system disk, so the later VM backup contains its encrypted archive. Standalone off-host extraction/matching digest and application restoration are not yet verified. The attached raw user-data disk itself remains excluded. |
| Wazuh | Created an encrypted configuration archive including manager configuration/custom rules/decoders, indexer, dashboard and Filebeat configuration. Archive creation and decryption/tar check returned success; private SHA-256 digest recorded.  | Embedded in the subsequent system disk backup. Independent extraction and recovery remain pending. This is not an application-consistent backup of indexed Wazuh data. |

Keep both original staged archives until independent extraction and integrity have been demonstrated.

## Temporary access and off-host archive creation

Initial SSH connections from the administrative workstation were denied by the existing inter-zone policy; the operator verified the firewall log. This operation did not install, enable or expose guest SSH. A temporary logged TCP SSH exception was limited to an approved administrative path, without opening guest SSH or altering authentication policy. The owner verified the hypervisor host-key fingerprint and authenticated through the approved route.

The core host configuration was archived and encrypted directly on the receiving workstation. It contains VM definitions, network and storage settings, and other core configuration including sensitive identity material; it is not a full host operating-system image. The archive listing and return statuses were checked successfully.

VM backups were streamed one at a time from Proxmox using `vzdump` snapshot mode, Zstandard compression and the documented SSH route, then encrypted on the receiver with GPG AES-256. The stopped Media Services VM remained stopped. The operator followed the staged backup/verification procedure using partial-file protection and pipe failure checks; no full-size unencrypted backup archive was retained on the host. VM snapshot-mode backups of running workloads are not guaranteed application-consistent.

## Backup inventory

| Artifact | Approximate size | Evidence |
|---|---:|---|
| Core Proxmox configuration archive | Small configuration archive | Archive creation and decrypt/list success shown |
| Public projects system disk | Included | Encrypted VMA archive present |
| Nextcloud system disk | Included | Encrypted VMA archive present; separate data archive nested inside |
| Media system disk | Included | Encrypted VMA archive present; VM remained stopped |
| SOC system disk | Included | Encrypted VMA archive present; separate configuration archive nested inside |
| **Total off-host encrypted backup set** | **Approximately 22 GiB** | Five encrypted artifacts, excluding the checksum manifest and without double-counting embedded application/configuration archives |

The final listing showed substantial remaining free capacity on the independent destination.

## Verification and rollback

- The five encrypted artifacts passed the SHA-256 manifest check, directly shown in the final terminal output. These hashes establish agreement with the locally recorded manifest; they do not prove application restorability or independent tamper resistance.
- The operator reported VM backup and VMA verification steps passed; individual VMA outputs were not separately supplied in the final screenshot.
- The reusable SSH backup connection was terminated. The temporary firewall exception was disabled and applied; the owner confirmed a fresh connection failed and a corresponding block appeared in firewall logs.
- No guest SSH server was installed, enabled or exposed.
- Post-backup VM status: Public Projects, Nextcloud and SOC Wazuh running; Media Services intentionally stopped.
- Nextcloud container output showed all four workloads running, MariaDB healthy and application maintenance mode disabled. Wazuh manager, indexer, dashboard and Filebeat reported active. The operator reported successful dashboard/telemetry, Nextcloud existing-file and public-service checks. No isolated restore was performed.

## December 30 follow-up

All five original encrypted artifacts passed SHA-256 manifest, decryption and archive-readability checks (compressed-stream tests for VM archives and tar traversal for the host configuration). These checks do not establish VMA parsing, guest recovery or independent application-data consistency. The verified December 23 point was retained; no new backup run or automated job was created. See the [latest checkpoint](../00_Project_Overview/08_Progress_and_Validation_2026-12-30.md).

## Remaining recovery work

- Confirm configuration-export freshness and a protected copy of each required network device configuration.
- Independently extract the embedded Nextcloud and Wazuh archives from the off-host VM backups; compare with original private checksums and verify decryption and contents. Record the procedure, passphrase recovery arrangements and results.
- Perform isolated VM restoration with conflict-free network placement and verify permitted and denied reachability.
- Recover and validate the matched Nextcloud application/database/user-data set, accounting for the excluded external disk; validate actual files and database/application state.
- Verify Wazuh config/rules/decoder and agent enrollment recovery plus an application-appropriate indexed-data recovery strategy. Live VM archive integrity is not an index consistency guarantee.
- Define backup frequency, retention, recovery point/time objectives, backup failure visibility and periodic restore testing. Plan NAS routine backups and separately encrypted offline media; no automation or additional copy is claimed for this checkpoint.

## References

- [Proxmox Backup and Restore](https://pve.proxmox.com/pve-docs/chapter-vzdump.html)
- [Nextcloud server backup documentation](https://docs.nextcloud.com/server/latest/admin_manual/maintenance/backup.html)
- [Hardening, backup, and operations plan](01_Hardening_Backup_and_Operations.md)

**Publication scope:** Only summarized validation results are public. Actual backup archives, private digests, device exports, internal addressing, operator identifiers, credentials, tokens and unredacted screenshots are not included. Material containing sensitive information must stay in protected private storage. The publication does not imply that recovery is fully validated.
