2023-05-23 | 03:00 EDT | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Q/A

 Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * [Sync #16](https://github.com/openBackhaul/synchronization/issues/16)  | Method for managing require-instance statements to found
 * [VLAN-IF #28](https://github.com/openBackhaul/vlanInterface/issues/28) | require-instance==false at object-creation- and attribute-value-changed-notification manually corrected
 * [VLAN-FD #19](https://github.com/openBackhaul/vlanFd/issues/19) | require-instance==false at object-creation- and attribute-value-changed-notification manually corrected
 * [VLAN-FC #6](https://github.com/openBackhaul/vlanFc/issues/6) | require-instance==false at object-creation- and attribute-value-changed-notification manually corrected
 * [hybridMwStructure #29](https://github.com/openBackhaul/hybridMwStructure/issues/29) | clearingThresholdCrossAlarmsIsOn to be replaced by RPC 
 
### Issue to be approved next week 

 * none

## Next Steps towards 2.0

 * UML (almost done)
 * YANG (to be updated and generated: revision 2023-05-?? including the core-model)
 * YANG Tests 
 * init implementation and test with the current test functions
 * feedback from Implementation to UML/YANG and iterate
 * Creation of TR-532 v2.0

 * Tracking
   * https://github.com/openBackhaul/core/wiki/summary-of-issues
   * https://github.com/openBackhaul/core/wiki/Summary-of-issues(new)

## UML and YANG updates

 * [ltpAugment](https://github.com/openBackhaul/ltpAugment/tree/tsp)
 * [equipment](https://github.com/openBackhaul/equipment/tree/tsp)
 * [lldp](https://github.com/openBackhaul/lldp/tree/tsi)

 * first feedback: looks ok
 * any new finding should be followed by issues and its normal tracking

## CoreModel/SyncModel updates:

 * Clarification of current implementation required, please see comments of issue https://github.com/openBackhaul/synchronization/issues/7

## Mediator Instance Manager 

 * new requirement for operationalStatus and reset operation for a single mediator-instance by the mediator-instance-manager
 * changes on OpenAPI expected to cover the functionality
 * Mediator Instance Manager is not part of TR532 2.0
 * next step: architecting the issues and solution -> next Friday
   * further discussions with vendors

END OF THE MEETING

