Step 1:
Login to vCenter Server 6 (steps to install vCenter Server)
To open VMs and templates either click on Home and then click on VMs and templates or click on Inventory and then click on VMs and templates or press Ctrl+Shift+V to open VMs and templates.

Step 2:
Right click the template and select the option “Deploy Virtual Machine from this template”.

After creating, go to console 

after deployed VM :- 

we need to delete rules under /etc/udev/rules.d/

(like 70-persistent-net.rules)

for giving Hostname:- open the file network

/etc/sysconfig/network 

place the ipnumber under /etc/sysconfig/network-scripts/ifcfg-eth0
 which is chosen by you 

/etc/sysconfig/network-scripts/ifcfg-eth0


and reboot the VM


