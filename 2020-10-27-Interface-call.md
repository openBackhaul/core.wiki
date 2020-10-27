2020-10-27 | 04:00 EDT | **08:00 UTC** | 9:00 CET | 10:00 EST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/join/andreas.lattoch.external)

# Agenda

- Current issues 

none

- Firmware 

[See working document](https://wiki.opennetworking.org/download/attachments/265093121/200928-TEF-working-document-FirmwareModeling.pptx?api=v2)

Working assumption:
- Firmware points to equipment
- Model should be challenged against use cases
AI: use cases and operational task to be listed

- License
First into into the topic, to be continued

- Websocket

Subscription of websocket notification
- ws://<controller-ip>:8181/websocket
- {"data":"scopes","scopes":["ObjectCreationNotification","ObjectDeletionNotification","AttributeValueChangedNotification","ProblemNotification"]}
