2022-08-02 | 03:00 EST | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Q/A

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * [Sync #32](https://github.com/openBackhaul/synchronization/issues/32)
 * [Sync #30](https://github.com/openBackhaul/synchronization/issues/30)
   * INFO: [Sync #31](https://github.com/openBackhaul/synchronization/issues/31) - ??? we should not decided on #30 before #31 ???
 * [Sync #29](https://github.com/openBackhaul/synchronization/issues/29)
 * [Sync #28](https://github.com/openBackhaul/synchronization/issues/28)

### Issues to be approved next week

 * [WireInterface #45](https://github.com/openBackhaul/wireInterface/issues/45)
 * [Firmware #8](https://github.com/openBackhaul/firmware/issues/8)

## Synchronization

 * Thorsten has send a new gendoc and UML view by email 2022-07-28 - thanks a lot!
 * Contribution by Eduardo
   * https://github.com/openBackhaul/synchronization #34 ... #35

Proposal made for 
  * https://github.com/openBackhaul/synchronization/issues/34
  * https://github.com/openBackhaul/synchronization/issues/35

END OF THE MEETING

## Profiles with capability

 * How indicate the profile capability if not profile instance exists?
 * Profiles are created by server/device or client/operator?
   * Instantiation of profiles - from transmitter equipment (please see document chapter 6 profile)
   => at least one default profile
 * Issue: there is the exceptional case that existing devices can follow this requirement.
   * an RPC to create a default profile will solve the issue. 
   * profile parameters differ - issue per profile to be created for detailed discussion - Thanks Thorsten.
