# Intro

Bobtail could potentially be implemented as a hard fork or as a soft fork.

Hard Fork: A permanent divergence in the block chain, commonly occurs when non-upgraded nodes can’t validate blocks created by upgraded nodes that follow newer consensus rules.

Soft Fork: A softfork is a change to the bitcoin protocol wherein only previously valid blocks/transactions are made invalid. Since old nodes will recognise the new blocks as valid, a softfork is backward-compatible.

For more information, check out https://bitcoin.org/en/developer-guide#consensus-rule-changes and https://en.bitcoin.it/wiki/Softfork

Many of the Bobtail implementation details would be similar for either a hard or a soft fork, but for the sake of consistency this guide will talk about changes in terms of a soft fork.

Here's a summary of how to implement Bobtail as soft fork by Brian Levine: https://github.com/jpikovsky/bitcoin-guide/blob/master/bobtail-softfork.pdf

# Mining

Bobtail should not have much of an effect on mining. ASICs will still be solving the same Proof-of-Work puzzle. The only difference is what samples found by the miner are broadcast to the network. ASICs currently report some block headers greater than the target to their mining pools (to show their mining power), so they should be capable of reporting all samples less than k\*t.

# Messaging

Currently, there is no need for miners to send out block headers other than as part of publishing a valid block. With bobtail, miners need to start sending block headers to the network when they hash to less than k\*t. The code needs to be updated to support sending and handling this new type of message. A new message type needs to be added and handled by processMessage() in [[src/main.cpp|https://github.com/BitcoinUnlimited/BitcoinUnlimited/blob/release/src/main.cpp]].

# Blocks

The published block header can be left as is. However, bobtail information (such as the other k-1 block headers) needs to be appended to the block. This can potentially be done in similar style to SegWit. See the [[SegWit pull request|https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki]] for reference.

# Coinbase Payouts

To implement Bobtail, the coinbase code should be slightly altered to give the lowest order statistic a different payout than the winning miner would ordinarily get. 

The first part of code that would need to get changed is at line 161 of [[src/miner.cpp|https://github.com/bitcoin/bitcoin/blob/1afc22a7667a7a5c66b4b5d7f50832356dd5ec12/src/miner.cpp#L161]]. This part of the code is responsible for creating the coinbase payout. Essentially, this is the miner claiming the reward.

The other part of the code is found in [[src/validation.cpp|https://github.com/bitcoin/bitcoin/blob/470c730e3fa9d1120dda1de2d433304023c8aa78/src/validation.cpp#L1819]]. This part of the code validates the transaction where the miner sends themselves the payout.


# Validation

Block validation also needs to be updated. When a node hears about a new block, it needs to also look at the accompanying Bobtail information. Instead of just checking that the block header hashes to less than the target, validation now requires hashing all k headers and checking that the average is less than t. Block validation is in [[src/validation.cpp|https://github.com/bitcoin/bitcoin/blob/master/src/validation.cpp]].
The most relevant function to examine is probably `CheckBlock`.