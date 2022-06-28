2022-06-28 | 03:00 EST | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

 * [Equipment #13](https://github.com/openBackhaul/equipment/issues/13)
 * [Equipment #14](https://github.com/openBackhaul/equipment/issues/14)
 * [AirInterface #55](https://github.com/openBackhaul/airInterface/issues/55) 

### Issues to be approved next week

 * none

## Synchronization

 * What is the transport used?
    * According to [ITU G.8275.1 Telecom Profile](https://www.itu.int/rec/T-REC-G.8275.1-202003-I/en), ETH needs to be used as transport
    * AlexW to check whether the profile is used in TEF network
    * This would mean we don't need ptp/udp configuration in the model, probably we need to keep vlan (but not as string!), to be checked

 * Default values
   * based on gendoc file
   * clarification needed
   * Discussion based gendoc
     * page#3: parameter 'ptpAsymmetryCorrection' and 'ptpAnnounceInterval' - default value should be out of 'senseful' range; 
     * Q: what is a nice default value for a range "-200000 to 200000"
     * A: min of int32: -2.147.483.648 should be used
   * ptpLocalPriority: ieee range 1-255 -> onf 0 is default indicating (not supported)

END OF THE MEETING

## Open issues:

 * [Ethernet Container FD](https://github.com/openBackhaul/ethernetContainerFd/issues)
 * [VLAN Interface](https://github.com/openBackhaul/vlanInterface/issues)
 * [VLAN FC](https://github.com/openBackhaul/vlanFc/issues)
 * [Synchronization](https://github.com/openBackhaul/synchronization/issues)
 * [Policing Profile](https://github.com/openBackhaul/policingProfile/issues) (proposal made?)
 * [LTP Augment](https://github.com/openBackhaul/ltpAugment/issues)
 * [Equipment](https://github.com/openBackhaul/equipment/issues)
 * [ApplicationPattern](https://github.com/openBackhaul/ApplicationPattern/issues)

 * [VLAN FD](https://github.com/openBackhaul/vlanFd/issues) (-> Prathiba?)
   * one issue is "yang-fixed" -closed - reopen -> new stereotype - open-interface model profile? in IISOMI? in ONF-5G-xHaul - a new profile.
   * last issue remains open
 * [WireInterface](https://github.com/openBackhaul/wireInterface/issues) (-> issue can be closed -> closed)

## Profiles with capability

 * How indicate the profile capability if not profile instance exists?
 * Profiles are created by server/device or client/operator?
   * Instantiation of profiles - from transmitter equipment (please see document chapter 6 profile)
   => at least one default profile
 * Issue: there is the exceptional case that existing devices can follow this requirement.
   * an RPC to create a default profile will solve the issue. 
   * profile parameters differ - issue per profile to be created for detailed discussion - Thanks Thorsten.
   
## Mediator Instance Manager

## Alarms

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
   * Is there a need for such "group interface" in modelling?
     * Current Groups:
       * MicroWave Section (PureEthernet Structure)
       * Ethernet Container
       * Co-Channel Group 
 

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

