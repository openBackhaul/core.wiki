2021-08-24 | 03:00 EDT | **07:00 UTC** | 08:00 BST | 09:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator implementations to be discussed?
none for today

## Issues to be approved tomorrow 

none

## Synchronization

Questions during the conversion to yang.

5. How to add SynchProtectionSpec to the CoreModel?

In File:
https://github.com/OpenNetworkingFoundation/5G-xHaul/blob/experimental/models/tools/pruning-and-refactoring/core-model/src/main/resources/xslt/pruning-control.xml

the line #532 must be change to prune="false" ...
<class id="_k1gHQJo5EeOyHKqw-cQ_eg" name="ConfigurationAndSwitchControl" prune="true"/>

... and then we need to trouble shoot potential yang issues. 

6. ClockSpec - where we have to augment clock

Task find out where the Clock Class is created in CoreModel.

Analyze by non pruning the UML...

7. SynchCdSpec 

Same as #6.

END OF THE MEETING

## MAC Example 

by Andreas

current favorite: Option 4

A table of learned-mac-address, vlan-id, physical-port-reference on MAC-FD level (like aging time).  

## Relation between planning and actual data from the network

- planning identifiers <-??-> network managed object identifiers

