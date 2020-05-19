2020-05-19 | 03:00 EDT | **07:00 UTC** | 9:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=madae79da623bad14311c12b975ac376f)

# Agenda

***

## Questions of Mediator Development

If possible, please send questions in advance.

prio: combo-port vs transmitter equipment
continue with equipment

INFO: no call on 2020-05-21.

***
## ComboPort


## Proposal to align modeling of AirEquipment with WireEquipment [link](https://groups.google.com/a/opennetworking.org/forum/#!topic/wireless-transport/xUikKrOuF8k)

Info: Word Document under develop can be found here: 

* https://github.com/openBackhaul/equipment/tree/tsp
* first feedback was given by Pawel ;)
* Please review the document,

  * prepare for asking questions during next week’s meetings and
  * provide your feedback as comments and amendments in a copy of the document until latest 27th of May.

### ExpectedEquipment

How does the planning tool know about it?

- Data must be "somehow" given to the planning tool: offline, catalog, ...

- different types of SFP
-- Ethernet
-- Synch

--- How does DeviceSoftware know which SFP type is meant?

>> The document will be updated/ a comment will be added.  

- "Version" field is optional for remote creation of ExpectedEquipment.

### Section "Sequence"

* ExpectedEquipment
* Profile (if needed but not existing) (exception co-channel-profile)
* LTP

## Proposal to replace maxQueueDepth by availableQueueDepthList [link](https://groups.google.com/a/opennetworking.org/forum/#!topic/wireless-transport/40qUn2_NXTw)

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

goes for decision to 5g-xhaul 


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