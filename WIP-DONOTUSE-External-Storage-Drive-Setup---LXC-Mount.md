THIS GUIDE IS CURRENTLY A WIP. DO NOT USE UNTIL THIS NOTICE DISAPPEARS

This guide will cover the scenario where you want to add an external drive to your Proxmox host. For instance, you may want to mount a storage drive to be used as a media drive you can mount to Plex. There is different setup required depending on the state of your drive and the LXCs.

# Passing a Blank Disk To a Privileged Container

Only use these instructions if your disk is either blank or is safe to be wiped. Do NOT use these steps is you have existing data on the drive.

## Mounting to Proxmox

1. Connect your drive up to your Proxmox host.
2. Head to the PVE > Disks section in Proxmox. Make note of the device path. For example, in my case the device path is `/dev/sdb`
3. Select the disk and click on the "Wipe Disk" button. This will delete any data stored on the disk.
4. Go to PVE > Shell and enter the command `mkfs.ext4 /dev/sdb`. Make sure the path you use is the same one you found in step 2. This will set up the drive as an ext4
5. Create the folder path you want to create. In this example we will create a folder in /mnt called media so the folder path will be /mt/media. Enter the command `mkdir /mnt/media`
6. Enter the command `mount /dev/sdb /mnt/media` to create the mountpoint. This command in particular will mount the `/dev/sdb` drive (make sure this is the same path for your drive you got in step 2) to the mountpoint `/mnt/media` (make sure this is the same folder path you created in step 5). You can change the mountpoint name to something else. it doesn't need to be `media`. You can also unmount it again later if you need by entering `umount /mnt/media`

## Mounting to a Container (Privileged)

The drive is now configured to be used in Proxmox and you can access it via its mountpoint. However, you still need to pass through the drive to your LXCs. Please be aware that the following instructions are for mounting to a privileged container. The setup is different if providing access to an unprivileged container.

1. Identify the container ID for the container you wish to mount the drive to. For the purpose of this setup, we will be mounting to container 101.
2. Enter PVE > Shell
3. Enter the command `nano /etc/pve/lxc/101.conf`, substitute `101` in the command for your container id you found in step 1.
4. Add the following to the bottom of the file. This will mount the mountpoint from the host (on the left), to the location (on the right) in the container
`mp0: /mnt/media,mp=/media`
5. Save your changes to the file and boot up your container. Browse to the folder you selected to mount, in this case /media, and you should be able to see all your files

