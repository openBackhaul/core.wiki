2023-09-12 | 03:00 EDT | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Q/A

 Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * [AirInterface #57](https://github.com/openBackhaul/airInterface/issues/57)
 * [Equipment #30](https://github.com/openBackhaul/equipment/issues/30) | ObjectCreationNotification for Classes of CorePhysicalModel

### Issue to be approved next week 

 * [BackupAndRestore #1](https://github.com/openBackhaul/BackupAndRestore/issues/1) | Activating an old system version from a not backward compatible one
 * [MAC Interface #43](https://github.com/openBackhaul/macInterface/issues/43) | Mandatory Attributes

### Backup and Restore

 * is part of 2.0
 * Backup And Restore
   * Looking into the other requirements on [backupAndRestore/BackUpAndRestoreRequirements.md](https://github.com/openBackhaul/backupAndRestore/blob/tsp/BackUpAndRestoreRequirements.md)
     Do we need a Configuration value for configuring the period for waiting for confirmation of the management connection?
     * Alignment of behaviour between firmware-activation and back-and-restore is preferred
     * Check if the requirements are already fulfilled 

       * Capabilities to be checked for completeness
       * Status to be checked for completeness
       * Do we need a Configuration value for configuring the period for waiting for confirmation of the management connection?
         * 2023-09-12 
           * lengthOfConfirmationPeriod remains in Configuration and should be removed from RPC  restoreSystem
           * Proposal for Sep27 - please see [BackupAndRestore #2]
(https://github.com/openBackhaul/backupAndRestore/issues/2)
           * validationPeriod should be moved from RPC to configuration
             * validation may happen with the restore RPC
             * there is no need to have a "validation-status" for each backup file in the system
           * Proposal for Sep27 - please see [BackupAndRestore #3]
(https://github.com/openBackhaul/backupAndRestore/issues/3)

       * Capabilities to be checked for completeness
         * ok

       * Status to be checked for completeness
       * Could FirmwareComponent just be deleted, or is some similar element needed for BackUp&Restore?
       * Could FirmwareCollection just be deleted, or is some similar element needed for BackUp&Restore?
       * Do we need DownloadType and DownloadStatusType?
       * Where to attach the Backup and Restore model to the CoreIM?
       * Shall the validationPeriod attribute be moved into the Configuration class, or the lengthOfConfirmationPeriod attribute be deleted from there?

 * all requirements are fulfilled just some question which should be addressed by issues (see above)
 * Discussion about locking DB during Restoration/Validation period
   * should be handled as implementation detail and must not be part of modelling

 * Reset on device exists - preferred also on component level 



### EthernetContainer

   * [EthernetContainer #54](https://github.com/openBackhaul/ethernetContainer/issues/54) | Choosing kind of forwarding
     * UML proposal expected 
     * How to add "Layer1 Forwarding only"?
     * Discussion should continue once the proposal is available. 

### WireInterface

  * [WireInterface #46](https://github.com/openBackhaul/wireInterface/issues/46) | Clarification about the scope of the WireInterface
    * Discussion should continue after feedback from NEC (or others)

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
