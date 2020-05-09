# Equipment Model Alignment

Status: draft [2020-04-22]

Editor: 

* Pawel Krecicki <pawel.krecicki@comarch.com>
* Alex Stancu <alexandru.stancu@highstreet-technologies.com>
* Martin Skorupski <martin.skorupski@highstreet-technologies.com>

## Problem Statement

The current equipment model implementations of the microwave outdoor unit (ODU) are different, which lead to the necessity of an implementation-specific adaptation in SDN µService layer. For automation purposes, an efficient interfacing to microwave devices is required. The objective of this document is to describe how the ONF Core Model - Equipment Model should be used to expose configuration APIs for microwave ODUs.  


## Motivation

In case of using in an operator network microwave devices provided by different vendors, for an end-user it is difficult to understand and learn different presentation and configuration of the same use cases in different equipment. This is the motivation to prepare generic model guidelines for how to use it in specific use cases. Below we define which generic cases should be supported and described in this guidelines:

### Roll-out

The Planning Driven Approach represents nowadays a method for humans to use planning tools to define a future should-be-network. The planning is often done before the devices are actually existing in the network and it shall be exactly executed, or not at all. This means that Interfaces and ExpectedEquipment are instantiated and configured on the application layer first and on the device later.

The Plug'n'Play Approach assumes that applications are automatically configuring already existing devices. In divergence to the Planning Driven Approach, ExpectedEquipment is instantiated on the device first (namely identically to the ActualEquipment) and afterwards on the application layer.

### Repair

Replacing ODUs is another area of contradictory requirements. Surely, the majority of users is expecting the configuration of an interface to “survive” a failure of the associated ODU. It can also be anticipated that the replacing ODU will not be of the same version or even model in some cases.

The modeling described in this document leaves it to the operators’ responsibility to decide about which hardware related information is needed for assuring sufficient compatibility of an existing Interface Configuration and a replacing ODU.

### Different types of configurations

Microwaves have many possibilities of configuration. The most popular are:

-	1+0 – non-protection configuration
-	1+1 HSB/FD/SD – protection configuration 
-	2+0 XPIC – XPIC configuration
-	N+0 – non-protection configuration
-	N+1 – protection configuration

It should be possible to distinguish each type of configuration is supported on defined microwave and each ODU are related to each working group.

Protection configuration and it’s presentation in data model are out of the scope of this document.

## Requirements

### Indicate IF port related with ODU

User and application must have a possibility to identify which IF port is connected to each ODU. This is important for example for changing a faulty ODU or identifying which IF port are still available on physical devices. This information must be described in this solution.

### Replacement ODU without remove logical configuration

It should be possible to replace broken ODU without necessary changing the related logical termination points.

### Possibility to distinguish type of physical equipment support.

The Equipment object models many of physical types of components (Board, SFP, Ports, ODU). It should be possible to clearly identify what type of component each of the instances represents. Users should quickly identify and filter component types because each type requires a different behavior for them.

### Possibility to distinguish type of Microwave configuration

ODU based on microwave configuration could work independently or in a group (for XPIC or in protection cases). User or application should have the possibility to quickly identify the ODUs working together in a group, in case of some more complex configuration. It could determine their behavior. In the solution proposal, we should include this point.

Protection configuration and it’s presentation in data model are out of the scope of this document.

## Definition

### General understanding

An instance of the Equipment class represents an abstract potential for equipment, which is already bound to a specific position.

An instance of the ActualEquipment class represents a concrete module, which is actually plugged into the Device.

The group of instances of the ExpectedEquipment class, which is associated with the instance of the Equipment class, represents the variety of modules that could be plugged for operating the same interface configuration (according to general linguistic usage).

All existing Equipment instances have to be associated (composite) by the _equipment[*] attribute to the ControlConstruct instance. The _occupyingFru[1][0..1] attribute at the Holder instance is just referencing (shared) already existing Equipment instances. 

### Instantiation

#### Equipment and Holder

ExpectedEquipment can be instantiated either by means of plug'n'play or by configuration via management interface. 

The mandatory parameters to create an ExpectedEquipment instance are:

- ManufacturerProperties::manufacturerIdentifier
- ManufacturerProperties::manufacturerName
- EquipmentType::partTypeIdentifier
- EquipmentType::version (needed only if not already part of partTypeIdentifier)

Please see also related chapters in WireEquipment_1.0.0-tsp.190920.1230+spec.1.

The device/mediator software must be able to derive the interface capabilities from such information. The mapping from such parameter values to the interface capabilities are part of the device software package. 

In case more than 1 ExpectedEquipment is configured, it must be ensured, that only one ExpectedEquipment is driving the creation of LTPs. Therefore a configurable pointer to ExpectedEquipment on equipment is required to define the driver. A change on this pointer may delete existing LTPs and instanciate new LTPs. This pointer will be automatically modified by the device software in case of plug'n'play. 

Alternatives: 
- Only one ExpectedEquipment must exist for any non-SFP equipment. Supported equipment is not needed on device level. This option does not require a model change. If a second ExpectedEquipment should be created (command or plug'n'play), then the device software should reject the creation. IN case of plug'n'play it means that the physical equipment is not activated.  


Holder, as well as associated Equipment, shall be automatically instantiated as soon as the ExpectedEquipment in the overlying level of the hierarchy got instantiated. Every existing Holder instance shall always be referencing an Equipment instance. In this case, it seems reasonable to always fill the _occupyingFru on Holder with information about UUID of related equipment.

As a guideline for MW devices it is assumed that only one top-level equipment object exists and it represents either IDU or full Outdoor Unit (ODU). This concept ensures the association between all equipment objects. 

Holder represents a place for IF Port (or virtual slot for ODU) in IDU IF board or IDU Device. In case of full Outdoor Unit this holder don’t exist. 
  
Example: As soon as an IF board accommodating two IF ports got instantiated as ExpectedEquipment, the corresponding two Holder and ten Equipment objects shall be instantiated. Everything shall be prepared for instantiating an ODU as ExpectedEquipment in the next step.

#### ActualEquipment

The Equipment class of the ONF Core IM comprises a reference to 0 or 1 ActualEquipment instances.

If there is no ODU connected to IF Ports (includes: never before, just pulled, or broken), there shall be no instance of ActualEquipment.

When an ODU is connected to IF Ports, the device shall automatically instantiate an ActualEquipment object and associate it with the Equipment object.

#### ExpectedEquipment

The Equipment class of the ONF Core IM comprises a reference to a list of an undefined number of ExpectedEquipment instances.

An arbitrary number of ExpectedEquipment objects might be instantiated and associated to the Equipment object via the management interface at any time.

A single ExpectedEquipment object shall be automatically instantiated by the device whenever an ActualEquipment object gets instantiated and no ExpectedEquipment object is already existing.

#### LogicalTerminationPoint and LayerProtocol

As soon as an ExpectedEquipment object, which is representing an ODU, has been instantiated, the device shall automatically instantiate a LogicalTerminationPoint and a matching (including e.g. Capability information) technology specifically augmented LayerProtocol object.

The LogicalTerminationPoint::_physicalPortReference attribute shall be automatically configured to associate the Equipment object with the LogicalTerminationPoint object and fill by UUID of related Equipment.

#### Co-Channel-Profile

coChannelProfile define groups of microwave radio interfaces, which are using the same frequency channel. Three types of groups could be modeled by coChannelProfile:

* XPIC group
* MIMO group
* ALIC group

Each of the group configured on devices should have dedicated instance of a profile with Profile::profileName==PROFILE_NAME_TYPE_CO_CHANNEL_PROFILE.
logicalTerminationPointList store the information about associated to coChannelProfile LTPs [0..*]. It gives us possibility to indicate which LTPs is working together within the group.  

# TO BE DISCUSSED
(start)

Additional solution proposal for problem described in: Possibility to distinguish type of physical equipment support. Please propagate it   - right now I don’t know where this should be included – in my opinion it will be based on decision.


Problem with indication of type of physical equipment in my opinion could be solved in different way – below option which came to my mind:

* On Equipment object add new parameter : for example equipment-kind which will have define values from list: Subrack, Board or Module, Small_Factor_Pluggable, Fixed_Port, Outdoor_Unit  (or we can use some existing dictionary – but I don’t know which could be ok for this).

* Extend EQUIPMENT_CATEGORY identity list : add EQUIPMENT_CATEGORY_OUTDOOR_UNIT, EQUIPMENT_CATEGORY_FIXED_PORT, EQUIPMENT_CATEGORY_BOARD. This information is stored in actual/expectedEquipment::structure.category and it could be used to solve described problem.

* Change manufacturedThing::equipmentType.typeName from string to identity (enum in UML) with defined values : Subrack, Board or Module, Small_Factor_Pluggable, Fixed_Port, Outdoor_Unit  

My intention is not define big list of possible type of equipment but only define most generic option which will be accepted and give enough information to user about which kind of equipment they have.

(end) 

## Usage

To be modify
