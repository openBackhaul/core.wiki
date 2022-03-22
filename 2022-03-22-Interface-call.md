2022-03-22 | 03:00 EST | **08:00 UTC** | 08:00 GMT | 09:00 CET | 10:00 EET | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * [AirInterface #46](https://github.com/openBackhaul/airInterface/issues/46)
   * plus similar issues for other PACs
 * [Ethernet Container #39](https://github.com/openBackhaul/ethernetContainer/issues/39)

### Issues to be approved next week

 * none

## Further YANG generations

... after all issues are resolved for PACs

 * Wire interface [new yangs](https://github.com/openBackhaul/wireInterface/blob/tsp/WireInterface_2.0.0-tsp.220314.1810+yang.1.zip)
 * MAC interface [new yangs](https://github.com/openBackhaul/macInterface/blob/tsp/MacInterface_1.0.0-tsp.220314.1200%2Byang.1.zip)

Next PACs (PAC name, open issues / total number of issues)

 *    tdmContainer 0/3
 *    hybridMwStructure 0/2
 *    pureEthernetStructure 0/1
 *    vlanInterface 0/1
 *    airInterface 1/18
 *    ethernetContainer 1/20

## Backup and restore

 * pre-condition for firmware updates
 * starting point somewhere here: https://github.com/openBackhaul/firmware/tree/tsp
 * [Requirements from TEF](https://github.com/openBackhaul/firmware/blob/tsp/BackUpAndRestore/BackUpAndRestoreRequirements.md)

 * Feedback from Nader 
   * further feedback expected form NEC experts
   * expectations the the device is FTP client might be different (FTP server on the device)
     * trigger needed to collect the backup (first idea: same backup operation for all cases but would require optional parameters for the different cases)
     * file transfer is triggered by app layer
   * rollback might be automatically in case of failure
     * no manual rollback after successful operations (which might be ok, because a new restore could be triggered)

 * Continue with the UML specifications
   * Feedback from vendors about the operations discussed 2 weeks ago 
     * especially restart operation is not available for now (as currently available in implementations)
     * restore operator in some(!) implementation is "only" file downlead - manually "apply" which triggers a restart is required. 
     * applyRestoreOperation (opetional, and with no parameters)

   * status
     * backupOperationStatus
     * restartOperationStatus






END OF THE MEETING  

## Centralized Alarm list

 * no content

## Synchronization

 * no content

## Sequence-ID

Related issue [Equipment #17](https://github.com/openBackhaul/equipment/issues/17) - further tasks should be documented in GitHub. 

Examples by AlexW for tomorrow - 2022-02-02

## Mediator Instance Manager

- Link to [recording](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/ldr.php?RCID=1f53dcea407cc04ed306d361bac7cf5b)

- Clarification questions can be raised in future call. 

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

- proposed official ONF **TR532 3.0**
  - CoreModel 1.5
  - NMDA alternative

