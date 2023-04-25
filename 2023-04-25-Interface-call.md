2023-04-18 | 03:00 EDT | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Q/A

 Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * [EthernetContainerFD #2](https://github.com/openBackhaul/ethernetContainerFd/issues/2) | Supporting EthernetContainerFc Creation with proper UUID 
 * [QoS Profile #10](https://github.com/openBackhaul/qosProfile/issues/10) | Wrong index in ingress-ip-dscp-to-per-hop-behavior-mapping-list
 * [QoS Profile #13](https://github.com/openBackhaul/qosProfile/issues/13) | QOS profile configuration: ingress list key parameter
 
### Issue to be approved next week 

 * [EthernetContainerFD #4](https://github.com/openBackhaul/ethernetContainerFd/issues/4) | Adding references to Policing and QoS Profile? 
 * [Equipment #11](https://github.com/openBackhaul/equipment/issues/11) | Expansion towards a general Equipment specification

## Equipment

 * [Equipment #27](https://github.com/openBackhaul/equipment/issues/27) | IpInterface Instantiation (on hold?)

 * Brainstorming:
   * IP Interface is part of 2.0 and implemented (at least be one vendor)
   * Is it possible having several IP-Interfaces per physical connector.
     * maybe, but we start with 1:1 - for MW - Routers might be different.
     * focus on DCN termination point - "OAM port", "management port"

  * IP address is currently configured onsite when bringing the node is added to the network.
  * Topic was part of PoC#5
  * Guidance: auto creation based on expected equipment
  * Adding an additional example in TransmitterEquipment for OAM port and its IP-Interface creation.
  * working on a proposal for May10th

## Open Issues

 * [Priority](https://github.com/openBackhaul/core/wiki/priority-of-issues) 

2.0 | [Sync #15](https://github.com/openBackhaul/synchronization/issues/15) | Method for managing mandatory statements to found | addressed | check with P
2.0 | [VLAN Fc #5](https://github.com/openBackhaul/vlanFc/issues/5) | RPC operation parameters should be mandatory | check with P
2.0 | [VLAN FD #20](https://github.com/openBackhaul/vlanFd/issues/20)| mandatory==true at _objectIdRef attributes inside notifications manually corrected | check with P

Possible solution for UML2Yang tool
- if multiplicity=1 AND no default value in UML -> yang mandatory statement should be added. 
- Prathiba is checking the code and provide feedback 


## Next Steps towards 2.0

 * UML (almost done)
 * YANG (to be updated and generated: revision 2023-05-??)
 * YANG Tests 
 * init implementation
 * Creation of TR-532 v2.0

END OF THE MEETING











