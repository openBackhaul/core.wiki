2023-09-05 | 03:00 EDT | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Q/A

 Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * [PureEthernetStructure #24](https://github.com/openBackhaul/pureEthernetStructure/issues/24)
 * [Alarms #11](https://github.com/openBackhaul/alarms/issues/11) 
 * [Alarms #12](https://github.com/openBackhaul/alarms/issues/12) 
 * [Alarms #13](https://github.com/openBackhaul/alarms/issues/13) 
 * [Equipment #29](https://github.com/openBackhaul/equipment/issues/29)
 * [EthernetContainer #55](https://github.com/openBackhaul/ethernetContainer/issues/55)

### Issue to be approved next week 

 * [AirInterface #57](https://github.com/openBackhaul/airInterface/issues/57)
 * [Equipment #30](https://github.com/openBackhaul/equipment/issues/30) | ObjectCreationNotification for Classes of CorePhysicalModel

### Backup and Restore

 * is part of 2.0
 * [Backup and Restore #1](https://github.com/openBackhaul/backupAndRestore/issues/1) | Activating an old system version from a not backward compatible one
   * should be discussed one Danilo is back
   * proposal made for Sep20 to "reject" it

 * Backup And Restore
   * Looking into the other requirements on [backupAndRestore/BackUpAndRestoreRequirements.md](https://github.com/openBackhaul/backupAndRestore/blob/tsp/BackUpAndRestoreRequirements.md)
     Do we need a Configuration value for configuring the period for waiting for confirmation of the management connection?
     * Alignment of behaviour between firmware-activation and back-and-restore is preferred
     * Check if the requirements are already fulfilled 

- Capabilities to be checked for completeness

- Status to be checked for completeness

- Do we need a Configuration value for configuring the period for waiting for confirmation of the management connection?

- Capabilities to be checked for completeness

- Status to be checked for completeness

- Could FirmwareComponent just be deleted, or is some similar element needed for BackUp&Restore?

- Could FirmwareCollection just be deleted, or is some similar element needed for BackUp&Restore?

- Do we need DownloadType and DownloadStatusType?

- Where to attach the Backup and Restore model to the CoreIM?

- Shall the validationPeriod attribute be moved into the Configuration class, or the lengthOfConfirmationPeriod attribute be deleted from there?


### EthernetContainer

   * [EthernetContainer #54](https://github.com/openBackhaul/ethernetContainer/issues/54) | Choosing kind of forwarding
     * UML proposal expected 
     * How to add "Layer1 Forwarding only"?
     * Discussion should continue once the proposal is available. 

### WireInterface

  * [WireInterface #46](https://github.com/openBackhaul/wireInterface/issues/46) | Clarification about the scope of the WireInterface
    * Discussion should continue after feedback from NEC (or others)

### MAC Interface

  * [MAC Interface #43](https://github.com/openBackhaul/macInterface/issues/43) | Mandatory Attributes
    * Proposal will be create for Sep20 by Thorsten based on AirInterface.

## Open issues

 * https://github.com/openBackhaul/core/wiki/summary-of-issues
  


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
