2023-07-04 | 03:00 EDT | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Q/A

 Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * [VLAN IF #28](https://github.com/openBackhaul/vlanInterface/issues/28) | require-instance==false at object-creation- and attribute-value-changed-notification manually corrected
 * [VLAN FD #19](https://github.com/openBackhaul/vlanFd/issues/19) | require-instance==false at object-creation- and attribute-value-changed-notification manually corrected
 * [VLAN FC #06](https://github.com/openBackhaul/vlanFc/issues/6) | require-instance==false at object-creation- and attribute-value-changed-notification manually corrected
 
### Issue to be approved next week 

 * [Sync #50](https://github.com/openBackhaul/synchronization/issues/50) | ptp-transparent-clock-default-dataset: Wrong data type
 * core #32
 
## VLAN-IF #32 updates:

 * [VLAN-IF #32](https://github.com/openBackhaul/vlanInterface/issues/32) | Contradictory type and description for vlan-interface-configuration/sub-layer-protocol-name -> proposal made

## Open Issues

 * [Sync #51](https://github.com/openBackhaul/synchronization/issues/51) | run-mode duplicates? -> proposal made
    * later yang generation to be check for intern-clock-ssm
    * the run-mode should stay "optional" in core-model.
 * [Sync #52](https://github.com/openBackhaul/synchronization/issues/52) | local-clock-identity duplicates?
   * to be checked - propose to discuss tomorrow.
 * [Sync #53](https://github.com/openBackhaul/synchronization/issues/53) | time-source duplicates?
   * to be checked - propose to discuss tomorrow.
 * [Sync #54](https://github.com/openBackhaul/synchronization/issues/54) | Mutually exclusive containers in sync-lp-spec
   * proposal made for July19th

END OF THE MEETING

--
Backlog 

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
00:40	[Sync #51](https://github.com/openBackhaul/synchronization/issues/51)	
[Michael Binder](https://wiki.opennetworking.org/display/~michael.binder) 

run-mode duplicates?
00:45	[Sync #52](https://github.com/openBackhaul/synchronization/issues/52)	
[Michael Binder](https://wiki.opennetworking.org/display/~michael.binder) 

local-clock-identity duplicates?
00:50	[Sync #53](https://github.com/openBackhaul/synchronization/issues/53)	
[Michael Binder](https://wiki.opennetworking.org/display/~michael.binder) 

time-source duplicates?
00:55	[Sync #54](https://github.com/openBackhaul/synchronization/issues/54)	
[Michael Binder](https://wiki.opennetworking.org/display/~michael.binder) 

Mutually exclusive containers in sync-lp-spec