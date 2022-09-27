2022-09-27 | 03:00 EST | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Q/A

Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * Andreas: regarding RPC learned MAC address - includes management ports for OAM/DCN - different between OAM traffic and Data traffic

   - Which is the requirement LTP for OAM port (ETY, ETC, ..., MAC, VLAN-IF?) vs MAC Address in Table MAC Address in Table?
   - buffer size for MAC Address Tables in the device (MAC bridging table)
   - as a consequence not each MAC Address has an LTP associated

  - different parameters for OAM port -> OAM port conditional package???? 

  - create issue for later (2.1) to find a concept as consequence app at this moment must accept that fact not all MAC addresses point to an LTP

## Issue tracking

### Issue to be approved tomorrow 

 * [Sync #42](https://github.com/openBackhaul/synchronization/issues/42)
 * [Core #10](https://github.com/openBackhaul/core/issues/10)
 * [Core #12](https://github.com/openBackhaul/core/issues/12)
 * [Core #24](https://github.com/openBackhaul/core/issues/24)
 * [Core #25](https://github.com/openBackhaul/core/issues/25)
 * [Core #29](https://github.com/openBackhaul/core/issues/29)
 * [Core #21](https://github.com/openBackhaul/core/issues/21)

### Issue to be approved next week 

 * [Equipment #24](https://github.com/openBackhaul/core/issues/24)
 * [Equipment #22](https://github.com/openBackhaul/core/issues/22)
 * [Equipment #18](https://github.com/openBackhaul/core/issues/18)

## Equipment Discussion

 * [Equipment #12](https://github.com/openBackhaul/equipment/issues/12) | Name of the Vendor | | Create a proposal and go for it - see also comment 
 * [Equipment #11](https://github.com/openBackhaul/equipment/issues/11) | Expansion towards a general Equipment specification | Create a proposal and go for it. 
 * [Equipment #10](https://github.com/openBackhaul/equipment/issues/10) | Empty occupying-fru - WireEquipment | bug -> Prathiba should have a look, if the situation can be solved by UML2YANG. 
 * [Equipment #9](https://github.com/openBackhaul/equipment/issues/9] | UUID | see comments 
 * [Equipment #8](https://github.com/openBackhaul/equipment/issues/8) | Root instantiation | go with the proposal 
 * [Equipment #7](https://github.com/openBackhaul/equipment/issues/7) | VlanInterface and Profiles | go with the proposal
 * [Equipment #6](https://github.com/openBackhaul/equipment/issues/6) | MacInterface and IpInterface Instantiation
 * [Equipment #5](https://github.com/openBackhaul/equipment/issues/5) | EthernetContainer
 * [Equipment #4](https://github.com/openBackhaul/equipment/issues/4) | PureEthernetStructure
 * [Equipment #3](https://github.com/openBackhaul/equipment/issues/3) | AirEquipment
 * [Equipment #2](https://github.com/openBackhaul/equipment/issues/2) | partTypeIdentifier of non-pluggable connectors needs a rule to be filled
 * [Equipment #1](https://github.com/openBackhaul/equipment/issues/1) | OUI needs a rule to translate it from hex to string

END OF THE MEETING


## Profiles with capability 

 * How indicate the profile capability if not profile instance exists?
 * Profiles are created by server/device or client/operator?
   * Instantiation of profiles - from transmitter equipment (please see document chapter 6 profile)
   => at least one default profile
 * Issue: there is the exceptional case that existing devices can follow this requirement.
   * an RPC to create a default profile will solve the issue. 
   * profile parameters differ - issue per profile to be created for detailed discussion - Thanks Thorsten.
