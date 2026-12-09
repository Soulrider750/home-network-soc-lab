# Public Projects and Cloudflare Tunnel

## Purpose

Public Projects VM 100 on VLAN 81 hosts the CISA KEV dashboard and portfolio. Each site has its own Compose project, NGINX origin, and outbound `cloudflared` connector. External HTTPS passed for both sites after cutover. See the [December 9 deployment checkpoint](../00_Project_Overview/05_NucBox_and_Service_Deployment_2026-12-09.md) for the migration and refresh evidence.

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
| Jellyfin | Private setup verified in VLAN 30. VM stopped pending NAS storage. | The planned media library belongs on the NAS. |
| Wazuh and administration | Private management access | No public hostname |

Keep tunnel credentials outside Git and scope each connector to its own public origin. The private service access paths are managed separately through OPNsense.

## Network policy

- No inbound WAN port forward is required for the KEV dashboard or portfolio when served exclusively through the tunnel. A static public IP is not a dependency for these sites.
- Allow the public connectors outbound traffic to Cloudflare's documented tunnel endpoints on UDP 7844 (QUIC) and TCP 7844 (HTTP/2), plus required DNS and update traffic. Recheck the Cloudflare destination list before changing egress policy.
- Permit only the public VM's necessary outbound feed retrieval, updates, and log delivery. Block public-project access to Nextcloud data, Jellyfin, Wazuh administration, and the Management VLAN.
- Keep NGINX access/error logs and application logs for Wazuh. OPNsense can see the encrypted tunnel connection, not the visitors' underlying HTTP requests.

## Remaining validation

Confirm the scheduled KEV refresh from service logs, test recovery of both deployments and their tunnel paths, and document origin logging and blocked traffic from the public VM to private and management zones.

Cloudflare's current public-route guidance calls for a specific paid service to serve video and other large files. This plan keeps Jellyfin and private Nextcloud transfers off the ordinary public tunnel.
