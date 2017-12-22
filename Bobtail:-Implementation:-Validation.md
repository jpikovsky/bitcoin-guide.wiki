# Validation

*Note: This wiki refers to the Bitcoin Unlimited code base. This info could still be helpful for working on other versions of Bitcoin, but code may be in different areas.*

## Overview

In short, here are the rules for what makes a "valid" block with Bobtail:
1. All the existing rules for valid blocks hold true. 
2. The mean of the k proofs are below the difficulty.
3. Each proof is valid according to the rules above.
4. Let B_0 be the prior block of B_1, and assume B_0 is valid. For B_1 to be considered valid, it's coinbase must disburses appropriate funds to  the miners that authored the proofs of B_0.  
5. The block includes a null data transaction that states, for each proof used by B_0 (other than the first order statistic), its nonce, Merkle root, time,  its support, and all Merkle proofs. 

When a node hears about a new block, it needs to also get the accompanying Bobtail information. Instead of just checking that the block header hashes to less than the target, validation now requires hashing all k headers and checking that the average is less than t.

Additionally, the coinbase paid out by the block needs to be validated. With a soft fork, this coinbase transaction should include coinbase going to the winner of that block and all the supports from the previous block. The code currently does a quick check of the coinbase transaction, so this will just require adding some logic to that. Rather than just verifying the amount is correct (i.e. not too much), the bobtail info from the last block also needs to be included in this validation. The latest thought is that a hard fork would also involve this same validation set up. The reason is that there isn't a good way to pay out the supports in the actual block they support because the Merkle root of the winner is determined prior to knowing who the supports are. Therefore, it seems necessary to pay the supports in the next block and to include this in block validation.

## Relevant Code
Block validation is in [[src/validation.cpp|https://github.com/bitcoin/bitcoin/blob/master/src/validation.cpp]].
The most relevant function to examine is probably `CheckBlock`.

![checkBlock() method](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/check_block.PNG)