[https://waydro.id/](https://waydro.id/)
[https://docs.waydro.id/usage/install-on-desktops](https://docs.waydro.id/usage/install-on-desktops)

Create container
1. Choose in Promox to create a container
1. Choose a Debian 11 template.

In terminal:
1. `apt install curl ca-certificates -y`
1. `export DISTRO="bullseye"`
1. 
   ```
   curl --proto '=https' --tlsv1.2 -Sf https://repo.waydro.id/waydroid.gpg --output /usr/share/keyrings/waydroid.gpg
   echo "deb [signed-by=/usr/share/keyrings/waydroid.gpg] https://repo.waydro.id/ $DISTRO main" | tee /etc/apt/sources.list.d/waydroid.list
   apt update
   ```
1. `apt install waydroid -y`



root@waydroid:~# waydroid container start
ERROR: WayDroid is not initialized, run "waydroid init"
root@waydroid:~# waydroid init
[08:18:47] Failed to load binder driver
[08:18:47] modprobe: FATAL: Module binder_linux not found in directory /lib/modules/5.15.83-1-pve
[08:18:47] ERROR: Binder node "binder" for waydroid not found
[08:18:47] See also: <https://github.com/waydroid>
Run 'waydroid log' for details.


https://github.com/lxc/lxc/issues/4083

https://sourceforge.net/projects/waydroid/

http://download.proxmox.com/images/system/

alpine v3.17 template:
* http://download.proxmox.com/images/system/alpine-3.17-default_20221129_amd64.tar.xz
* Extract template has folders: bin, dev, etc, root, etc.
* lineage-18.1-20221217-GAPPS-waydroid_x86_64-system.zip
* Extract zip has folders: system.img > extract > android file system.

https://github.com/waydroid/waydroid/blob/main/tools/helpers/lxc.py