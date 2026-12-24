# SOC Investigation — Blocked Outbound Firefox Communication

**Date:** December 24, 2026  
**Project:** Home Network and SOC Monitoring Lab  
**Severity:** Informational  
**Disposition:** Benign Positive  
**Confidence:** High  
**Status:** Closed

## Initial observation

While reviewing blocked outbound connections in my home network, I identified an OPNsense firewall event involving a Linux workstation communicating with a public IP address over TCP port 443. I initially considered this a low-severity event based on the destination's IP reputation and decided to investigate further before determining whether the activity was suspicious.

The following details are relevant to the investigation. Internal addressing, network placement, firewall identifiers, and raw telemetry have been omitted from this public record.

| Indicator | Finding |
|---|---|
| Destination IP (public third-party service) | 34.107.243.93 |
| Destination port | TCP/443 |
| Firewall action | Block |
| Firewall event category | Default deny / state violation |
| TCP flags | PSH, ACK |

## Investigation and findings

I reviewed the firewall event and identified that the packet contained PSH and ACK flags rather than an initial SYN. The packet was consistent with data being sent during an existing TCP connection. A missing or expired firewall state was a possible explanation, but the event alone did not establish the exact cause of the block or whether earlier traffic had been permitted.

I then reviewed the reputation of the destination IP and found the following:

| Source | Finding at the time of investigation |
|---|---|
| AbuseIPDB | 100% abuse confidence score; 1,721 reports from 116 distinct reporters |
| SANS Internet Storm Center | Risk score of 0/10; Google Cloud infrastructure (AS396982) |
| Mozilla Bugzilla | Issue #2101371 identifies the IP as part of Mozilla's push notification service and documents concerns about its AbuseIPDB reputation |

The most useful finding was the association with `push.services.mozilla.com`. Mozilla documents that Firefox maintains a connection to its push service while the browser is open. I had left Firefox open for several days, and I confirmed that Firefox was responsible for the observed connection.

These findings gave me a reasonable explanation for the traffic despite the high AbuseIPDB score. A stale firewall state remains a possible explanation for the block, rather than a confirmed finding. A previous TCP handshake, TLS contents, and historical DNS or SIEM correlation were not verified in the evidence recorded for this investigation.

## Disposition

I classified the event as a **Benign Positive** and reduced its severity from Low to Informational. The firewall block was a legitimate logged event, but the available evidence was consistent with expected Firefox background communication rather than malicious activity.

I determined that further investigation, endpoint isolation, or a firewall policy change was not warranted for this particular event. This disposition does not establish that every future connection to the same IP address will be benign.

## Takeaways

This investigation was a useful example of applying SOC investigation practices to my own network. Had I relied strictly on IP reputation, I could have unnecessarily classified legitimate browser activity as suspicious.

- I will continue to use IP reputation as an investigative indicator rather than definitive evidence of malicious activity.
- Identifying the responsible application and the destination service is important before determining an appropriate disposition.
- I will distinguish confirmed firewall behavior from assumptions about connection state and avoid unnecessary firewall rule changes based on a single event.

## References

- [Mozilla Bugzilla #2101371 — Mozilla push service IP flagged by AbuseIPDB](https://bugzilla.mozilla.org/show_bug.cgi?id=2101371)
- [Mozilla Support — Web Push notifications in Firefox](https://support.mozilla.org/en-US/kb/push-notifications-firefox)
- [AbuseIPDB — 34.107.243.93](https://www.abuseipdb.com/check/34.107.243.93)
- [SANS Internet Storm Center — 34.107.243.93](https://isc.sans.edu/ipinfo/34.107.243.93)
