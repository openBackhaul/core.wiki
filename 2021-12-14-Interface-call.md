2021-12-14 | 03:00 EST | **08:00 UTC** | 08:00 GMT | 09:00 CET | 10:00 EET | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator implementations to be discussed?

 * none

### ltpName

Q: Where shall we document the usage and definition of the "ltpName"? 
`            {`
                `"uuid": " LTP-ETC-TTP-LAN-2`
                `"name": [`
                    `{`
                        `"value-name": "ltpName",`
                        `"value": "LAN-2"`
                    `},`
                    `{`
                        `"value-name": "externalLabel",`
                        `"value": "202322466"`
                    `}`
                `]`
            `},`

A: we defined also for equipment the "top-level-equipment". Conceptual the ltpName follows the same concept.

## Issue tracking

### Issue to be approved tomorrow 

 * none

### Issues to be approved next week

 * none

## ONF Blog/News

- Text for TEF is on the way 
- waiting for confirmation (this week)
- next to convert it to ONF for ONF blog/news page
- proposal available on Thursday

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

2021-11-30 Presentation by Prathiba

- 2 step approach for App development
  1. interfacing with other components
  2. Business logic within the application

>> idea: app-template with item #1

App-template acts as a reference implementation

- Link to [recording](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/ldr.php?RCID=1f53dcea407cc04ed306d361bac7cf5b)

2021-12-07
Questions
- LoadFile -> configuration file
- Why is the file ControlConstruct based? 
  - Concerns
    - lots of lines, may lead to lots of config errors
    - structure/topology between app is unknown to app and needs to be feed into that app from outside - so there is "knowledge" outside of the app: 
    - apps are "processing" not much "forwarding"

  - Answers
    - reuse of the models and data files (data structure) across applications
    - the ONF:CoreModel fulfils the requirements of the needed "app-topology" (relations in terms of connectivity between apps)
    - reuse of known terms and definitions 
    - load file needed for automation across apps
    - management of apps is very close (target - the same) to the management of devices 
      - allows management using the same tools

    - a Mediator Instance is a (virtualized) network function, as a consequence the "management" requires similar functions
    - IP connectivity between apps can be expressed as Links
    - "processing" needs to be considered and evaluated ... 

    - app operation layer
      - app-a is consuming a service of app-b 
      - such things should be documented (as part of the LoadFile)
      - re-configure the end-points between the apps
        - to app-a: please use new app-b end-point (url)
        - use case: live-cycle management of apps (update of apps, instantiations/embedding of apps)




END OF THE MEETING

## Synchronization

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
[sko] also here I would go first for removal

### TR 512.5 Resilience (Protection, Restoration and Recovery)

Please find the ONF specs here:
https://opennetworking.org/software-defined-standards/models-apis/ (look for "Previous Versions")

CoreModel 1.4 TR 512.5 – which is part of the zip file
https://opennetworking.org/wp-content/uploads/2018/12/TR-512_v1.4_OnfCoreIm-info.zip


- 2.1 Some working definitions
  See difference between 
  - Resilience
    - Protection
    - Restoration

- 3 Resilience model detail
  - 3.4 Further explanation of the model
    - 3.4.4 Resilience Attributes
      - 3.4.4.3 **ConfigurationAndSwitchControl**

 * Looking to the diagram only it already seams that a lot of function are effected.

Update tomorrow in ONF 5G-xHaul call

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

## Centralized Alarm list

  UML Modeling
  - probableCause vs alarmTypeId


