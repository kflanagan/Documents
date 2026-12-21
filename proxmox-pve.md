# Proxmox Configuration Documentation
> Generated on Sun Dec 20 08:14:40 PM EST 2026

## Virtual Machines

## Containers

## Container ID: 101

### Status:
`status: running`

### Service URL:
http://pihole:80/admin

### Configuration:
<table style="width: 100%; max-width: 94ch; table-layout: fixed; border-collapse: collapse;">
<colgroup><col style="width: 30ch;"><col></colgroup>
<thead>
<tr><th style="text-align: left;">Setting</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>arch</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">amd64</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>cores</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>description</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"><div align='center'> <a href='https://Helper-Scripts.com' target='_blank' rel='noopener noreferrer'> <img src='https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/misc/images/logo-81x112.png' alt='Logo' style='width:81px;height:112px;'/> </a> <h2 style='font-size: 24px; margin: 20px 0;'>Pihole LXC</h2> <p style='margin: 16px 0;'> <a href='https://ko-fi.com/community_scripts' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/&#x2615;-Buy us a coffee-blue' alt='spend Coffee' /> </a> </p> <span style='margin: 0 10px;'> <i class="fa fa-github fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>GitHub</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-comments fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/discussions' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Discussions</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-exclamation-circle fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/issues' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Issues</a> </span> </div></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>features</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">keyctl=1,nesting=1,fuse=1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>hostname</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">pihole</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>memory</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>net0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">name=eth0,bridge=vmbr0,hwaddr=BC:24:11:75:83:EE,ip=dhcp,type=veth</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>onboot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-101-disk-1,size=5G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>startup</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">order=6</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">adblock;community-script</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 10:200 rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/net/tun dev/net/tun none bind,create=file</td></tr>
</tbody>
</table>

### Resources:
| Resource | Value |
| --- | --- |
| Memory | 512MB |
| Swap | 512MB |
| Disk (rootfs) | local-lvm:vm-101-disk-1 |
| Disk Size (rootfs) | size=5G |
| Disk Free percentage (rootfs) | 39.9 percent |
| Startup | order=6 |
| Privilege Mode | Unprivileged |
| Uptime |  20:14:48 up 1 day |

### IP Addresses:
- `192.168.1.248/24`

## Container ID: 102

### Status:
`status: running`

### Service URL:
http://excalidraw:3000

### Configuration:
<table style="width: 100%; max-width: 94ch; table-layout: fixed; border-collapse: collapse;">
<colgroup><col style="width: 30ch;"><col></colgroup>
<thead>
<tr><th style="text-align: left;">Setting</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>arch</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">amd64</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>cores</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">2</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>description</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"><div align='center'> <a href='https://Helper-Scripts.com' target='_blank' rel='noopener noreferrer'> <img src='https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/misc/images/logo-81x112.png' alt='Logo' style='width:81px;height:112px;'/> </a> <h2 style='font-size: 24px; margin: 20px 0;'>Excalidraw LXC</h2> <p style='margin: 16px 0;'> <a href='https://ko-fi.com/community_scripts' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/&#x2615;-Buy us a coffee-blue' alt='spend Coffee' /> </a> </p> <span style='margin: 0 10px;'> <i class="fa fa-github fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>GitHub</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-comments fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/discussions' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Discussions</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-exclamation-circle fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/issues' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Issues</a> </span> </div></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>features</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">nesting=1,fuse=1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>hostname</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">excalidraw</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>memory</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">3072</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>meta</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">rtime=1797771672715,uid=wmpqizwsj3cwgp6esni7</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/data,mp=/data</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>net0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">name=eth0,bridge=vmbr0,hwaddr=BC:24:11:97:BD:11,ip=dhcp,ip6=auto,type=veth</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>onboot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-102-disk-1,size=10G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>startup</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">order=5</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">768</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;tailscale</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">a</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cap.drop</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 188:* rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 189:* rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/serial/by-id  dev/serial/by-id  none bind,optional,create=dir</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/ttyUSB0       dev/ttyUSB0       none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/ttyUSB1       dev/ttyUSB1       none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/ttyACM0       dev/ttyACM0       none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/ttyACM1       dev/ttyACM1       none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 226:128 rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/dri/renderD128 dev/dri/renderD128 none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 29:0 rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/fb0 dev/fb0 none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/dri dev/dri none bind,optional,create=dir</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 10:200 rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/net/tun dev/net/tun none bind,create=file</td></tr>
</tbody>
</table>

### Resources:
| Resource | Value |
| --- | --- |
| Memory | 3072MB |
| Swap | 768MB |
| Disk (rootfs) | local-lvm:vm-102-disk-1 |
| Disk Size (rootfs) | size=10G |
| Disk Free percentage (rootfs) | 37.2 percent |
| Startup | order=5 |
| Privilege Mode | Privileged |
| Uptime |  20:14:56 up 1 day |

### IP Addresses:
- `192.168.1.74/24`
- `100.94.126.128/32`

## Container ID: 103

### Status:
`status: running`

### Service URL:
http://audiobookshelf:13378

### Configuration:
<table style="width: 100%; max-width: 94ch; table-layout: fixed; border-collapse: collapse;">
<colgroup><col style="width: 30ch;"><col></colgroup>
<thead>
<tr><th style="text-align: left;">Setting</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>arch</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">amd64</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>cores</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">2</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>description</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"><div align='center'> <a href='https://Helper-Scripts.com' target='_blank' rel='noopener noreferrer'> <img src='https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/misc/images/logo-81x112.png' alt='Logo' style='width:81px;height:112px;'/> </a> <h2 style='font-size: 24px; margin: 20px 0;'>audiobookshelf LXC</h2> <p style='margin: 16px 0;'> <a href='https://ko-fi.com/community_scripts' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/&#x2615;-Buy us a coffee-blue' alt='spend Coffee' /> </a> </p> <span style='margin: 0 10px;'> <i class="fa fa-github fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>GitHub</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-comments fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/discussions' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Discussions</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-exclamation-circle fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/issues' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Issues</a> </span> </div></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>features</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">nesting=1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>hostname</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">audiobookshelf</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>memory</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">2048</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/data,mp=/data</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>net0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">name=eth0,bridge=vmbr0,hwaddr=BC:24:11:4D:D9:51,ip=dhcp,ip6=auto,type=veth</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>onboot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-103-disk-1,size=4G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>startup</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">order=4,up=20</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">audiobook;community-script;podcast;tailscale</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">a</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cap.drop</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 188:* rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 189:* rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/serial/by-id  dev/serial/by-id  none bind,optional,create=dir</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/ttyUSB0       dev/ttyUSB0       none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/ttyUSB1       dev/ttyUSB1       none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/ttyACM0       dev/ttyACM0       none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/ttyACM1       dev/ttyACM1       none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 226:128 rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/dri/renderD128 dev/dri/renderD128 none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 29:0 rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/fb0 dev/fb0 none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/dri dev/dri none bind,optional,create=dir</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 10:200 rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/net/tun dev/net/tun none bind,create=file</td></tr>
</tbody>
</table>

### Resources:
| Resource | Value |
| --- | --- |
| Memory | 2048MB |
| Swap | 512MB |
| Disk (rootfs) | local-lvm:vm-103-disk-1 |
| Disk Size (rootfs) | size=4G |
| Disk Free percentage (rootfs) | 42.8 percent |
| Startup | order=4,up=20 |
| Privilege Mode | Privileged |
| Uptime |  20:15:04 up 1 day |

### IP Addresses:
- `192.168.1.180/24`
- `100.67.39.60/32`

## Container ID: 104

### Status:
`status: running`

### Service URL:
http://jellyfin:8096

### Configuration:
<table style="width: 100%; max-width: 94ch; table-layout: fixed; border-collapse: collapse;">
<colgroup><col style="width: 30ch;"><col></colgroup>
<thead>
<tr><th style="text-align: left;">Setting</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>arch</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">amd64</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>cores</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">4</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>description</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"><div align='center'> <a href='https://Helper-Scripts.com' target='_blank' rel='noopener noreferrer'> <img src='https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/misc/images/logo-81x112.png' alt='Logo' style='width:81px;height:112px;'/> </a> <h2 style='font-size: 24px; margin: 20px 0;'>Jellyfin LXC</h2> <p style='margin: 16px 0;'> <a href='https://ko-fi.com/community_scripts' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/&#x2615;-Buy us a coffee-blue' alt='spend Coffee' /> </a> </p> <span style='margin: 0 10px;'> <i class="fa fa-github fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>GitHub</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-comments fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/discussions' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Discussions</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-exclamation-circle fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/issues' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Issues</a> </span> </div></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>features</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">nesting=1,fuse=1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>hostname</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">jellyfin</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>memory</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">2048</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/data,mp=/data</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>net0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">name=eth0,bridge=vmbr0,hwaddr=BC:24:11:30:2D:33,ip=dhcp,ip6=auto,type=veth</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>onboot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">ubuntu</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-104-disk-0,size=8G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>startup</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">order=3,up=30</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;media;tailscale</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">a</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cap.drop</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 188:* rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 189:* rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/serial/by-id  dev/serial/by-id  none bind,optional,create=dir</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/ttyUSB0       dev/ttyUSB0       none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/ttyUSB1       dev/ttyUSB1       none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/ttyACM0       dev/ttyACM0       none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/ttyACM1       dev/ttyACM1       none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 226:128 rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/dri/renderD128 dev/dri/renderD128 none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 29:0 rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/fb0 dev/fb0 none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/dri dev/dri none bind,optional,create=dir</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 10:200 rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/net/tun dev/net/tun none bind,create=file</td></tr>
</tbody>
</table>

### Resources:
| Resource | Value |
| --- | --- |
| Memory | 2048MB |
| Swap | 512MB |
| Disk (rootfs) | local-lvm:vm-104-disk-0 |
| Disk Size (rootfs) | size=8G |
| Disk Free percentage (rootfs) | 41.8 percent |
| Startup | order=3,up=30 |
| Privilege Mode | Privileged |
| Uptime |  20:15:12 up 1 day |

### IP Addresses:
- `192.168.1.203/24`
- `100.69.151.40/32`

## Container ID: 106

### Status:
`status: running`

### Service URL:
http://stirling-pdf:8080

### Configuration:
<table style="width: 100%; max-width: 94ch; table-layout: fixed; border-collapse: collapse;">
<colgroup><col style="width: 30ch;"><col></colgroup>
<thead>
<tr><th style="text-align: left;">Setting</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>arch</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">amd64</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>cores</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">2</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>description</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"><div align='center'> <a href='https://Helper-Scripts.com' target='_blank' rel='noopener noreferrer'> <img src='https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/misc/images/logo-81x112.png' alt='Logo' style='width:81px;height:112px;'/> </a> <h2 style='font-size: 24px; margin: 20px 0;'>Stirling-PDF LXC</h2> <p style='margin: 16px 0;'> <a href='https://ko-fi.com/community_scripts' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/&#x2615;-Buy us a coffee-blue' alt='spend Coffee' /> </a> </p> <span style='margin: 0 10px;'> <i class="fa fa-github fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>GitHub</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-comments fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/discussions' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Discussions</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-exclamation-circle fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/issues' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Issues</a> </span> </div></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>features</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">nesting=1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>hostname</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">stirling-pdf</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>memory</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">2048</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>meta</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">rtime=1797771686623,uid=gh2ihml5z4ytxybsyo7v</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/data,mp=/data</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>net0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">name=eth0,bridge=vmbr0,hwaddr=BC:24:11:4D:0E:09,ip=dhcp,ip6=auto,type=veth</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>onboot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-106-disk-0,size=12G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;pdf-editor;tailscale</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">a</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cap.drop</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 188:* rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 189:* rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/serial/by-id  dev/serial/by-id  none bind,optional,create=dir</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/ttyUSB0       dev/ttyUSB0       none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/ttyUSB1       dev/ttyUSB1       none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/ttyACM0       dev/ttyACM0       none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/ttyACM1       dev/ttyACM1       none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 226:128 rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/dri/renderD128 dev/dri/renderD128 none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 29:0 rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/fb0 dev/fb0 none bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/dri dev/dri none bind,optional,create=dir</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 10:200 rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/net/tun dev/net/tun none bind,create=file</td></tr>
</tbody>
</table>

### Resources:
| Resource | Value |
| --- | --- |
| Memory | 2048MB |
| Swap | 512MB |
| Disk (rootfs) | local-lvm:vm-106-disk-0 |
| Disk Size (rootfs) | size=12G |
| Disk Free percentage (rootfs) | 49.6 percent |
| Startup |  |
| Privilege Mode | Privileged |
| Uptime |  20:15:20 up 1 day |

### IP Addresses:
- `192.168.1.186/24`
- `100.80.57.104/32`

## Container ID: 109

### Status:
`status: running`

### Service URL:
http://qbittorrent:8090

### Configuration:
<table style="width: 100%; max-width: 94ch; table-layout: fixed; border-collapse: collapse;">
<colgroup><col style="width: 30ch;"><col></colgroup>
<thead>
<tr><th style="text-align: left;">Setting</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>arch</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">amd64</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>cores</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">2</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>description</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"><div align='center'> <a href='https://community-scripts.org' target='_blank' rel='noopener noreferrer'> <img src='https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/misc/images/logo-81x112.png' alt='Logo' style='width:81px;height:112px;'/> </a> <h2 style='font-size: 24px; margin: 20px 0;'>qBittorrent LXC</h2> <p style='margin: 16px 0;'> <a href='https://community-scripts.org/donate' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%E2%9D%A4%EF%B8%8F-Sponsoring%20%26%20Donations-FF5E5B' alt='Sponsoring and donations' /> </a> </p> <p style='margin: 12px 0;'> <a href='https://community-scripts.org/scripts/qbittorrent' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%F0%9F%93%A6-Open%20Script%20Page-00617f' alt='Open script page' /> </a> </p> <span style='margin: 0 10px;'> <i class="fa fa-github fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>GitHub</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-comments fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/discussions' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Discussions</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-exclamation-circle fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/issues' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Issues</a> </span> </div></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>features</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">nesting=1,keyctl=1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>hostname</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">qbittorrent</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>memory</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">2048</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/data,mp=/data</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>net0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">name=eth0,bridge=vmbr0,hwaddr=BC:24:11:20:01:5D,ip=dhcp,type=veth</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>onboot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-109-disk-0,size=8G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;torrent</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Resources:
| Resource | Value |
| --- | --- |
| Memory | 2048MB |
| Swap | 512MB |
| Disk (rootfs) | local-lvm:vm-109-disk-0 |
| Disk Size (rootfs) | size=8G |
| Disk Free percentage (rootfs) | 10.9 percent |
| Startup |  |
| Privilege Mode | Unprivileged |
| Uptime |  20:15:28 up 1 day |

### IP Addresses:
- `192.168.1.45/24`

## Container ID: 111

### Status:
`status: running`

### Service URL:
http://espconnect:443

### Configuration:
<table style="width: 100%; max-width: 94ch; table-layout: fixed; border-collapse: collapse;">
<colgroup><col style="width: 30ch;"><col></colgroup>
<thead>
<tr><th style="text-align: left;">Setting</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>arch</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">amd64</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>cores</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>description</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"><div align='center'> <a href='https://community-scripts.org' target='_blank' rel='noopener noreferrer'> <img src='https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/misc/images/logo-81x112.png' alt='Logo' style='width:81px;height:112px;'/> </a> <h2 style='font-size: 24px; margin: 20px 0;'>ESPConnect LXC</h2> <p style='margin: 16px 0;'> <a href='https://community-scripts.org/donate' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%E2%9D%A4%EF%B8%8F-Sponsoring%20%26%20Donations-FF5E5B' alt='Sponsoring and donations' /> </a> </p> <p style='margin: 12px 0;'> <a href='https://community-scripts.org/scripts/espconnect' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%F0%9F%93%A6-Open%20Script%20Page-00617f' alt='Open script page' /> </a> </p> <span style='margin: 0 10px;'> <i class="fa fa-github fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>GitHub</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-comments fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/discussions' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Discussions</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-exclamation-circle fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/issues' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Issues</a> </span> </div></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>features</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">nesting=1,keyctl=1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>hostname</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">espconnect</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>memory</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>net0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">name=eth0,bridge=vmbr0,hwaddr=BC:24:11:1C:33:7B,ip=dhcp,type=veth</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>onboot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-111-disk-0,size=4G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;esp32;flash;iot</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Resources:
| Resource | Value |
| --- | --- |
| Memory | 512MB |
| Swap | 512MB |
| Disk (rootfs) | local-lvm:vm-111-disk-0 |
| Disk Size (rootfs) | size=4G |
| Disk Free percentage (rootfs) | 20.1 percent |
| Startup |  |
| Privilege Mode | Unprivileged |
| Uptime |  20:15:36 up 1 day |

### IP Addresses:
- `192.168.1.34/24`

## Container ID: 112

### Status:
`status: running`

### Service URL:
http://metube:8081

### Configuration:
<table style="width: 100%; max-width: 94ch; table-layout: fixed; border-collapse: collapse;">
<colgroup><col style="width: 30ch;"><col></colgroup>
<thead>
<tr><th style="text-align: left;">Setting</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>arch</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">amd64</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>cores</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>description</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"><div align='center'> <a href='https://community-scripts.org' target='_blank' rel='noopener noreferrer'> <img src='https://raw.githubusercontent.com/community-scripts/ProxmoxVE/main/misc/images/logo-81x112.png' alt='Logo' style='width:81px;height:112px;'/> </a> <h2 style='font-size: 24px; margin: 20px 0;'>MeTube LXC</h2> <p style='margin: 16px 0;'> <a href='https://community-scripts.org/donate' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%E2%9D%A4%EF%B8%8F-Sponsoring%20%26%20Donations-FF5E5B' alt='Sponsoring and donations' /> </a> </p> <p style='margin: 12px 0;'> <a href='https://community-scripts.org/scripts/metube' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%F0%9F%93%A6-Open%20Script%20Page-00617f' alt='Open script page' /> </a> </p> <span style='margin: 0 10px;'> <i class="fa fa-github fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>GitHub</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-comments fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/discussions' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Discussions</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-exclamation-circle fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/issues' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Issues</a> </span> </div></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>features</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">nesting=1,keyctl=1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>hostname</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">metube</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>memory</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">2048</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/data,mp=/data</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>net0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">name=eth0,bridge=vmbr0,hwaddr=BC:24:11:C7:AA:72,ip=dhcp,type=veth</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>onboot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-112-disk-0,size=10G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;media;youtube</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Resources:
| Resource | Value |
| --- | --- |
| Memory | 2048MB |
| Swap | 512MB |
| Disk (rootfs) | local-lvm:vm-112-disk-0 |
| Disk Size (rootfs) | size=10G |
| Disk Free percentage (rootfs) | 34.4 percent |
| Startup |  |
| Privilege Mode | Unprivileged |
| Uptime |  20:15:44 up 1 day |

### IP Addresses:
- `192.168.1.247/24`

## Container ID: 113

### Status:
`status: running`

### Configuration:
<table style="width: 100%; max-width: 94ch; table-layout: fixed; border-collapse: collapse;">
<colgroup><col style="width: 30ch;"><col></colgroup>
<thead>
<tr><th style="text-align: left;">Setting</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>arch</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">amd64</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>cores</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">3</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>description</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"><div align='center'> <a href='https://community-scripts.org' target='_blank' rel='noopener noreferrer'> <img src='https://raw.githubusercontent.com/community-scripts/core/main/images/logo-81x112.png' alt='Logo' style='width:81px;height:112px;'/> </a> <h2 style='font-size: 24px; margin: 20px 0;'>Fedora LXC</h2> <p style='margin: 16px 0;'> <a href='https://community-scripts.org/donate' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%E2%9D%A4%EF%B8%8F-Sponsoring%20%26%20Donations-FF5E5B' alt='Sponsoring and donations' /> </a> </p> <p style='margin: 12px 0;'> <a href='https://community-scripts.org/scripts/fedora' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%F0%9F%93%A6-Open%20Script%20Page-00617f' alt='Open script page' /> </a> </p> <span style='margin: 0 10px;'> <i class="fa fa-github fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>GitHub</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-comments fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/discussions' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Discussions</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-exclamation-circle fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/issues' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Issues</a> </span> </div></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>features</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">nesting=1,keyctl=1,fuse=1,mount=nfs</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>hostname</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">ansible</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>memory</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1024</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>meta</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">rtime=1797771698009,uid=vfsx3doz6t5nchfaavqu</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/data,mp=/data</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>net0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">name=eth0,bridge=vmbr0,hwaddr=BC:24:11:88:5C:65,ip=dhcp,ip6=auto,type=veth</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>onboot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">fedora</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-113-disk-0,size=8G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;os</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Resources:
| Resource | Value |
| --- | --- |
| Memory | 1024MB |
| Swap | 512MB |
| Disk (rootfs) | local-lvm:vm-113-disk-0 |
| Disk Size (rootfs) | size=8G |
| Disk Free percentage (rootfs) | 16.1 percent |
| Startup |  |
| Privilege Mode | Unprivileged |
| Uptime |  20:15:52 up 1 day |

### IP Addresses:
- `192.168.1.90/24`

## Container ID: 114

### Status:
`status: running`

### Service URL:
http://semaphore:3000

### Configuration:
<table style="width: 100%; max-width: 94ch; table-layout: fixed; border-collapse: collapse;">
<colgroup><col style="width: 30ch;"><col></colgroup>
<thead>
<tr><th style="text-align: left;">Setting</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>arch</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">amd64</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>cores</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">2</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>description</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"><div align='center'> <a href='https://community-scripts.org' target='_blank' rel='noopener noreferrer'> <img src='https://raw.githubusercontent.com/community-scripts/core/main/images/logo-81x112.png' alt='Logo' style='width:81px;height:112px;'/> </a> <h2 style='font-size: 24px; margin: 20px 0;'>Semaphore LXC</h2> <p style='margin: 16px 0;'> <a href='https://community-scripts.org/donate' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%E2%9D%A4%EF%B8%8F-Sponsoring%20%26%20Donations-FF5E5B' alt='Sponsoring and donations' /> </a> </p> <p style='margin: 12px 0;'> <a href='https://community-scripts.org/scripts/semaphore' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%F0%9F%93%A6-Open%20Script%20Page-00617f' alt='Open script page' /> </a> </p> <span style='margin: 0 10px;'> <i class="fa fa-github fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>GitHub</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-comments fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/discussions' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Discussions</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-exclamation-circle fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/issues' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Issues</a> </span> </div></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>features</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">nesting=1,keyctl=1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>hostname</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">semaphore</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>memory</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">2048</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>meta</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">rtime=1797771704952,uid=pxnbe7eu6u2nikncwhos</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/data,mp=/data</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>net0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">name=eth0,bridge=vmbr0,hwaddr=BC:24:11:B7:FF:82,ip=dhcp,ip6=dhcp,type=veth</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>onboot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">ubuntu</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-114-disk-0,size=4G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;dev_ops</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Resources:
| Resource | Value |
| --- | --- |
| Memory | 2048MB |
| Swap | 512MB |
| Disk (rootfs) | local-lvm:vm-114-disk-0 |
| Disk Size (rootfs) | size=4G |
| Disk Free percentage (rootfs) | 45.2 percent |
| Startup |  |
| Privilege Mode | Unprivileged |
| Uptime |  20:16:00 up 1 day |

### IP Addresses:
- `192.168.1.11/24`

## Container ID: 115

### Status:
`status: running`

### Service URL:
http://n8n:5678

### Configuration:
<table style="width: 100%; max-width: 94ch; table-layout: fixed; border-collapse: collapse;">
<colgroup><col style="width: 30ch;"><col></colgroup>
<thead>
<tr><th style="text-align: left;">Setting</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>arch</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">amd64</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>cores</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">2</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>description</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"><div align='center'> <a href='https://community-scripts.org' target='_blank' rel='noopener noreferrer'> <img src='https://raw.githubusercontent.com/community-scripts/core/main/images/logo-description.png' alt='Community-Scripts' width='192' height='112' style='width:192px;height:112px;'/> </a> <h2 style='font-size: 24px; margin: 20px 0;'>n8n LXC</h2> <p style='margin: 16px 0;'> <a href='https://community-scripts.org/donate' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%E2%9D%A4%EF%B8%8F-Sponsoring%20%26%20Donations-FF5E5B' alt='Sponsoring and donations' /> </a> </p> <p style='margin: 12px 0;'> <a href='https://community-scripts.org/scripts/n8n' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%F0%9F%93%A6-Open%20Script%20Page-00617f' alt='Open script page' /> </a> </p> <span style='margin: 0 10px;'> <i class="fa fa-github fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>GitHub</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-comments fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/discussions' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Discussions</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-exclamation-circle fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/issues' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Issues</a> </span> </div></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>features</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">nesting=1,keyctl=1,mount=nfs</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>hostname</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">n8n</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>memory</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">2048</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>meta</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">rtime=1797771718454,uid=bfqq5236fi7dtrygsaq3</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/data,mp=/data</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>net0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">name=eth0,bridge=vmbr0,hwaddr=BC:24:11:0E:AB:36,ip=dhcp,ip6=auto,type=veth</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>onboot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-115-disk-0,size=20G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">automation;community-script</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Resources:
| Resource | Value |
| --- | --- |
| Memory | 2048MB |
| Swap | 512MB |
| Disk (rootfs) | local-lvm:vm-115-disk-0 |
| Disk Size (rootfs) | size=20G |
| Disk Free percentage (rootfs) | 23.9 percent |
| Startup |  |
| Privilege Mode | Unprivileged |
| Uptime |  20:16:07 up 1 day |

### IP Addresses:
- `192.168.1.241/24`

## Container ID: 116

### Status:
`status: running`

### Service URL:
http://convertx:3000

### Configuration:
<table style="width: 100%; max-width: 94ch; table-layout: fixed; border-collapse: collapse;">
<colgroup><col style="width: 30ch;"><col></colgroup>
<thead>
<tr><th style="text-align: left;">Setting</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>arch</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">amd64</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>cores</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">2</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>description</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"><div align='center'> <a href='https://community-scripts.org' target='_blank' rel='noopener noreferrer'> <img src='https://raw.githubusercontent.com/community-scripts/core/main/images/logo-81x112.png' alt='Logo' style='width:81px;height:112px;'/> </a> <h2 style='font-size: 24px; margin: 20px 0;'>ConvertX LXC</h2> <p style='margin: 16px 0;'> <a href='https://community-scripts.org/donate' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%E2%9D%A4%EF%B8%8F-Sponsoring%20%26%20Donations-FF5E5B' alt='Sponsoring and donations' /> </a> </p> <p style='margin: 12px 0;'> <a href='https://community-scripts.org/scripts/convertx' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%F0%9F%93%A6-Open%20Script%20Page-00617f' alt='Open script page' /> </a> </p> <span style='margin: 0 10px;'> <i class="fa fa-github fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>GitHub</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-comments fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/discussions' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Discussions</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-exclamation-circle fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/issues' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Issues</a> </span> </div></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>features</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">nesting=1,keyctl=1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>hostname</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">convertx</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>memory</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">4096</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>meta</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">rtime=1797771723245,uid=wkanafr63vsetxgcym5x</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/data,mp=/data</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>net0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">name=eth0,bridge=vmbr0,hwaddr=BC:24:11:10:FB:5C,ip=dhcp,type=veth</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>onboot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-116-disk-0,size=20G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;converter</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Resources:
| Resource | Value |
| --- | --- |
| Memory | 4096MB |
| Swap | 512MB |
| Disk (rootfs) | local-lvm:vm-116-disk-0 |
| Disk Size (rootfs) | size=20G |
| Disk Free percentage (rootfs) | 29.7 percent |
| Startup |  |
| Privilege Mode | Unprivileged |
| Uptime |  20:16:15 up 1 day |

### IP Addresses:
- `192.168.1.18/24`

## Container ID: 117

### Status:
`status: running`

### Configuration:
<table style="width: 100%; max-width: 94ch; table-layout: fixed; border-collapse: collapse;">
<colgroup><col style="width: 30ch;"><col></colgroup>
<thead>
<tr><th style="text-align: left;">Setting</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>arch</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">amd64</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>cores</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>description</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"><div align='center'> <a href='https://community-scripts.org' target='_blank' rel='noopener noreferrer'> <img src='https://raw.githubusercontent.com/community-scripts/core/main/images/logo-81x112.png' alt='Logo' style='width:81px;height:112px;'/> </a> <h2 style='font-size: 24px; margin: 20px 0;'>CentOS LXC</h2> <p style='margin: 16px 0;'> <a href='https://community-scripts.org/donate' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%E2%9D%A4%EF%B8%8F-Sponsoring%20%26%20Donations-FF5E5B' alt='Sponsoring and donations' /> </a> </p> <p style='margin: 12px 0;'> <a href='https://community-scripts.org/scripts/centos' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%F0%9F%93%A6-Open%20Script%20Page-00617f' alt='Open script page' /> </a> </p> <span style='margin: 0 10px;'> <i class="fa fa-github fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>GitHub</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-comments fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/discussions' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Discussions</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-exclamation-circle fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/issues' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Issues</a> </span> </div></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>features</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">nesting=1,keyctl=1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>hostname</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">centos</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>memory</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>meta</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">rtime=1797771736826,uid=yqpn4ivi4bgeghmxad2m</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/data,mp=/data</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>net0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">name=eth0,bridge=vmbr0,hwaddr=BC:24:11:44:69:DD,ip=dhcp,type=veth</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>onboot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">centos</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-117-disk-0,size=4G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;os</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Resources:
| Resource | Value |
| --- | --- |
| Memory | 512MB |
| Swap | 512MB |
| Disk (rootfs) | local-lvm:vm-117-disk-0 |
| Disk Size (rootfs) | size=4G |
| Disk Free percentage (rootfs) | 15.2 percent |
| Startup |  |
| Privilege Mode | Unprivileged |
| Uptime |  20:16:22 up 1 day |

### IP Addresses:
- `192.168.1.117/24`

## Container ID: 119

### Status:
`status: running`

### Service URL:
http://homebridge:8581

### Configuration:
<table style="width: 100%; max-width: 94ch; table-layout: fixed; border-collapse: collapse;">
<colgroup><col style="width: 30ch;"><col></colgroup>
<thead>
<tr><th style="text-align: left;">Setting</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>arch</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">amd64</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>cores</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>description</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"><div align='center'> <a href='https://community-scripts.org' target='_blank' rel='noopener noreferrer'> <img src='https://raw.githubusercontent.com/community-scripts/core/main/images/logo-description.png' alt='Community-Scripts' width='192' height='112' style='width:192px;height:112px;'/> </a> <h2 style='font-size: 24px; margin: 20px 0;'>Homebridge LXC</h2> <p style='margin: 16px 0;'> <a href='https://community-scripts.org/donate' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%E2%9D%A4%EF%B8%8F-Sponsoring%20%26%20Donations-FF5E5B' alt='Sponsoring and donations' /> </a> </p> <p style='margin: 12px 0;'> <a href='https://community-scripts.org/scripts/homebridge' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%F0%9F%93%A6-Open%20Script%20Page-00617f' alt='Open script page' /> </a> </p> <span style='margin: 0 10px;'> <i class="fa fa-github fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>GitHub</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-comments fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/discussions' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Discussions</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-exclamation-circle fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/issues' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Issues</a> </span> </div></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>features</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">nesting=1,keyctl=1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>hostname</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">homebridge</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>memory</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1024</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>net0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">name=eth0,bridge=vmbr0,hwaddr=BC:24:11:64:F4:CB,ip=dhcp,type=veth</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>onboot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-119-disk-0,size=4G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;homekit;smarthome</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Resources:
| Resource | Value |
| --- | --- |
| Memory | 1024MB |
| Swap | 512MB |
| Disk (rootfs) | local-lvm:vm-119-disk-0 |
| Disk Size (rootfs) | size=4G |
| Disk Free percentage (rootfs) | 42.5 percent |
| Startup |  |
| Privilege Mode | Unprivileged |
| Uptime |  20:16:29 up 1 day |

### IP Addresses:
- `192.168.1.126/24`

## Host Disk Space Summary

<table style="width: 100%; max-width: 94ch; border-collapse: collapse;">
<thead>
<tr><th style="text-align: left;">Filesystem</th><th style="text-align: right;">Size</th><th style="text-align: right;">Used</th><th style="text-align: right;">Available</th><th style="text-align: right;">Use</th><th style="text-align: left;">Mounted on</th></tr>
</thead>
<tbody>
<tr><td>udev</td><td style="text-align: right;">16G</td><td style="text-align: right;">0</td><td style="text-align: right;">16G</td><td style="text-align: right;">0%</td><td>/dev</td></tr>
<tr><td>tmpfs</td><td style="text-align: right;">3.1G</td><td style="text-align: right;">3.2M</td><td style="text-align: right;">3.1G</td><td style="text-align: right;">1%</td><td>/run</td></tr>
<tr><td>/dev/mapper/pve-root</td><td style="text-align: right;">94G</td><td style="text-align: right;">24G</td><td style="text-align: right;">66G</td><td style="text-align: right;">27%</td><td>/</td></tr>
<tr><td>tmpfs</td><td style="text-align: right;">16G</td><td style="text-align: right;">72M</td><td style="text-align: right;">16G</td><td style="text-align: right;">1%</td><td>/dev/shm</td></tr>
<tr><td>efivarfs</td><td style="text-align: right;">128K</td><td style="text-align: right;">46K</td><td style="text-align: right;">78K</td><td style="text-align: right;">37%</td><td>/sys/firmware/efi/efivars</td></tr>
<tr><td>tmpfs</td><td style="text-align: right;">5.0M</td><td style="text-align: right;">0</td><td style="text-align: right;">5.0M</td><td style="text-align: right;">0%</td><td>/run/lock</td></tr>
<tr><td>tmpfs</td><td style="text-align: right;">1.0M</td><td style="text-align: right;">0</td><td style="text-align: right;">1.0M</td><td style="text-align: right;">0%</td><td>/run/credentials/systemd-journald.service</td></tr>
<tr><td>tmpfs</td><td style="text-align: right;">16G</td><td style="text-align: right;">0</td><td style="text-align: right;">16G</td><td style="text-align: right;">0%</td><td>/tmp</td></tr>
<tr><td>/dev/sda2</td><td style="text-align: right;">1022M</td><td style="text-align: right;">9.1M</td><td style="text-align: right;">1013M</td><td style="text-align: right;">1%</td><td>/boot/efi</td></tr>
<tr><td>data</td><td style="text-align: right;">1.9T</td><td style="text-align: right;">900G</td><td style="text-align: right;">946G</td><td style="text-align: right;">49%</td><td>/data</td></tr>
<tr><td>/dev/fuse</td><td style="text-align: right;">128M</td><td style="text-align: right;">60K</td><td style="text-align: right;">128M</td><td style="text-align: right;">1%</td><td>/etc/pve</td></tr>
<tr><td>tmpfs</td><td style="text-align: right;">1.0M</td><td style="text-align: right;">0</td><td style="text-align: right;">1.0M</td><td style="text-align: right;">0%</td><td>/run/credentials/getty@tty1.service</td></tr>
<tr><td>tmpfs</td><td style="text-align: right;">3.1G</td><td style="text-align: right;">4.0K</td><td style="text-align: right;">3.1G</td><td style="text-align: right;">1%</td><td>/run/user/0</td></tr>
</tbody>
</table>

