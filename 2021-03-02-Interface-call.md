2020-03-02 | 03:00 EST | **08:00 UTC** | 9:00 CET | 10:00 EST | 13:30 IST | 16:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Questions

- equipment

-- administrative state vs operational state - or is-on-attribute vs its state

--- NMDA [RFC8342](https://tools.ietf.org/html/rfc8342) -> just for NetConf ([RFC8526](https://tools.ietf.org/html/rfc8526)) and RestConf ([RFC8527](https://tools.ietf.org/html/rfc8527))


# Agenda


- Firmware 

-- Notifications required?
--- object deletion, object creation, status change, download/upload process (started, inProgess x%, finished)

-- RPCs
--- process
---- download, activation, activation with confirmation


Questions:
- How to activate the new SW?
-- proposal: a trigger on Firmware object class for activation
- is a reboot trigger required/beneficial on control-construct/equipment

- License
First into into the topic, to be continued


- Mediator: Definition and terms

-- MediatorVM -> MediatorHost - after discussion we keep the term MediatorVM, which host several MediatorInstances

-- MediatorInstance -> reference to the "translation" functions

-- MediatorManager -> MediatorInstanceManager

-- MediatorOrchestrator -> an App on OSS layer to configure and instantiate MediatorInstances 

-- Mountpoint Orchestrator -> management of NetConf Server representations on SDN Controller
