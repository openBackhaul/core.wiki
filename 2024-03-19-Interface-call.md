2024-03-19 | 03:00 EDT | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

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

 * [Sync #61](https://github.com/openBackhaul/synchronization/issues/61)

## Open issues

 * https://github.com/openBackhaul/core/wiki/summary-of-issues

## Current discussions

### Sync modelling

 * [Sync #62](https://github.com/openBackhaul/synchronization/issues/62)
    * proposal is to add a new attribute to cover that case
    * where do we put it?
    * potentially needed to put in 2 different places: `SsmInBandPac` and `FcPort` for covering the case in which this applies to Selector B
    * attribute to be just a boolean 
    * name: `clockDirectionDrivenBySsm`
    * we are relying on the default value, that should be `false`
    * we probably need an enum such that we can model cases when devices do not support this -> to be checked by vendors
    * to discuss tomorrow if we need it also in `FcPort` or not.

### Equipment modelling

 * none

### LLF

 * none


END OF THE MEETING
