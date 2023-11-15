2023-11-15 | 04:00 EDT | **10:00 UTC** | 10:00 GMT | 11:00 CET | 12:00 EET | 14:30 IST | 17:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

Mailing list: [link](https://groups.google.com/u/1/a/opennetworking.org/g/wireless-transport)

# Agenda

## Admin

 * no progress on the chair

## [MAC Interface #42](https://github.com/openBackhaul/macInterface/issues/42)

* Discussion on the proposed solutions

  * Maybe related standards?
    * IEEE has developed IEEE 802.1ag – Connectivity Fault Management
    * ITU-T has developed Recommendation Y.1731 - OAM functions and mechanisms for Ethernet based networks

  * Can be FD/FC modelling be applied to ControlPlane?
    * Comment by Martin: yes, the objects are abstract enough, but of case an explicit layer-protocol-name is required (maybe more?) 

  * Another proposal should be created to discuss an FD/FC solution based on the "requirement" that upper-layer operational-states are derived from lower-layer operational states. (later comment by Martin after the meeting: Attention: notifications!)

## [WireInterface #46](https://github.com/openBackhaul/wireInterface/issues/46)

  * Acceptance by NEC that the model does not need to be changed
  * Proposal to change the "description"
  * Check by TEF for the relationship of pmd-names and speed and duplex - to see the expected behaviour. 

## Open issues

 * https://github.com/openBackhaul/core/wiki/summary-of-issues

END OF THE MEETING

--
## Next Steps towards 2.0

 * UML (almost done)
 * YANG (to be updated and generated: revision 2023-05-?? including the core-model)
 * YANG Tests 
 * init implementation and test with the current test functions
 * feedback from Implementation to UML/YANG and iterate
 * Creation of TR-532 v2.0

 * Tracking
   * https://github.com/openBackhaul/core/wiki/Summary-of-issues








