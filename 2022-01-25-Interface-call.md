2022-01-25 | 03:00 EST | **08:00 UTC** | 08:00 GMT | 09:00 CET | 10:00 EET | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator implementations to be discussed?

 * none

## ONF 5G-xHaul Group text

Please see last modification in the last sentence highlighted in _**bold**_.

_Another breakthrough in Software Defined Networking (SDN) for microwave transmission._

_Mobile network automation presents a significant opportunity for the telecom industry to further reduce cost and improve service quality.  With thousands of network elements, the radio access network is a prime area of focus for automation innovation by mobile operators today._

_An essential component of modern mobile network deployments, microwave links provide a cost efficient, rapid deployment option to connect radio units that can be sited for optimal coverage and performance.  As 5G networks continue to grow, this flexibility becomes more important and the volume and complexity of mobile backhaul continues to increase, placing ever more value on mobile network automation._

_Achieving automation of microwave transmission requires a standardized management interface. The information and data models developed by ONF OTCC 5G-xHaul group resulted in a reference implementation integrating 40.000 microwave devices into an Open Daylight Controller,  operating in the Telefónica production network. _

_All microwave devices in Telefónica’s mobile backhaul network are now accessible via a single harmonised API (ONF TR-532), which is the key enabler of a microservices architecture._

_Special thanks to the ONF OTCC 5G-xHaul group contributors **and the partners of Telefónica**: Ericsson, highstreet technologies, Huawei, NEC, Nokia, SIAE Microelettronica, Telefónica, TechMahindra, ZTE_



## Mediator Instance Manager

- Link to [recording](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/ldr.php?RCID=1f53dcea407cc04ed306d361bac7cf5b)

### Info and Updates

by Thorsten - Spec published - https://github.com/openBackhaul/MediatorInstanceManager

first server side implementation by Prathiba

- https://github.com/openBackhaul/MediatorInstanceManager/tree/tsi/server

- OAM layer implementation

- Service layer implementation

- App layer implementation

- assumption: rest needs to be implemented by vendors

- further implementation by Prathiba (and team) - common service for apps for release management and its traffic relationship - (pointers and data updates) for app handover

Plan by vendors for Implementation

- Clarification Process

- general topics to by handled in this call

- vendor specifics handled in individual calls 

Further info

- TEF internal meeting - all-hands-meeting - 150 participants - 5 most relevant projects for 2021 were high-lighted - 39k devices in live network - intent: to add more life to this projects - increased interested by transport business unit. Mediator instance manager will be first app in this software environment. 

## Issue tracking

### Issue to be approved tomorrow 

 * none

### Issues to be approved next week

 * [Core #23](https://github.com/openBackhaul/core/issues/23)
 * [Equipment #16](https://github.com/openBackhaul/equipment/issues/16)

## Synchronization

YANG generation CoreModel 1.4 
- RC#1: https://github.com/openBackhaul/core
YANG generation SyncPac
- update expected here: https://github.com/openBackhaul/synchronization
  - embedded-clock handling

Meeting (Prathiba, AlexW) was proponed to WED

 * [Core #22](https://github.com/openBackhaul/core/issues/22)


## Centralized Alarm list

  UML Modeling
  - probableCause vs alarmTypeId

 **2021-12-14**
- Alignment between alarm types in capability and configuration
- Preference to have the same number of entries in capability and configuration

 **2021-12-21**
  - open question regarding severity level
    - by alarmType
    - by alarmType and objectClass (resourceType) 
    - by alarmType and objectClass (resourceType) and instance (implementation by several devices available today)

  - Discussion
    - pointer from resource (LTP, ...) to alarmType with its severity
    - using profile ids as reference from resources (LTP, ...)
    - config of severity per profile and config for all resources pointing to a profile

 **2022-01-11**
  - List of AlarmType Definitions
  - Configuration section for severity 
    - config per instance required 

  - AI to Operator representatives: use case description for severity assignment
    - shall the severity be defined by network/topology applications only? 

 **2022-01-18**

 - severity configuration required
 -  



END OF THE MEETING



## Relation between planning and actual data from the network

Current Experience from implementation
  * Mapping of equipment from onf:CoreModel/MW2.0 model to app-internal-model(s)
  * not possible? so a trigger for this discussion
  * planning view vs. SDN view (onf:CoreModel/MW2.0)
  * due to big difference no mapping on port and equipment
  * different mappings required for different app-internal-model(s)
    * need to base on relations inside the onf:CoreModel/MW2.0)
    * onf:CoreModel hierarchical equipment matters

Please see the latest version of the proposal: https://wiki.opennetworking.org/download/attachments/265093121/proposal-sequence-id.docx?api=v2

Request for feedback.

Introduction for sequence-id

AI Thomas: to check if the link above is the latest document
Answer: link above is latest version 

AI Vendors: Please prepare questions to continue.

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

