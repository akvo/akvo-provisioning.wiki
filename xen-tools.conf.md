```
# virtual disks will live here
dir = /xen

install-method = debootstrap

# these are the default settings for guests which you'll probably
# override when you actually create it
size    = 20Gb
memory  = 512Mb
swap    = 512Mb
fs      = ext3

# this sets all guests up to use Ubuntu 12.04
dist    = precise
image   = sparse

# the gateway IP here MUST be the IP address of your host machine,
# and the netmask and broadcast addresses should match the output
# for eth0 when you run `ifconfig`
gateway   = __IP_ADDRESS__
netmask   = __NETMASK__
broadcast = __IP_ADDRESS__

# prompt for a root password when creating a guest
passwd = 1

kernel = /boot/vmlinuz-`uname -r`
initrd = /boot/initrd.img-`uname -r`
arch = amd64

# german mirror to download ubuntu, as this server is in germany
mirror = http://de.archive.ubuntu.com/ubuntu

ext3_options     = noatime,nodiratime,errors=remount-ro
ext2_options     = noatime,nodiratime,errors=remount-ro
xfs_options      = defaults
reiserfs_options = defaults
btrfs_options    = defaults

# auto boot new guests
boot = 1

serial_device = hvc0
disk_device = xvda
```