2020-05-12 | 03:00 EDT | **07:00 UTC** | 9:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=madae79da623bad14311c12b975ac376f)

# Agenda

***

## Questions of Mediator Development

If possible, please send questions in advance.

By Leo:
- inconsidency EthContainer - Restconf to ODL vs NetConf to Device
- Proposal requested by RestConf example for EthContainer 
>> Alex and Leo - 
>> By Roberto: Validator and Postmen are available by Git hub. 
>> closed???

***

## Proposal to align modeling of AirEquipment with WireEquipment [link](https://groups.google.com/a/opennetworking.org/forum/#!topic/wireless-transport/xUikKrOuF8k)

**AI: all** Please review and comment until tomorrow for ONF 5G-xHaul: [link](https://github.com/openBackhaul/core/wiki/equipment-model-alignment)

### creation of ExpectedEquipment objects.

The mandatory parameters and independent of remote creation via SDN-Controller or device internal creation due to Plug'n'Play - to create an ExpectedEquipment instance are:

* ManufacturerProperties::manufacturerIdentifier
* ManufacturerProperties::manufacturerName
* EquipmentType::partTypeIdentifier
* EquipmentType::version (needed only if not already part of partTypeIdentifier)

Based on these 4 parameters the different LTP::ConditionalPackages::Capabilities must be derived.

How the data for such mapping is known by device software is device specific. as capabilities are dependent on device software impelentations, it most cases a device software upgrade is required when a new ExpectedEquipment version was designed. 

## Proposal to replace maxQueueDepth by availableQueueDepthList [link](https://groups.google.com/a/opennetworking.org/forum/#!topic/wireless-transport/40qUn2_NXTw)


### Further information:

In current device implementation we find 3 kinds of value ranges.
(values are just examples to express the different existing implementations)
- fixed gabs of size=1: 0 ... 64000 
- fixed-gaps of size<1: 0 | 1000 | 2000 | 3000 | 4000 | ... | 64000
- duplication of gaps:  0 | 1000 | 2000 | 4000 | 8000 | ... | 64000

### Several proposals were discussed.
- replacement of leaf max-queue-depth by leaf-list available-queue-depth, no list length limitations (the proposal of the referenced email)
- adding an optional leaf-list available-queue-depth, no list length limitations
- adding an optional leaf to describe a fixed length of gabs -> draw back the duplication use case is not addressed.
- adding shared knowledge how to read and interpret the leaf-list of the email proposal.

### Conclusion:

**AI**: to software and hardware vendors to if proposed solution of the email is ok.


***

## RMON counter for MAC interface 

Please follow related emails and proposed solution by Andreas.

***

## Misc
by Thorsten: Q-depth - more parameters will come-up.
Mantis bug tracker - may go to issues here.
Documentation and decision must be handled as issue in openBackhaul (here).


Next calls: 
+ ONF 5G-xHaul call 

** Please use the new WebexLink by Telefonica: https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m5b898c3d96e97f4e17c713485aa35026

+ next Tuesday