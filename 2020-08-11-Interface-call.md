2020-08-11 | 03:00 EDT | **07:00 UTC** | 9:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=madae79da623bad14311c12b975ac376f)

# Agenda

## VLAN

Please see issues in VLAN.

## How to set the "externalLabel"?

Please see the contribution by Alex. 
https://wiki.opennetworking.org/display/OTCC/2020-08-05+5G-xHaul+Meeting+notes

Search for "SET externalLabel in ControlConstruct"

## Notification

notification streams should be tested.
Alex will give a notification trigger sample. 

## RMON





# Backlog

## VLAN (per vlan-id per if-port???)

Target for a VLAN-YANG-PAC soon.

First minimal functions, more functions be added to along the way.

## RMON Counters

- Status vs. History
-- proposal to follow the RMON [RFC2819](https://tools.ietf.org/html/rfc2819)


***



Subjects to be discussed next:
(incl. preliminary ordering)

Finalizing the VLAN – Modelling

Discrete Configuration values to be expressed in Capability for following Configuration attributes
-	maximum-information-rate
-	maximum-burst-size
-	queue-depth
-	maximum-frame-size
-	…

Potentially deleting alarm attributes from PureEthernet- and HybridMwStructure

Modelling of Combo-Port and Layer1/Bridge Connection
(How to model device internal connections or port functions)

Harmonizing the Semantics of the error messages
(Generic rules for sending “out of value range”, “not supported” or “conflict with existing configuration”)

Modelling of Firmware (based on the Core IM, if possible)

Modeling of function Licenses (based on the Core IM, if possible)

Modeling of LTP augmentation by _connector and _equipment

Making Writing into Candidate, Validation and Copying into Running available on the RESTCONF
(How to address a NETCONF manager function inside the controller via RESTCONF)

In some implementations, some of the EthernetContainer characteristics are board or device related (, but not interface related). Additional Profiles might be required for:
-	Queue configuration
-	Drop mode configuration
-	Scheduler configuration
-	…

Modelling Equipment Alarms
-	SFP mismatch
-	Board/ODU temperature
-	Board removed or broken
-	Database corruption

Modelling additional Equipment Status attributes
-	Memory utilization

Defining attributes for managing Firmware Upgrade (support of the FTP operation and activation)

Defining attributes for managing Database Backup and Restore

***

### Continue with key/uuid handling for as started last week


## Questions of Mediator Development

By Felix
- basekeys vs mediator keys
-- proposal for a mapping service
-- less preferred by TEF due to operational complexity in case of mapping table loss 
--- planned, build, operate - planning base keys are generated in advance and independent of device key.
-- short term for device names: naming convention alignment used for ODL device mounting. 
-- mapping from device to IP
-- chassis-id to IP mapping

- net-element-id == odl:node-id (also called odl:mount-name) == chassis-id == control-construct:name

- How to identify airInterface-LTP?
-- LTP with LP:LP-name==AirLayer should be configured with the correct name in TSP for (some) applications.
-- How to store the name on the device/mediator?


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
 
