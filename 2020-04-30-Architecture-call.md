2020-04-30 | 10:00 EDT | **14:00 UTC** | 16:00 CEST | 17:00 EEST | 19:30 IST | 22:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=madae79da623bad14311c12b975ac376f)

# Agenda

***

## Questions of Mediator Development

If possible, please send questions in advance.

by Thorsten: Q-depth - more parameters will come-up.
Mantis bug tracker - may go to issues here.
Documentation and decision must be handled as issue in openBackhaul (here).


***

## How can header compression be switched off? - see [issue](https://github.com/openBackhaul/ethernetContainer/issues/29)

Quick update: 
The solution is described in the related issue.

Related new [issue#31](https://github.com/openBackhaul/ethernetContainer/issues/31)
* key attribute; therefore on default value by the model.

Related old [issue#26](https://github.com/openBackhaul/ethernetContainer/issues/26)
* multiplicity remains =1

Related old [issue#17](https://github.com/openBackhaul/ethernetContainer/issues/26)
* multiplicity remains =1

All 4 issues should be closed together. 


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

## Proposal to align modeling of AirEquipment with WireEquipment [link](https://groups.google.com/a/opennetworking.org/forum/#!topic/wireless-transport/xUikKrOuF8k)

**AI: all** Please review and comment: [link](https://github.com/openBackhaul/core/wiki/equipment-model-alignment)

***

## RMON counter for MAC interface 

Different types of counters identified.
- historical (perf)
- current    (perf)
- statistic - never reset - endless counters (reset manually and wrap around) (status)

AI hardware vendors how did not have send implemented counter details should please do so - thanks!!!

AI Andreas: consolidate counter information from vendors and develop a proposal on how to continue for next week Tuesday. 

TO BE CONTINUED BY EMAIL.

***

Next calls: 
+ ONF 5G-xHaul call 

** Please use the new WebexLink by Telefonica: https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m5b898c3d96e97f4e17c713485aa35026

+ next Tuesday