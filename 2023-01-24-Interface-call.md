2023-01-24 | 03:00 EST | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Q/A

 Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * [Sync #48](https://github.com/openBackhaul/synchronization/issues/48) -> proposal made for Jan25
 * [Equipment #4](https://github.com/openBackhaul/equipment/issues/4) | PureEthernetStructure -> proposal made for Jan25
 * [Equipment #3](https://github.com/openBackhaul/equipment/issues/3) | AirEquipment -> proposal made for Jan25

### Issue to be approved next week 

 * [Equipment #1](https://github.com/openBackhaul/equipment/issues/1) | OUI needs a rule to translate it from hex to string
 * [LTP Augment #6](https://github.com/openBackhaul/ltpAugment/issues/6) | label information at LTP to be harmonized with Holder

## LTP Augment

 * [LTP Augment #5](https://github.com/openBackhaul/ltpAugment/issues/5) | Original LTP name as a dedicated attribute -> proposal for Feb8
 * [LTP Augment #5](https://github.com/openBackhaul/ltpAugment/issues/4) -> closed
 * [LTP Augment #5](https://github.com/openBackhaul/ltpAugment/issues/3) -> closed
 * [LTP Augment #5](https://github.com/openBackhaul/ltpAugment/issues/2) -> closed
 * [LTP Augment #1](https://github.com/openBackhaul/ltpAugment/issues/1) | YANG model importing unused model -> closed

## UML control of 'yang: mandatory = true' and 'yang: default-values'

 * [Sync #15](https://github.com/openBackhaul/synchronization/issues/15) -> on hold for 2.0
 * [VLAN FC #5](https://github.com/openBackhaul/vlanFc/issues/5) -> on hold for 2.0
 * [VlanFd #20](https://github.com/openBackhaul/vlanFd/issues/20) -> on hold for 2.0

Issues should discussed once UML2YANG can be chanced

## EthernetContainerFD

 * [EthernetContainerFD #2](https://github.com/openBackhaul/ethernetContainerFd/issues/2) | Supporting EthernetContainerFc Creation with proper UUID | create a proposal

## Open Issues

 * [Priority](https://github.com/openBackhaul/core/wiki/priority-of-issues) 

END OF THE MEETING


## Profiles with capability 

 * How indicate the profile capability if not profile instance exists?
 * Profiles are created by server/device or client/operator?
   * Instantiation of profiles - from transmitter equipment (please see document chapter 6 profile)
   => at least one default profile
 * Issue: there is the exceptional case that existing devices can follow this requirement.
   * an RPC to create a default profile will solve the issue. 
   * profile parameters differ - issue per profile to be created for detailed discussion - Thanks Thorsten.
