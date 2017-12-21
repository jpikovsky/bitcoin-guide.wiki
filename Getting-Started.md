# Intro
Bitcoin is most easily used on a Linux system. We have included two Ubuntu Virtual Machines, one containing Bitcoin Core, and the other containing Bitcoin ABC and BitcoinUnlimited. This section will take you through using the VMs, finding the source code, and successfully building the source code.

# Using VirtualBox
VirtualBox allows you to run virtual machines on your computer. A download can be found here:
https://www.virtualbox.org/wiki/Downloads

A .vmdk hard disk file associated with a VM equipped with Bitcoin ABC and Bitcoin Unlimited can be found here:
https://umass.box.com/s/kh93c6o3m5hv7ioz928qsffo3ljsay2m

Once you have the appropriate distribution for your operating system, install and run it. To use our VM, select File > "New Appliance". Choose Linux and Ubuntu 64-bit. Then select the downloaded Ubuntu-Unlimited-ABC-disk002.vmdk file as this VM's hard disk. Now you can select it from the VM Manager, and hit the green "Start" arrow at the top menu. 

# Navigating the VM
Accessing the relevant code can be done via the file explorer interface or command line. To use the file explorer, simply click on the filing cabinet icon at the top of the sidebar. In the "Home" folder, there should be several directories, including "bitcoin-abc", which is the repository for Bitcoin cash. To access the BitcoinUnlimited code, go to "src" in the "Home" folder, and then go into "bu-src". Inside is the development repository for BitcoinUnlimited.

Using the terminal, type "ls" to view the contents of the "Home" directory. From there, you can use "cd *dir name*" to navigate to the Bitcoin Cash and BitcoinUnlimited directories. 

