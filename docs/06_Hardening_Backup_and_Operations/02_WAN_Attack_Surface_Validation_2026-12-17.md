# WAN Attack-Surface Validation — December 17, 2026

**Status: planned; no scan output or live exposure assessment has been recorded.** This checklist is for the operator's authorized assessment of the home network, not an Attack Lab exercise or third-party penetration test. Do not publish the actual WAN address or raw outputs.

## Scope and expected policy

- Confirm the exact public IPv4 address currently assigned to the operator and, if applicable, any owned globally routed IPv6 targets before testing. Establish ownership and ISP authorization/terms; exclude any ISP-managed or third-party infrastructure.
- Use an independent, authorized off-LAN vantage point. A scan from inside the network or through the private VPN does not measure the ordinary Internet-facing boundary.
- Compare exposure with intended OPNsense firewall, NAT/forwarding, VPN and IPv6 policies. Public portfolio and KEV applications are intentionally published through outbound Cloudflare Tunnels; their shared Cloudflare edge addresses are not owned WAN targets.
- Expect no direct inbound application or management service. A deliberately configured, authenticated VPN listener is an expected exception only if verified against current configuration.
- Keep the test non-destructive: low-rate discovery, port-state checks, and limited service identification for unexpected open ports. Avoid intrusive scripts, exploit attempts, denial-of-service or authentication attempts.

## Assessment and evidence checklist

- [ ] Record date, time zone, tool/version, authorization and source vantage point. Store target as `<OWNED_WAN_IP>` in public records.
- [ ] Export or inspect current WAN rules, NAT, VPN configuration, and any IPv6 firewall policy; identify intentionally permitted listeners without disclosing their real addresses, credentials or tokens.
- [ ] Record TCP reachability from the outside, including ports relevant to public web, private applications and management. A filtered or closed observation describes this vantage and time, not all possible traffic paths.
- [ ] Check only justified UDP candidates, such as an intended VPN listener; document ambiguity where UDP state is inconclusive.
- [ ] Compare observed listeners against the approved inventory. Investigate unexpected exposure using firewall logs and private service inventory before making changes.
- [ ] Independently check public site HTTPS via the normal public hostnames and approved private access via LAN/VPN. Do not scan Cloudflare shared infrastructure; tests of the owned site must stay within authorized application scope.
- [ ] Confirm denied paths for selected private services and management endpoints. Include checks when VPN is disconnected and repeat from approved clients when connected.
- [ ] If an unexpected rule or listener is confirmed, record the remediation, preserve recovery access, and repeat the same checks to validate it.
- [ ] Retain full evidence privately; publish only sanitized results and clearly state what was not tested.

## Results

| Check | Expected outcome | Actual result |
|---|---|---|
| WAN TCP exposure | No direct application/management listeners; approved exceptions only | Not recorded |
| WAN UDP exposure | Only documented listeners, if configured | Not recorded |
| IPv6 exposure (if applicable) | Same trust boundaries as intended IPv4 policy | Not recorded |
| Public website HTTPS | Approved service hostnames available through existing tunnels | Awaiting assessment |
| Private/management WAN denial | Not reachable directly | Not recorded |
| Authorized VPN and local service access | Succeeds only for approved paths | Awaiting assessment |

See the [firewall rule matrix](../01_Network_Design/03_Firewall_Rule_Matrix.md), [operations record](01_Hardening_Backup_and_Operations.md), and [current project checkpoint](../00_Project_Overview/06_Progress_and_Validation_2026-12-17.md).
