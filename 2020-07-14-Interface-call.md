2020-07-14 | 03:00 EDT | **07:00 UTC** | 9:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=madae79da623bad14311c12b975ac376f)

# Agenda

***

## TransmitterEquipment is out for review since 2 weeks

-- Target: Agreement should be reached for tomorrows ONF-5G-xHaul

@Roberto:

**1. related to Page 4 - item 8**

PhysicalPortReference and accessPortConnecttor

Q: Is a new core-model.yang needed?

A: No, a new augmentation yang for the CoreModel is needed. 

**2. LTP creation**

Process under question: 

1st switch (FD) then LTPs(ethernet-container) are created. EthernetContainer are not associated to lower layers.

2nd when expected equipment is created then the LTP server/client are created and the air-interface-LTPs

Proposal: LTP EthernetContainer creation only created together structure and air-interface - meaning together after expected equipment.

Potential issue: new uuids for EthernetContainer when new expected equipment is associated to ethernet-container

No - not an issue - the EthernetContainer looks the same as before, because of sync between device and mediator

Next potential issue: the connection is lost, because the EthernetContainer is temporarily lost. 

>> will be addressed in implementation specific calls. It should be avoided to created complex mediators.

**3. Profile on page 5**

Q: Is a default WRED profile created by the mediator SW, based on configuration of the device read by the mediator.

A: needed for model consistencies (no pointers to NULL).

Conclusion: yes, default profile! Exception: Co-Channel-Profile - a note should be added to address this exception.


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
 
