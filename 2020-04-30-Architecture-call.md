2020-04-30 | 10:00 EDT | **14:00 UTC** | 16:00 CEST | 17:00 EEST | 19:30 IST | 22:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=maf8277c6d77a05591e22f736ba1061c6)

# Agenda

***

## Questions of Mediator Development

If possible, please send questions in advance.

- no topics

***
##  dropping-behavior-kind on device/switch level- see [issue](https://github.com/openBackhaul/ethernetContainer/issues/30)

on the agenda for next meeting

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

Related [issue#28](https://github.com/openBackhaul/ethernetContainer/issues/28)

***

## Proposal to align modeling of AirEquipment with WireEquipment [link](https://groups.google.com/a/opennetworking.org/forum/#!topic/wireless-transport/xUikKrOuF8k)

**AI: all** Please review and comment: [link](https://github.com/openBackhaul/core/wiki/equipment-model-alignment)

***

## RMON counter for MAC interface 

Different types of counters identified.
- historical (perf)
- current    (perf)
- statistic - never reset - endless counters (reset manually and wrap around) (status)

AI hardware vendors how did not have send implemented counter details should please do so - thanks!!! DONE!

AI Andreas: consolidate counter information from vendors and develop a proposal on how to continue for next week Tuesday. DONE!

Andreas explained a proposal for harmonization.

- same name used for "intervals" and for "statistics"
- counters to be supported in the model at "intervals" and "statistics" - 
- to be checked "rx-, tx-" vs. "-input, -output" - which one to be used?
- statistics and intervals must be kept in parallel 

@all: Please review and comment the proposal by Thorsten until 2020-05-05 - Thanks!
https://github.com/openBackhaul/macInterface/issues/24


***

Next calls: 
+ ONF 5G-xHaul call 

** Please use the new WebexLink by Telefonica: https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m5b898c3d96e97f4e17c713485aa35026

+ next Tuesday