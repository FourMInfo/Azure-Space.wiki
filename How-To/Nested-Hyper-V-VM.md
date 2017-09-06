# How to Set Up a Nested Hyper-V Windows Server VM on Azure
_How to set up, configure and deploy a nested Hyper-V Windows Server VM on Azure_

> _As of July, 2017 Microsoft has added the capability to use Hyper-V inside a Windows Server 2016 VM. This is called “nested" because Azure itself is based on Hyper-V so essentially you are running a VM inside another VM. This capability is only available in the version V3 Azure VMs which are also using virtual CPUs. Nested Hyper-V has several uses e.g. specialized payloads such as applications which have high security needs,  legacy 32 bit applications (Azure does not support 32-bit VMs) or creating Windows 10 VMs._

## Step-by-step guide
1. In the Azure Portal create a VM using one of the v3 virtual machines, choosing the amount of memory and initial disk size you want.  For the image, choose the _Windows Server 2016-Datacenter with Containers_. This image already has all you need for using Hyper V, including a _NAT_ virtual switch. Keep in mind that you can’t get DHCP for the nested container VMs directly from Azure. Hence using an _external_ virtual switch won’t get you connected. In the Azure blogs and documentation listed below there are instructions on how you can set up your own _NAT_ virtual switch, but I was not able to get those to work. Using the above image avoided those steps and it worked great.
2. You can use most of the default settings for the rest of the setup (although see other pages for discussion on network topology). However, be sure to set the external IP as static and give it a DNS name so it’s easy to RDP into.
3. Add an additional disk either at set up time or after. Chose a 1 TB disk to give yourself plenty of room for the VM images to grow. You can find instructions on how to initialize that disk for use by the Windows Server, [here][1]. Once the disk is initialized add a directory at the top level called _VMs_ and a sub-directory _Hard Drives_.
4. Once the machine is up and running, RDP into it and make sure all the moving parts are ok. Download _Google Chrome_ and make it your default browser. 
5. Download in _Chrome_ and _ISO_ image of the OSes you want to install in nested VMs, e.g. _Ubuntu Linux_ or _Windows 10_ 
6. Then choose from the _Start menu -\> Windows Administrative Tools -\> Hyper-V Manager_. 
8. If your server is not listed under the Hyper-V Manager choose _Connect to Server_ from the right panel, click on _Local Computer_ and then _Ok_ (this is also what you need to do if you accidentally remove your server).
9. Chose _Hyper-v Settings_ from the right panel, and for _Virtual Hard Disks_ and _Virtual Machines_ settings add the directories you created in step 3. In this way, the default disk where the VMs are created is the large one.
10. Open a PowerShell Administrator Window (right click on _Windows Powershell_ and choose _Run as Adminstrator_ then issue the following command:
	```
	Get-NetNat
	```
11.  The output you see should be something like this:
```
Name                             : H2d459337-0cfd-4960-a560-de1d0c12b7f1
ExternalIPInterfaceAddressPrefix :
InternalIPInterfaceAddressPrefix : 172.26.176.0/20
IcmpQueryTimeout                 : 30
TcpEstablishedConnectionTimeout  : 1800
TcpTransientConnectionTimeout    : 120
TcpFilteringBehavior             : AddressDependentFiltering
UdpFilteringBehavior             : AddressDependentFiltering
UdpIdleSessionTimeout            : 120
UdpInboundRefresh                : False
Store                            : Local
Active                           : True
```
12. You will be needing both the _Name_ and  _InternalIPInterfaceAddressPrefix_ for setting up the nested VM networks.
13. Once all this is done, you are now ready to set up a nested VM. Under _Actions_ chose _New -\> Virtual Machine_ and hit _Next_ to skip to first question. Specify a name you like–-the default location should be already set. 
14. Hit _Next_  and choose _Generation 1_ for 32 bit VMs, _Generation 2_ for all other VMs. 
15. Hit _Next_  and  choose the amount of memory the VM will require. Check _Use Dynamic Memory_ and hit _Next_. 
16. For _Connection_ choose _nat_ which should be in the dropdown (see discussion in step 1 above). 
17. Hit _Next_  and  choose a size for the VM hard disk (the location should be the directory you set as default above.
18. Hit _Next_  and choose _Install an operating system from a bootable CD/DVD-ROM_ (nostalgia) and choose the .iso image you downloaded earlier.
19. Hit _Next_  and  view the _Summary_. If all is well hit _Finish_ .
20. Click on the VM you created and hit _Turn On_ from the options now available for the new VM you just created. This will boot the machine and start installing from the ISO.
21. From the VM options choose _Connect_. This will open a window with a view into the VM as its starting up. This same option can be used to connect to the VM at any time in the future.
22. Answer all the usual installation questions in the way that meets your use case. The one thing that you will need to do is set up the network manually, since as noted above DNS is not an option.
23. For Linux, in the installation it gives you an option to enter a manual IP address. Choose something in the range of the _ InternalIPInterfaceAddressPrefix_ e.g. _172.26.176.10_. For _DNS_ you should use the OpenDNS IPs: _208.67.222.222 and 208.67.220.220_
24. For Windows, once the machine is set up, go to _Settings_ and choose _Network and Internet -\> Network Connections_. Then right-click on the _Ethernet_ connection. Choose _Properties_ and click on _Internet Protocol Version 4_. Then click on _Properties_
25. Choose _Use the Following IP Address_ and fill in the table something like below, depending on the _ InternalIPInterfaceAddressPrefix_. You can calculate valid entries for the IP and Subnet Mask by entering the value of the prefix into [this CIDR calculator][2]:

	Key | Value
	---|---
	IP Address: | 172.26.176.20
	Subnet Mask: | 255.255.240.0
	Default Gateway | 172.26.176.1

26.  For the two DNS addresses use the OpenDNS IPs: _208.67.222.222 and 208.67.220.220_
27. Once you hit _OK_ and save your entries, open a browser to check that you have access to the Internet.
28. If everything is working download _Google Chrome_ as your default browser.
29. In the containing Windows Server you need to set up the NAT for whatever outward facing IPs you need. You also need to add those IPs in the Azure portal as _incoming allowed_ in the _security group_ of the VM’s _network interface_ and _subnet_ . To set up the _nat_ you need to enter commands in the Powershell administrator terminal. Some examples are listed below. Note that the _name_ used is from step 11-12 above, and the IP is the one assigned to the nested containers:
	```
	PS C:\Users\you> Add-NetNatStaticMapping -NatName "H2d459337-0cfd-4960-a560-de1d0c12b7f1" -Protocol TCP -ExternalIPAddress 0.0.0.0 -InternalIPAddress 172.26.176.10 -InternalPort 22 -ExternalPort 8022
	PS C:\Users\you> Add-NetNatStaticMapping -NatName "H2d459337-0cfd-4960-a560-de1d0c12b7f1" -Protocol TCP -ExternalIPAddress 0.0.0.0 -InternalIPAddress 172.26.176.20 -InternalPort 3389 -ExternalPort 3390
	```
30. Notice for the Windows 10 machine we use the _Nat_ to do a port forwarding from port 3390 to 3389 because 3389 is already used for RDP to the Windows Server itself. Before you can RDP though, you still have one more thing to do in the connected window. Go to _Settings_ and search for _Remote Access_. Enable it and uncheck RD-NLA if you want to use remote desktop for Mac or iOS.
31. There is also a port forwarding for _SSH_. Unlike for _RDP_ that’s optional in this case.
32. From this point onwards you can configure your nested VMs in anyway that suites you. You don’t actually have to use the _Hyper-V Manager_ for nearly anything else you want to do. You might have to do other types of _nat_ port forwarding as in step 30, but that’s all done in _Powershell_.

## Related Links

Link | Description
---|---
[Nested Hyper-V Blog][3] | Microsoft Blog on Nested Virtualization in Azure
[Hyper-V Doco][4] | Documentation for Hyper-V on Windows Server 2016
[Nested Hyper-V Doco ][5]| Doco for Run Hyper-V in a Virtual Machine with Nested Virtualization
[Hyper-V NAT Setup][6] | Blog on Set Up A Hyper-V Virtual Switch Using A Nat Network
[Hyper V Import-Export][7] | Blog on The versatility of Hyper-V Export / Import 
[Managed Disks on Windows VM ][8]| Doco on How to attach a managed data disk to a Windows VM in the Azure portal
[IP Address Calculator][9] | IP Address CIDR Calculator
[Ubuntu on Hyper-V][10] | How to run Linux on Hyper-V with Ubuntu Linux





[1]:	https://docs.microsoft.com/en-us/azure/virtual-machines/windows/attach-managed-disk-portal
[2]:	http://www.ipaddressguide.com/cidr
[3]:	https://azure.microsoft.com/en-us/blog/nested-virtualization-in-azure/
[4]:	https://docs.microsoft.com/en-us/windows-server/virtualization/hyper-v/hyper-v-on-windows-server
[5]:	https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/user-guide/nested-virtualization
[6]:	https://www.thomasmaurer.ch/2016/05/set-up-a-hyper-v-virtual-switch-using-a-nat-network/
[7]:	http://itproctology.blogspot.co.il/2008/05/versatility-of-hyper-v-export-import.html
[8]:	https://docs.microsoft.com/en-us/azure/virtual-machines/windows/attach-managed-disk-portal
[9]:	http://www.ipaddressguide.com/cidr
[10]:	https://www.altaro.com/hyper-v/ubuntu-linux-server-hyper-v-guest/