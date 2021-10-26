2021-10-19 | 03:00 EDT | **07:00 UTC** | 08:00 BST | 09:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator implementations to be discussed?

  none

## Synchronization

  * first generation done by Prathiba 
  * several findings to be analyzed and addresses
  * after discussion with AlexW and his colleges the Clock/encapsulated-fc* [uuid] 
  * next step is the generation of core-model - first version for further discussion target for next weeks

## Centralized Alarm list

  * there seams to be an agreement possible to use a centralized alarm list
  * AlexS is presenting RFC8632 ietf-alarms 
  * next step
    * check with TAPI and ONF
    * on the agenda tomorrow

## Announcement of the activities addressed by Andreas

  * report to ONF about large scale of the model in production
  * testing 
  * beyond PoC
  * ONF Activities -> AI Martin: reach out to Lyndon
  * TIP 

AI Martin: further content needs to be added to the document before presenting.

## Issue to be approved tomorrow 

 * none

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

## Synchronization

  * first generation done by Prathiba 
  * several findings to be analyzed and addresses
    * augment path, when path...


