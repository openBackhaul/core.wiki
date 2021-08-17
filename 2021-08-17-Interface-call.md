2021-08-17 | 03:00 EDT | **07:00 UTC** | 08:00 BST | 09:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator implementations to be discussed?

### Firmware component

- some parameters are not supported be the equipment

- according to yang all parameters are "optional" or list with multiplicity [*]

- solution: provide default values from yang

- latest yang: https://github.com/openBackhaul/firmware/blob/tsp/Firmware_1.0.0-tsp.210401.1700+yang.1.zip

## Issues to be approved tomorrow 

* https://github.com/openBackhaul/wireInterface/issues/32

* https://github.com/openBackhaul/wireInterface/issues/35

## Synchronization

Questions during the conversion to yang.

1. Duplicated object classes

   - UML needs to be changes - maybe related to the "missing data-type issue" - composite/shared?

   - uml files difference between itu-t version - and tef version  - AI: Martin

   - at the same time Prathiba is checking the reason, why the containers are not created in tef version.

2. Same leaf identifier for 2 descriptions.

   - UML issue: ptp-local-priority is twice. needs to be aligned with IEEE/ITU-T.


3. How to attach the synch objects to the core-model?

   - sync-lp-spec as augmentation to layer-protocol class.

   - condition is needed. 



## MAC Example 

by Andreas

current favorite: Option 4

A table of learned-mac-address, vlan-id, physical-port-reference on MAC-FD level (like aging time).  

## Relation between planning and actual data from the network

- planning identifiers <-??-> network managed object identifiers


END OF THE MEETING
