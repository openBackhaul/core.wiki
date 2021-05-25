2021-05-25 | 03:00 EDT | **07:00 UTC** | 08:00 BST | 09:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Synchronization model

- doc as provided is ok

- doc covers the TEF requirements

- request to mark and prioritize the attributes directly in GenDoc

- type of port available on this device SFP or fix port - synch port to equipment port (physicals port)

- roadmap by vendors could be one of the next steps

- on the agenda for next week

## Mediator Instance Manager API

- feedback given later

- info by Thorsten for app data

  - shared app database 

  - application specific data on folder

  - internal data structure

  - init data in a file


Function of the Mediator Instance Manager

- Create/delete Mediator Instances

- Give all running Mediator Instance and it status

- Mapping from NETCONF end-point to device-end point(s)

- further discussion required

## generic Response code

- https response code in case of wrong messages

- in case the REST client sends data which is violating the API definition, it is expected that the server response with 400 (Bad Request) to indicate the wrong data send by the client which must not be processed by the REST server. 

## EthernetContainer issues

- #28 - leafref -> will come with MUST statement - no issue, because leafref will not be used in this case.

- [#41](https://github.com/openBackhaul/ethernetContainer/issues/41)

Issue could be closed without further actions

should be closed - meaning it was never raised.






