2022-04-12 | 03:00 EST | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * [VLAN-FD #16](https://github.com/openBackhaul/vlanFd/issues/16) - to be rejected
 * [VLAN-FD #17](https://github.com/openBackhaul/vlanFd/issues/17)

### Issues to be approved next week

 * none

## Scheduler Profiles required?

 * [EthernetContainer #40](https://github.com/openBackhaul/ethernetContainer/issues/40)
 * new profile in UML for scheduler
 * new repo is available
 * AI to all: please check

## ingress-policing-profile needs to be removed from both UML and YANG 

 * [EthernetContainer #39](https://github.com/openBackhaul/ethernetContainer/issues/39)
 * new profile in UML for scheduler
 * new repo is available
 * AI to all: please check

## Synchronization

 * issue with setting the stereotype, which require deep review.
 * reason for the issue: categories capability/status/configuration are missing 

## Further YANG generations

Note:
 * Empty repos where from the "[overview](https://github.com/openBackhaul/Overview)"
 * bold marked repos on the "overview" are available - meaning all issues are addressed in UML and YANG
 * VLAN-FD issues needs to be addressed next for 2.0 version

## Backup and restore

 * pre-condition for firmware updates
 * starting point somewhere here: https://github.com/openBackhaul/firmware/tree/tsp
 * [Requirements from TEF](https://github.com/openBackhaul/firmware/blob/tsp/BackUpAndRestore/BackUpAndRestoreRequirements.md)

 * status
   * backupOperationStatus
   * restoreOperationStatus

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
  - SVLAN

- proposed official ONF **TR532 3.0**
  - CoreModel 1.5
  - NMDA alternative

