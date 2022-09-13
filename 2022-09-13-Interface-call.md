2022-09-13 | 03:00 EST | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Q/A

Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * [Sync #45](https://github.com/openBackhaul/synchronization/issues/45)

### Issue to be approved next week 

 * [Sync #26](https://github.com/openBackhaul/synchronization/issues/26)
 * [Sync #33](https://github.com/openBackhaul/synchronization/issues/33)

## Synchronization

 * [Sync #42](https://github.com/openBackhaul/synchronization/issues/42) -> AlexW, if draft proposal is ok
 * Email discussion: diff between implementation and model -> to be check by AlexW 

## CoreModel

 * 2.0 | [Core #9](https://github.com/openBackhaul/core/issues/9) | Identityref pointing to base identity is not valid | SyncProtection - to be checked if already solved -> check was successful - yang-to-be-provided -> thanks Prathiba -> addressed see commnents
 * 2.0 | [Core #10](https://github.com/openBackhaul/core/issues/10) | LogicalTerminationPoint::_(!)physicalPortReference String -> leafref | to be checked if already solved | AT&T  -> addressed see commnents
 * 2.0 | [Core #12](https://github.com/openBackhaul/core/issues/12) | manufacture-date is not date and time | to be checked if already solved | highstreet -> addressed see commnents
 * 2.0 | [Core #13](https://github.com/openBackhaul/core/issues/13) | Missing "reference" substatement in "revision" statement | to be checked if already solved | Huawei   -> addressed see commnents
 * 2.0 | [Core #14](https://github.com/openBackhaul/core/issues/14) | Wrong ordering of "path" statement | to be checked if already solved | TechM -> addressed see commnents
 * 2.0 | [Core #15](https://github.com/openBackhaul/core/issues/15) | Firmware Release and Licenses might influence Interface Capabilities | to be discussed | Tef Global -> addressed see commnents
 * 2.0 | [Core #16](https://github.com/openBackhaul/core/issues/16) | performance-monitoring-is-on on device level required | to be discussed - moving to 2.1  -> addressed see commnents
 * 2.0 | [Core #24](https://github.com/openBackhaul/core/issues/24) | Centralize storing of the timestamp of the latest attributeValueChangedNotification | to be discussed - moving to 2.1 | Nokia - to be continued tomorrow..
 * 2.0 | [Core #25](https://github.com/openBackhaul/core/issues/25) | New core module name? | answer: no - to be closed. | NEC
 * 2.0 | [Core #29](https://github.com/openBackhaul/core/issues/29) | Delete attributes related to configuration-and-switch-control | to be addressed | SIAE

END OF THE MEETING

## Profiles with capability 

 * How indicate the profile capability if not profile instance exists?
 * Profiles are created by server/device or client/operator?
   * Instantiation of profiles - from transmitter equipment (please see document chapter 6 profile)
   => at least one default profile
 * Issue: there is the exceptional case that existing devices can follow this requirement.
   * an RPC to create a default profile will solve the issue. 
   * profile parameters differ - issue per profile to be created for detailed discussion - Thanks Thorsten.
