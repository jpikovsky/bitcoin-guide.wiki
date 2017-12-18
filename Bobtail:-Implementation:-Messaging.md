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

Additional info must also be included in this new bobtail message sent out to the network, such as lowest-order statistic (LOS), the miner's bitcoin address, and accompanying Merkle proofs. The LOS is the lowest hash of a block header you have heard of so far from the new bobtail messages. This LOS is used to incentivize collaboration and is needed for the new payout structure. The miner's bitcoin address is also needed for the new payout structure. The Merkle proofs must show this block header corresponds to a block that correctly pays out coinbase in the bobtail manner. In addition to the coinbase transaction, the Merkle proofs need to include enough of the rest of the Merkle tree to verify the hash of the Merkle root.

![Merkle Proofs](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/merkle_proofs.png)

In this image, the green transaction is the one you want to verify is in the Merkle tree (in our case that would be the coinbase transaction). The blue ones are the other hashes that are needed to calculate the hash of the Merkle root. Using the green and block ones, you can calculate all the dotted-blue ones up to the Merkle root and then verify this against the Merkle root also sent in this Bobtail message.

## Relevant Code
The code needs to be updated to support sending and handling this new type of message. A new message type needs to be added and handled by processMessage() in [[src/main.cpp|https://github.com/BitcoinUnlimited/BitcoinUnlimited/blob/release/src/main.cpp]].

![processMessage() code](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/processMessage.PNG)

processMessage() is a very long method that handles all types of messages send in the p2p network. Each message has it's own if (or else if) handling it. Originally, all the logic was put inside the if for each message, but Andrew Stone recommended trying to just put a call to another method inside the if for new message types. Luckily, there are plenty of examples in processMessage() of how other types of messages are handled, which you could base your handling of Bobtail messages off of.