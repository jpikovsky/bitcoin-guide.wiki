# Blocks

*Note: This wiki refers to the Bitcoin Unlimited code base. This info could still be helpful for working on other versions of Bitcoin, but code may be in different areas.*

## Overview
Implementing Bobtail requires an additional SegWit-style structure. Essentially, the block header and structure will remain the same, but it will be broadcast through the network with an extra extended block that contains the addresses of all the supports who were among the k values that helped the block to be published. This is also discussed in the "Messaging" section. 

## Relevant Code
Developing this additional structure will require similar changes as were made in SegWit. For reference, examine the SegWit pull request:
https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki#Commitment_structure

These changes can potentially be made in src/primitives, which contains other relevant classes like `block.h` and `block.cpp`.


# SegWit-style Change
A potential strategy for implementing this additional information is following the format of the SegWit change. In SegWit, the developers added an additional field to the transactions, called the witness field. This field contains the signatures, and it is after the transaction outputs and before the nLockTime. 
![](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/segwit1.JPG)
As you can see above, in transactions.h, there is a new field for the witness data.
In the BobTail implementation, the information about which supports need to be added to the transactions of the next block can be included in a similar additional field in transactions. Transactions would need to be hashed and serialized in a slightly different way, but the blocks essentially remain the same.

An alternative strategy would be to include all the additional data in an extra extended structure which could be placed in primitives. 
![](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/primitives.JPG)
This extra block would requre a .h and .cpp file, and messaging would need to be altered as well.