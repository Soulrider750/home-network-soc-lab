# Jellyfin Server Plan

**Status: On hold pending a NAS for the media library.** The NAS will keep the library off the NucBox SSD. VM inventory, host capacity, NAS access, and VLAN 30 readiness will be checked when work resumes.

## Purpose and placement

The plan places Jellyfin in the NucBox **Media/internal-services VM** on VLAN 30 (`10.10.30.0/24`). Approved Trusted and Media clients will reach only the Jellyfin application endpoint. Remote playback will be evaluated separately. The existing Nextcloud VPN is dedicated to Nextcloud HTTPS.

| Component | Placement |
|---|---|
| Jellyfin application and metadata database | Media/internal-services VM, VLAN 30 |
| Media files | NAS library mounted for the Media/internal-services VM |
| Media clients | VLAN 40 Media and approved VLAN 20 Trusted clients |
| Logs | Specific forwarding path to Wazuh in VLAN 70 |

## Security requirements

- Do not forward Jellyfin application ports from the WAN or publish it through the public-project tunnel.
- Evaluate a private VPN path if remote streaming is needed. Restrict administrative access to approved devices.
- Use strong accounts and avoid public guest accounts.
- Limit Media VLAN access to the Jellyfin service; block Media-to-Trusted and unrelated Server services.
- Keep the guest OS and Jellyfin updated, and monitor authentication and service errors.
- Validate transcoding performance and storage demand on the actual NucBox before setting VM resources.

## Validation and recovery

Test local playback, NAS access, blocked WAN/public-tunnel access, and denied cross-zone paths. If remote playback is added, test its VPN path. Verify failed-login events after Wazuh is deployed. Back up Jellyfin configuration and metadata separately from replaceable media, and decide media backup scope before testing a restore.
