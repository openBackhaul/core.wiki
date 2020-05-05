2020-05-05 | 03:00 EDT | **07:00 UTC** | 9:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=madae79da623bad14311c12b975ac376f)

# Agenda

***

## Questions of Mediator Development

If possible, please send questions in advance.

By Leo:
- inconsidency EthContainer - Restconf to ODL vs NetConf to Device
- Proposal requested by RestConf example for EthContainer 
>> Alex and Leo - 
>> By Roberto: Validator and Postmen are available by Git hub. 


***

## Proposal to align modeling of AirEquipment with WireEquipment [link](https://groups.google.com/a/opennetworking.org/forum/#!topic/wireless-transport/xUikKrOuF8k)

**AI: all** Please review and comment: [link](https://github.com/openBackhaul/core/wiki/equipment-model-alignment)

Quick introduction by Pawel  5 to 10min

### Comments by Michael

#### General comments

Please keep in mind that some (compact) devices do not have IDU and ODU. 
[add] needs to be addressed -> requires updated of the text
first idea: IDU + ODU goes to "IDU" 

#### IF Port

(sections Indicate IF port related with ODU, Equipment and Holder)

I assume that “IF port” means the interface between IDU and ODU.
[add] correct!

Be aware that this interface is not visible in the MW information model, that is, it is not represented as LTP.
[add] correct - looks like such representation is not needed - also hard as all is "passive".

In my understanding such a port would be represented as “Connector” object in the Core Model.
(Our mediator in fact reports it as “Connector”.)
[add] In wire-equipment there are holders only

I would not expect it to be represented as “Holder” object. A Holder represents a slot which can hold other equipment.
[add] similar topics were discussed and decided - 
SFP vs ODU - there are some differences
fixed ports 

by Thorsten: AirInterface is combing Modem and radio
which
App needs info which IDU IF port is connected which ODU

IDU (equipment)
- IF Port (holder)
-- occupingFRU -> pointer to another equipment

ODU (equipment)

In case a device  reports a slot for ODU -> slot becomes a holder
In case a device does not report a slot for ODU -> some virtual slot object needs to be invented and mapped to the IDU equipment

>> discussion will become part of the updated text - thanks Pawel

#### Replacing an ODU

The section Replacement ODU without remove logical configuration imposes a requirement on the behavior of a MW device itself. Existing devices may or may not fulfill this requirement.

Problem: 
ODU replacement - will configuration get lost 

AI to vendors: Do you see issues loosing configuration data on device/mediator level?

Answer by ...

#### Distinguishing equipment categories

(section Possibility to distinguish type of physical equipment support)

I would like to see some use cases of applications which need to be able to distinguish ODUs from other pluggable units.

A user who is charge of maintenance works needs more information anyway, e.g. the exact type and location of equipment. 

[add] network view gives options for planning 
Assignment between planning and actual network on equipment level. 
Human interaction is the use case. 

Workflow is of interest - first level: ODU yes/no - second step: ODU-Type
Category should be for all equipment types (if possible) 


#### XPIC
(section Possibility to distinguish type of Microwave configuration)

Note that the MW information model handles XPIC groups through LTPs (air interfaces) and profiles but not on equipment level.

[add] xpic -> co-channel-profile of type xpic-> LTPs (2x expected) -> LTPs-> points to Equipment (physical port reference)

Text will be updated with this information. 

Protection uses different object classes covered by the CoreModel. Protection out of scope for this document.

Link aggregation: 
- Ethernet layer of higher
- L1 link agg / link bundling: -> covered by EthernetContainer
>> all available. 


***

## Proposal to replace maxQueueDepth by availableQueueDepthList [link](https://groups.google.com/a/opennetworking.org/forum/#!topic/wireless-transport/40qUn2_NXTw)

PUSHED OUT TO NEXT WEEK!

### Further information:

In current device implementation we find 3 kinds of value ranges.
(values are just examples to express the different existing implementations)
- fixed gabs of size=1: 0 ... 64000 
- fixed-gaps of size<1: 0 | 1000 | 2000 | 3000 | 4000 | ... | 64000
- duplication of gaps:  0 | 1000 | 2000 | 4000 | 8000 | ... | 64000

### Several proposals were discussed.
- replacement of leaf max-queue-depth by leaf-list available-queue-depth, no list length limitations (the proposal of the referenced email)
- adding an optional leaf-list available-queue-depth, no list length limitations
- adding an optional leaf to describe a fixed length of gabs -> draw back the duplication use case is not addressed.
- adding shared knowledge how to read and interpret the leaf-list of the email proposal.

### Conclusion:

**AI**: to software and hardware vendors to if proposed solution of the email is ok.


***

## RMON counter for MAC interface 

Please follow related emails and proposed solution by Andreas.

***

## Misc
by Thorsten: Q-depth - more parameters will come-up.
Mantis bug tracker - may go to issues here.
Documentation and decision must be handled as issue in openBackhaul (here).


Next calls: 
+ ONF 5G-xHaul call 

** Please use the new WebexLink by Telefonica: https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m5b898c3d96e97f4e17c713485aa35026

+ next Tuesday