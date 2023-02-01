# Priority of Issues

This page list all open issues and its relation to the TR532 versions.
Open issues in the sense of this page means 'untagged' or tagged with 'need for change' or 'bug'.
The order of the issues define its priority. 

Please note: this page requires manual maintenance. 
Don't hesitate to update or correct this page.

FFU: for future study

## Open Issues

1. 2.0 | [EthernetContainerFD #2](https://github.com/openBackhaul/ethernetContainerFd/issues/2) | Supporting EthernetContainerFc Creation with proper UUID | create a proposal
1. 2.0 | [EthernetContainerFD #1](https://github.com/openBackhaul/ethernetContainerFd/issues/1) | Switched based configuration of queue depth, dropping behavior, wred profile and scheduler kind | ?

1. 2.0 | [Co-Channel-Profile #4](https://github.com/openBackhaul/coChannelProfile/issues/4) | Instantiation | ?
1. 2.0 | [l3vpnProfile #4](https://github.com/openBackhaul/l3vpnProfile/issues/4) | Instantiation | go with existing proposal
1. 2.0 | [Policing Profile #4](https://github.com/openBackhaul/policingProfile/issues/4) | Instantiation | go with existing proposal
1. 2.0 | [QoS Profile #14](https://github.com/openBackhaul/qosProfile/issues/14) | Instantiation 
1. 2.0 | [WRED Profile #10](https://github.com/openBackhaul/qosProfile/issues/10) | Instantiation

1. 2.0 | [Policing Profile #5](https://github.com/openBackhaul/policingProfile/issues/5) | Request update from int16 to int32 for committed/excess/peak burst size | go with existing proposal
1. 2.0 | [QoS Profile #10](https://github.com/openBackhaul/qosProfile/issues/10) | Wrong index in ingress-ip-dscp-to-per-hop-behavior-mapping-list 
1. 2.0 | [QoS Profile #13](https://github.com/openBackhaul/qosProfile/issues/13) | QOS profile configuration: ingress list key parameter



1. 2.0 | [Sync #15](https://github.com/openBackhaul/synchronization/issues/15) | Method for managing mandatory statements to found | addressed | check with P
1. 2.0 | [VLAN Fc #5](https://github.com/openBackhaul/vlanFc/issues/5) | RPC operation parameters should be mandatory | check with P
1. 2.0 | [VLAN FD #20](https://github.com/openBackhaul/vlanFd/issues/20)| mandatory==true at _objectIdRef attributes inside notifications manually corrected | check with P

# discussed

1. 2.0 | [Core #31](https://github.com/openBackhaul/core/issues/31) | Generic grouping of attributes, which can just be configured together
1. 2.0 | [VLAN IF #28](https://github.com/openBackhaul/vlanInterface/issues/28) | require-instance==false at object-creation- and attribute-value-changed-notification manually corrected | ?
1. 2.0 | [VLAN Fc #6](https://github.com/openBackhaul/vlanFc/issues/6) | require-instance==false at object-creation- and attribute-value-changed-notification manually corrected | ?

1. 2.0 | [Core #29](https://github.com/openBackhaul/core/issues/29) | Delete attributes related to configuration-and-switch-control | addressed | 
1. 2.0 | [Core #25](https://github.com/openBackhaul/core/issues/25) | New core module name? | addressed| 
1. 2.0 | [Core #24](https://github.com/openBackhaul/core/issues/24) | Centralize storing of the timestamp of the latest attributeValueChangedNotification | addressed | 
1. 2.0 | [Sync #42](https://github.com/openBackhaul/synchronization/issues/42) | ptpSourceDataset isSf parameter | addressed | 
1. 2.0 | [Sync #26](https://github.com/openBackhaul/synchronization/issues/26) | Inconsistent definition of "switch-type" LOCK_OUT | addressed | 
1. 2.0 | [Sync #16](https://github.com/openBackhaul/synchronization/issues/16) | Method for managing require-instance statements to found | addressed | 
1. 2.0 | [Core #16](https://github.com/openBackhaul/core/issues/16) | performance-monitoring-is-on on device level required | addressed | 
1. 2.0 | [Core #15](https://github.com/openBackhaul/core/issues/15) | Firmware Release and Licenses might influence Interface Capabilities | addressed |
1. 2.0 | [Core #14](https://github.com/openBackhaul/core/issues/14) | Wrong ordering of "path" statement | addressed |
1. 2.0 | [Core #13](https://github.com/openBackhaul/core/issues/13) | Missing "reference" substatement in "revision" statement | addressed |
1. 2.0 | [Core #12](https://github.com/openBackhaul/core/issues/12) | manufacture-date is not date and time | addressed | highstreet |
1. 2.0 | [Core #10](https://github.com/openBackhaul/core/issues/10) | LogicalTerminationPoint::_(!)physicalPortReference String -> leafref | addressed |
1. 2.0 | [Core #9](https://github.com/openBackhaul/core/issues/9) | Identityref pointing to base identity is not valid | addressed |

1. 2.0 | [Equipment #24](https://github.com/openBackhaul/equipment/issues/24) | Statement about Technology specific operationalState attributes to be double checked | Create a proposal and go for it.
1. 2.0 | [Equipment #22](https://github.com/openBackhaul/equipment/issues/22) | Wrong class diagram in TransmitterEquipment specification | Create a proposal and go for it.
1. 2.0 | [Equipment #18](https://github.com/openBackhaul/equipment/issues/18) | Sequence-id examples as annex to TransmitterEquipment document | Create a proposal and go for it.
1. 2.0 | [Equipment #12](https://github.com/openBackhaul/equipment/issues/12) | Name of the Vendor | | Create a proposal and go for it - see also comment
1. 2.0 | [Equipment #11](https://github.com/openBackhaul/equipment/issues/11) | Expansion towards a general Equipment specification 
1. 2.0 | [Equipment #10](https://github.com/openBackhaul/equipment/issues/10) | Empty occupying-fru - WireEquipment | bug -> Prathiba should have a look, if the situation can be solved by UML2YANG.
1. 2.0 | [Equipment #9](https://github.com/openBackhaul/equipment/issues/9) | UUID | see comments
1. 2.0 | [Equipment #8](https://github.com/openBackhaul/equipment/issues/8) | Root instantiation | go with the proposal
1. 2.0 | [Equipment #7](https://github.com/openBackhaul/equipment/issues/7) | VlanInterface and Profiles | go with the proposal | AT&T
1. 2.0 | [Equipment #6](https://github.com/openBackhaul/equipment/issues/6) | MacInterface and IpInterface Instantiation | go with the proposal | TechM
1. 2.0 | [Equipment #5](https://github.com/openBackhaul/equipment/issues/5) | EthernetContainer | go with the proposal | NEC
1. 2.0 | [Equipment #4](https://github.com/openBackhaul/equipment/issues/4) | PureEthernetStructure | go with the proposal | TEF Global
1. 2.0 | [Equipment #3](https://github.com/openBackhaul/equipment/issues/3) | AirEquipment | ?
1. 2.0 | [Equipment #2](https://github.com/openBackhaul/equipment/issues/2) | partTypeIdentifier of non-pluggable connectors needs a rule to be filled | Define binary representation as string.
1. 2.0 | [Equipment #1](https://github.com/openBackhaul/equipment/issues/1) | OUI needs a rule to translate it from hex to string | Define hex representation as string.


1. 2.0 | [Scheduler Profile #2](https://github.com/openBackhaul/schedulerProfile/issues/2) | Instantiation | go with existing proposal

1. 2.0 | [LTP Augment #6](https://github.com/openBackhaul/ltpAugment/issues/6) | label information at LTP to be harmonized with Holder | ?
1. 2.0 | [LTP Augment #5](https://github.com/openBackhaul/ltpAugment/issues/5) | Original LTP name as a dedicated attribute | ?
1. 2.0 | [LTP Augment #1](https://github.com/openBackhaul/ltpAugment/issues/1) | YANG model importing unused model | Prathiba?


1. 2.0 | [ApplicationPattern #258](https://github.com/openBackhaul/ApplicationPattern/issues/258) | Processing personalized data according to official rules | ?
1. 2.0 | [ApplicationPattern #246](https://github.com/openBackhaul/ApplicationPattern/issues/246) | List for translating fake IP addresses into the TCP/IP addresses of the live environment | ?
1. 2.0 | [ApplicationPattern #245](https://github.com/openBackhaul/ApplicationPattern/issues/245) | List for translating fake IP addresses into the TCP/IP addresses of the SDN laboratory | ?
1. 2.0 | [ApplicationPattern #241](https://github.com/openBackhaul/ApplicationPattern/issues/241) | /v1/register-yourself is not working for the first time | ?
1. 2.0 | [ApplicationPattern #240](https://github.com/openBackhaul/ApplicationPattern/issues/240) | fc ServiceRequestCausesFcPortUpdateRequest (/v1/update-fc-port) needs update in load-file and forwarding definition | ?
1. 2.0 | [ApplicationPattern #235](https://github.com/openBackhaul/ApplicationPattern/issues/235) | Client for addressing databases required | ?
1. 2.0 | [ApplicationPattern #231](https://github.com/openBackhaul/ApplicationPattern/issues/231) | Testcases to be updated on new UUID format | ?
1. 2.0 | [ApplicationPattern #159](https://github.com/openBackhaul/ApplicationPattern/issues/159) | required:false ignored in request body of /v1/register-yourself | ?
1. 2.0 | [ApplicationPattern #144](https://github.com/openBackhaul/ApplicationPattern/issues/144) | Remove AuthorizationService, ExecutionAndTraceService, OamLogService services from basicServices | ?
1. 2.0 | [ApplicationPattern #125](https://github.com/openBackhaul/ApplicationPattern/issues/125) | Error handling | ?
1. 2.0 | [ApplicationPattern #97](https://github.com/openBackhaul/ApplicationPattern/issues/97) | Add : domain name in the TCP Server and client configuration | ?
1. 2.1 | [Mac If #41](https://github.com/openBackhaul/macInterface/issues/41) | The Device OAM Ports not supporting MAC, VLAN, ETH-Phy today |
1. 2.1 | [Backup and Restore](https://github.com/openBackhaul/backupAndRestore/issues) | Activating an old system version from a not backward compatible one | 
1. FFS | [Core #8](https://github.com/openBackhaul/core/issues/8) | Link Class to be added to the Core IM YANG | NBI not SBI
