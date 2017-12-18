# Payouts

*Note: This wiki refers to the Bitcoin Unlimited code base. This info could still be helpful for working on other versions of Bitcoin, but code may be in different areas.*

## Overview

## Relevant Code

To implement Bobtail, the coinbase code should be slightly altered to give the lowest order statistic a different payout than the winning miner would ordinarily get.

The first part of code that would need to get changed is at line 161 of src/miner.cpp. This part of the code is responsible for creating the coinbase payout. Essentially, this is the miner claiming the reward.

![](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/miner%20payout%20code.JPG)

The other part of the code is found in src/validation.cpp. This part of the code validates the transaction where the miner sends themselves the payout.

![](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/validation%20payout.JPG)