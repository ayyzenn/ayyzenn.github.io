---
title: "Gentoo Install: What I Did on My Laptop"
description: "How I installed Gentoo on my laptop from the minimal ISO, from partitioning to the first reboot, step by step."
author: "Saad"
date: 2022-12-03
tags: ["gentoo", "linux", "openrc"]
categories: ["Others"]
---

## Why I Installed Gentoo

- **Processor:** Intel Core i5 4th Gen (4 cores)
- **RAM:** 8GB
- **Storage:** 256GB SSD

I’ll be using the **Minimal ISO** because I like full control over my system, but if you prefer a GUI installer, that’s totally fine too!

This guide uses **UEFI**, **OpenRC** and **GRUB**. If you want systemd instead, the steps are mostly the same, but you need the systemd stage3 and profile, and the service commands are different. When in doubt, check the [Gentoo Handbook (AMD64)](https://wiki.gentoo.org/wiki/Handbook:AMD64).

---

## Step 1: Grab the Gentoo ISO

Head over to [Gentoo’s downloads page](https://www.gentoo.org/downloads/) and download the ISO. You’ll see two options:
- **GUI Installer** (the LiveGUI ISO, if you want an easier time)
- **Minimal (CLI) Installer** (if you want to go full pro mode)

For this guide, we’re going **Minimal**. Write it to a USB, boot from it in UEFI mode, and let’s get our hands dirty!

### Get Online

You need internet in the live environment. Ethernet usually works on its own. For Wi-Fi, run the setup tool:
```bash
net-setup
```

Check that it works:
```bash
ping -c 3 gentoo.org
```

---

## Step 2: Setting Up the Disk

> [!WARNING]
> Partitioning wipes the disk. Back up anything you care about first, and double-check the disk name. On NVMe drives it's something like `/dev/nvme0n1` (partitions `/dev/nvme0n1p1`, `/dev/nvme0n1p2`) instead of `/dev/sda`.

Check your available disks:
```bash
lsblk
```

Partition your disk (choose the **gpt** label):
```bash
cfdisk /dev/sda
```

You need two partitions:
- `/dev/sda1`: around 1GB, type **EFI System** (this is `/boot`)
- `/dev/sda2`: the rest, type **Linux filesystem** (this is `/`)

Format the partitions:
```bash
mkfs.fat -F 32 /dev/sda1
mkfs.ext4 /dev/sda2
```

Mount the partitions:
```bash
mkdir -p /mnt/gentoo
mount /dev/sda2 /mnt/gentoo
mkdir -p /mnt/gentoo/boot
mount /dev/sda1 /mnt/gentoo/boot
```

---

## Step 3: Getting Stage 3 Ready

Make sure the date and time are right (a wrong clock breaks downloads and builds):
```bash
date
chronyd -q
```

Go into the mount point so the tarball downloads there:
```bash
cd /mnt/gentoo
```

Download the latest Stage 3 tarball:
```bash
links https://www.gentoo.org/downloads/mirrors/
```

Pick a mirror, then go to `releases/amd64/autobuilds/` and download the **stage3-amd64-openrc** tarball (the `.tar.xz` file). The stage3 has to match the profile you pick later: OpenRC stage3 with an OpenRC profile, systemd stage3 with a systemd profile.

Extract it:
```bash
tar xpvf stage3-*.tar.xz --xattrs-include='*.*' --numeric-owner -C /mnt/gentoo
```

Copy your network settings (DNS) so the internet works inside the chroot:
```bash
cp --dereference /etc/resolv.conf /mnt/gentoo/etc/
```

---

## Step 4: Mounting System Directories

```bash
mount --types proc /proc /mnt/gentoo/proc
mount --rbind /sys /mnt/gentoo/sys
mount --make-rslave /mnt/gentoo/sys
mount --rbind /dev /mnt/gentoo/dev
mount --make-rslave /mnt/gentoo/dev
mount --bind /run /mnt/gentoo/run
mount --make-slave /mnt/gentoo/run
```

---

## Step 5: Entering the Gentoo World

```bash
chroot /mnt/gentoo /bin/bash
source /etc/profile
export PS1="(chroot) ${PS1}"
```

Boom! You’re now inside Gentoo. Feels good, right?

---

## Step 6: Syncing and Configuring the System

First, sync the package repository (only once is needed):
```bash
emerge-webrsync
```

Pick a profile. List them first:
```bash
eselect profile list
```

Then set the number of the profile you want from that list. The number changes between releases, so don't copy mine. For this guide, pick the plain `default/linux/amd64/<version> (stable)` one, which is OpenRC (not one with `systemd` in the name):
```bash
eselect profile set <number>
```

Tweak your `make.conf` file:
```bash
nano /etc/portage/make.conf
```
Example settings:
```bash
COMMON_FLAGS="-march=native -O2 -pipe"
MAKEOPTS="-j4"   # number of CPU cores
```

Update everything:
```bash
emerge -vuDN @world  # Grab a coffee, this takes a while (12hrs for me)
```

Clean up the mess:
```bash
emerge --depclean
```

### Timezone

Set your timezone (replace `Europe/London` with yours, they are listed in `/usr/share/zoneinfo`):
```bash
ln -sf ../usr/share/zoneinfo/Europe/London /etc/localtime
```

### Locale

Uncomment the locales you want (for example `en_US.UTF-8 UTF-8`):
```bash
nano /etc/locale.gen
```

Generate them and set one as default:
```bash
locale-gen
eselect locale list
eselect locale set <number>
env-update && source /etc/profile && export PS1="(chroot) ${PS1}"
```

Set up pinentry (only if you have `pinentry-gnome3` installed, otherwise skip this):
```bash
eselect pinentry set pinentry-gnome3
```

---

## Step 7: Installing Firmware and the Kernel

### Firmware

Accept the firmware license, then install firmware (needed for Wi-Fi, GPU, etc.) and Intel microcode:
```bash
echo "sys-kernel/linux-firmware linux-fw-redistributable" >> /etc/portage/package.license
emerge sys-kernel/linux-firmware
emerge sys-firmware/intel-microcode   # Intel CPUs only
```

### Kernel

There are two ways. Pick **one**.

**Option A: prebuilt kernel (easy path).** This installs a ready-made kernel and an initramfs:
```bash
mkdir -p /etc/portage/package.use
echo "sys-kernel/installkernel dracut" >> /etc/portage/package.use/installkernel
emerge sys-kernel/gentoo-kernel-bin
```

**Option B: what I did, gentoo-sources with Genkernel.** Install the kernel sources:
```bash
emerge sys-kernel/gentoo-sources
```

Point `/usr/src/linux` to the kernel you just installed:
```bash
eselect kernel list
eselect kernel set 1   # use the number from the list
```

Install Genkernel and build the kernel:
```bash
emerge sys-kernel/genkernel
genkernel all
```

### Some Useful Tools

```bash
emerge app-admin/sysklogd sys-process/cronie app-admin/sudo app-misc/fastfetch
```

`neofetch` is no longer in the Gentoo repository, so install `fastfetch` instead. It does the same thing.

---

## Step 8: Fstab Configuration

Edit `/etc/fstab`:
```bash
nano /etc/fstab
```
Set up your partitions with UUIDs (find them using `blkid`):
```text
UUID=<your-root-uuid>   /       ext4    defaults,noatime    0 1
UUID=<your-boot-uuid>   /boot   vfat    defaults            0 2
```
Test it:
```bash
mount -a
```

---

## Step 9: Installing and Configuring the Bootloader

Tell Portage to build GRUB for 64-bit EFI, then install it:
```bash
echo 'GRUB_PLATFORMS="efi-64"' >> /etc/portage/make.conf
emerge sys-boot/grub
```

Install GRUB to the EFI partition and generate the config:
```bash
grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=Gentoo
grub-mkconfig -o /boot/grub/grub.cfg
```

Check that `grub-mkconfig` found your kernel (it prints a `Found linux image` line). If it didn't, go back to Step 7.

Set your hostname:
```bash
echo "gentoo" > /etc/hostname
```

Set a root password:
```bash
passwd
```

---

## Step 10: Creating a User Account

Create a user (in the `wheel` group so it can use sudo):
```bash
groupadd mail
mkdir -p /var/spool/mail
touch /var/spool/mail/yourusername
chmod 660 /var/spool/mail/yourusername
useradd -m -G wheel,mail -s /bin/bash yourusername
passwd yourusername
chown yourusername:mail /var/spool/mail/yourusername
```

If `groupadd mail` says the group already exists, that's fine, just carry on.

Give them sudo access:
```bash
EDITOR=nano visudo
```
Uncomment this line:
```text
%wheel ALL=(ALL:ALL) ALL
```

Set up their home directory (`useradd -m` normally creates it, this just makes sure the owner and permissions are right):
```bash
mkdir -p /home/yourusername
chown yourusername:users /home/yourusername
chmod 700 /home/yourusername
```

Test your new user:
```bash
su - yourusername
exit # exit from your new user
```

---

## Step 11: Networking and Important Services

Without this, you'll have no internet after the reboot. Pick **one** of these.

NetworkManager (easiest, works for Wi-Fi too, use `nmtui` to connect after boot):
```bash
emerge net-misc/networkmanager
rc-update add NetworkManager default
```

Or dhcpcd (fine for wired Ethernet):
```bash
emerge net-misc/dhcpcd
rc-update add dhcpcd default
```

Then enable the logger and cron:
```bash
rc-update add sysklogd default
rc-update add cronie default
```

---

## Step 12: Final Steps and Reboot

Exit chroot and unmount everything:
```bash
exit
cd
umount -l /mnt/gentoo/dev{/shm,/pts,}
umount -R /mnt/gentoo
```

If it says the drive is busy, use a lazy unmount instead:
```bash
umount -l /mnt/gentoo
```

And finally, the moment of truth (remove the USB when the screen goes black):
```bash
reboot
```

After you log in, run `fastfetch` to show off your system.

---

![Neofetch Showing System Info](/gentoo/gentoo.png)



## Conclusion

Congratulations! You just installed **Gentoo Linux** from scratch. Enjoy your custom-built system.

If you hit any snags, check the [Gentoo Handbook](https://wiki.gentoo.org/wiki/Handbook:AMD64) or the forums.
