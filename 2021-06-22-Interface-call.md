2021-06-22 | 03:00 EDT | **07:00 UTC** | 08:00 BST | 09:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Info

Question to the vendors - are there some now findings by mediator implementations to be discussed?

TEF internal meeting - Thorsten reported about SDN - and Mediators - Mediator VM host 30 to 50 instances increased to 7000 instances. 

## Synchronization model

Checks by vendors

- model inconsistencies found

- to be addressed


Info by Alexander

- feedback from vendors

- data type and access info (rw/ro) issue reported
 

Feedback form KAM (ITU-T)

```
Hi Martin,

The editor of G.7721 is Rongduo (Rod) LU. His email is lurongduo@chinamobile.com.

ITU-T Q14/15 has an active work item on a new Recommendation G.7721.1, which will specify a data model in YANG based on G.7721. 
The co-editors of G.7721.1 are Rod LU and Bin LUO (email luo.bin5@zte.com.cn). I include their email addresses in the CC list above, 
and also Italo and Scott. 

Q14/15’s current plan is that the G.7721.1 YANG model will have two modules, 
- one for the PTP Telecom profiles, refactoring the G.7711 (same UML model as ONF TR-512) and G.7721 UML models 
  to augment the PTP YANG model defined in RFC8575, so that PTP management of all telecom profiles including G.8265.1 
  (for frequency), G.8275.1 (for full support of phase and time) and G.8275.2 (for partial support of phase and time) 
  can be supported; and 
- one for the SyncPHY, refactoring the G.7711 and G.7721 UML models, so that management of SyncE or SyncO as specified 
  in G.781 series can be supported. 

Q14/15’s modeling approach is to specify the model in UML first, and then to translate the UML model into YANG, with 
the assistance of the IISOMI UML-to-YANG tool.

Q14/15 has a series of virtual meetings on Information/Data Model coordination. Modelling experts of IEEE 802.1, 
IEEE 802.3, IEEE1588, ONF, MEF, BBF, and IETF have been invited. The next meetings will be on 2021 July 7, 
August 4, September 1, September 29, and November 3. The time of these meetings is 13:00 – 16:00 Geneva Time.

Regards,
Kam
```

Please see https://www.itu.int/ITU-T/workprog/wp_search.aspx?Q=14/15.

## RMON

Please see issues listed in [excel](https://wiki.opennetworking.org/download/attachments/265093121/Proposed_Changes_on_PM_Data_for_Ethernet_and_Mac_If_1562021.xlsx?api=v2)

Request for approval tomorrow. 

## Policing Profile

- feedback from Eduardo

- first answer - seems promising

- further investigation ongoing

## 

## Ethernet Container

Scheduler Profile
Could you please double check the status of the discussion, which is described here https://github.com/openBackhaul/ethernetContainer/issues/40, against your devices?

