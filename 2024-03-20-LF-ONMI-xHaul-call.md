2024-03-20 | 04:00 EDT | **10:00 UTC** | 10:00 GMT | 11:00 CET | 12:00 EET | 14:30 IST | 17:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_NzJmY2FiNjktMGZiZS00MzYzLWExMmEtMDY3YjJmNmQyZGE0%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

Mailing list: [link](https://groups.google.com/u/1/a/opennetworking.org/g/wireless-transport)

# Agenda

## Admin

 * none

## Approval session

 * none

## Open issues

 * https://github.com/openBackhaul/core/wiki/summary-of-issues

## Sync model

 * Continue discussion on [Sync #62](https://github.com/openBackhaul/synchronization/issues/62).
    * we could add it to fcPort -> this means it is applicable only to Sync Sources, but that should be fine
    * not available on all types of devices, so probably having an ENUM with ENABLED / DISABLED / NOT_SUPPORTED is feasible
    * alternative is to have a boolean with a default value of `false` and devices which do not support this feature will disallow configuring it to `true`
    * maybe a capability attribute makes sense
      * agreement is to go ahead with 2 attributes: a capability attribute expressing the availability and a configuration attribute with a default value of false
      * ssmBasedClockDirectionIsAvailable -> name of the capability attribute
      * proposal made to the LF ONMI xHaul call on 3rd of April

--
END OF THE MEETING
