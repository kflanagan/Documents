# Proxmox Configuration Documentation
> Generated on Sun Dec 20 09:11:26 PM EST 2026

## Virtual Machines

## VM ID: 107

### Status:
 `status: running`

### Configuration:
| Setting | Value |
| --- | --- |
| **agent** | enabled=1 |
| **bios** | ovmf |
| **boot** | order=scsi0 |
| **cores** | 4 |
| **cpu** | kvm64 |
| **description** | <div align='center'><br>  <a href='https://community-scripts.org' target='_blank' rel='noopener noreferrer'><br>    <img src='https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/misc/images/logo-81x112.png' alt='Logo' style='width:81px;height:112px;'/><br>  </a><br><br>  <h2 style='font-size: 24px; margin: 20px 0;'>Homeassistant OS VM</h2><br><br>  <p style='margin: 16px 0;'><br>    <a href='https://ko-fi.com/community_scripts' target='_blank' rel='noopener noreferrer'><br>      <img src='https://img.shields.io/badge/&#x2615;-Buy us a coffee-blue' alt='spend Coffee' /><br>    </a><br>  </p><br><br>  <span style='margin: 0 10px;'><br>    <i class="fa fa-github fa-fw" style="color: #f5f5f5;"></i><br>    <a href='https://github.com/community-scripts/ProxmoxVE' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>GitHub</a><br>  </span><br>  <span style='margin: 0 10px;'><br>    <i class="fa fa-comments fa-fw" style="color: #f5f5f5;"></i><br>    <a href='https://github.com/community-scripts/ProxmoxVE/discussions' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Discussions</a><br>  </span><br>  <span style='margin: 0 10px;'><br>    <i class="fa fa-exclamation-circle fa-fw" style="color: #f5f5f5;"></i><br>    <a href='https://github.com/community-scripts/ProxmoxVE/issues' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Issues</a><br>  </span><br></div> |
| **efidisk0** | local-lvm:vm-107-disk-1,efitype=4m,size=4M |
| **localtime** | 1 |
| **machine** | q35 |
| **memory** | 12288 |
| **meta** | creation-qemu=11.0.0,ctime=1781971072 |
| **name** | haos-mini |
| **net0** | virtio=02:20:3A:93:FB:5F,bridge=vmbr0 |
| **numa** | 0 |
| **onboot** | 1 |
| **ostype** | l26 |
| **scsi0** | local-lvm:vm-107-disk-0,discard=on,size=40G,ssd=1 |
| **scsihw** | virtio-scsi-pci |
| **serial0** | socket |
| **smbios1** | uuid=318c759b-642c-4f7b-91a7-b27f8dbb29b4 |
| **sockets** | 1 |
| **tablet** | 0 |
| **tags** | community-script |
| **usb0** | host=10c4:ea60 |
| **vmgenid** | e7df6ed9-2ac0-4690-89ec-74feb91ac98a |

### IP Addresses:
- Unable to retrieve IP addresses (guest agent may not be installed)

## Containers

## Host Disk Space Summary

| Filesystem | Size | Used | Available | Use | Mounted on |
| --- | ---: | ---: | ---: | ---: | --- |
| udev | 7.7G | 0 | 7.7G | 0% | /dev |
| tmpfs | 1.6G | 2.4M | 1.6G | 1% | /run |
| /dev/mapper/pve-root | 94G | 35G | 55G | 40% | / |
| tmpfs | 7.7G | 66M | 7.7G | 1% | /dev/shm |
| efivarfs | 192K | 100K | 88K | 54% | /sys/firmware/efi/efivars |
| tmpfs | 1.0M | 0 | 1.0M | 0% | /run/credentials/systemd-journald.service |
| tmpfs | 5.0M | 0 | 5.0M | 0% | /run/lock |
| /dev/sda2 | 1022M | 9.1M | 1013M | 1% | /boot/efi |
| tmpfs | 7.7G | 0 | 7.7G | 0% | /tmp |
| data | 900G | 577G | 324G | 65% | /data |
| /dev/fuse | 128M | 60K | 128M | 1% | /etc/pve |
| tmpfs | 1.0M | 0 | 1.0M | 0% | /run/credentials/getty@tty1.service |
| tmpfs | 1.6G | 4.0K | 1.6G | 1% | /run/user/0 |

