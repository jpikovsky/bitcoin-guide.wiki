# Messaging

*Note: This wiki refers to the Bitcoin Unlimited code base. This info could still be helpful for working on other versions of Bitcoin, but code may be in different areas.*

## Overview

Currently, there is no need for miners to send out block headers other than as part of publishing a valid block. With bobtail, miners need to start sending block headers to the network when they hash to less than k\*t. To determine what this new message needs to contain, we first need to look at the bitcoin block header in [[src/primitives/block.h|https://github.com/BitcoinUnlimited/BitcoinUnlimited/blob/release/src/primitives/block.h]]. Graphically, a header looks like:

| Header |
| --- |
| nVersion |
| hashPrevBlock |
| hashMerkleRoot |
| nTime |
| nBits |
| nNonce |

With Bobtail if a newly discovered proof is smaller than at least one of the  k-lowest proofs previously announced for the given prior (and h<kt), the miner announces the full header over the network (as a new type of message).

To validate a proof announcement, a peer requires two more values: a support and an address for depositing rewards. To express these values and tie them securely to the proof, the announcement includes:

A null data transaction that states the high order 4-bytes of a support (sufficient for matching) and a 20-byte address for depositing rewards; i.e., OP_RETURN 24 0x\<support\>\<address\>. 

The values required to prove that the data transaction is represented by the Merkle Tree root stated in the header. These Merkle proofs can be expressed with 352 bytes for today's blocks (growing to  512 bytes for a block with 65,535 transactions). 

For more info on null data transactions, check out https://bitcoin.org/en/glossary/null-data-transaction

Upgraded miners will consider the announcement valid  if it meets the kt bound and the Merkle tree contains the transaction.

The Merkle proofs must show the Merkle root in this block header corresponds to a block containing an appropriate null data transaction. In addition to the null data transaction, the Merkle proofs need to include enough of the rest of the Merkle tree to verify the hash of the Merkle root.

![Merkle Proofs](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/merkle_proofs.png)

In this image, the green transaction is the one you want to verify is in the Merkle tree (in our case that would be the null data transaction). The blue ones are the other hashes that are needed to calculate the hash of the Merkle root. Using the green and blue ones, you can calculate all the dotted-blue ones up to the Merkle root and then verify this against the Merkle root also sent in this Bobtail message.

The "support" in the first 4 bytes of the null data transaction refers the lowest-order statistic (LOS). The LOS is the lowest hash of a block header you have heard of so far from the new bobtail messages. This LOS is used to incentivize collaboration and is needed with the new payout structure.

## Relevant Code
The code needs to be updated to support sending and handling this new type of message. A new message type needs to be added and handled by processMessage() in [[src/main.cpp|https://github.com/BitcoinUnlimited/BitcoinUnlimited/blob/release/src/main.cpp]].

![processMessage() code](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/processMessage.PNG)

processMessage() is a very long method that handles all types of messages send in the p2p network. Each message has it's own if (or else if) handling it. Originally, all the logic was put inside the if for each message, but Andrew Stone recommended trying to just put a call to another method inside the if for new message types. Luckily, there are plenty of examples in processMessage() of how other types of messages are handled, which you could base your handling of Bobtail messages off of.