# Proxmox Configuration Documentation
> Generated on Fri Jan  1 08:13:56 PM EST 2027

## Virtual Machines

## Containers

## Container ID: 100

### Status:
`status: running`

### Configuration:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Setting</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>arch</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">amd64</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>cores</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>description</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"><div align='center'> <a href='https://community-scripts.org' target='_blank' rel='noopener noreferrer'> <img src='https://raw.githubusercontent.com/community-scripts/core/main/images/logo-description.png' alt='Community-Scripts' width='192' height='112' style='width:192px;height:112px;'/> </a> <h2 style='font-size: 24px; margin: 20px 0;'>Traefik LXC</h2> <p style='margin: 16px 0;'> <a href='https://community-scripts.org/donate' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%E2%9D%A4%EF%B8%8F-Sponsoring%20%26%20Donations-FF5E5B' alt='Sponsoring and donations' /> </a> </p> <p style='margin: 12px 0;'> <a href='https://community-scripts.org/scripts/traefik' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%F0%9F%93%A6-Open%20Script%20Page-00617f' alt='Open script page' /> </a> </p> <span style='margin: 0 10px;'> <i class="fa fa-github fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>GitHub</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-comments fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/discussions' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Discussions</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-exclamation-circle fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/issues' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Issues</a> </span> </div></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>features</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">nesting=1,keyctl=1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>hostname</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">traefik</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>memory</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>meta</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">ctime=1797894426,rtime=1797894426712,uid=r2yslsmmqt3ezjt7ban3</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>net0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">name=eth0,bridge=vmbr0,hwaddr=BC:24:11:6F:DE:68,ip=dhcp,type=veth</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>Start on boot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">yes</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-100-disk-0,size=2G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>startup</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">order=2</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;proxy</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Resources:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Resource</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere;">Memory</td><td style="overflow-wrap: anywhere;">512MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Swap</td><td style="overflow-wrap: anywhere;">512MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk (rootfs)</td><td style="overflow-wrap: anywhere;">local-lvm:vm-100-disk-0</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Size (rootfs)</td><td style="overflow-wrap: anywhere;">size=2G</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Free percentage (rootfs)</td><td style="overflow-wrap: anywhere;">68.6 percent</td></tr>
<tr><td style="overflow-wrap: anywhere;">Startup</td><td style="overflow-wrap: anywhere;">order=2</td></tr>
<tr><td style="overflow-wrap: anywhere;">Privilege Mode</td><td style="overflow-wrap: anywhere;">Unprivileged</td></tr>
<tr><td style="overflow-wrap: anywhere;">Uptime</td><td style="overflow-wrap: anywhere;"> 20:14:04 up 7 days</td></tr>
</tbody>
</table>

### IP Addresses:
- `192.168.1.76/24`

## Container ID: 101

### Status:
`status: running`

### Service URL:
http://pihole:80/admin

### Configuration:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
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
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>meta</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">rtime=1798406104447,uid=26pbucpfxvgkmgciit35</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>net0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">name=eth0,bridge=vmbr0,hwaddr=BC:24:11:75:83:EE,ip=dhcp,type=veth</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>Start on boot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">yes</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-101-disk-1,size=5G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>startup</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">order=1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">adblock;community-script</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.cgroup2.devices.allow</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">c 10:200 rwm</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">/dev/net/tun dev/net/tun none bind,create=file</td></tr>
</tbody>
</table>

### Bind Mounts:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 17%;"><col style="width: 16%;"><col style="width: 21%;"><col style="width: 21%;"><col style="width: 25%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Mount</th><th style="text-align: left;">Type</th><th style="text-align: left;">Source</th><th style="text-align: left;">Target</th><th style="text-align: left;">Properties</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/net/tun</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/net/tun</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,create=file</td></tr>
</tbody>
</table>

### Resources:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Resource</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere;">Memory</td><td style="overflow-wrap: anywhere;">512MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Swap</td><td style="overflow-wrap: anywhere;">512MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk (rootfs)</td><td style="overflow-wrap: anywhere;">local-lvm:vm-101-disk-1</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Size (rootfs)</td><td style="overflow-wrap: anywhere;">size=5G</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Free percentage (rootfs)</td><td style="overflow-wrap: anywhere;">39.6 percent</td></tr>
<tr><td style="overflow-wrap: anywhere;">Startup</td><td style="overflow-wrap: anywhere;">order=1</td></tr>
<tr><td style="overflow-wrap: anywhere;">Privilege Mode</td><td style="overflow-wrap: anywhere;">Unprivileged</td></tr>
<tr><td style="overflow-wrap: anywhere;">Uptime</td><td style="overflow-wrap: anywhere;"> 20:14:11 up 1 day</td></tr>
</tbody>
</table>

### IP Addresses:
- `192.168.1.248/24`

## Container ID: 102

### Status:
`status: running`

### Service URL:
http://excalidraw:3000

### Configuration:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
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
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>Start on boot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">yes</td></tr>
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

### Bind Mounts:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 17%;"><col style="width: 16%;"><col style="width: 21%;"><col style="width: 21%;"><col style="width: 25%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Mount</th><th style="text-align: left;">Type</th><th style="text-align: left;">Source</th><th style="text-align: left;">Target</th><th style="text-align: left;">Properties</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">Bind Mount</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">none</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/serial/by-id</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/serial/by-id</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=dir</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/ttyUSB0</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/ttyUSB0</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/ttyUSB1</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/ttyUSB1</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/ttyACM0</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/ttyACM0</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/ttyACM1</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/ttyACM1</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/dri/renderD128</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/dri/renderD128</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/fb0</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/fb0</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/dri</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/dri</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=dir</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/net/tun</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/net/tun</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,create=file</td></tr>
</tbody>
</table>

### Resources:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Resource</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere;">Memory</td><td style="overflow-wrap: anywhere;">3072MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Swap</td><td style="overflow-wrap: anywhere;">768MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk (rootfs)</td><td style="overflow-wrap: anywhere;">local-lvm:vm-102-disk-1</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Size (rootfs)</td><td style="overflow-wrap: anywhere;">size=10G</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Free percentage (rootfs)</td><td style="overflow-wrap: anywhere;">37.5 percent</td></tr>
<tr><td style="overflow-wrap: anywhere;">Startup</td><td style="overflow-wrap: anywhere;">order=5</td></tr>
<tr><td style="overflow-wrap: anywhere;">Privilege Mode</td><td style="overflow-wrap: anywhere;">Privileged</td></tr>
<tr><td style="overflow-wrap: anywhere;">Uptime</td><td style="overflow-wrap: anywhere;"> 20:14:19 up 11 days</td></tr>
</tbody>
</table>

### IP Addresses:
- `192.168.1.74/24`
- `100.94.126.128/32`

## Container ID: 103

### Status:
`status: running`

### Service URL:
http://audiobookshelf:13378

### Configuration:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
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
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>Start on boot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">yes</td></tr>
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

### Bind Mounts:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 17%;"><col style="width: 16%;"><col style="width: 21%;"><col style="width: 21%;"><col style="width: 25%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Mount</th><th style="text-align: left;">Type</th><th style="text-align: left;">Source</th><th style="text-align: left;">Target</th><th style="text-align: left;">Properties</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">Bind Mount</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">none</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/serial/by-id</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/serial/by-id</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=dir</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/ttyUSB0</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/ttyUSB0</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/ttyUSB1</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/ttyUSB1</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/ttyACM0</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/ttyACM0</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/ttyACM1</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/ttyACM1</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/dri/renderD128</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/dri/renderD128</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/fb0</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/fb0</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/dri</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/dri</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=dir</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/net/tun</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/net/tun</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,create=file</td></tr>
</tbody>
</table>

### Resources:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Resource</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere;">Memory</td><td style="overflow-wrap: anywhere;">2048MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Swap</td><td style="overflow-wrap: anywhere;">512MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk (rootfs)</td><td style="overflow-wrap: anywhere;">local-lvm:vm-103-disk-1</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Size (rootfs)</td><td style="overflow-wrap: anywhere;">size=4G</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Free percentage (rootfs)</td><td style="overflow-wrap: anywhere;">45.2 percent</td></tr>
<tr><td style="overflow-wrap: anywhere;">Startup</td><td style="overflow-wrap: anywhere;">order=4,up=20</td></tr>
<tr><td style="overflow-wrap: anywhere;">Privilege Mode</td><td style="overflow-wrap: anywhere;">Privileged</td></tr>
<tr><td style="overflow-wrap: anywhere;">Uptime</td><td style="overflow-wrap: anywhere;"> 20:14:26 up 11 days</td></tr>
</tbody>
</table>

### IP Addresses:
- `192.168.1.180/24`
- `100.67.39.60/32`

## Container ID: 104

### Status:
`status: running`

### Service URL:
http://jellyfin:8096

### Configuration:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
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
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>Start on boot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">yes</td></tr>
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

### Bind Mounts:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 17%;"><col style="width: 16%;"><col style="width: 21%;"><col style="width: 21%;"><col style="width: 25%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Mount</th><th style="text-align: left;">Type</th><th style="text-align: left;">Source</th><th style="text-align: left;">Target</th><th style="text-align: left;">Properties</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">Bind Mount</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">none</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/serial/by-id</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/serial/by-id</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=dir</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/ttyUSB0</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/ttyUSB0</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/ttyUSB1</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/ttyUSB1</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/ttyACM0</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/ttyACM0</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/ttyACM1</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/ttyACM1</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/dri/renderD128</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/dri/renderD128</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/fb0</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/fb0</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/dri</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/dri</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=dir</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/net/tun</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/net/tun</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,create=file</td></tr>
</tbody>
</table>

### Resources:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Resource</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere;">Memory</td><td style="overflow-wrap: anywhere;">2048MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Swap</td><td style="overflow-wrap: anywhere;">512MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk (rootfs)</td><td style="overflow-wrap: anywhere;">local-lvm:vm-104-disk-0</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Size (rootfs)</td><td style="overflow-wrap: anywhere;">size=8G</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Free percentage (rootfs)</td><td style="overflow-wrap: anywhere;">43.2 percent</td></tr>
<tr><td style="overflow-wrap: anywhere;">Startup</td><td style="overflow-wrap: anywhere;">order=3,up=30</td></tr>
<tr><td style="overflow-wrap: anywhere;">Privilege Mode</td><td style="overflow-wrap: anywhere;">Privileged</td></tr>
<tr><td style="overflow-wrap: anywhere;">Uptime</td><td style="overflow-wrap: anywhere;"> 20:14:32 up 11 days</td></tr>
</tbody>
</table>

### IP Addresses:
- `192.168.1.203/24`
- `100.69.151.40/32`

## Container ID: 105

### Status:
`status: running`

### Configuration:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Setting</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>arch</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">amd64</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>cores</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>description</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"><div align='center'> <a href='https://community-scripts.org' target='_blank' rel='noopener noreferrer'> <img src='https://raw.githubusercontent.com/community-scripts/core/main/images/logo-description.png' alt='Community-Scripts' width='192' height='112' style='width:192px;height:112px;'/> </a> <h2 style='font-size: 24px; margin: 20px 0;'>step-ca LXC</h2> <p style='margin: 16px 0;'> <a href='https://community-scripts.org/donate' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%E2%9D%A4%EF%B8%8F-Sponsoring%20%26%20Donations-FF5E5B' alt='Sponsoring and donations' /> </a> </p> <p style='margin: 12px 0;'> <a href='https://community-scripts.org/scripts/step-ca' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%F0%9F%93%A6-Open%20Script%20Page-00617f' alt='Open script page' /> </a> </p> <span style='margin: 0 10px;'> <i class="fa fa-github fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>GitHub</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-comments fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/discussions' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Discussions</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-exclamation-circle fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/issues' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Issues</a> </span> </div></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>features</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">nesting=1,keyctl=1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>hostname</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">step-ca</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>memory</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>meta</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">ctime=1798332825,rtime=1798332825561,uid=l2uh7weyujelfmqpgnuo</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>net0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">name=eth0,bridge=vmbr0,hwaddr=BC:24:11:73:8A:27,ip=dhcp,type=veth</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>Start on boot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">yes</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-105-disk-0,size=2G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">acme-server;certificate-authority;community-script;pki</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Resources:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Resource</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere;">Memory</td><td style="overflow-wrap: anywhere;">512MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Swap</td><td style="overflow-wrap: anywhere;">512MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk (rootfs)</td><td style="overflow-wrap: anywhere;">local-lvm:vm-105-disk-0</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Size (rootfs)</td><td style="overflow-wrap: anywhere;">size=2G</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Free percentage (rootfs)</td><td style="overflow-wrap: anywhere;">47.9 percent</td></tr>
<tr><td style="overflow-wrap: anywhere;">Startup</td><td style="overflow-wrap: anywhere;"></td></tr>
<tr><td style="overflow-wrap: anywhere;">Privilege Mode</td><td style="overflow-wrap: anywhere;">Unprivileged</td></tr>
<tr><td style="overflow-wrap: anywhere;">Uptime</td><td style="overflow-wrap: anywhere;"> 20:14:39 up 6 days</td></tr>
</tbody>
</table>

### IP Addresses:
- `192.168.1.163/24`

## Container ID: 106

### Status:
`status: running`

### Service URL:
http://stirling-pdf:8080

### Configuration:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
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
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>Start on boot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">yes</td></tr>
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

### Bind Mounts:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 17%;"><col style="width: 16%;"><col style="width: 21%;"><col style="width: 21%;"><col style="width: 25%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Mount</th><th style="text-align: left;">Type</th><th style="text-align: left;">Source</th><th style="text-align: left;">Target</th><th style="text-align: left;">Properties</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">Bind Mount</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">none</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/serial/by-id</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/serial/by-id</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=dir</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/ttyUSB0</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/ttyUSB0</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/ttyUSB1</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/ttyUSB1</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/ttyACM0</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/ttyACM0</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/ttyACM1</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/ttyACM1</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/dri/renderD128</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/dri/renderD128</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/fb0</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/fb0</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=file</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/dri</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/dri</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,optional,create=dir</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>lxc.mount.entry</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">LXC Bind Entry</td><td style="overflow-wrap: anywhere; vertical-align: top;">/dev/net/tun</td><td style="overflow-wrap: anywhere; vertical-align: top;">dev/net/tun</td><td style="overflow-wrap: anywhere; vertical-align: top;">fstype=none, bind,create=file</td></tr>
</tbody>
</table>

### Resources:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Resource</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere;">Memory</td><td style="overflow-wrap: anywhere;">2048MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Swap</td><td style="overflow-wrap: anywhere;">512MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk (rootfs)</td><td style="overflow-wrap: anywhere;">local-lvm:vm-106-disk-0</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Size (rootfs)</td><td style="overflow-wrap: anywhere;">size=12G</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Free percentage (rootfs)</td><td style="overflow-wrap: anywhere;">50.2 percent</td></tr>
<tr><td style="overflow-wrap: anywhere;">Startup</td><td style="overflow-wrap: anywhere;"></td></tr>
<tr><td style="overflow-wrap: anywhere;">Privilege Mode</td><td style="overflow-wrap: anywhere;">Privileged</td></tr>
<tr><td style="overflow-wrap: anywhere;">Uptime</td><td style="overflow-wrap: anywhere;"> 20:14:46 up 11 days</td></tr>
</tbody>
</table>

### IP Addresses:
- `192.168.1.186/24`
- `100.80.57.104/32`

## Container ID: 108

### Status:
`status: running`

### Configuration:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Setting</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>arch</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">amd64</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>cores</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">2</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>description</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;"><div align='center'> <a href='https://community-scripts.org' target='_blank' rel='noopener noreferrer'> <img src='https://raw.githubusercontent.com/community-scripts/core/main/images/logo-description.png' alt='Community-Scripts' width='192' height='112' style='width:192px;height:112px;'/> </a> <h2 style='font-size: 24px; margin: 20px 0;'>Homepage LXC</h2> <p style='margin: 16px 0;'> <a href='https://community-scripts.org/donate' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%E2%9D%A4%EF%B8%8F-Sponsoring%20%26%20Donations-FF5E5B' alt='Sponsoring and donations' /> </a> </p> <p style='margin: 12px 0;'> <a href='https://community-scripts.org/scripts/homepage' target='_blank' rel='noopener noreferrer'> <img src='https://img.shields.io/badge/%F0%9F%93%A6-Open%20Script%20Page-00617f' alt='Open script page' /> </a> </p> <span style='margin: 0 10px;'> <i class="fa fa-github fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>GitHub</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-comments fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/discussions' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Discussions</a> </span> <span style='margin: 0 10px;'> <i class="fa fa-exclamation-circle fa-fw" style="color: #f5f5f5;"></i> <a href='https://github.com/community-scripts/ProxmoxVE/issues' target='_blank' rel='noopener noreferrer' style='text-decoration: none; color: #00617f;'>Issues</a> </span> </div></td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>features</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">nesting=1,keyctl=1</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>hostname</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">homepage</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>memory</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">4096</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>meta</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">ctime=1798846670,rtime=1798846670840,uid=274mqdbij5jyzts7wsk6</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>net0</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">name=eth0,bridge=vmbr0,hwaddr=BC:24:11:A1:01:E5,ip=dhcp,type=veth</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>Start on boot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">yes</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-108-disk-0,size=6G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;dashboard</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Resources:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Resource</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere;">Memory</td><td style="overflow-wrap: anywhere;">4096MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Swap</td><td style="overflow-wrap: anywhere;">512MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk (rootfs)</td><td style="overflow-wrap: anywhere;">local-lvm:vm-108-disk-0</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Size (rootfs)</td><td style="overflow-wrap: anywhere;">size=6G</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Free percentage (rootfs)</td><td style="overflow-wrap: anywhere;">48.4 percent</td></tr>
<tr><td style="overflow-wrap: anywhere;">Startup</td><td style="overflow-wrap: anywhere;"></td></tr>
<tr><td style="overflow-wrap: anywhere;">Privilege Mode</td><td style="overflow-wrap: anywhere;">Unprivileged</td></tr>
<tr><td style="overflow-wrap: anywhere;">Uptime</td><td style="overflow-wrap: anywhere;"> 20:14:53 up  1:36</td></tr>
</tbody>
</table>

### IP Addresses:
- `192.168.1.64/24`

## Container ID: 109

### Status:
`status: running`

### Service URL:
http://qbittorrent:8090

### Configuration:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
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
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>Start on boot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">yes</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-109-disk-0,size=8G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;torrent</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Bind Mounts:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 17%;"><col style="width: 16%;"><col style="width: 21%;"><col style="width: 21%;"><col style="width: 25%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Mount</th><th style="text-align: left;">Type</th><th style="text-align: left;">Source</th><th style="text-align: left;">Target</th><th style="text-align: left;">Properties</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">Bind Mount</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">none</td></tr>
</tbody>
</table>

### Resources:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Resource</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere;">Memory</td><td style="overflow-wrap: anywhere;">2048MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Swap</td><td style="overflow-wrap: anywhere;">512MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk (rootfs)</td><td style="overflow-wrap: anywhere;">local-lvm:vm-109-disk-0</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Size (rootfs)</td><td style="overflow-wrap: anywhere;">size=8G</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Free percentage (rootfs)</td><td style="overflow-wrap: anywhere;">11.0 percent</td></tr>
<tr><td style="overflow-wrap: anywhere;">Startup</td><td style="overflow-wrap: anywhere;"></td></tr>
<tr><td style="overflow-wrap: anywhere;">Privilege Mode</td><td style="overflow-wrap: anywhere;">Unprivileged</td></tr>
<tr><td style="overflow-wrap: anywhere;">Uptime</td><td style="overflow-wrap: anywhere;"> 20:14:59 up 11 days</td></tr>
</tbody>
</table>

### IP Addresses:
- `192.168.1.45/24`

## Container ID: 111

### Status:
`status: running`

### Service URL:
http://espconnect:443

### Configuration:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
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
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>Start on boot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">yes</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-111-disk-0,size=4G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;esp32;flash;iot</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Resources:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Resource</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere;">Memory</td><td style="overflow-wrap: anywhere;">512MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Swap</td><td style="overflow-wrap: anywhere;">512MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk (rootfs)</td><td style="overflow-wrap: anywhere;">local-lvm:vm-111-disk-0</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Size (rootfs)</td><td style="overflow-wrap: anywhere;">size=4G</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Free percentage (rootfs)</td><td style="overflow-wrap: anywhere;">20.1 percent</td></tr>
<tr><td style="overflow-wrap: anywhere;">Startup</td><td style="overflow-wrap: anywhere;"></td></tr>
<tr><td style="overflow-wrap: anywhere;">Privilege Mode</td><td style="overflow-wrap: anywhere;">Unprivileged</td></tr>
<tr><td style="overflow-wrap: anywhere;">Uptime</td><td style="overflow-wrap: anywhere;"> 20:15:06 up 11 days</td></tr>
</tbody>
</table>

### IP Addresses:
- `192.168.1.34/24`

## Container ID: 112

### Status:
`status: running`

### Service URL:
http://metube:8081

### Configuration:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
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
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>Start on boot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">yes</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-112-disk-0,size=10G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;media;youtube</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Bind Mounts:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 17%;"><col style="width: 16%;"><col style="width: 21%;"><col style="width: 21%;"><col style="width: 25%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Mount</th><th style="text-align: left;">Type</th><th style="text-align: left;">Source</th><th style="text-align: left;">Target</th><th style="text-align: left;">Properties</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">Bind Mount</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">none</td></tr>
</tbody>
</table>

### Resources:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Resource</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere;">Memory</td><td style="overflow-wrap: anywhere;">2048MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Swap</td><td style="overflow-wrap: anywhere;">512MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk (rootfs)</td><td style="overflow-wrap: anywhere;">local-lvm:vm-112-disk-0</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Size (rootfs)</td><td style="overflow-wrap: anywhere;">size=10G</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Free percentage (rootfs)</td><td style="overflow-wrap: anywhere;">34.5 percent</td></tr>
<tr><td style="overflow-wrap: anywhere;">Startup</td><td style="overflow-wrap: anywhere;"></td></tr>
<tr><td style="overflow-wrap: anywhere;">Privilege Mode</td><td style="overflow-wrap: anywhere;">Unprivileged</td></tr>
<tr><td style="overflow-wrap: anywhere;">Uptime</td><td style="overflow-wrap: anywhere;"> 20:15:12 up 11 days</td></tr>
</tbody>
</table>

### IP Addresses:
- `192.168.1.247/24`

## Container ID: 113

### Status:
`status: stopped`

### Configuration:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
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
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>Start on boot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">no</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">fedora</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-113-disk-0,size=8G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;os</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Bind Mounts:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 17%;"><col style="width: 16%;"><col style="width: 21%;"><col style="width: 21%;"><col style="width: 25%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Mount</th><th style="text-align: left;">Type</th><th style="text-align: left;">Source</th><th style="text-align: left;">Target</th><th style="text-align: left;">Properties</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">Bind Mount</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">none</td></tr>
</tbody>
</table>

### Resources:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Resource</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere;">Memory</td><td style="overflow-wrap: anywhere;">1024MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Swap</td><td style="overflow-wrap: anywhere;">512MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk (rootfs)</td><td style="overflow-wrap: anywhere;">local-lvm:vm-113-disk-0</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Size (rootfs)</td><td style="overflow-wrap: anywhere;">size=8G</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Free percentage (rootfs)</td><td style="overflow-wrap: anywhere;">16.1 percent</td></tr>
<tr><td style="overflow-wrap: anywhere;">Startup</td><td style="overflow-wrap: anywhere;"></td></tr>
<tr><td style="overflow-wrap: anywhere;">Privilege Mode</td><td style="overflow-wrap: anywhere;">Unprivileged</td></tr>
<tr><td style="overflow-wrap: anywhere;">Uptime</td><td style="overflow-wrap: anywhere;"></td></tr>
</tbody>
</table>

### IP Addresses:
- Container not running

## Container ID: 114

### Status:
`status: stopped`

### Service URL:
http://semaphore:3000

### Configuration:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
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
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>Start on boot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">no</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">ubuntu</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-114-disk-0,size=4G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;dev_ops</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Bind Mounts:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 17%;"><col style="width: 16%;"><col style="width: 21%;"><col style="width: 21%;"><col style="width: 25%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Mount</th><th style="text-align: left;">Type</th><th style="text-align: left;">Source</th><th style="text-align: left;">Target</th><th style="text-align: left;">Properties</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">Bind Mount</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">none</td></tr>
</tbody>
</table>

### Resources:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Resource</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere;">Memory</td><td style="overflow-wrap: anywhere;">2048MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Swap</td><td style="overflow-wrap: anywhere;">512MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk (rootfs)</td><td style="overflow-wrap: anywhere;">local-lvm:vm-114-disk-0</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Size (rootfs)</td><td style="overflow-wrap: anywhere;">size=4G</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Free percentage (rootfs)</td><td style="overflow-wrap: anywhere;">45.3 percent</td></tr>
<tr><td style="overflow-wrap: anywhere;">Startup</td><td style="overflow-wrap: anywhere;"></td></tr>
<tr><td style="overflow-wrap: anywhere;">Privilege Mode</td><td style="overflow-wrap: anywhere;">Unprivileged</td></tr>
<tr><td style="overflow-wrap: anywhere;">Uptime</td><td style="overflow-wrap: anywhere;"></td></tr>
</tbody>
</table>

### IP Addresses:
- Container not running

## Container ID: 115

### Status:
`status: running`

### Service URL:
http://n8n:5678

### Configuration:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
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
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>Start on boot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">yes</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-115-disk-0,size=20G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">automation;community-script</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Bind Mounts:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 17%;"><col style="width: 16%;"><col style="width: 21%;"><col style="width: 21%;"><col style="width: 25%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Mount</th><th style="text-align: left;">Type</th><th style="text-align: left;">Source</th><th style="text-align: left;">Target</th><th style="text-align: left;">Properties</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">Bind Mount</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">none</td></tr>
</tbody>
</table>

### Resources:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Resource</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere;">Memory</td><td style="overflow-wrap: anywhere;">2048MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Swap</td><td style="overflow-wrap: anywhere;">512MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk (rootfs)</td><td style="overflow-wrap: anywhere;">local-lvm:vm-115-disk-0</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Size (rootfs)</td><td style="overflow-wrap: anywhere;">size=20G</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Free percentage (rootfs)</td><td style="overflow-wrap: anywhere;">24.0 percent</td></tr>
<tr><td style="overflow-wrap: anywhere;">Startup</td><td style="overflow-wrap: anywhere;"></td></tr>
<tr><td style="overflow-wrap: anywhere;">Privilege Mode</td><td style="overflow-wrap: anywhere;">Unprivileged</td></tr>
<tr><td style="overflow-wrap: anywhere;">Uptime</td><td style="overflow-wrap: anywhere;"> 20:15:32 up 11 days</td></tr>
</tbody>
</table>

### IP Addresses:
- `192.168.1.241/24`

## Container ID: 116

### Status:
`status: stopped`

### Service URL:
http://convertx:3000

### Configuration:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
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
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>Start on boot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">no</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-116-disk-0,size=20G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;converter</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Bind Mounts:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 17%;"><col style="width: 16%;"><col style="width: 21%;"><col style="width: 21%;"><col style="width: 25%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Mount</th><th style="text-align: left;">Type</th><th style="text-align: left;">Source</th><th style="text-align: left;">Target</th><th style="text-align: left;">Properties</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>mp0</strong></td><td style="overflow-wrap: anywhere; vertical-align: top;">Bind Mount</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">/data</td><td style="overflow-wrap: anywhere; vertical-align: top;">none</td></tr>
</tbody>
</table>

### Resources:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Resource</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere;">Memory</td><td style="overflow-wrap: anywhere;">4096MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Swap</td><td style="overflow-wrap: anywhere;">512MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk (rootfs)</td><td style="overflow-wrap: anywhere;">local-lvm:vm-116-disk-0</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Size (rootfs)</td><td style="overflow-wrap: anywhere;">size=20G</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Free percentage (rootfs)</td><td style="overflow-wrap: anywhere;">29.7 percent</td></tr>
<tr><td style="overflow-wrap: anywhere;">Startup</td><td style="overflow-wrap: anywhere;"></td></tr>
<tr><td style="overflow-wrap: anywhere;">Privilege Mode</td><td style="overflow-wrap: anywhere;">Unprivileged</td></tr>
<tr><td style="overflow-wrap: anywhere;">Uptime</td><td style="overflow-wrap: anywhere;"></td></tr>
</tbody>
</table>

### IP Addresses:
- Container not running

## Container ID: 119

### Status:
`status: running`

### Service URL:
http://homebridge:8581

### Configuration:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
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
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>Start on boot</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">yes</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>ostype</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">debian</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>rootfs</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">local-lvm:vm-119-disk-0,size=4G</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>swap</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">512</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>tags</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">community-script;homekit;smarthome</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>timezone</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">America/New_York</td></tr>
<tr><td style="overflow-wrap: anywhere; vertical-align: top;"><strong>unprivileged</strong></td><td style="overflow-wrap: anywhere; word-break: break-word; vertical-align: top;">1</td></tr>
</tbody>
</table>

### Resources:
<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 32%;"><col style="width: 68%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Resource</th><th style="text-align: left;">Value</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere;">Memory</td><td style="overflow-wrap: anywhere;">1024MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Swap</td><td style="overflow-wrap: anywhere;">512MB</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk (rootfs)</td><td style="overflow-wrap: anywhere;">local-lvm:vm-119-disk-0</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Size (rootfs)</td><td style="overflow-wrap: anywhere;">size=4G</td></tr>
<tr><td style="overflow-wrap: anywhere;">Disk Free percentage (rootfs)</td><td style="overflow-wrap: anywhere;">47.3 percent</td></tr>
<tr><td style="overflow-wrap: anywhere;">Startup</td><td style="overflow-wrap: anywhere;"></td></tr>
<tr><td style="overflow-wrap: anywhere;">Privilege Mode</td><td style="overflow-wrap: anywhere;">Unprivileged</td></tr>
<tr><td style="overflow-wrap: anywhere;">Uptime</td><td style="overflow-wrap: anywhere;"> 20:15:45 up 11 days</td></tr>
</tbody>
</table>

### IP Addresses:
- `192.168.1.126/24`

## Host Disk Space Summary

<table style="display: table; width: 100%; max-width: 94ch; table-layout: fixed; box-sizing: border-box; border-collapse: collapse;">
<colgroup><col style="width: 22%;"><col style="width: 8%;"><col style="width: 8%;"><col style="width: 10%;"><col style="width: 6%;"><col style="width: 46%;"></colgroup>
<thead>
<tr><th style="text-align: left;">Filesystem</th><th style="text-align: right;">Size</th><th style="text-align: right;">Used</th><th style="text-align: right;">Available</th><th style="text-align: right;">Use</th><th style="text-align: left;">Mounted on</th></tr>
</thead>
<tbody>
<tr><td style="overflow-wrap: anywhere;">udev</td><td style="text-align: right; overflow-wrap: anywhere;">16G</td><td style="text-align: right; overflow-wrap: anywhere;">0</td><td style="text-align: right; overflow-wrap: anywhere;">16G</td><td style="text-align: right; overflow-wrap: anywhere;">0%</td><td style="overflow-wrap: anywhere;">/dev</td></tr>
<tr><td style="overflow-wrap: anywhere;">tmpfs</td><td style="text-align: right; overflow-wrap: anywhere;">3.1G</td><td style="text-align: right; overflow-wrap: anywhere;">3.3M</td><td style="text-align: right; overflow-wrap: anywhere;">3.1G</td><td style="text-align: right; overflow-wrap: anywhere;">1%</td><td style="overflow-wrap: anywhere;">/run</td></tr>
<tr><td style="overflow-wrap: anywhere;">/dev/mapper/pve-root</td><td style="text-align: right; overflow-wrap: anywhere;">94G</td><td style="text-align: right; overflow-wrap: anywhere;">26G</td><td style="text-align: right; overflow-wrap: anywhere;">64G</td><td style="text-align: right; overflow-wrap: anywhere;">29%</td><td style="overflow-wrap: anywhere;">/</td></tr>
<tr><td style="overflow-wrap: anywhere;">tmpfs</td><td style="text-align: right; overflow-wrap: anywhere;">16G</td><td style="text-align: right; overflow-wrap: anywhere;">71M</td><td style="text-align: right; overflow-wrap: anywhere;">16G</td><td style="text-align: right; overflow-wrap: anywhere;">1%</td><td style="overflow-wrap: anywhere;">/dev/shm</td></tr>
<tr><td style="overflow-wrap: anywhere;">efivarfs</td><td style="text-align: right; overflow-wrap: anywhere;">128K</td><td style="text-align: right; overflow-wrap: anywhere;">46K</td><td style="text-align: right; overflow-wrap: anywhere;">78K</td><td style="text-align: right; overflow-wrap: anywhere;">37%</td><td style="overflow-wrap: anywhere;">/sys/firmware/efi/efivars</td></tr>
<tr><td style="overflow-wrap: anywhere;">tmpfs</td><td style="text-align: right; overflow-wrap: anywhere;">5.0M</td><td style="text-align: right; overflow-wrap: anywhere;">0</td><td style="text-align: right; overflow-wrap: anywhere;">5.0M</td><td style="text-align: right; overflow-wrap: anywhere;">0%</td><td style="overflow-wrap: anywhere;">/run/lock</td></tr>
<tr><td style="overflow-wrap: anywhere;">tmpfs</td><td style="text-align: right; overflow-wrap: anywhere;">1.0M</td><td style="text-align: right; overflow-wrap: anywhere;">0</td><td style="text-align: right; overflow-wrap: anywhere;">1.0M</td><td style="text-align: right; overflow-wrap: anywhere;">0%</td><td style="overflow-wrap: anywhere;">/run/credentials/systemd-journald.service</td></tr>
<tr><td style="overflow-wrap: anywhere;">tmpfs</td><td style="text-align: right; overflow-wrap: anywhere;">16G</td><td style="text-align: right; overflow-wrap: anywhere;">84K</td><td style="text-align: right; overflow-wrap: anywhere;">16G</td><td style="text-align: right; overflow-wrap: anywhere;">1%</td><td style="overflow-wrap: anywhere;">/tmp</td></tr>
<tr><td style="overflow-wrap: anywhere;">/dev/sda2</td><td style="text-align: right; overflow-wrap: anywhere;">1022M</td><td style="text-align: right; overflow-wrap: anywhere;">9.1M</td><td style="text-align: right; overflow-wrap: anywhere;">1013M</td><td style="text-align: right; overflow-wrap: anywhere;">1%</td><td style="overflow-wrap: anywhere;">/boot/efi</td></tr>
<tr><td style="overflow-wrap: anywhere;">data</td><td style="text-align: right; overflow-wrap: anywhere;">1.9T</td><td style="text-align: right; overflow-wrap: anywhere;">902G</td><td style="text-align: right; overflow-wrap: anywhere;">944G</td><td style="text-align: right; overflow-wrap: anywhere;">49%</td><td style="overflow-wrap: anywhere;">/data</td></tr>
<tr><td style="overflow-wrap: anywhere;">/dev/fuse</td><td style="text-align: right; overflow-wrap: anywhere;">128M</td><td style="text-align: right; overflow-wrap: anywhere;">64K</td><td style="text-align: right; overflow-wrap: anywhere;">128M</td><td style="text-align: right; overflow-wrap: anywhere;">1%</td><td style="overflow-wrap: anywhere;">/etc/pve</td></tr>
<tr><td style="overflow-wrap: anywhere;">tmpfs</td><td style="text-align: right; overflow-wrap: anywhere;">1.0M</td><td style="text-align: right; overflow-wrap: anywhere;">0</td><td style="text-align: right; overflow-wrap: anywhere;">1.0M</td><td style="text-align: right; overflow-wrap: anywhere;">0%</td><td style="overflow-wrap: anywhere;">/run/credentials/getty@tty1.service</td></tr>
<tr><td style="overflow-wrap: anywhere;">tmpfs</td><td style="text-align: right; overflow-wrap: anywhere;">3.1G</td><td style="text-align: right; overflow-wrap: anywhere;">4.0K</td><td style="text-align: right; overflow-wrap: anywhere;">3.1G</td><td style="text-align: right; overflow-wrap: anywhere;">1%</td><td style="overflow-wrap: anywhere;">/run/user/0</td></tr>
</tbody>
</table>

