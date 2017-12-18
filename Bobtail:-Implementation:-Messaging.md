# Messaging

*Note: This wiki refers to the Bitcoin Unlimited code base. This info could still be helpful for working on other versions of Bitcoin, but code may be in different areas.*

## Overview

Currently, there is no need for miners to send out block headers other than as part of publishing a valid block. With bobtail, miners need to start sending block headers to the network when they hash to less than k\*t. To determine what this new message needs to contain, we first need to look at the bitcoin block header in [[src/primitive/block.h|https://github.com/BitcoinUnlimited/BitcoinUnlimited/blob/release/src/primitives/block.h]]. Graphically, a header looks like:
| Header |
| --- |
| nVersion |
| hashPrevBlock |
| hashMerkleRoot |
| nTime |
| nBits |
| nNonce |

## Relevant Code
The code needs to be updated to support sending and handling this new type of message. A new message type needs to be added and handled by processMessage() in [[src/main.cpp|https://github.com/BitcoinUnlimited/BitcoinUnlimited/blob/release/src/main.cpp]].

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |