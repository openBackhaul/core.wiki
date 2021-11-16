2021-11-16 | 03:00 EST | **08:00 UTC** | 08:00 GMT | 09:00 CET | 10:00 EET | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * none

### Issues to be approved next week

 * none

### Info

"Proposal made" to "Need to be changed" for:

 * https://github.com/openBackhaul/ethernetContainerFd/issues/2
 * https://github.com/openBackhaul/vlanFd/issues/11
 * https://github.com/openBackhaul/vlanFd/issues/10
 * https://github.com/openBackhaul/vlanFd/issues/8

## Synchronization

### Further findings by Prathiba

error: circular dependency for grouping "configuration-and-switch-control"

#### Next steps:
**2.1**: casc-port is having a ltp list , and ltp is having embedded-clock which have a fc(encapsulated-fc) 
[PJ] Since we are going to remove the attribute encapsulated-fc , this issue will be resolved
[sko] good!

**2.2**: fc-switch grouping is having a container "configuration-and-switch-control" that uses the grouping "configuration-and-switch-control"
[PJ] Need to discuss whether removing the attribute coordinated-fc will not cause any impact. If so we can remove it.
[sko] FC must be instantiated only in FDs - all there "fc-attributes" must reference such fd/fds but not create FC objects. 
I would go for removal first removal - I don't expect any impact - in case I overlooked something the attribute type must be a refactored to a leafref.

**2.3**:
[PJ] In the current published core-model , in the fc-switch , we have the attribute “configuration-and-switch-control” as a list of string as below ,
leaf-list configuration-and-switch-control {
      type string; // the default type if the referenced object was pruned. 
      description
        "Reference to a ConfigurationAndSwitchController that coordinates switches encapsulated in the FC.
         The controller coordinates multiple switches in the same FC.";
    }
In the recent tool generated one , (after unpruned configuration-and-switch-control) , now fc-switch/configuration-and-switch-control got impacted and changed as below,
container configuration-and-switch-control {
      uses configuration-and-switch-control;
      description
        "A ConfigurationAndSwitchController that is external to the switch (it is coordinating many switches and hence cannot be encapsulated in the FcSwitch.";
    }
We have to further discuss on the importance or need of this container inside fc-switch to come to a conclusion.
[sko] also here I would go first for removal.

by Michael: looking into the documents of the CoreModel there is a description of the use cases.
AI  Martin and Michael to check the use cases for MW.
Working Assumption: removal of the container. 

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

Request for feedback.

Introduction for sequence-id

AI Thomas: to check if the link above is the latest document
Answer: link above is latest version 

AI Vendors: Please prepare questions to continue.

## Centralized Alarm list

  UML Modeling
  - probableCause vs alarmTypeId

END OF THE MEETING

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
