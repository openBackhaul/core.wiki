2021-11-09 | 03:00 EST | **08:00 UTC** | 08:00 GMT | 09:00 CET | 10:00 EET | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * https://github.com/openBackhaul/ethernetContainer/issues/46
 * https://github.com/openBackhaul/tdmContainer/issues/17
 * https://github.com/openBackhaul/wireInterface/issues/37
 * https://github.com/openBackhaul/wireInterface/issues/38

### Issues to be approved next week

 * none

### Proposal made

  * https://github.com/openBackhaul/ethernetContainerFd/issues/2
  * https://github.com/openBackhaul/vlanFd/issues/11
  * https://github.com/openBackhaul/vlanFd/issues/10
  * https://github.com/openBackhaul/vlanFd/issues/8

.. to be reviewed and to get on an agenda to be approved or ....

## Announcement of the activities addressed by Andreas

  * report under construction
  * to be forwarded to the small group first for review
  * Lyndon is "waiting"

## Synchronization

  * first generation done by Prathiba 
  * several findings to be analyzed and addresses
  * after discussion with AlexW and his colleges the Clock/encapsulated-fc* [uuid] 
  * next step is the generation of core-model - first version for further discussion target for next weeks
  * generation is ongoing

## Centralized Alarm list

  * There seams to be an agreement possible to use a centralized alarm list
  * Further discussion on TAPI notifications (fm, oam)
  * Thanks Alfredo for joining :)
  * Issue to be addressed:
    * Alarm model per LTP conditional package
    * but Alarm model is "common" for all LTPs and should not be defined per conditional package
    * idea of a Alarm Inventory/Alarm Dictionary 
    * idea of a Alarm History (raised/cleared alarms using a "is-cleared" flag - or using sperate lists for "current" vs. "history" list)
  * TAPI discussion
    * list of storing TAPI notifications
    * new fields inspired by openconfig

  * How to add ietf-alarm classes to core-model?
    * first idea
      - control-construct
        - alarms (container from ietf-algoarms)
    * issues
      * xpath filtering needed to get current-alarms only -> 
      * leads to xml response only and the usually RESTCONF URL info goes into an HTTP POST body
    * second idea
      - uml:ControlConstruct <--<<specify>>-- Alarm_PAC 
      *  AI Martin: AlarmIdentity in UML??
        * See current IISOMI UML YANG Guidelines draft: https://wiki.opennetworking.org/download/attachments/376340491/Draft_TR-531_UML-YANG_Mapping_Gdls_v1.1.03.docx?api=v2 - 5.5.4 Mapping of Enumeration Types
        



END OF THE MEETING


## Relation between planning and actual data from the network

 * Marian explained the process from adopting planning to SDN means. 
 * How to address equipment instance? -> Proposal
   * sequencing child object instances
   * starting with 0
   * sequence-id as part of name["value-name":"sequence-id", "value": {connector: 0..n-1; holder: n..m-1}]
     * n: number of connectors for THIS equipment object instance
     * m: number of holders for THIS equipment object instance

updated proposal
 * holders identified by a, b, c, ...
   * links to equipment by occupying-fru
 * connectors identified by 0, 1, 2, ...

Current Experience from implementation
  * Mapping of equipment from onf:CoreModel/MW2.0 model to app-internal-model(s)
  * not possible? so a trigger for this discussion
  * planning view vs. SDN view (onf:CoreModel/MW2.0)
  * due to big difference no mapping on port and equipment
  * different mappings required for different app-internal-model(s)
    * need to base on relations inside the onf:CoreModel/MW2.0)
    * onf:CoreModel hierarchical equipment matters

Please see the latest version of the proposal: https://wiki.opennetworking.org/download/attachments/265093121/proposal-sequence-id.docx?api=v2

## Mediator Instance Manager

  * REST for Mediator Instance Manager
  * Functions for such interface
  * first implementation experience using OpenAPI Specification
    * access control
    * logging
    * other common functions
  * results in "application pattern" (dev guidance) 
  * on the agenda on meetings ...
    * introduction on a Thursday call
  * version in a github
