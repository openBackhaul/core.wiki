2021-10-12 | 03:00 EDT | **07:00 UTC** | 08:00 BST | 09:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator implementations to be discussed?

 * wire-interface 2.5G - new issue #37

## Issue to be approved tomorrow 

  * none

## Relation between planning and actual data from the network

 * Marian explained the process from adopting planning to SDN means. 
 * How to address equipment instance? -> Proposal
   * sequencing child object instances
   * starting with 0
   * sequence-id as part of name["value-name":"sequence-id", "value": {connector: 0..n-1; holder: n..m-1}]
     * n: number of connectors for THIS equipment object instance
     * m: number of holders for THIS equipment object instance

updated proposal
 * holders identified by a, c, ...
 * connectors identified by 0, 1, ...



## Synchronization

Some answer about modeling and mappings can be found here

  * https://www.itu.int/rec/dologin_pub.asp?lang=s&id=T-REC-G.7721-201811-I!!PDF-E&type=items

Working Assumption to be proven about figure 7-21 – UML model diagram – CdSpecificView

  * PtpDomainConstraint_Pac is a model OUTSIDE of the device (control-construct)

    * There is the first expectation that all attributes are already in the LTP(Sync) and CLOCK object class.

  * NeSync_Pac
        
    * under the assumption that "Ne..." mean "NetworkElement..." the "NeSync_Pac" could be called "ControlConstructSync_Pac" and attached to the ControlConstruct itself


## Mediator Instance manager REST interface



END OF THE MEETING