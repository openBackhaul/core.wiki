2022-03-08 | 03:00 EST | **08:00 UTC** | 08:00 GMT | 09:00 CET | 10:00 EET | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator and mediator instance manager implementations to be discussed?

* new issue related to alarms: [Alarms #6](https://github.com/openBackhaul/alarms/issues/6)
* Possible Solutions
  * see comment by Daniela: type instance-identifier
  * discussion about union, string, instance-identifier and how to translate
  * working assumption: go with uml:InstanceIdentifier to be translated to yang build-in type "instance-identifier". In this case the sub-resource (local-id) can be removed. 

## Issue tracking

### Issue to be approved tomorrow 

 * none

### Issues to be approved next week

 * none

## Centralized Alarm list

 * Please see: https://github.com/openBackhaul/alarms/tree/tsi
 * [Alarms #6](https://github.com/openBackhaul/alarms/issues/6) is CLOSED


## Synchronization

 * Please see: https://github.com/openBackhaul/synchronization/tree/tsi

## Backup and restore
   * pre-condition for firmware updates
   * starting point somewhere here: https://github.com/openBackhaul/firmware/tree/tsp

END OF THE MEETING  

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

