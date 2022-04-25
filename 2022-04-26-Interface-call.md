2022-04-26 | 03:00 EST | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * none

### Issues to be approved next week

 * none

## Question about profiles

 * Handling of profile
   * no capabilities if no profile 
   * first assumption 
     * a "default" profile exists always, (if the device is managed by profiles) 
     * maybe a default profile with default values only 

 * note: profile configuration is in-variant after creation

Discussion:

List of Profiles

**coChannelProfile** : Groups of microwave radio interfaces, which are using the same frequency channel
- is there a co-channel-profile by default?
-- first comment: exists only if xpic (xpic_is_on = true) is configured 
   -> further details to be checked as behavior and implementation is device type specific.

**l3vpnProfile** : Layer 3 Virtual Private Networks
- skip

**policingProfile** :
- to be checked by vendors

**qosProfile** : Quality of Service based on 802.1p, MPLS Exp and IP DSCP
**schedulerProfile** : Scheduler for sending frames
**wredProfile** : WRED (Weighted Random Early Detection)
- Is there a doubt that for the 3 profiles a default profile is mandatory once the functionality is enabled?
-- Answer (init): (ethernet-container) interface configuration could be used only -> so not always a profile is needed. 

Different implementations
- native vs mediator
- legacy vs new

Current workaround: addressing missing capabilities once the applications announce some issues of missing capabilities


### issue reported with respect to EthernetContainer

- please see: https://github.com/openBackhaul/ethernetContainer/issues/50

## influencing yang output by UML

 * mandatory statement in yang by UML to YANG
   * useful for RPCs
   * useful in notifications
     * issue when shared association are used? 
     * type leafref is used or instance-identifier
       * in case of instance-identifier 
       * so the instance-identifier attributes must get the mandatory statement = true
            ??? UML for all: multiplicity should be [1] or [1..*] or [2..*]

         *  create-object notification and attribute-value-change-notification
            must get required-instance = true 
         *  delete-object-notification
            must get required-instance = false 

   * Proposal: new value in uml-profile - or even a new profile - gives an indication how yang to be generated
   * AI: Martin/Bernd: check existing solution and/or create such uml-profile > gendoc 
   * Prathiba: multiplicity + default value and tool-intelligence 

## Synchronization

 * issue with setting the stereotype, which require deep review.
 * reason for the issue: categories capability/status/configuration are missing 
 * https://github.com/openBackhaul/synchronization/issues

 * "refactoring" the "structure" for the sync-model
 * draft available in repo by Prathiba
 * [gendoc](https://github.com/openBackhaul/synchronization/blob/tsi/Synchronization_1.0.0-tsp.220406.1230+gendoc.1.doc) 
   * to be commented with units, integer-bit-length, default values,  ...
   *  which enums are default - "not-yet-defined" used to indicate "not supported" - what if mandatory?

## Equipment

 * SDN vs tool vs legacy
 * info in key/value pairs
 * requires a separate document for explanation - no code automation
 * better way might equipment augmentation model

## Backup and restore

 * pre-condition for firmware updates
 * starting point somewhere here: https://github.com/openBackhaul/firmware/tree/tsp
 * [Requirements from TEF](https://github.com/openBackhaul/firmware/blob/tsp/BackUpAndRestore/BackUpAndRestoreRequirements.md)

 * status
   * backupOperationStatus
   * restoreOperationStatus

END OF THE MEETING  

## Modeling Roadmap

- update sequence to pre-MW-2.0-yangs

  * all currently implemented pre-TR532 2.0 -> PACs   (existing today, including RMON, PM)
  * Sync and the updates of the CoreModel 1.4 yang (target to be available as YANG in 2021-12)
  * Centralized Alarm List                         (target to be available as YANG in 2022-02)
  * Mediator Instance Manager                      (target to be available as OpenAPI, LoadFile, test-cases in 2021-12(?))
    (REST for Mediators not for devices)
    (reusable component to be prepared)        

- proposed official ONF **TR532 2.0**
  - Sync and the updates of the CoreModel 1.4 yang
  - Centralized Alarm List - needs to be in 2.0 because it has impact on all PACs
  - Mediator Instance Manager (REST)
  - all currently implemented pre-TR532 2.0 -> PACs

- proposed official ONF **TR532 2.1**
  - Backup and Restore 
  - LLDP -> related automatic link discovery 
  - SVLAN

- proposed official ONF **TR532 3.0**
  - CoreModel 1.5
  - NMDA alternative

