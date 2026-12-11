---
tags:
  - Arch
  - Linux
  - VM
---
## Install
#### Update
``` bash
sudo pacman -Sy
```
#### Install virt-manager and necessary packages
``` bash
sudo pacman -S libvirt dnsmasq qemu-desktop virt-manager
```
#### Add user to the libvirt group
``` bash
sudo usermod -aG libvirt $USER
```
#### Add or modify libvirtd configuration
/etc/libvirt/libvirtd.conf
``` bash
unix_sock_group = "libvirt"
unix_sock_ro_perms = "0770"
```
#### GUI
Before running Virt-Manager in GUI mode, start the libvirt daemon
``` bash
sudo systemctl start libvirtd
```

## Network
Check if default network is running:
``` bash
sudo virsh net-list --all
```

If default network is not running use:
``` bash
sudo virsh net-start default
```

To make default network autostart use:
``` bash
sudo virsh net-autostart default
```