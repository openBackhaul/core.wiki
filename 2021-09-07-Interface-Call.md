2021-09-07 | 03:00 EDT | **07:00 UTC** | 08:00 BST | 09:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator implementations to be discussed?

none for today

## Issues to be approved tomorrow 

none

## MAC Example 

Option A)
Modeling with FD and FC -> issue high dynamics

Option B)
A table of learned-mac-address, vlan-id, physical-port-reference. 
Mac-FD or somewhere else
Brakes the model
attribute value chance notification handling must be defined

Option C)
RPC (including filtering) to gather the infos. 
- filtering for VLAN should be feasible as expected that VLAN-IDs are used in the device-oam-model as key.
- filtering for other values is problematic.
- filtering is optional
-- the use case prefers filtering for MAC-Addresses

For the use-case was the MAC-Address learned in the the last (aging time) 5min it might be sufficient to send back a boolean.

RPC get-learned-mac-addresses
- input (not used for this RPC)
- output
-- list learned-mac-addresses
--- leaf mac-fd-reference (type leafref) 
--- leaf mac-address
--- leaf vlan-id uint (type as used in VLAN-FC)
--- leaf ltp-reference - type leafref -> from her the app knows the MAC-FD and the physical port

AI: Thorsten
- add to existing issue -> MAC-FD - 
- send info per email




## Synchronization

Three open question regarding augmentation

1. synch-protection-spec can be resolved by "unpruning -> pruning flag to false" - related object classes

2. clock / clock-spec 

Proposal: The augmentation of the ControlContruct with a list of clocks
LTP/embeddedClock would reference one instance of the list of clocks from ControlConstruct.
This means a specify association to within the SynchModel. 
Same process as for "profiles" -> "clocks"

Alternative:
Modifying the CoreModel directly and adding a composite association. 

Decision depend on additional changes on the core-model.

> The LTP/embeddedClock "issue" can be fix only be modification of the core-model

LTP (Synch) -> with a reference to physical interfaces (wire-interface, air-interface)

LTP (MW:2.0:logical-interfaces-> layer-protocol-name)

Example
-- wire-interface (LTP)
 |-- pure-ethernet-structure (LTP)
 | |-- ethernet-container (LTP)
 |- synch (LTP)


3. sync-cd-spec (cd: constrain-domain - which is part of the ProcessingConstructModel - which is not part of the CoreModel

The Processing-Construct is parallel to the ControlConstruct

This means a addition yang root container within the "core-model.yang".


## Relation between planning and actual data from the network

- planning identifiers <-??-> network managed object identifiers

END OF THE MEETING
