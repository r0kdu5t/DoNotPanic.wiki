#### Stuff that's useful to know about Proxmox VE

[From this forum post](https://forum.proxmox.com/threads/how-can-i-move-proxmox-virtual-machines-from-a-server-to-another-without-cluster.2106)

Connect the USB drive to the Source Proxmox server.

Go to source proxmox console
Determine which drive is the USB drive (in my case it was /dev/sdc):
```
fdisk -l 
```
prepare disk for mounting:
```
cfdisk /dev/sdc
```
create primary partition and write and quit
Format new partition:
```
mkfs.ext4 /dev/sdc1
```
Manually mount disk (in my case I called it backuplocal1TB):
```
mkdir -p /mnt/backuplocal1TB
mount -t ext4 /dev/sdc1 /mnt/backuplocal1TB
```
Go to source proxmox web interface to setup local proxmox backup directory:
```
Select Datacenter folder
Select Storage tab
Click Add | Directory
ID: backup1TB
Directory: /mnt/backuplocal1TB
Content: Backups
OK
```
Backup vms to USB drive:
```
Select vm
Goto Backup tab
Ensure the USB Storage location is selected
Click the Backup now button
```
Do this for every vm you want to migrate

Remove USB directory from source:
```
Datacentre
Storage
Select backuplocal1TB and click the remove button
```
Restore backups to Destination Proxmox server:
Connect USB backup drive to destination proxmox server

Go to destination proxmox console
Determine which drive is the USB drive (in my case it was /dev/sdc):
```
fdisk -l 
```
Manually mount disk (in my case I again called it backuplocal1TB):
```
mkdir -p /mnt/backuplocal1TB
mount -t ext4 /dev/sdc1 /mnt/backuplocal1TB
```
Go to destination proxmox web interface to setup local proxmox backup directory:
```
Select Datacenter folder
Select Storage tab
Click Add | Directory
ID: backup1TB
Directory: /mnt/backuplocal1TB
Content: Backups
OK
```
Expand destination proxmox server folder and select backuplocal1TB
```
Select Content tab
Select backup and click the Restore button
Confirm Storage location and VM ID and click Restore again.
```
Do this for each vm
All VM config settings are preserved.