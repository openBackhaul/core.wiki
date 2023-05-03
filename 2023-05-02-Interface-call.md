2023-05-02 | 03:00 EDT | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Q/A

 Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * [EthernetContainerFD #4](https://github.com/openBackhaul/ethernetContainerFd/issues/4) | Adding references to Policing and QoS Profile? 
 * [Equipment #11](https://github.com/openBackhaul/equipment/issues/11) | Expansion towards a general Equipment specification
 
### Issue to be approved next week 

 * [Equipment #27](https://github.com/openBackhaul/equipment/issues/27) | IpInterface Instantiation

## LLDP 
 * CIM input (https://wiki.opennetworking.org/download/attachments/265093121/Attaching%20to%20CIM.pptx?api=v2)
 * ControlConstruct vs ForwardingDomain
   * Advantages for ControlConstruct/Protocols
     * where Protocols is just a grouping functionality which contains LLDP functions and later
       maybe OSPF and others 

   * Disadvantages for ForwardingDomain
     * could be confusion as the configuration for different ForwardingDomains can be different
     * several Identifiers for the node/device because there are several FD
     * does not consider the requirement for similar modelling like IEEE 802.1 ABcu
     * each LLDP port works by its own - there is no forwarding -> so the FD as root should not give the 
      impression the forwarding will happen

  * Conclusion: 

    * a new ObjectClass 'Protocols' should be attached to the ControlContruct ObjectClass
    * the LLDP ObjectClass will be attached to 'Protocols'

       |- ControlConstuct

          |- Protocols

             |- LLDP

             |- <more in future e.g. OSPF>

## Open Issues

 * [Priority](https://github.com/openBackhaul/core/wiki/priority-of-issues) 

2.0 | [Sync #15](https://github.com/openBackhaul/synchronization/issues/15) | Method for managing mandatory statements to found | addressed | Proposal made for 17th May 2023

2.0 | [VLAN Fc #5](https://github.com/openBackhaul/vlanFc/issues/5) | RPC operation parameters should be mandatory | Proposal made for 17th May 2023

2.0 | [VLAN FD #20](https://github.com/openBackhaul/vlanFd/issues/20)| mandatory==true at _objectIdRef attributes inside notifications manually corrected | Proposal made for 17th May 2023

## Next Steps towards 2.0

 * UML (almost done)
 * YANG (to be updated and generated: revision 2023-05-?? including the core-model)
 * YANG Tests 
 * init implementation and test with the current test functions
 * feedback from Implementation to UML/YANG and iterate
 * Creation of TR-532 v2.0

END OF THE MEETING











