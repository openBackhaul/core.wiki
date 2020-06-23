2020-06-16 | 03:00 EDT | **07:00 UTC** | 9:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=madae79da623bad14311c12b975ac376f)

# Agenda

for next week RMON (Andreas)

***

## Questions of Mediator Development

If possible, please send questions in advance.

- Improvement raised by Leo and immediately addressed. 

- General Problem in yang 'must' statements (see 'https://github.com/openBackhaul/ethernetContainer/issues/32')
-- UML-to-yang tool updates
-- Prathiba and Alex are going to verify the result in yang in preparation once UML is updated. 
-- no new YANG modules just for issue 32 - new YANG modules will be delivered together with UML updates.


***

## Equipment topics

### Fixed port model 

* Ports which are not SFPs::=Equipment.

* Typical Ethernet ports.

* Connectors vs Equipment

* LTP:PhysicalPortReference -> in case of Connector::=EthPort(RJ45) all Ports point to the same Equipment

Idea:

* RJ45 is represented as Connector instead of Equipment

-- The difference is
--- creation of ExpectedEquipment per Connector vs creation of Connector based on "parent" ExpectedEquipment.

Thorsten guides to updates of the document based on review comments.

- online update of the an 'equipment mismatch' between expected and actual equipment.


=== Topics below not discussed ===

### plug'n'play (PnP) complexity for out-door-units (ODU)

- PnP: first ODU plugged -> 1+0 and its LTP creation

- PnP: second ODU plugged -> next 1+0 is configured and its LTP are created

- 2+0 is only possible by "plan-build-run" processes (or pre-configuration)

### Plug'n'Play Ethernet Switch (SIAE feedback for TransmitterEquipment)

- Use Case: Ethernet Switch with 4 interfaces (SFPs) is plugged

- Result: Equipment, FD, FC, LTPs (EthernetContainer, PureEthernetStructure, MacInterfaces, ...) are created by PnP process (may be more :) ).

- There are ObjectCreation notifications expected (if subscription exists)

## Further discussion needed for notification handling

- two mediator implementations

  - no data stores at all even not in memory, only 
 
