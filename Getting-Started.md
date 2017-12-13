# Intro
Bitcoin is most easily used on a Linux system. We have included two Ubuntu Virtual Machines, one containing Bitcoin Core, and the other containing Bitcoin ABC and BitcoinUnlimited. This section will take you through using the VMs, finding the source code, and successfully building the source code.

# Using VirtualBox
VirtualBox allows you to run virtual machines on your computer. A download can be found here:
https://www.virtualbox.org/wiki/Downloads
Once you have the appropriate distribution for your operating system, install and run it. To import our VMs, select File > "Import Appliance". A menu will open, prompting the user to find a Open Virtualization Format (OVF) file to import. Find "UbuntForTim.ova" and hit Next through the menus. The .vmdk hard disk file associated with the .ova will automatically import. Once it has finished importing (this may take some time), you can select it from the VM Manager, and hit the green "Start" arrow at the top menu. 

# Navigating the VM
Accessing the relevant code can be done via the file explorer interface or command line. To use the file explorer, simply click on the filing cabinet icon at the top of the sidebar. In the "Home" folder, there should be several directories, including "bitcoin-abc", which is the repository for Bitcoin cash. To access the BitcoinUnlimited code, go to "src" in the "Home" folder, and then go into "bu-src". Inside is the development repository for BitcoinUnlimited.

Using the terminal, type "ls" to view the contents of the "Home" directory. From there, you can use "cd *dir name*" to navigate to the Bitcoin Cash and BitcoinUnlimited directories. 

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




