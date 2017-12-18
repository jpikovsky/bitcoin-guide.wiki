# Building Bitcoin ABC
To build the code, all dependencies must be present. The required dependencies for Bitcoin-ABC are libssl, libboost, and libevent. These should be present, but may require update. Once present, building can be done with the following lines.

`./autogen.sh`

`./configure`

`make`

`make install`

# Building BitcoinUnlimited
Navigate to the "bu-src" folder. Run the following command:

`./autogen.sh`

Expected Output:

![Autogen Output](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/autogen_output.JPG)

Create a debug directory, either via the file explorer or use the command line ("mkdir debug"). Once inside the debug directory, use the following command

`../configure --enable-debug --disable-hardening`

Once this command, it's time to make the code base. Return to the outer directory using `cd ..`. Then, use the make command with the -j# flag, substituting the number of cores in your machine minus one.

`make -j3 V=1`

Expected Output:
![](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/make%20output%20bu.JPG)

# Creating the Configuration File
To run the bitcoin-daemon, you must have an existing configuration file. The file should be located at "~/.bitcoin/bitcoin.conf". The file is hidden, so if you do not see it, remember to use "ls -a" instead of just "ls". 
If it doesn't exist, you can just create a file called "bitcoin.conf" with the following lines:

``regtest = 1``

``server = 1``

``discover = 0``

``rpcuser = rt``

``rpcpassword = rt``

Bitcoin Conf File and Terminal Location:
![](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/bitcoin%20conf.JPG)
