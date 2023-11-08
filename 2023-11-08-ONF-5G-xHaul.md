2023-11-08 | 03:00 EDT | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

ONF Info: https://opennetworking.org/password-recovery/

## Issue to be approved 

 * [Sync #54](https://github.com/openBackhaul/synchronization/issues/54) | Mutually exclusive containers in sync-lp-spec -> approved as proposed
 * [Sync #57](https://github.com/openBackhaul/synchronization/issues/57) Redundant definitions of notifications -> approved as proposed
 * [HybridMWStructure #32](https://github.com/openBackhaul/HybridMWStructure/issues/32) Redundant definitions of notifications -> approved as proposed
 * [LLDP #5](https://github.com/openBackhaul/lldp/issues/5) | Redundant definitions of notifications -> approved as proposed
 * [MAC Interface #44](https://github.com/openBackhaul/macInterface/issues/44) | Redundant definitions of notifications  -> approved as proposed
 * [MAC FD #8](https://github.com/openBackhaul/macFd/issues/8) | Redundant definitions of notifications -> approved as proposed
 * [TDM Container #23](https://github.com/openBackhaul/tdmContainer/issues/23) | Redundant definitions of notifications -> approved as proposed
 * [VLAN Interface #33](https://github.com/openBackhaul/vlanInterface/issues/33) | Mandatory Attributes -> approved as proposed
 * [VLAN Interface #34](https://github.com/openBackhaul/vlanInterface/issues/34) | Redundant definitions of notifications -> approved as proposed
 * [VLAN FD #24](https://github.com/openBackhaul/vlanFd/issues/24) | Redundant definitions of notifications  -> approved as proposed
 * [VLAN FC #8](https://github.com/openBackhaul/vlanFc/issues/8) | Redundant definitions of notifications -> approved as proposed
 * [Wire Interface #47](https://github.com/openBackhaul/wireInterface/issues/47) | Mandatory Attributes  -> approved as proposed
 * [Wire Interface #48](https://github.com/openBackhaul/wireInterface/issues/48) | Redundant definitions -> approved as proposed
 * [IP Interface #17](https://github.com/openBackhaul/ipInterface/issues/17) | Redundant definitions  -> approved as proposed
 * [Alarms #14](https://github.com/openBackhaul/alarms/issues/14) | "resource-group-description" erroneously mandatory? -> approved as proposed
 * [Notifications #1](https://github.com/openBackhaul/Notifications/issues/1) | ??? Redundant definitions of notifications ??? -> rejected and closed
 * [AirInterface #59](https://github.com/openBackhaul/airInterface/issues/59) | Redundant definitions of notifications -> approved as proposed
 * [BackupAndRestore #5](https://github.com/openBackhaul/BackupAndRestore/issues/5) | Redundant definitions of notifications -> approved as proposed
 * [Equipment #32](https://github.com/openBackhaul/equipment/issues/32) | Redundant definitions of notifications -> approved as proposed
 * [Ethernet Container #56](https://github.com/openBackhaul/ethernetContainer/issues/56) | Redundant definitions of notifications -> approved as proposed
 * [Ethernet Container FC #1](https://github.com/openBackhaul/ethernetContainerFC/issues/1) | Redundant definitions of notifications -> approved as proposed
 * [Ethernet Container FD #5](https://github.com/openBackhaul/ethernetContainerFD/issues/5) | Redundant definitions of notifications -> approved as proposed
 * [Firmware #9](https://github.com/openBackhaul/firmware/issues/9) | Redundant definitions of notifications -> approved  as proposed
 * [LTP Augment #8](https://github.com/openBackhaul/LTPAugment/issues/8) | Redundant definitions of notifications -> approved as proposed
 * [Pure Ethernet Structure #25](https://github.com/openBackhaul/pureEthernetStructure/issues/25) | Redundant definitions of notifications -> approved as proposed

## LLDP

- identity after augment statement
  - Martin to give pyang feature of sorting according to yang guidelines to Prathiba 
  - `pyang -f yang --yang-canonical -o lldp-1-0.yang lldp-1-0.yang`

  - the command above should be used in the "post-processing" for all new generated yang models.

## AirInterface FD

 - see email from 2023-10-28
   - driven by app dev
   - link ID for legacy OSS tool - connection between two air-interface
   - action required for parallel air-interface-links
   - list of AirInterfaces 
     - NETCONF Subtree-filtering seams not an option
     - AirInterfaceFD - just to provide a List of AirInterface-LTPs

  - after discussion and a proposal there no further need for additional clarifications.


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








