# Blocks

*Note: This wiki refers to the Bitcoin Unlimited code base. This info could still be helpful for working on other versions of Bitcoin, but code may be in different areas.*

## Overview
Implementing Bobtail requires an additional SegWit-style structure. Essentially, the block header and structure will remain the same, but it will be broadcast through the network with an extra extended block that contains the addresses of all the supports who were among the k values that helped the block to be published. This is also discussed in the "Messaging" section. 

## Relevant Code
Developing this additional structure will require similar changes as were made in SegWit. For reference, examine the SegWit pull request:
https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki#Commitment_structure

These changes can potentially be made in src/primitives, which contains other relevant classes like `block.h` and `block.cpp`.