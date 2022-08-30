2022-08-30 | 03:00 EST | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Q/A

Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * none

### Issues to be approved next time: **2022-09-07**

 * [Sync #24](https://github.com/openBackhaul/synchronization/issues/24)
 * [Sync #25](https://github.com/openBackhaul/synchronization/issues/25)
 * [Sync #26](https://github.com/openBackhaul/synchronization/issues/26)
 * [Sync #34](https://github.com/openBackhaul/synchronization/issues/34)
 * [Sync #35](https://github.com/openBackhaul/synchronization/issues/35)
 * [Sync #36](https://github.com/openBackhaul/synchronization/issues/36)
 * [Sync #37](https://github.com/openBackhaul/synchronization/issues/37)
 * [Sync #38](https://github.com/openBackhaul/synchronization/issues/38)
 * [Sync #39](https://github.com/openBackhaul/synchronization/issues/39)
 * [Sync #40](https://github.com/openBackhaul/synchronization/issues/40)
 * [Sync #41](https://github.com/openBackhaul/synchronization/issues/41)
 * [Sync #43](https://github.com/openBackhaul/synchronization/issues/43)
 * [Core #28](https://github.com/openBackhaul/core/issues/28) selected-fc-port must be a reference

## Synchronization

 * [Sync #42](https://github.com/openBackhaul/synchronization/issues/42) -> AlexW, if draft proposal is ok
 * [Sync #45](https://github.com/openBackhaul/synchronization/issues/45) -> proposal made

END OF THE MEETING

## Profiles with capability 

 * How indicate the profile capability if not profile instance exists?
 * Profiles are created by server/device or client/operator?
   * Instantiation of profiles - from transmitter equipment (please see document chapter 6 profile)
   => at least one default profile
 * Issue: there is the exceptional case that existing devices can follow this requirement.
   * an RPC to create a default profile will solve the issue. 
   * profile parameters differ - issue per profile to be created for detailed discussion - Thanks Thorsten.
