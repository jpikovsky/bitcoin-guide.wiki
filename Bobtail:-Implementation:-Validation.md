# Validation

*Note: This wiki refers to the Bitcoin Unlimited code base. This info could still be helpful for working on other versions of Bitcoin, but code may be in different areas.*

## Overview

Block validation also needs to be updated. When a node hears about a new block, it needs to also get the accompanying Bobtail information. Instead of just checking that the block header hashes to less than the target, validation now requires hashing all k headers and checking that the average is less than t.

## Relevant Code
Block validation is in [[src/validation.cpp|https://github.com/bitcoin/bitcoin/blob/master/src/validation.cpp]].
The most relevant function to examine is probably `CheckBlock`.

![checkBlock() method](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/check_block.PNG)