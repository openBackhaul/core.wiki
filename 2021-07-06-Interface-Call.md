2021-07-06 | 03:00 EDT | **07:00 UTC** | 08:00 BST | 09:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator implementations to be discussed?

## Issues to be approved tomorrow for EthernetContainer

RMON - [EthernetContainer #45](https://github.com/openBackhaul/ethernetContainer/issues/45)

[MacInterface #36](https://github.com/openBackhaul/macInterface/issues/36)

[MacInterface #37](https://github.com/openBackhaul/macInterface/issues/37)

-HybridMWStructure: 16, 17, 19, 20

## Synchronization

Info from Alex W. 

- Mismatch: ITU document - and GenDoc from UML

- Create issues in OpenBackhaul for tracking 

- Correction expected in UML are targeted according to vendor feedback

- estimated number of issues: around 15 - seams ok

- [repo](https://github.com/openBackhaul/synchronization/tree/tsi) exists - issues can be created - first issue is created

- Procedure

  - UML to be corrected -> YANG to be created from this UML -> Implementation -> feedback updates -> ...



## Equipment issue

- Equipment [#14](https://github.com/openBackhaul/equipment/issues/14)

- control-construct::equipment::actual-equipment::is-hot-swappable

  - requirement
  
    - equipment can be changed without rebooting the device controller card - rest of the system remains functionable

Proposal

"The control-construct::equipment::actual-equipment::is-hot-swappable attribute shall be set on true, if the described equipment could be inserted or removed from the running system, without causing damage or any effects on the performance of other components of the system. The aforementioned characteristic shall not require any manual change on other components of the system.
Note: Traffic interruption on the interfaces supported by the card that is being replaced, is still considered hot-swappable."

Discussion about traffic

- Example: damage -> traffic is interrupted anyhow

- Example: there is still traffic on the to be changed equipment 

     - no issue in case of equipment protection - traffic is not affected -> hot-swappable = true

     - if there is no equipment protection - traffic over this card is affected -> still it is considered as hot-swappable = true (under the condition to the proposal above). 

Please send proposals until Thursday for consolidation.

from Thorsten Heinze to everyone:    10:05 AM
.... 
Potential traffic interruption on the interfaces supported by the component, which is being replaced, shall not matter to the value of the is-hot-swappable attribute.


## Requests to vendors from ONF-5G-xhaul call

- https://github.com/openBackhaul/macInterface/issues/38

- https://github.com/openBackhaul/macInterface/issues/26

## 

ETH 40

ETH 44

MAC Interface #new


## What about other issues?

https://github.com/openBackhaul/airInterface/issues/46

https://github.com/openBackhaul/ethernetContainer/issues/44
https://github.com/openBackhaul/ethernetContainer/issues/40
https://github.com/openBackhaul/ethernetContainer/issues/39
https://github.com/openBackhaul/hybridMwStructure/issues/23
https://github.com/openBackhaul/hybridMwStructure/issues/21

https://github.com/openBackhaul/ipInterface/issues

https://github.com/openBackhaul/pureEthernetStructure/issues

https://github.com/openBackhaul/tdmContainer/issues

https://github.com/openBackhaul/wireInterface/issues

