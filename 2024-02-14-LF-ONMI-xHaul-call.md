2024-02-14 | 04:00 EDT | **10:00 UTC** | 10:00 GMT | 11:00 CET | 12:00 EET | 14:30 IST | 17:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_NzJmY2FiNjktMGZiZS00MzYzLWExMmEtMDY3YjJmNmQyZGE0%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

Mailing list: [link](https://groups.google.com/u/1/a/opennetworking.org/g/wireless-transport)

# Agenda

## Admin

 * Alex not available next week, will be in Athens for the O-RAN face-to-face meeting

## Approval session

 * [Sync #58](https://github.com/openBackhaul/synchronization/issues/58) | Wrong when condition for augment
    * approved on 2024-02-14
 * [Sync #59](https://github.com/openBackhaul/synchronization/issues/59) | PtpDeviceType to be configurable
    * approved on 2024-02-14
 * [Sync #60](https://github.com/openBackhaul/synchronization/issues/60) | BitsType to be configurable
    * approved on 2024-02-14

## Open issues

 * https://github.com/openBackhaul/core/wiki/summary-of-issues

## Link Loss Forwarding

 * Assumption is that LLF Container is unidirectional, we can talk about if it should be bidirectional
 * Do we need to express the LLF Link?
 * LLF Containers number depends on the underlying hardware
 * Do other vendors implement LLF as well?
    * Nokia uses standard CCM and link loss, no specific LLF implementation -> that looks like not intra devices
    * E/// is a single configurable attribute (LLF enabled), available for Layer1, not for Layer2; it is bidirectional; present at the connection level (e.g. EthernetContainer FC) --> Issue [#2](https://github.com/openBackhaul/ethernetContainerFc/issues/2) added to ethernetFc to express such a capability 
    * 

--
END OF THE MEETING
