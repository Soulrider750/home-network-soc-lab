# SOC Investigation — Blocked Outbound Firefox Communication

**Date:** December 24, 2026  
**Project:** Home Network and SOC Lab  
**Severity:** Informational  
**Disposition:** Benign Positive  
**Confidence:** High  
**Status:** Closed

## Initial observation

While reviewing blocked outbound traffic, I identified an OPNsense firewall event involving a Linux workstation attempting HTTPS communication with a public third-party service. I initially considered it a low-severity event because of the destination's IP reputation and investigated before reaching a disposition.

The public record omits actual source and destination addresses, network placement, firewall identifiers, raw logs and lookup URLs that embed observed addresses.

| Indicator | Finding |
|---|---|
| Destination | Public cloud-hosted service |
| Protocol | TCP/HTTPS |
| Firewall action | Block |
| Firewall event category | Default deny / state violation |
| TCP flags | PSH, ACK |

## Investigation and findings

The packet contained PSH and ACK flags rather than an initial SYN and was consistent with data transfer during an existing TCP connection. Missing or expired firewall state was a possible explanation; the event alone did not establish the exact cause or whether earlier traffic was permitted.

Destination reputation was mixed:

| Source | Finding at the time of investigation |
|---|---|
| AbuseIPDB | High reported abuse confidence and numerous reports |
| SANS Internet Storm Center | Low observed risk score; cloud infrastructure |
| Mozilla vendor issue tracker | A vendor discussion associated the observed service with Firefox push notifications and described concerns about its reputation classification |

Mozilla documents that Firefox maintains a connection to its push service while the browser is open. Firefox had been left open for several days; I confirmed it was responsible for the observed connection. These observations provided a reasonable explanation despite the high abuse reputation. A stale firewall state remains a hypothesis. The prior TCP handshake, TLS contents, historical DNS and SIEM correlation were not verified in the recorded evidence.

## Disposition

I classified the event as a **Benign Positive** and lowered its severity from Low to Informational. The firewall block was a legitimate logged event, but the evidence was consistent with expected browser background communication rather than malicious activity. No endpoint isolation or firewall policy change was warranted for this particular event; future connections to the service or its infrastructure still require independent context.

## Takeaways

- Use IP reputation as an investigative indicator, not definitive evidence of malicious activity.
- Identify the responsible application and destination service before determining disposition.
- Distinguish confirmed firewall behavior from assumptions about connection state, and avoid unnecessary firewall policy changes based on a single event.

## References

- [Mozilla Support — Web Push notifications in Firefox](https://support.mozilla.org/en-US/kb/push-notifications-firefox)
- [AbuseIPDB](https://www.abuseipdb.com/)
- [SANS Internet Storm Center](https://isc.sans.edu/)

The original destination-specific lookups and evidence are retained privately to avoid correlating actual home-network communications with the public record.
