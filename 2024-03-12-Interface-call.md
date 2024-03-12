2024-03-12 | 03:00 EDT | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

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

 * Continue discussion on [Sync #61](https://github.com/openBackhaul/synchronization/issues/61).
 * No need for a "change" RPC, because the attributes can be changed using NETCONF means, since they are read-write
 * we need to augment the FCPort with priority as a string (like the ITU-T standard suggests), but for that we need a when statement pointing to the `layer-protocol-name`, since we don't want to change the core-model
 * Potential proposal to be formulated by Thorsten and tomorrow we make it official

### Equipment modelling

 * Interface validator advancements by Thorsten
 * Issues will be created for individual implementations
 * Issues of the modelling will be created on Github

END OF THE MEETING
