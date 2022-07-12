2022-07-12 | 03:00 EST | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * [Alarms #9](https://github.com/openBackhaul/alarms/issues/9)

### Issues to be approved next week

 * none

## Synchronization

 * continue working on Gendoc
   * 1588ProtocolVersion
   * ptpMacEncapsulation
     * destinationMacAddress (read-only)
     * vlanConfiguration
 * Telecom profile (see eMail of Danilo)
 * OpenIssues: https://github.com/openBackhaul/synchronization/issues

## Equipment (sequence-id)

 * Proposal Document: https://wiki.opennetworking.org/download/attachments/265093121/proposal-sequence-id.0.3.docx?api=v2
 * Issue: https://github.com/openBackhaul/equipment/issues/25


END OF THE MEETING

## Profiles with capability

 * How indicate the profile capability if not profile instance exists?
 * Profiles are created by server/device or client/operator?
   * Instantiation of profiles - from transmitter equipment (please see document chapter 6 profile)
   => at least one default profile
 * Issue: there is the exceptional case that existing devices can follow this requirement.
   * an RPC to create a default profile will solve the issue. 
   * profile parameters differ - issue per profile to be created for detailed discussion - Thanks Thorsten.
   
