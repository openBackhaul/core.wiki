2020-05-05 | 03:00 EDT | **07:00 UTC** | 9:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=madae79da623bad14311c12b975ac376f)

# Agenda

***

## Questions of Mediator Development

If possible, please send questions in advance.


***

## Proposal to align modeling of AirEquipment with WireEquipment [link](https://groups.google.com/a/opennetworking.org/forum/#!topic/wireless-transport/xUikKrOuF8k)

**AI: all** Please review and comment: [link](https://github.com/openBackhaul/core/wiki/equipment-model-alignment)

Quick introduction by Pawel  5 to 10min

### Comments by Michael

#### General comments

Please keep in mind that some (compact) devices do not have IDU and ODU. 

#### IF Port

(sections Indicate IF port related with ODU, Equipment and Holder)

I assume that “IF port” means the interface between IDU and ODU.

Be aware that this interface is not visible in the MW information model, that is, it is not represented as LTP.

In my understanding such a port would be represented as “Connector” object in the Core Model.
(Our mediator in fact reports it as “Connector”.)

I would not expect it to be represented as “Holder” object. A Holder represents a slot which can hold other equipment.

#### Replacing an ODU

The section Replacement ODU without remove logical configuration  imposes a requirement on the behavior of a MW device itself. Existing devices may or may not fulfill this requirement.
 

#### Distinguishing equipment categories

(section Possibility to distinguish type of physical equipment support)

I would like to see some use cases of applications which need to be able to distinguish ODUs from other pluggable units.

A user who is charge of maintenance works needs more information anyway, e.g. the exact type and location of equipment. 

 
#### XPIC
(section Possibility to distinguish type of Microwave configuration)

Note that the MW information model handles XPIC groups through LTPs (air interfaces) and profiles but not on equipment level.

 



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