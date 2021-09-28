2021-09-28 | 03:00 EDT | **07:00 UTC** | 08:00 BST | 09:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator implementations to be discussed?

  * Pending UML changes.
    * to be discussed with Thorsten next week...
  * Pending YANG changes 
    * status in git are current

## Issue to be approved tomorrow 

  * [VLAN-FD #12](https://github.com/openBackhaul/vlanFd/issues/12) 
  * [VLAN-FD #15](https://github.com/openBackhaul/vlanFd/issues/15)
  * [MAC-FD #5](https://github.com/openBackhaul/macFd/issues/5) - (learned MAC Addresses)

## Synchronization

Topics to be discussed:

PTP vs. “Sync-E”
- Type (PTP, “Sync-E”) as part of SyncIF 

Answer in the figures of 
 * https://www.itu.int/rec/dologin_pub.asp?lang=s&id=T-REC-G.7721-201811-I!!PDF-E&type=items

PTP-clock-port? 
Physical port would be the “physical port reference of the Server LTP”
Logical port – to be checked ….

Transparent, boundary, slave-clock

To be continued tomorrow...


END OF THE MEETING


## Relation between planning and actual data from the network

- planning identifiers <-??-> network managed object identifiers

- link-id into LTP vs handling on controller/app level

  - Proposal based on inventory data

  - How to address the right air-interface if only the polarization is different? -Which cannot be remotely configured → cabling matters.

  -  identification could base on the sequence of ordered holder labels. 

For discussion in tomorrow's call


