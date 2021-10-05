2021-10-05 | 03:00 EDT | **07:00 UTC** | 08:00 BST | 09:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator implementations to be discussed?

  * Pending UML changes.
    * to be discussed with Thorsten next week...
  * Pending YANG changes 
    * status in git are current
    * Prathiba: Status "YANG to be delivered" is correct and can be done any time.

### rxSettings (Axel Lauer)

- near-end vs far-end

- atpc settings settings to the radio

  - rx threshold min and max

  - setting is related sometimes to far-end to sometimes to near-end

     - [near-end] [tx] ---> [rx] [far-end]
     - [near-end] [rx] <--- [tx] [far-end]

new issue created for this finding: https://github.com/openBackhaul/airInterface/issues/53

Proposal made - approval expected Oct20.

## Issue to be approved tomorrow 

  * none

## Synchronization

Some answer about modeling and mappings can be found here

  * https://www.itu.int/rec/dologin_pub.asp?lang=s&id=T-REC-G.7721-201811-I!!PDF-E&type=items

Working Assumption to be proven about figure 7-21 – UML model diagram – CdSpecificView

  * PtpDomainConstraint_Pac is a model OUTSIDE of the device (control-construct)

    * There is the first expectation that all attributes are already in the LTP(Sync) and CLOCK object class.

  * NeSync_Pac
        
    * under the assumption that "Ne..." mean "NetworkElement..." the "NeSync_Pac" could be called "ControlConstructSync_Pac" and attached to the ControlConstruct itself


END OF THE MEETING


## Relation between planning and actual data from the network

- planning identifiers <-??-> network managed object identifiers

- link-id into LTP vs handling on controller/app level

  - Proposal based on inventory data

  - How to address the right air-interface if only the polarization is different? -Which cannot be remotely configured → cabling matters.

  -  identification could base on the sequence of ordered holder labels. 




