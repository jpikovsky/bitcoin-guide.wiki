# What is Bobtail?

Bobtail is an alternative process for proof-of-work based block discovery proposed in "Bobtail: A Proof-of-Work Target that Minimizes Blockchain Mining Variance" by George Bissias and Brian Levine. The paper describes a modification to the mining process that results in significantly decreased variance in block publication times. In the current setup, miners must provide a hash of a possible block header that must be below a target value to result in a published block. Bobtail generalizes the process by using the k smallest header hashes provided by miners in the network, as opposed to just one value. If this algorithm is introduced into the Bitcoin mining process, inter-block variance would become inversely proportional to k and the average inter-block time would still be 10 minutes. For example, approximately 80% of the blocks would be found within 7-12 minutes using k=40.

# High-level Overview

Let k = # of samples averaged with Bobtail

Let t = target difficulty

Bobtail involves all miners working together to find these k-lowest samples. When a miner finds a block header that hashes to less that k*t, the miner broadcasts that header to the p2p network. Note: any samples greater than k*t do not need to be broadcast because that sample can't be included with k-1 other samples that average to less than t.

Miners keep track of the samples they have heard of and check to see if the average of the k-lowest samples is less than t. When the average is less than t, the miner that found the lowest-order sample makes a block and publishes it. The miner must include some extra bobtail with this block, so that it can be properly validated by other nodes when they receive the block.

# Mining

Bobtail should not have much of an effect on mining. ASICs will still be solving the same Proof-of-Work puzzle. The only difference is what samples found by the miner are broadcast to the network. ASICs currently report some block headers greater than the target to their mining pools (to show their mining power), so they should be capable of reporting all samples less than k*t.

# Messaging Overhead

Currently, there is no need for miners to send out block headers other than as part of publishing a valid block. With bobtail, miners need to start sending block headers to the network when they hash to less than k*t. The code needs to be updated to support sending and handling this new type of message.

# Blocks

The published block header can be left as is. However, bobtail information (such as the other k-1 block headers) needs to be appended to the block. This can potentially be done in similar style to SegWit.

# Validation

Block validation also needs to be updated. When a node hears about a new block, it needs to also get the accompanying Bobtail information. Instead of just checking that the block header hashes to less than the target, validation now requires hashing all k headers and checking that the average is less than t.