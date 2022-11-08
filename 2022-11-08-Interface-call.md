2022-11-08 | 03:00 EST | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Q/A

 Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

* [vlanFd #21](https://github.com/openBackhaul/vlanFd/issues/21) | Probably the pair of attributes is redundant and should be deleted from the vlanFd layer. Proposal to be made.

### Issue to be approved tomorrow 

 * [PolicingProfile #5](https://github.com/openBackhaul/policingProfile/issues/5)

### Issue to be approved next week 

 * none

## VLAN discussion

Discussion with TEF experts Dirk and Rainer. Probably Provider Edge Bridge not to be used in TEF network too soon. Maybe it will be relevant in Open RAN context, slicing, etc., but there is no plan yet.

Conclusion: assuring Customer Bridge and extended coverage of Provider Edge Bridge with reasonable effort.

END OF THE MEETING

## Frequency Synchronization Modelling

Mapping of T-REC-G.8264 Figure A.1 to FC and LTPs?

- https://www.itu.int/rec/T-REC-G.8264-201708-I (Figure A.2)
- https://www.etsi.org/deliver/etsi_i_ets/300400_300499/3004170601/01_60/ets_3004170601e01p.pdf (Figure 6) - same as G.781 

How this kind of schema can be implemented based on CoreModel and Sync_Pac?

- https://wiki.opennetworking.org/download/attachments/265093121/itut-goes-onf.pptx?api=v2

## Equipment Discussion

 * [Equipment #7](https://github.com/openBackhaul/equipment/issues/7) | VlanInterface and Profiles 

   * Common sense reached for "Consumer Bridge" and "Provider Bridge". 
   * https://wiki.opennetworking.org/download/attachments/265093121/ProviderEdgeBridge%20Discussion.pptx?api=v2

 * [Equipment #6](https://github.com/openBackhaul/equipment/issues/6) | MacInterface and IpInterface Instantiation
 * [Equipment #5](https://github.com/openBackhaul/equipment/issues/5) | EthernetContainer
 * [Equipment #4](https://github.com/openBackhaul/equipment/issues/4) | PureEthernetStructure
 * [Equipment #3](https://github.com/openBackhaul/equipment/issues/3) | AirEquipment
 * [Equipment #2](https://github.com/openBackhaul/equipment/issues/2) | partTypeIdentifier of non-pluggable connectors needs a rule to be filled
 * [Equipment #1](https://github.com/openBackhaul/equipment/issues/1) | OUI needs a rule to translate it from hex to string

## Profiles with capability 

 * How indicate the profile capability if not profile instance exists?
 * Profiles are created by server/device or client/operator?
   * Instantiation of profiles - from transmitter equipment (please see document chapter 6 profile)
   => at least one default profile
 * Issue: there is the exceptional case that existing devices can follow this requirement.
   * an RPC to create a default profile will solve the issue. 
   * profile parameters differ - issue per profile to be created for detailed discussion - Thanks Thorsten.
