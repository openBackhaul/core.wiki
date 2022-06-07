2022-06-07 | 03:00 EST | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * info: ONF wiki - seams to be broken :( 

   (https://wiki.opennetworking.org/pages/viewpage.action?pageId=306184213&src=sidebar)

   Link for tomorrow's webex?

  Join the Meeting
  (https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m849236edb092dffd10071725f5b8839f)


## Questions related to the alarm-model:

a)    No value is defined for type alarm-type-id-type.
[sko] This points to an extensible enum – please add your proprietary alarm-types, to be consistent with your ElementManagementSystem. Otherwise we would confuse operations when looking to different UIs – so it is intended NOT to specific the alarm-types in the model but to provide a mechanism how to consume device proprietary alarm-types.

Note: there was an offline discussion with Prathiba about the association from extensible enum to the core-model - UML-to-YANG fix in "post processing". 

For "alarm-type-id-type" the description should be improve - issue to be created.

b)    We need an xpath example of the resource-list node.
[sko] here an Example for an LTP (air-interface which it the emitter object for an alarm.

/core-model-1-4:control-construct/logical-termination-point[uuid='410dcc94-7916-11ec-90d6-0242ac120003']

Please see also the examples here:
https://wiki.opennetworking.org/display/OTCC/2022-01-19+5G-xHaul+Meeting+notes (see :0048)


c)    What is the meaning of the alarm-type-id field?

[sko] The statically defined alarm type identifier for this possible alarm.
Call it the alarm-name 😊

d)    What is the meaning of the alarm-type-qualifier field?

[sko] there are alarms possible which are unknown during compile time – for example, the device supports a generic interface for environment-alarms where the operator can add a door-opener or an air-condition 

e)    Why is the severity level defined in severity-level-list a list?

[sko] … because we want to have thresholds for alarms – example: temperature-too-high – for 60°C the severity of the alarm is “major” for 90°C it is “critical” – in this case the list should be filled with [“major”, “critical”].

## Mediator (MW2.0 - UML/YANG)

- notification handling as in YANG
  - Download, Upload, ...
    - attribute value change notification - of several status values 
      - further discussion with the related development needed.
      - issue: some notification missing in existing devices. 

    - missing in UML/YANG might be the processing/percentage notifications 
      - long running transaction
      - conclusion: no change on the model.
 
## Mediator Instance Manager

- shall 'error messages' be defined? 
  - answer: yes would be a good of idea
    - preferred to use the same/similar set of error message as in the ONF MW2.0 model(s)

## Issue tracking

### Issue to be approved tomorrow 

 * none

### Issues to be approved next week

 *  none 

### Open issues:

 * [Ethernet Container FD](https://github.com/openBackhaul/ethernetContainerFd/issues)
 * [VLAN Interface](https://github.com/openBackhaul/vlanInterface/issues)
 * [VLAN FD](https://github.com/openBackhaul/vlanFd/issues] (-> Prathiba?)
 * [VLAN FC](https://github.com/openBackhaul/vlanFc/issues)
 * [WireInterface](https://github.com/openBackhaul/wireInterface/issues)
 * [Synchronization](https://github.com/openBackhaul/synchronization/issues)
 * [Policing Profile](https://github.com/openBackhaul/policingProfile/issues) (proposal made?)
 * [LTP Augment](https://github.com/openBackhaul/ltpAugment/issues)
 * [Equipment](https://github.com/openBackhaul/equipment/issues)
   // Martin: Please update list.

## Synchronization

Adding new layer-protocol discussion [Sketch](https://wiki.opennetworking.org/download/attachments/265093121/220427%20SynchObjectSketch.pptx?api=v2)


Current Assumption - not agreed - just for discussion purposes:

* a split between SyncE LTPs and PTP LTPs is useful
  
  [AlexW] agreed

* a split between SyncE Clocks and PTP Clocks is useful
  
  [AlexW) agreed

* There is a difference between Boundary Clocks and Transparent clocks and MasterClocks and Client Clocks?
 
  [AlexW] Boundary Clocks are specified in G8275. But it makes sense to distinguish between telecom boundary clocks (T-BC) and telecom transparent clocks (T-TC)
  * Ordinary clock -> just one ptp clock port -> e.g. grandmaster clock - client clock maybe a base station 

* There is no need to address grand-master clocks in the 5G-xHaul model, because the addresses devices are not (and never will be Grand-Master Clocks)

  [AlexW] to be discussed in the meeting

  * TEF internal discussion about handling of grand-master clocks with SDN interface
  * no SDN-interfaces specification for grandmaster clocks

* An FC for PTP is needed to express the status of the selected source

  [AlexW] agreed
  [info] PTP parent data-set -> information could be in a clock/port attributes
  ptp port selection from configured potential clock/ltp sources
  selection process: manual or automatic
  Q: forwarding? in:ltp#2 (source, incoming) -> out:ltp#2 (sink, outgoing) -answer: yes
  to be check: delay configuration - untouched signal for boundary clocks

  UML - PTP_PAC -> layer-protocol-name defined here, which is reused by core-FC
  UML - there is currently no need for a FC-PTP-PAC

* An FC for SyncE is needed to express the status of the selected source and the configuration of possible sources

  [AlexW] agreed
  Working assumption: 
  We need a FC-SyncE-PAC - for configuration of possible sources and for status which is the current selected clock.
  
 * Discussion Eduardo/AlexW
   * Implementation support by looking into PTP vendor implementation
   * concept of a "group interface" (multi carrier links) assigned to a clock - not single LTP
   * Is there a need for such "group interface" in modeling?
     * Current Groups:
       * MicroWave Section
       * Ethernet Structure
       * Co-Channel Group 
       * 

**2022-05-24**

1. What is the possibility LTP/layer-protocol-names of LTPs which can act as ServerLTP/ClientLTP for SyncE? 

Frequency Synchronization. 
a) Sync Ethernet (G.8261/G.8262/G.8264)

Server LTP could be Wire-Interface, Air-Interface LTP.

Server LTP could also be Ethernet Container LTP - which could be used for aggregated radio (but also for single radio)

There is NO need for Client LTPs.

// To be checked the case of EthernetContainer in agg- scenario and the configuration of the individual IF
// Please differentiate PTP and FreqSync


2. What is the possibility LTP/layer-protocol-names of LTPs which can act as ServerLTP/ClientLTP for PTP?

Server LTP could be VlanInterface LTP or even a VLAN-FC - (VLAN-ID).

// Configuration for PTP packets via VLAN? 
- pointer to VLAN-FC with an EthernetContainer as ServerLTP
- vs new instantiation of VLAN-FC

Server LTP could be Ethernet Container LTP. 

There is NO need for Client LTPs.


3. What kind of information are required to associate a LTP:SyncE to its ServerLTP/ClientLTP? Are there default assumptions about such association? I assume that the ServerLTP/ClientLTP can be configured on runtime – do you share this view?

“Sync source candidates” (source LTPs) are reported by the device and the operator can select a subset for the clock source selection process.
In addition the priority of the source LTP can be configured. 

manually vs automatic (device does clock source selection) -> configurable default values (e.g. wait-to-restore timer)
via interface API selection of a subset of freq-sync Source LTPs.


4. What kind of information are required to associate a LTP:PTP to its ServerLTP/ClientLTP? 
Are there default assumptions about such association? I assume that the ServerLTP/ClientLTP can be configured on runtime – do you share this view? 

PTP clock ports are created by the operator and assigned to LTPs of VLAN-FCs.

almost the same as for SynchE (freq-sync) but without priority configuration.
Note: don't mix with the priority of the clock itself.  


**2022-05-31**

Info: AlexW
1) How to configure SyncE/PTP for aggregated links?
- in some cases "virtual ports" are used to combine link
- in other cases each link must be configured individual
>> Conclusion - we are going to use the LTP(EthernetContainer) to aggregated physical links  


2) Handling of PTP over VLAN (transport for PTP message) and sync?
- not used by TEF.
- however, needed in other networks 
>> Conclusion - we are adding a "pointer attribute" from LTP(PTP-PAC) to a VlanId
   -> ptpMacEncapsulation 
      -> VLAN-Configuration (string) -> should it be a pointer to an VLAN-FC?
      -> macAddress -> UML-to-YANG -> ietf-yang-type


Info: Nader about PTP over VLAN in xHaul from O-RAN Alliance
- PTP over VLAN: optional for Transparent Clock - but must not be used used for Boundary Clocks
  (source: ORAN-WG9.XTRP-SYN.0-v02.00 Chapter chapter 6.2.4)

Question: 
- Is the "conclusion" above "ok"?
- Do we want or need to differ from O-RAN Alliance WG9? 
   - highstreet and NEC would prefer to stay in sync with O-RAN-Alliance WG9. 
   - Nokia uses PTP over VLAN - there are valid use cases 

>> We stay with the "Conclusion" above.

Next question:
- How to select a subset for sync-source-LTPs for the selection mechanism?
- sync-if (LTP) is a sync-source-LTP (LTP with SynchLpSpec, PtpLsSpec)
- PTP -> all LTPs with PtpLpSpec are used for the selection mechanism by the PTP-Clock (no chance by the operator to select a subset)
- SyncE -> only in this case the operator has the chance to define subset of the LTP with SynchLpSpec for the selection mechanism by the SyncE-Clock



Next: Configuration to select SyncE for PTP?
- a dependency between SyncE and PTP. 

- FC:systemClockSourcePriorityList (rw) -> to be investigated: could be used for definition of a subset
    Working assumption: UML -> data-type with prio and LTP-ref.

- FC:externalClockSourcePriorityList (ro) -> to be investigated: could be used as potential list of clock sources


END OF THE MEETING  

## Equipment

 * SDN vs tool vs legacy
 * info in key/value pairs
 * requires a separate document for explanation - no code automation
 * better way might equipment augmentation model

## Backup and restore

 * pre-condition for firmware updates
 * starting point somewhere here: https://github.com/openBackhaul/firmware/tree/tsp
 * [Requirements from TEF](https://github.com/openBackhaul/firmware/blob/tsp/BackUpAndRestore/BackUpAndRestoreRequirements.md)

 * status
   * backupOperationStatus
   * restoreOperationStatus

## Modeling Roadmap

- update sequence to pre-MW-2.0-yangs

  * all currently implemented pre-TR532 2.0 -> PACs   (existing today, including RMON, PM)
  * Sync and the updates of the CoreModel 1.4 yang (target to be available as YANG in 2021-12)
  * Centralized Alarm List                         (target to be available as YANG in 2022-02)
  * Mediator Instance Manager                      (target to be available as OpenAPI, LoadFile, test-cases in 2021-12(?))
    (REST for Mediators not for devices)
    (reusable component to be prepared)        

- proposed official ONF **TR532 2.0**
  - Sync and the updates of the CoreModel 1.4 yang
  - Centralized Alarm List - needs to be in 2.0 because it has impact on all PACs
  - Mediator Instance Manager (REST)
  - Equipment Augment Module
  - all currently implemented pre-TR532 2.0 -> PACs

- proposed official ONF **TR532 2.1**
  - Backup and Restore 
  - LLDP -> related automatic link discovery 
  - SVLAN

- proposed official ONF **TR532 3.0**
  - CoreModel 1.6
  - NMDA alternative



