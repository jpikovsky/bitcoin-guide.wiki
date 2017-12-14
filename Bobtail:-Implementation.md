# Messaging

A new message type needs to be added and handled by processMessage() in src/main.cpp (https://github.com/BitcoinUnlimited/BitcoinUnlimited/blob/release/src/main.cpp).

# Blocks

One potential way of appending this Bobtail information is to do it similar to SegWit. See the SegWit pull request for reference (https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki)

# Validation

Block validation is in src/validation.cpp (https://github.com/bitcoin/bitcoin/blob/master/src/validation.cpp)