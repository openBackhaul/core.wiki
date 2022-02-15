2022-02-15 | 03:00 EST | **08:00 UTC** | 08:00 GMT | 09:00 CET | 10:00 EET | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator and mediator instance manager implementations to be discussed?

- none

## Issue tracking

### Issue to be approved tomorrow 

 * [Equipment # 17](https://github.com/openBackhaul/equipment/issues/17)

### Issues to be approved next week

 * [Equipment #19](https://github.com/openBackhaul/equipment/issues/19)

## Centralized Alarm list

  UML Modeling

  * Result of discussion last Thursday
    - Severity configuration for service-affecting and non-service-affecting alarms
    - Definition for "service-affecting" and "non-service-affecting"
      - Definition is "node dependent"?? 
      - Terms were mentioned by ITU-T X.733.
        - service-affecting -> is traffic (payload/user-plane/data-plane) affecting (??)
        - https://forge.etsi.org/api/nfv/sol005-master/19/SOL005-NSFaultManagement-API.pdf (thanks Nader)

      - Example: 1+1 Protection - a LOS is "non-service-affecting" due to the protection configuration

      


  * alarm type uniqueness across device-firmware-versions (device firmware will be vendor and device type specific)
    * string vs yang-identities
    * info: yang and other schema formats are available northbound of the controller for applications. 
    * for yang-identities there is some effort to create and yang module in addition

  * How to automate consequence actions for device-specific alarms?
    * external document (customer documentation)


## Synchronization

Impact on SyncModel

- Proposal for UML related to [Sync #8](https://github.com/openBackhaul/synchronization/issues/8)
  
  As an association directly to an attribute is not much intended (or even not supported) by UML all references should to the Clock class.
  * embedded-clock is type of Clock[*]
  * encompassed-clock is type of Clock[*]
  * phase-aligned-clock is type of Clock[*]

  But values for encompassed-clock and phase-aligned-clock should be "constrained" by the values for embedded-clock.
  Such concept should lead to a must statement in YANG.
  The model above was confirmed by IISOMI ([2022-02-04]())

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
  - LLDP

- proposed official ONF **TR532 3.0**
  - CoreModel 1.5
  - NMDA alternative

