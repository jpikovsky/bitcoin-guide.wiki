# High-level Overview

Let k = # of samples averaged with Bobtail

Let t = target difficulty

Bobtail involves all miners working together to find these k-lowest samples. When a miner finds a block header that hashes to less that k\*t, the miner broadcasts that header to the p2p network. Note: any samples greater than k\*t do not need to be broadcast because that sample can't be included with k-1 other samples that average to less than t.

Miners keep track of the samples they have heard of and check to see if the average of the k-lowest samples is less than t. When the average is less than t, the miner that found the lowest-order sample makes a block and publishes it. The miner must include some extra bobtail with this block, so that it can be properly validated by other nodes when they receive the block.

# Underlying Math

Bobtail takes advantage of the fact the increasing sample size decreases variance. Brian Levine and George Bissias did a lot of math proving the effect Bobtail would have on inter-block time variance. They also further verified their new protocol with simulations. For more info on the underlying math, check out their paper at:
(https://arxiv.org/abs/1709.08750)