2022-07-26 | 03:00 EST | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Q/A

Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

2022-07-19 | 03:00 EST | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference **NEW**: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Q/A

Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * [Equipment #25](https://github.com/openBackhaul/equipment/issues/25) 
 * [Sync #27](https://github.com/openBackhaul/synchronization/issues/27)

### Issues to be approved next week

 * [Sync #32](https://github.com/openBackhaul/synchronization/issues/32)

## Synchronization

 * continue working on Gendoc
   * 1588ProtocolVersion
   * ptpMacEncapsulation
     * destinationMacAddress (read-only)
     * vlanConfiguration
 * Telecom profile (see eMail of Danilo)
 * OpenIssues: https://github.com/openBackhaul/synchronization/issues


 * Info from Alex
   * PACP file to check the detail
   * ETHERNET/PTP
   * DestinationAddress is in the ETHERNET as part of the MAC layer
   * Please follow up: [Sync #27](https://github.com/openBackhaul/synchronization/issues/27)

 * parameter 1588ProtocolVersion
   * version 2
   * rename to Ieee1588ProtocolVersion
   * uint 8bit (Ieee1588-2019 states 4bit, but we dont have 4 bit as an option in UML)
   * comment discussed and modified 
   * readonly

 * parameter currentAbsoluteTime
   * to be checked by Eduardo 
   * assumption - this is the sysTime

 * parameter PTP_MAC_Encapsulation vlanConfiguration 
   * rename VLAN Configuration to vlanId
   * type int(16)
   * default: -1
   * Thorsten is going to create an issue

END OF THE MEETING

## Profiles with capability

 * How indicate the profile capability if not profile instance exists?
 * Profiles are created by server/device or client/operator?
   * Instantiation of profiles - from transmitter equipment (please see document chapter 6 profile)
   => at least one default profile
 * Issue: there is the exceptional case that existing devices can follow this requirement.
   * an RPC to create a default profile will solve the issue. 
   * profile parameters differ - issue per profile to be created for detailed discussion - Thanks Thorsten.
   

### Issues to be approved next week

 * [Equipment #25](https://github.com/openBackhaul/equipment/issues/25) 
 * [Sync #27](https://github.com/openBackhaul/synchronization/issues/27)

## Synchronization

 * continue working on Gendoc
   * 1588ProtocolVersion
   * ptpMacEncapsulation
     * destinationMacAddress (read-only)
     * vlanConfiguration
 * Telecom profile (see eMail of Danilo)
 * OpenIssues: https://github.com/openBackhaul/synchronization/issues


 * Info from Alex
   * PACP file to check the detail
   * ETHERNET/PTP
   * DestinationAddress is in the ETHERNET as part of the MAC layer
   * Please follow up: [Sync #27](https://github.com/openBackhaul/synchronization/issues/27)

 * parameter 1588ProtocolVersion
   * version 2
   * rename to Ieee1588ProtocolVersion
   * uint 8bit (Ieee1588-2019 states 4bit, but we dont have 4 bit as an option in UML)
   * comment discussed and modified 
   * readonly

 * parameter currentAbsoluteTime
   * to be checked by Eduardo 
   * assumption - this is the sysTime

 * parameter PTP_MAC_Encapsulation vlanConfiguration 
   * rename VLAN Configuration to vlanId
   * type int(16)
   * default: -1
   * Thorsten is going to create an issue

END OF THE MEETING

## Profiles with capability

 * How indicate the profile capability if not profile instance exists?
 * Profiles are created by server/device or client/operator?
   * Instantiation of profiles - from transmitter equipment (please see document chapter 6 profile)
   => at least one default profile
 * Issue: there is the exceptional case that existing devices can follow this requirement.
   * an RPC to create a default profile will solve the issue. 
   * profile parameters differ - issue per profile to be created for detailed discussion - Thanks Thorsten.
   
