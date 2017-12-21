# Intro
Bitcoin is most easily used on a Linux system. We have included two Ubuntu Virtual Machines, one containing Bitcoin Core, and the other containing Bitcoin ABC and BitcoinUnlimited. This section will take you through using the VMs, finding the source code, and successfully building the source code.

# Using VirtualBox
VirtualBox allows you to run virtual machines on your computer. A download can be found here:
https://www.virtualbox.org/wiki/Downloads
Once you have the appropriate distribution for your operating system, install and run it.

A .vmdk hard disk file associated with a VM equipped with Bitcoin ABC and Bitcoin Unlimited can be found here:
https://umass.box.com/s/kh93c6o3m5hv7ioz928qsffo3ljsay2m

To use our VM, open VirtualBox and click "New". You will be prompted for a Name, Type, and Version for this VM. Give it some meaningful name and choose Linux and Ubuntu (64 bit).

![](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/vm_setup1.PNG)

Next, you will choose the amount of memory for this VM. You'll likely want more than the default 512 MB if you're going to be building the bitcoin code. We used 4096 MB and VirtualBox also allows you to update this size later.

![](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/vm_setup2.PNG)

Then select "Use an existing virtual hard drive file" and click the folder icon to find the downloaded Ubuntu-Unlimited-ABC-disk002.vmdk file. Select this file and click Create.

![](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/vm_setup3.PNG)

After selecting the hard disk, we'd also recommend going into Setting > System > Processor and increasing the number of CPUs. This will help with building the code.

![](https://github.com/jpikovsky/bitcoin-guide/blob/master/images/vm_setup3.PNG)

Now you should be all set to begin using this VM. You can select it from the VM Manager, and hit the green "Start" arrow at the top menu. The login credentials are:
username: jimbob
password: toor

# Navigating the VM
Accessing the relevant code can be done via the file explorer interface or command line. To use the file explorer, simply click on the filing cabinet icon at the top of the sidebar. In the "Home" folder, there should be several directories, including "bitcoin-abc", which is the repository for Bitcoin cash. To access the BitcoinUnlimited code, go to "src" in the "Home" folder, and then go into "bu-src". Inside is the development repository for BitcoinUnlimited.

Using the terminal, type "ls" to view the contents of the "Home" directory. From there, you can use "cd *dir name*" to navigate to the Bitcoin Cash and BitcoinUnlimited directories. 

