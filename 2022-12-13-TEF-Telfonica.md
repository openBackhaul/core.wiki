2022-12-13 | 03:00 EST | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Q/A

 Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * QoS Profile
   * several lists
   * ingress list - qname is key - order matters
   * egress list has a different policy - here mapping number defines the order not the position in the list

  * request of introduction of the p-bit or - alignment between ingress and egress
  * AI: Roberto to create a new issue

 * sync 
   * clarification role for FD (FD-Port) and FC and FC-PORT

## Issue tracking

### Issue to be approved tomorrow 

 * [Equipment #6](https://github.com/openBackhaul/equipment/issues/6) MacInterface -a-n-d- -I-p-I-n-t-e-r-f-a-c-e- Instantiation
 * [Equipment #5](https://github.com/openBackhaul/equipment/issues/5) EthernetContainer

### Issue to be approved next week 

 * none

## Sync 
   * Clarification role for FD (FD-Port) and FC and FC-PORT
   * FC is representing Selector A, B and/or C 
   * FC as part of the FD
   * FC-ports -> are associated
   * selection process bases on limited LTPs - there are more LTP (sync)
     example: FD has more LTPs(potential)=10 - FC has less LTPs =2
   * FC-Switch references FC-port

   > creation for FC with a given number of FC-Ports - by the operator
   > sync source with parameters which are only available if selected 
     * parameters in the core-model are find
     * ssmConfigurationValue (ClockQualityLevel) parameter sync

The following procedure is proposed

- first create FC with FC-Port pointing to the LTPs as part of the selection process
- second modify LTP parameters which are functional once the LTP is part of a selection process

AI Martin: creation of an issue to agree about the process and to document the agreement

## VLAN Discussion

 *  Agreement on Description
   * Boolean 'untaggedCep'
   * Boolean 'untaggedPep' - not really needed as such function is provided on the other side (untaggedCep) but defined in standard - and implemented in several devices

 * Comments are review in the call 
 * terms untaggedCep and untaggedPep are defined by IEEE and should be kept.

 * discussion closed -> discussion should be added VLAN #30

## [SchedulerProfile](https://github.com/openBackhaul/schedulerProfile)

 * Options
   * use device CLI
   * create specific proposal 
   * create generic proposal 

  AI Martin: describe the generic way.

END OF THE MEETING

## Frequency Synchronization Modelling

 * [Sync #48](https://github.com/openBackhaul/synchronization/issues/48)
 * AI Martin: working on the proposal

## Equipment Discussion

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
