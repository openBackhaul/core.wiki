2023-07-18 | 03:00 EDT | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Q/A

 Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * Info by SIAE: implementation of the current version CoreModel.yang shows no issues. 
 * Some parameters in the actual equipment are mandatory -> which leads to the fact that the container 'actual-equipment' becomes mandatory. 
   see [Core #33](https://github.com/openBackhaul/core/issues/33)

## Issue tracking

### Issue to be approved tomorrow 

 * [VLAN-IF #32](https://github.com/openBackhaul/vlanInterface/issues/32) | Contradictory type and description for vlan-interface-configuration/sub-layer-protocol-name
 * [Sync #51](https://github.com/openBackhaul/synchronization/issues/51) | run-mode duplicates?
 * [Sync #52](https://github.com/openBackhaul/synchronization/issues/52) | local-clock-identity duplicates?
 * [Sync #53](https://github.com/openBackhaul/synchronization/issues/53) | time-source duplicates?
 * [Sync #54](https://github.com/openBackhaul/synchronization/issues/54) | Mutually exclusive containers in sync-lp-spec
 
### Issue to be approved next week 

 * [Core #33](https://github.com/openBackhaul/core/issues/33) | ActualEquipment does not longer depend on hardware plugged
 * [Sync #49](https://github.com/openBackhaul/synchronization/issues/49) | Mandatory Attributes 
 * [Sync #55](https://github.com/openBackhaul/synchronization/issues/55) | local-clock-identity duplicates again
 * [Alarm #10](https://github.com/openBackhaul/alarms/issues/10) | Mandatory Attributes 

## Open issues

 * https://github.com/openBackhaul/core/wiki/summary-of-issues
 * [EthernetContainer #54](https://github.com/openBackhaul/ethernetContainer/issues/54) | Choosing kind of forwarding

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