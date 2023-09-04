2023-09-05 | 03:00 EDT | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Q/A

 Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * @Andreas: #airInterface-configuration.powerIsOn=true/false
   * for on polarization
   * different behaviour in the implementations
   * Split mount
   * idea is to enhance the description
   * issue: [AirInterface #57](https://github.com/openBackhaul/airInterface/issues/57)
     * Proposal made: for Sep13.


 * @Nader: In relation to wireInterface issue#45 [Default value for pmd-kind-cur · WireInterface  #45](https://github.com/openBackhaul/wireInterface/issues/45)

Description of supported-pmd-kind-list/pmd-name define as following.
"To be chosen from the following list of PMD names according to IEEE 802.3….
So if 10GBASE-SR is supported by the equipment, pmd-name is “10GBASE-SR”.

And value of “fixed-pmd-kind” also chosen from the pmd-name.
But if we want to fix the speed at 1Gbps actual mounted SFP is “10GBASE-SR”,  there is no suitable pmd-name.
As such, we suggest to change description of pmd-name as “PMD names according to IEEE 802.3 or speed for the port”.

## Issue tracking

### Issue to be approved tomorrow 

 * [PureEthernetStructure #24](https://github.com/openBackhaul/pureEthernetStructure/issues/24)
 * [Alarms #11](https://github.com/openBackhaul/alarms/issues/11) 
 * [Alarms #12](https://github.com/openBackhaul/alarms/issues/12) 
 * [Alarms #13](https://github.com/openBackhaul/alarms/issues/13) 
 * [Equipment #29](https://github.com/openBackhaul/equipment/issues/29)
 * [EthernetContainer #55](https://github.com/openBackhaul/ethernetContainer/issues/55)

### Issue to be approved next week 

 *  [AirInterface #57](https://github.com/openBackhaul/airInterface/issues/57)

## Open issues

 * https://github.com/openBackhaul/core/wiki/summary-of-issues
   * [Equipment #30](https://github.com/openBackhaul/equipment/issues/30) | ObjectCreationNotification for Classes of CorePhysicalModel
      * proposal will be made for Sep6
   * [EthernetContainer #54](https://github.com/openBackhaul/ethernetContainer/issues/54) | Choosing kind of forwarding
     * UML proposal expected for next Wednesday - to create a proposal for Sep6
     * How to add "Layer1 Forwarding only"?
   * [AirInterface #57](https://github.com/openBackhaul/airInterface/issues/57) | Question to Config.powerIsOn 
     * further input is required 
   * [Backup and Restore #1](https://github.com/openBackhaul/backupAndRestore/issues/1) | Activating an old system version from a not backward compatible one
     * should be discussed one Danilo is back
   * [WireInterface #46](https://github.com/openBackhaul/wireInterface/issues/46) | Clarification about the scope of the WireInterface


END OF THE MEETING

--
## Next Steps towards 2.0

 * UML (almost done)
 * YANG (to be updated and generated: revision 2023-05-?? including the core-model)
 * YANG Tests 
 * init implementation and test with the current test functions
 * feedback from Implementation to UML/YANG and iterate
 * Creation of TR-532 v2.0

 * Tracking
   * https://github.com/openBackhaul/core/wiki/Summary-of-issues
