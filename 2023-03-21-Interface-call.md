2023-03-21 | 03:00 EST | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Q/A

 Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * [WRED Profile #10](https://github.com/openBackhaul/wredProfile/issues/10) | Instantiation  -> proposal will be completed offline
 
### Issue to be approved next week 

 * none

## LLDP Function in 2.0?

 * focus of a subset LLDP for topo discovery
 * base is IEEE 802.1
   * in control-construct as lldp-container? (vs. function split across several objects
   * pointers to LTP (EthernetContainer) or (physical) port
 * impact on timelines
 * pre-work already done (openConfig vs ieee - proposal: go with ieee)
 * presentation for base line by Eduardo - App focus Senthilvel
 * Thorsten will create a repo.
 * Intro by Eduardo

## Pilot details (Ethernet Container FD)

* Controller per type of domain (MW, Optical, Router)
* SDTN on top (Transport Network controller)
* MDOI on top (MultiDomain Orchestration and Inventory)
* Too many translations needed in this normal layering
* A new approach is proposed: aligning SDN domains in parallel with the OSI network layers 
  * Interfaces between the domains do not transfer technology specific attributes
* need for EthernetContainerFD
  * any feedback so far?
  * 8 transport service offered (RPCs)
  * How to distinguish forwarding? 
    * Creating VLAN-FC if no ETH forwarding is available.

## Open Issues

 * [Priority](https://github.com/openBackhaul/core/wiki/priority-of-issues) 

 * Improve comment/description of the attribute "defaultVlanId".
   [VLAN-IF #31](https://github.com/openBackhaul/vlanInterface/issues/31)
 * [Ethernet Container FD](https://github.com/openBackhaul/ethernetContainerFd/issues/4)

END OF THE MEETING


## EthernetContainerFC

 * There is a need for modelling EthernetContainerFC and EthernetContainerFD - at least for the use case "ETH pass-through".
 * With such statement - can we work on the open issues?

### EthernetContainerFD

 * How to show the ETH potential of a topology?
   * ETH forwarding is a valid concept within TEF. -> need to model an EthernetContainerFD
   * modelling for ETH frame transport independent form VLANs - e.g. for switches and routers
   * representing a transport topology based on ETH

 * EthernetContainerFD
   * core-model:FD with LTP(LP=EthernetContainer)
   * augmentation for EthernetContainerFD should contain
     * capability -> L1-transport support
       * L1-transport-support = true allows remote operation for ETH-FC (create, delete, modify)
       * frame-forwarding-without-vlan
     * configuration
       * RPCs for operations of ETH-FC
         * create-l1-connection
           * input
             * references to 2 LTP(EthernetContainer)
           * output
             * success
               * FC:uuid
             * error
               * error-message
         * modify-l1-connection - not needed -> not modelled 
         * delete-l1-connection 
           * input
             * FC:uuid

 * EthernetContainerFC
   * core-model:FC -> with number of FC-Ports equals to 2.
   * Is there a need for augmentation? no!




## Profiles with capability 

 * How indicate the profile capability if not profile instance exists?
 * Profiles are created by server/device or client/operator?
   * Instantiation of profiles - from transmitter equipment (please see document chapter 6 profile)
   => at least one default profile
 * Issue: there is the exceptional case that existing devices can follow this requirement.
   * an RPC to create a default profile will solve the issue. 
   * profile parameters differ - issue per profile to be created for detailed discussion - Thanks Thorsten.
