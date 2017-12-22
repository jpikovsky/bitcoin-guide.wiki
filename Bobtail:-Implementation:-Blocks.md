# Blocks

*Note: This wiki refers to the Bitcoin Unlimited code base. This info could still be helpful for working on other versions of Bitcoin, but code may be in different areas.*

## Overview

When the mean of k proofs are below a target t, a block B will be mined. This block is announced by the miner of the first order proof (i.e., the proof that hashes to the smallest value). The INV of each of the k-1 associated proofs is listed as an addendum to the block announcement; alternatively, the INV of each proof could be expressed as a Graphene message.  Any missing proofs are requested by the neighboring peer.

Miners that have not upgraded will validate the block. The reason is that the the header of the Bobtail block is the proof with the lowest hash value, i.e., the first order statistic. The first order statistic will always be less than the  difficulty stated in the header. The reason is that the mean of a set of k values must be greater than or equal to the lowest value in the set. 

Implementing Bobtail requires the broadcast of additional information about the supports who helped find the block, and should be compensated in the next block that gets published. Their addresses and the additional information needs to get passed to miners who will begin looking for the next proof. 

There are a few possible ways to do it, but they should not significantly alter the structures that are essential. For inspiration, we can look to how the developers implemented SegWit. In this change, signatures were removed from the transactions and stored in a different way to create space for additional spaces.
This changed kept the block header and structure the same, but it allowed the block t be broadcast through the network with an extra information. This is also discussed in the "Messaging" section. 

![](https://news.bitcoin.com/wp-content/uploads/2017/10/segwit-coin-explained-1024x506-1024x506.png)

## Relevant Code
Developing this additional structure will require similar changes as were made in SegWit. For reference, examine the SegWit pull request:
https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki#Commitment_structure

These changes can potentially be made in src/primitives, which contains other relevant classes like `block.h` and `block.cpp`.


## Approaches to Modification
A potential strategy for implementing this additional information is following the format of the SegWit change. In SegWit, the developers added an additional field to the transactions, called the witness field. This field contains the signatures, and it is after the transaction outputs and before the nLockTime. 

![](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/segwit1.JPG)

As you can see above, in transactions.h, there is a new field for the witness data.
In the BobTail implementation, the information about which supports need to be added to the transactions of the next block can be included in a similar additional field in transactions. Transactions would need to be hashed and serialized in a slightly different way, but the blocks essentially remain the same.

An alternative strategy would be to include all the additional data in an extra extended structure which could be placed in primitives. 
![](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/primitives.JPG)
This extra block would requre a .h and .cpp file, and messaging would need to be altered as well.