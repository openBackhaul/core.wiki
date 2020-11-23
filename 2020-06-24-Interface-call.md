2020-11-24 | 03:00 EST | **08:00 UTC** | 9:00 CET | 10:00 EST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/join/andreas.lattoch.external)

# Agenda

- Current issues

- Device identification

different model of device names
- separation of IDU, ODU (old style) -> 25, 27 (terminations - NEs) - 55 -MW-Link
- combined IDU/ODU (new style) -> MW-Link + identifier for farend and nearend (80GHz)

Question
- xPic?
-> 2x MW-Link - one is primary - one is secondary - the primary is driving the devicename

Example: not realistic - rar case - in 80GHz it is expected only one link and not a chain of links
[device] -- link55-1 --    [device] -- link55-2 -- [device]
farend ---              nearend    farend               nearend

In case of a 80GHz chain (unlikely) a rule will be defined for the "middle" device of the chain.

Proposal:

If the Basekey of the microwave element contains either 25 or 27 as network element type (4th and 5th digit of the basekey)

        mountname = 9 digit Device Planning Name

If the Basekey of the microwave element contains 55 as network element type (4th and 5th digit of the basekey)

        mountname = 9 digit Device Planning Name + “Site near / farend A or B”


Requirement for 
- Controller, Mediator and devices to support 9 and/or 10 characters.
- no objection

Question
- currently used in the controller
- vendor name + "_" + mountname

Recommendation
1. use the definition of mountname above across app, controller, mediator and device
2. apply new policies device specific (only needed in the lab????)

Vendor specific policies
- device specific policy 
-- all the time
-- temporary - dynamic 

Current ODL AAA support bases on REST URLs
- http:...../rests/.../<mountname>/...

AAA server expected


MEETING ENDED - further topics shifted to next week



- Firmware 

Continue with the feed back by vendors...

- License
First into into the topic, to be continued

