# Building Bitcoin ABC
To build the code, all dependencies must be present. The required dependencies for Bitcoin-ABC are libssl, libboost, and libevent. These should be present, but may require update. Once present, building can be done with the following lines.

`./autogen.sh`

`./configure`

`make`

`make install`

# Building BitcoinUnlimited
Navigate to the "bu-src" folder. Run the following command:

`./autogen.sh`

Create a debug directory, either via the file explorer or use the command line ("mkdir debug"). Once inside the debug directory, use the following command

`../configure --enable-debug --disable-hardening`

Once this command, it's time to make the code base. Use the make command with the -j# flag, substituting the number of cores in your machine minus one.

`make -j3 V=1`

# Creating the Configuration File
To run the bitcoin-daemon, you must have an existing configuration file. The file should be located at "~/.bitcoin/bitcoin.conf". The file is hidden, so if you do not see it, remember to use "ls -a" instead of just "ls". 
If it doesn't exist, you can just create a file called "bitcoin.conf" with the following lines:

``regtest = 1``

``server = 1``

``discover = 0``

``rpcuser = rt``

``rpcpassword = rt``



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
