2021-08-10 | 03:00 EDT | **07:00 UTC** | 08:00 BST | 09:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator implementations to be discussed?

Answer: no

## Issues to be approved tomorrow 

- none - next issues for Aug18

## MAC Example 

by Andreas

- MAC address table

- challenging option #1 - learned (source) MAC Addresses on MAC-IF

- How to filter for VLAN-ID on a MAC-IF?

-- if no VLAN is assigned - all MACs should be learned?

-- process/sequences:

--- first IP-frame comes in (into a port) - the source-mac-address is learned 

--- from now on all IP-frames incoming on all ports of the switch will be forwarded to the port where the mac-address was learned. 

--- instead of sending the frame to all ports of the switch.

--- What would be the assumption about the length of the learned mac-addresses per VLAN-ID?

--- What is the behavior of the aging time?

## Synchronization

- issues listed at https://github.com/openBackhaul/synchronization/issues

- [Synch #2](https://github.com/openBackhaul/synchronization/issues/2)

-- should be reported to ONF IM

- [Synch #3](https://github.com/openBackhaul/synchronization/issues/3)

-- should be possible

- [Synch #4](https://github.com/openBackhaul/synchronization/issues/4)

- [Synch #5](https://github.com/openBackhaul/synchronization/issues/5)

- [Synch #6](https://github.com/openBackhaul/synchronization/issues/6)


ITU-T, IEEE, ONF are working together for a synch model. - draft yang for nov 2021

Check is to check with Nigel 

Conclusion

-

## relation between planning and actual data from the network

- planning identifiers <-??-> network managed object identifiers

END OF THE MEETING
