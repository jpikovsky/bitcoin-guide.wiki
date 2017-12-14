
# Testing The Code
All distributions of the Bitcoin codebase come with a folder of unit tests found in the "Test" subdirectory of the root directory. To run these unit tests, simply use the command

`make check`

In addition, Bitcoin comes with two testing networks: Testnet and Regtest. Testnet is a live network where real miners compute blocks to test possible additions to the codebase. Regtest is a simple RPC server that runs on your own machine and simulates the conditions of a network. In the Regtest network, the difficulty is essentially nonexistent so blocks are automatically generated. To set up a Regtest network, open a terminal and run the following command:

`bitcoind regtest -printtoconsole`


This will open the server-side terminal. Now in another terminal, you can run the command

`bitcoin-cli -regtest generate 101`

To generate 101 blocks (coinbase does not get collected after 100 blocks).


# Using bitcoin-cli
To get basic information, you can use these commands:

`getinfo`

`getpeerinfo`

`getmempoolinfo`

`listbanned`

`help [command]`

Basic functions:

`addnode (ip:port) onetry`

`pushtx (ip)`

`clearbanned`

`setban (ip) "add|remove" (time)`

`generate N `
