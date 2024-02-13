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

* none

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


 * Tracking
   * https://github.com/openBackhaul/core/wiki/Summary-of-issues

END OF THE MEETING
