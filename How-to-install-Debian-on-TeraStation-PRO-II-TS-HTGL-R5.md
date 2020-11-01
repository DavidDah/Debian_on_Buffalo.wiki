Currently there is several way's to install Debian on Terastation Pro II with stock firmware.
In this case we will focus on clean install which means taking out HDD drives from Terastation and connecting
them to external PC which has 4 SATA connectors. 
Reason for this is because we want to change partition layout since original partition layout have too small partition to install Debian.
Original partition layout have /boot partition of 300MB, / partition of 500 MB and swap partitions of 128 MB, rest of free space is used
for data storage under.

In this case we will use Ubuntu 20.04.1 LTS from USB stick in live mode
First you need to connect HDD's to Your PC and verify that all HDD's are recognized by the system.
run command sudo su and then
`root@ubuntu:~# lsblk|grep sd
sda      8:0    0 465.8G  0 disk 
├─sda1   8:1    0 290.2M  0 part 
├─sda2   8:2    0   1.9G  0 part [SWAP]
├─sda3   8:3    0   9.3G  0 part 
└─sda4   8:4    0 454.3G  0 part 
sdb      8:16   0 465.8G  0 disk 
├─sdb1   8:17   0 290.2M  0 part 
├─sdb2   8:18   0     2G  0 part [SWAP]
├─sdb3   8:19   0    10G  0 part 
└─sdb4   8:20   0 453.5G  0 part 
sdc      8:32   0 465.8G  0 disk 
├─sdc1   8:33   0 290.2M  0 part 
├─sdc2   8:34   0     2G  0 part [SWAP]
├─sdc3   8:35   0    10G  0 part 
└─sdc4   8:36   0 453.5G  0 part 
sdd      8:48   0 465.8G  0 disk 
├─sdd1   8:49   0 290.2M  0 part 
├─sdd2   8:50   0     2G  0 part [SWAP]
├─sdd3   8:51   0    10G  0 part 
└─sdd4   8:52   0 453.5G  0 part `

