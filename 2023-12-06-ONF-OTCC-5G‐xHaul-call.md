2023-12-06 | 04:00 EDT | **10:00 UTC** | 10:00 GMT | 11:00 CET | 12:00 EET | 14:30 IST | 17:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_NzJmY2FiNjktMGZiZS00MzYzLWExMmEtMDY3YjJmNmQyZGE0%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

Mailing list: [link](https://groups.google.com/u/1/a/opennetworking.org/g/wireless-transport)

# Agenda

## Admin

 * no progress on the chair
 * Martin in vacation from 2023-12-11 to 2024-01-12 (blush)

 * Meeting Dec26 cancelled
 * Meeting Dec27 cancelled
 * Meeting Jan2 cancelled
 * Meeting Jan3 cancelled

## Approval session

 * [WireInterface #46](https://github.com/openBackhaul/wireInterface/issues/46) | PMD Names
   * approved as proposed

## YANG generation

  * order of YANG statements according to YANG Guidelines RFC 7950 Section 14
```
14.  YANG ABNF Grammar
   In YANG, almost all statements are unordered.  The ABNF grammar
   [RFC5234] [RFC7405] defines the canonical order.  To improve module
   readability, it is RECOMMENDED that clauses be entered in this order.
```
  * related statement was in ONF wiki and is lost
  * Example command : `pyang -f yang --yang-canonical -o lldp-1-0.yang lldp-1-0.yang`
  * now a the lost information from the meeting minutes are stored here again
  * By intention no issue is created, avoiding the overhead of issues tracking for all yang modules. 

## [Equipment Reset](https://github.com/openBackhaul/equipment/issues/31) | Equipment #31

 * Working on a proposal in UML
   * no further comments so far
   * working on the proposal
   * open question to be discussed Dec12
     * Do current devices support a "force" restart?

## Open issues

 * https://github.com/openBackhaul/core/wiki/summary-of-issues

--
END OF THE MEETING







