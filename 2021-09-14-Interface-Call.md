2021-09-14 | 03:00 EDT | **07:00 UTC** | 08:00 BST | 09:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator implementations to be discussed?

none for today

## MAC Example 

UML for MAC-FD model should get such RPC

Draft proposal by Thorsten: [MAC-FD](https://github.com/openBackhaul/macFd/issues/5)

- Discussion on VLAN-ID

- 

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

- link-id into LTP vs handling on controller/app level

  - Proposal based on inventory data

  - How to address the right air-interface if only the polarization is different? -Which cannot be remotely configured → cabling matters.

  -  identification could base on the sequence of ordered holder labels. 

END OF THE MEETING
