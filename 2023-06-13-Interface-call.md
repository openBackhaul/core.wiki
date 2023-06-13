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

## LTP Augment

 * new UML published 
 * YANG available too
 * https://github.com/openBackhaul/ltpAugment/tree/tsp
 * discussion about multi
 * https://git.opendaylight.org/gerrit/c/yangtools/+/47531
   * mandatory for augment

## UML and YANG

 * Email by Prathiba
 * no UML updates needed
 * LLDP shared association (remote statistics)

## LLDP 

 * further discussion - (e.g. protocol-collection)
 * input from Nader about 
   * copyright
   * "units" if already available

[2023-05-23]
 * missing when-statement for the augment for LLDP
   * should be similar to the LayerProtocolName
 * "ProtocolCollection" class to core-model-1-4
   * UML vs. PostProcessing
   /control-contruct/protocol-collection/protocol/lldp

   * protocol-collection and protocol are defined in EquipmentAugment
   * status: bug-free according to pyang
 * An LldpSpec class needs to be added
 * YANG defined a protocol-name-type-def better to use identify
   * Prathiba to check the process
   * first analysis: post-processing needs to be enhanced 

## require-instance

  * https://github.com/OpenNetworkingFoundation/5G-xHaul/pull/49


  * [Sync #16](https://github.com/openBackhaul/synchronization/issues/16)  | Method for managing require-instance statements to found
  * [VLAN-IF #28](https://github.com/openBackhaul/vlanInterface/issues/28) | require-instance==false at object-creation- and attribute-value-changed-notification manually corrected
  * [VLAN-FD #19](https://github.com/openBackhaul/vlanFd/issues/19) | require-instance==false at object-creation- and attribute-value-changed-notification manually corrected
  * [VLAN-FC #6](https://github.com/openBackhaul/vlanFc/issues/6) | require-instance==false at object-creation- and attribute-value-changed-notification manually corrected

## Next Steps towards 2.0

 * UML (almost done)
 * YANG (to be updated and generated: revision 2023-05-?? including the core-model)
 * YANG Tests 
 * init implementation and test with the current test functions
 * feedback from Implementation to UML/YANG and iterate
 * Creation of TR-532 v2.0

END OF THE MEETING















00:08	[hybridMwStructure #29](https://github.com/openBackhaul/hybridMwStructure/issues/29)	[Roberto Servadio](https://wiki.opennetworking.org/display/~roberto.servadio) 	
https://github.com/openBackhaul/hybridMwStructure/issues/29 → proposal made

INFO: to be approved next week