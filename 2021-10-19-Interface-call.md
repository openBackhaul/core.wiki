2021-10-19 | 03:00 EDT | **07:00 UTC** | 08:00 BST | 09:00 CEST | 10:00 EEST | 12:30 IST | 15:00 CST |

Duration: 1h

Web Conference: [link](https://thorsten-heinze-telefonica-de.webex.com/thorsten-heinze-telefonica-de/j.php?MTID=m0c9a6052fcd749469b170ea6647e6f54)

# Agenda

## Q/A

Are there some now findings by mediator implementations to be discussed?

  ? none

## Issue to be approved tomorrow 

  * [atpcThreshUpper and atpcThreshLower to be related to local site - AirInterface #53](https://github.com/openBackhaul/airInterface/issues/53)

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

  * first generation done by Prathiba 
  * several findings to be analyzed and addresses
    * augment path, when path...



## Mediator Instance manager REST interface



END OF THE MEETING