2024-02-13 | 03:00 EDT | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Admin

* none

## Q/A

Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * none

## Issue tracking

### Issue to be approved tomorrow 

* [Sync #58](https://github.com/openBackhaul/synchronization/issues/58) | Wrong when condition for augment
* [Sync #58](https://github.com/openBackhaul/synchronization/issues/59) | PtpDeviceType to be configurable
* [Sync #60](https://github.com/openBackhaul/synchronization/issues/60) | BitsType to be configurable

### Issue to be approved next week 

 * none

## Open issues

 * https://github.com/openBackhaul/core/wiki/summary-of-issues

## Current discussions

### Sync modelling

 * How to model the priorities (ITU-T G.8264 - selectors)

    * Hybrid SDH/synchronous Ethernet SETS function - selector A, selector B, selector C - how to model?
    * TEF uses typically `TE` signal as input and `T0` as output (SyncE) -> means only Selector B is used
    * outer box defines a Forwarding Domain
    * do we need additional attributes in the current core modelling?
    * `fcPort` class has a `selectionPriority`
    * `switch-control` and `selected-port` to be used for configuration from the `fcSwitch` class
    * `isProtectionLockout` attribute also available in `fcPort` class, it set to true it cannot be selected
    * sometimes you need to assign a priority to an input signal -> manual quality can be assigned, different from priority; selector can work either with priority only or with priority **and** quality (in this case, usually the quality is transported in the tributary signal; sometimes you can have a signal w/o quality and you could manually assign a quality) -> also on signals that transport a quality, it could be overwritten
    * `fcSwitch` is generic and probably does not contain a `quality`. Probably should be covered by Sync model. Could we use the `protectionType` instead?
    * how to proceed? tomorrow? Dirk is not available Wednesday, so we should continue next week tuesday. We need to check if TEF use cases are covered by the above parameters. 

* Tomorrow: continue discussion on Link Loss Forwarding


 * Tracking
   * https://github.com/openBackhaul/core/wiki/Summary-of-issues

END OF THE MEETING
