2024-02-27 | 03:00 EDT | **07:00 UTC** | 08:00 BSR | 09:00 CEST | 10:00 EEST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_MWM4ZTg4YmEtYTc0Mi00ZmY4LWIwNjEtYjI2MWNjMjllZjc3%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%228373ecd2-b5b9-4b48-849d-3bee853f6cc0%22%7d)

# Agenda

## Admin

* none

## Q/A

Are there some new findings by mediator and mediator instance manager implementations to be discussed?

 * Interface Validator for WireInterface was built, one issue was found -> Mantis issue to be opened

## Issue tracking

### Issue to be approved tomorrow 

 * [EthernetContainerFC #2](https://github.com/openBackhaul/ethernetContainerFc/issues/2) | LinkLossForwarding on Layer 1 Forwarding

### Issue to be approved next week 

 * none

## Open issues

 * https://github.com/openBackhaul/core/wiki/summary-of-issues

## Current discussions

### Sync modelling

 * We need to check if TEF use cases are covered by the already present `core-model` parameters. 

 * [Sync #61](https://github.com/openBackhaul/synchronization/issues/61): [options description](https://github.com/openBackhaul/synchronization/issues/61#issuecomment-1953743603)
   * Nokia -> Selector A not implemented, so T0 and T4 are the same, so using only Selector B, option 1 from
   * SIAE -> both options would be feasible, depends on what is needed and deployed in field
   * E/// -> only selector B implemented, option 1 would suffice
   * NEC -> not sure about the feasible variant
   * Huawei -> no feedback
   * TEF -> what is needed? T4 or is T0 sufficient? -> both are needed in field. Option 2 would be feasible for implementation, need to check what this implies for the vendors that do not support T4.
     * FCs don't have technology specific attributes
     * how/where to document that this can be covered in the core-model FC?
     * maybe we should use the description in the YANG model, it is already trying to explain how to use the core-model for describing Sync
     * description to be updated, we probably then need to add RPCs to the Sync model for adding FCs to Selector A/B
     * conclusions captured in [this comment](https://github.com/openBackhaul/synchronization/issues/61#issuecomment-1966113821).

* Tomorrow: continue with the RPC in the Sync model or start expanding the equipment specification (if requirements are gathered).


END OF THE MEETING
