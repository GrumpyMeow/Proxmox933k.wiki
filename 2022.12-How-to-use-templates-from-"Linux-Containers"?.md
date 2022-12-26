On this page there are many LXC templates made available: [https://uk.lxd.images.canonical.com/](https://uk.lxd.images.canonical.com/)

1. Open in browser: [https://uk.lxd.images.canonical.com/images/](https://uk.lxd.images.canonical.com/images/)
1. Navigate to the distro/version you want to use
1. Copy the link of the `rootfs.tar.xz` file

1. Open terminal on your Proxmox host
1. `cd /var/lib/vz/template/cache`
1. Download the file, example: `wget -O ubuntu-xenial-20221214.tar.xz https://uk.lxd.images.canonical.com/images/ubuntu/xenial/amd64/default/20221214_07:43/rootfs.tar.xz`