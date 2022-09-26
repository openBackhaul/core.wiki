2022-09-27 | 03:00 EST | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Q/A

Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * [Sync #26](https://github.com/openBackhaul/synchronization/issues/26)
 * [Sync #27](https://github.com/openBackhaul/synchronization/issues/27)
 * [Sync #33](https://github.com/openBackhaul/synchronization/issues/33)
 * [Core #20](https://github.com/openBackhaul/core/issues/20)

### Issue to be approved next week 

 * [Sync #42](https://github.com/openBackhaul/synchronization/issues/42)

 * [Core #10](https://github.com/openBackhaul/core/issues/10)
 * [Core #12](https://github.com/openBackhaul/core/issues/12)
 * [Core #24](https://github.com/openBackhaul/core/issues/24)
 * [Core #25](https://github.com/openBackhaul/core/issues/25)
 * [Core #29](https://github.com/openBackhaul/core/issues/29)
 * [Core #21](https://github.com/openBackhaul/core/issues/21)

## Synchronization

 * Email discussion: diff between implementation and model -> to be check by AlexW 

## Core-Model

   The following issues are related to CoreModel #28 and need to be reverted.
   
  * [Core #21](https://github.com/openBackhaul/core/issues/21)
  * [Core #20](https://github.com/openBackhaul/core/issues/20)

END OF THE MEETING

## Equipment

 * Equipment #24 | Statement about Technology specific operationalState attributes to be double checked | Create a proposal and go for it.
 * Equipment #22 | Wrong class diagram in TransmitterEquipment specification | Create a proposal and go for it.
 * Equipment #18 | Sequence-id examples as annex to TransmitterEquipment document | Create a proposal and go for it.
 * Equipment #12 | Name of the Vendor | | Create a proposal and go for it - see also comment 
 * Equipment #11 | Empty occupying-fru - WireEquipment | bug -> Prathiba should have a look, if the situation can be solved by UML2YANG. 
 * Equipment #11 | Expansion towards a general Equipment specification | Create a proposal and go for it. 
 * Equipment #10 | Empty occupying-fru - WireEquipment | bug -> Prathiba should have a look, if the situation can be solved by UML2YANG. 
 * Equipment #9 | UUID | see comments 
 * Equipment #8 | Root instantiation | go with the proposal 


## Profiles with capability 

 * How indicate the profile capability if not profile instance exists?
 * Profiles are created by server/device or client/operator?
   * Instantiation of profiles - from transmitter equipment (please see document chapter 6 profile)
   => at least one default profile
 * Issue: there is the exceptional case that existing devices can follow this requirement.
   * an RPC to create a default profile will solve the issue. 
   * profile parameters differ - issue per profile to be created for detailed discussion - Thanks Thorsten.
