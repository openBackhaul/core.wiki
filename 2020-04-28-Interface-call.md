2020-04-28 | 03:00 EDT | **07:00 UTC** | 9:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=madae79da623bad14311c12b975ac376f)

# Agenda

***

## Questions of Mediator Development

If possible, please send questions in advance.

***

## How can header compression be switched off? - see [issue](https://github.com/openBackhaul/ethernetContainer/issues/29)

Quick update: 
The solution is described in the related issue.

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


***

## Proposal to align modeling of AirEquipment with WireEquipment [link](https://groups.google.com/a/opennetworking.org/forum/#!topic/wireless-transport/xUikKrOuF8k)

**AI** Martin/Pawel: develop a draft document to be delivered for next Monday - to the agenda next week

Please see [link](https://github.com/openBackhaul/core/wiki/equipment-model-alignment)

***

## RMON counter for MAC interface 

Different types of counters identified.
- historical (perf)
- current    (perf)
- statistic - never reset - endless counters (reset manually and wrap around) (status)

AI hardware vendors how did not have send implemented counter details should please do so - thanks!!!

AI Andreas: consolidate counter information from vendors and develop a proposal on how to continue for next week Tuesday. 

***

Next calls: 
+ ONF 5G-xHaul call 

** Please use the new WebexLink by Telefonica: https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m5b898c3d96e97f4e17c713485aa35026

+ next Tuesday