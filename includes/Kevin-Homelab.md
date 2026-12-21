# Building, then updating a Homelab
Updated 16-Dec-2026

In a homelab you can have a starter place where you can learn some things, and re-purpose it later when your needs change.

## Hardware

A PC with enough storage for everything you want, VMs, data, containers.  These days the prices are up, storage and RAM especially, are expensive. Data storage is the only place where that's needed. 



Any cost info I added here would be out of date by the time I hit save, so I've just given approximates, and what I paid when I bought mine.

1.  The least expensive now is over $300 was $139 a year and a half ago
I would expect to run one VM, and a couple of containers at once. 
    - N150 CPU
    - 16GB RAM  
    - 256GB onboard storage 
1.  Mid-range is now over $500, was $327 a year and a half ago
You can easily run multiple VMs and several containers at once.
    - Ryzen 7 CPU
    - 32GB RAM
    - 1TB onboard storage
    - Room for another SSD to add more storage

If you want resilience built in to your configuration, so if one of your home servers fails the work continues automatically on the other server. I would use 2 of the same size computers and add independent storage, a NAS that you can get for about $200 on sale (without disks to put in it)  Check the specs to be sure that it supports NFS, iSCSI may be even better.  This lets you have your workloads move between your two servers.

- Network Attached Storage (NAS)
  - 2 drive bays
  - Support RAID to make the disks a redundant pair
  - 2 drives, of the same size, ideally same vendor and model



## Software

### Platform (operating system and management tools)
While there are several options, [Proxmox Virtual Environment](https://www.proxmox.com/en/products/proxmox-virtual-environment/overview), is a great place to start, and perhaps stay with for the long term. It is a free hypervisor and containers platform. There is good documentation for the installation.  You don't need to be all that technical, but instalaltion of an operating system with built in tools is what you are doing, so have some idea of how you expect to use this when you start, it will help when you have decisions to make.

There is a rich community, someone started creating [Helper Scripts](https://community-scripts.org/) These will make it really easy to install many different VMs or containers.

### Workloads

The real quesiton you should have thought about a bit is, what you want to do.  Not how, but what problem you want to solve, or what new things do you want to learn.

There are so many things you can do.  Proxmox offers a few fundamental options.

- Virtual Machines - a full operating system, that is persistent and you can install any software in that works on the operating system you start with.  Linux is the most common, mostly because you don't need a license for the OS, or almost any software you want to run on it.
- Containers - share the core of the operating system, but let you install things in a "fenced off" section of your computer, and remove them without leaving remnants behind.

There are so many options.

- Full development environment in a Virtual Machine

Ubuntu or Debian are great options, that you can get from the Helper Scripts above, but you can build your own VM using an ISO that you donwnload if you want that, or just want the experience installing an operating system a few times without quite as much work to start over.


  - Containers that you might find interesting
    - [Jellyfin](https://community-scripts.github.io/ProxmoxVE/scripts?id=jellyfin) a media server, remove access is not so simple, see notes below about tailscale
    - [Piehole](https://community-scripts.github.io/ProxmoxVE/scripts?id=pihole) a network level (whole home) ad blocker
    - [MySQL](https://community-scripts.github.io/ProxmoxVE/scripts?id=mysql) A very full featured database
    - [Grafana](https://community-scripts.github.io/ProxmoxVE/scripts?id=grafana) Data visualization
    - [Ubuntu Server 24.10](https://community-scripts.github.io/ProxmoxVE/scripts?id=ubuntu2410-vm) Yes, a "full OS" as a container




## My setup

I have Home Assistant in a VM, and containers running  Jellyfin, Audiobookshelf, pihole and others, to use as shared storage between containers/VMs on the machine, but also other comptuers in the house. The utilization is nice and low.  T
Proxmox does make it easier to set all this up, except for adding that disk and the USB pass through for the Zigbee dongle. 

### Home Assistant

  Home Assistant is a great way to bring all of the various smart lights etc. into one interface.  Beacause it's so good you can spend a ***lot*** of time adding buttons to dashboards, creating new automaitons etc.


To use a USB device inside of one of the Virtual Machines or containers, you need to make the VM or container think that it's local to it.  For my Home Assitant instance, I have a Zigbee dongle. Zigbee is a wireless protocol, much like WiFi, but it's local to my house only, cannot be sent over the internet. That means that interactions between zigbee devices are fast and nobody gets any data out of it about me.

####  USB Passthrough of Zigbee dongle
To add a USB Device, first select USB Device from the Add menu. 

![alt text](images/image-3.png)

The select the device in question.  You may have to use this add menu with the device unplugged, then plugged in to make sure you have the right device. 


![alt text](images/image-2.png)


The end result looks like this, with multiple USB devices passed through.
![alt text](images/image-6.png)


You can add storage in a very similar way 


***Adding USB storage***  

[This video is not bad](https://www.youtube.com/watch?v=tKD-dgSKBxU)

[This video is pretty helpful](https://www.youtube.com/watch?v=tKD-dgSKBxU) 

It's similar to the USB passthrough for the Zigbee stick above.

When you have passed the USB disk through, you can mount it, using the UUID, then you can NFS export directories on the disk.




### ZFS volumes


You can both pass a ZFS volume through to a guest (VM or container), known as Bind Mounts and make it a network share concurrently. 

By passing the bind mount through to both Jellyfin and Metube you can have the output from Metube automatically put in a directory that is in the Jellyfin library for Videos. 

  In the Metube LXC you go to /opt/metube and edit .env, changing both download and temp variables to be in the directory of my choice. I have a directory called "new", so I can later go in and move files to one of the subdirectories I have for different bands. 

  Here's what mine looks like now.

  ```root@metube:/opt/metube# cat .env
# Storage & Directories
#DOWNLOAD_DIR=/opt/metube_downloads
DOWNLOAD_DIR=/data/plex/MusicVideos/new
AUDIO_DOWNLOAD_DIR=/opt/metube_downloads/music
STATE_DIR=/opt/metube_downloads/.metube
# TEMP_DIR=/opt/metube_downloads
TEMP_DIR=/data/plex/MusicVideos/new
``` 






## Here's a look at the utilization as of now.
You can see a bit of a resource utilization just before the screenshot.  I booted the VM with the full PopOS installation, desktop and all.


![Summary of host](images/Proxmox-summary-view.png)

## Types of devices, Zigbee

Zigbee

The company that makes Home Assistant creates a few add-on devices,[ this Zigbee dongle ](https://www.home-assistant.io/connectzbt1/) works well.



This [Zigbee button](https://www.amazon.com/SONOFF-SNZB-01P-Wireless-Supports-Connected/dp/B0CL9JTMWF/ref=ast_sto_dp_puis) is simple, attractive, and works well

This [Zigbee pass through plug](https://www.amazon.com/THIRDREALITY-Real-time-Monitoring-Compatible-SmartThings/dp/B0BPY2KRHH?ref_=ast_sto_dp&th=1) is also simple and works well


This **System Diagram** shows the pieces all talking to some shared storage.  Each Container and Virtual Machine are on the home network, this makes it easy to use via browser. 

I have changed the containers over time, and will continue to adding some to explore, removing them, or something that they replaced.  For example, I'm migrating from Plex to Jellyfin, I have both installed now, they use the same storage, so they have the same music library, that's what makes the NFS server really useful.

![Workoad screenshot](images/PVE-Dashboard.png)


A logical diagram of the build 9-27-2026

![System diagram](images/HomeLab-9-27-2026.png)

## Handy links and commands

**blkid** is used to get the UUID of a disk or partition so that you can mount it irrespective of the device name, sdb sdc, etc. 

Output will look something like this
```
[root@EXAMPLE ~]# sudo blkid
/dev/sda1: UUID="12345678-dc78-4096-1111-c71111111111" TYPE="xfs"
/dev/sdb1: UUID="12345678-dc78-4096-1111-c71111111112" TYPE="xfs"
```

You would use this to be able to update fstab, USB disks will change device file names (/dev/sda might be /dev/sdb tomorrow if you disconnect it and re-connect it.)  Using the UUID in /etc/fstab means that it will always mount correctly for you.

## Remote access

I have found that Tailscale works well, the only limitation is that it can't be installed on managed devices, like the phone that my employer provides.  That's because it's a VPN and they will not allow a second VPN on the device.  

Tailscale can be installed on the VMs or the LXC containers, as well as your personal laptop, tablet, phone.

## What else do you do with the servers and services?

The NFS export from the Ubuntu server is where I put anything that is something I wish to keep, then I periocally sync that to an external disk. 
Backing up the user home dir is also going to that same external disk for now, but I'm likely to sync it to OneDrive or Google Drive. The options for that look like you need a client and those are a bit funky.  Maybe I'll look for alternatives.  In the mean time, I have a script that I'm working on to do the homedir backups. Some testing is in order.
