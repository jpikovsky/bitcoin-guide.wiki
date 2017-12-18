# Messaging

A new message type needs to be added and handled by processMessage() in src/main.cpp (https://github.com/BitcoinUnlimited/BitcoinUnlimited/blob/release/src/main.cpp).

# Blocks

One potential way of appending this Bobtail information is to do it similar to SegWit. See the SegWit pull request for reference (https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki)

# Validation

Block validation is in src/validation.cpp (https://github.com/bitcoin/bitcoin/blob/master/src/validation.cpp)
The most relevant function to examine is probably `CheckBlock`.

# Coinbase Payouts

To implement Bobtail, the coinbase code should be slightly altered to give the lowest order statistic a different payout than the winning miner would ordinarily get. 

The first part of code that would need to get changed is at line 161 of miner.cpp:
https://github.com/bitcoin/bitcoin/blob/1afc22a7667a7a5c66b4b5d7f50832356dd5ec12/src/miner.cpp#L161
This part of the code is responsible for creating the coinbase payout. Essentially, this is the miner claiming the reward.

The other part of the code is found in validation.cpp:
https://github.com/bitcoin/bitcoin/blob/470c730e3fa9d1120dda1de2d433304023c8aa78/src/validation.cpp#L1819
This part of the code validates the transaction where the miner sends themselves the payout. 