# Payouts

*Note: This wiki refers to the Bitcoin Unlimited code base. This info could still be helpful for working on other versions of Bitcoin, but code may be in different areas.*

## Overview

To implement Bobtail, the coinbase code should be slightly altered to give the lowest order statistic a different payout than the winning miner would ordinarily get. Each block would now also have to pay out coinbase corresponding to the previous block. When each miner individually makes a block and starts hashing the header, they don't know who the k-1 other supports might be. Blocks can't pay out coinbase to the supports for that block because the Merkle root has to be calculated before knowing the supports. Therefore, part of the validation for the next block must now include checking that the block correctly pays out coinbase to the supports of the previous block.

## Relevant Code

The first part of code that would need to get changed is at line 161 of src/miner.cpp. This part of the code is responsible for creating the coinbase payout. Essentially, this is the miner claiming the reward. As you can see, this piece of code creates a CMutableTransaction for the coinbase, then does the necessary resizing and signing.

![](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/miner%20payout%20code.JPG)


The other part of the code is found in src/validation.cpp. This part of the code validates the transaction where the miner sends themselves the payout. This section of the code essentially finds what the block reward should be in the first line. Then it takes the first transaction in block.vtx[], which is the coinbase transaction, and then compares that to the expected block reward value. If it's greater, then it throws an error because the payout is too high.

![](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/validation%20payout.JPG)