---
title: "Dual Boot Ubuntu and Windows: What I Did"
description: "How I installed Ubuntu next to Windows on one machine, from preparing Windows to picking the OS at boot."
author: "Saad"
date: 2021-08-13
tags: ["dual-boot", "ubuntu", "windows", "linux"]
categories: ["Others"]
---
## Why I Dual-Booted

I needed Windows for some things and Linux for everything else. Instead of picking one, I installed **Ubuntu alongside Windows** on the same machine. This is the process I followed.

> [!WARNING]
> Back up your important files before you start. Partitioning mistakes can wipe Windows.

---

## Steps to Dual Boot Ubuntu with Windows

### **Step 1: Prepare Windows**
Do this in Windows before touching the USB or the BIOS.

1. **Turn off Fast Startup.** Go to **Control Panel → Power Options → Choose what the power buttons do → Change settings that are currently unavailable**, untick **Turn on fast startup**, and save. With Fast Startup on, Windows doesn't fully shut down and Ubuntu can't safely touch the Windows drive.
2. **Check BitLocker / Device Encryption.** Open **Settings** and search for "BitLocker" or "Device encryption". If it's on, save your **recovery key** somewhere safe (or turn encryption off). Changing BIOS settings can make Windows ask for this key on the next boot.
3. **Shrink the Windows partition** to make free space for Ubuntu:
   - Right-click the Start button and open **Disk Management**.
   - Right-click your `C:` drive and choose **Shrink Volume**.
   - Enter how much space to free up in MB (at least 30GB, more if you can), then click **Shrink**.
   - You should now see **Unallocated** space. Leave it like that, Ubuntu will use it.

---

### **Step 2: Prepare a Bootable USB Drive**
1. Download the latest **Ubuntu Desktop LTS** ISO (for example 24.04 LTS or newer) from the [official Ubuntu website](https://ubuntu.com/download/desktop).
2. Insert a USB drive (at least 8GB) into your computer. Everything on it will be erased.

**On Windows:**
1. Download and install [Rufus](https://rufus.ie) or [balenaEtcher](https://etcher.balena.io/) to create a bootable USB.
2. Open Rufus or balenaEtcher:
   - Select the Ubuntu ISO file.
   - Choose the USB drive.
   - Click "Start" (or "Flash") to create the bootable drive.

**On Linux:**

You can use balenaEtcher here too, or `dd`. Find your USB name with `lsblk` first (for example `/dev/sdb`), and make sure it's the USB and not your main disk:
```bash
lsblk
sudo dd if=ubuntu-*.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

Replace `/dev/sdX` with your USB (the whole device like `/dev/sdb`, not a partition like `/dev/sdb1`). Another option is [Ventoy](https://www.ventoy.net/): install it on the USB once, then just copy ISO files onto it.

---

### **Step 3: Configure BIOS/UEFI Settings**
1. Restart your computer and enter BIOS/UEFI by pressing a specific key (usually **F2, F12, Del, or Esc**) during startup.
2. Look for **Boot Order/Boot Priority** and set the USB drive as the first boot device.
3. Make sure **UEFI mode** is enabled (recommended) instead of Legacy/CSM mode. Windows and Ubuntu should both use the same mode.
4. Save changes and exit BIOS.

> [!NOTE]
> Ubuntu works with **Secure Boot** turned on, so you usually don't need to disable it. If you install third-party drivers with Secure Boot on, the installer asks you to set a password, and on the next reboot a blue **MOK** screen asks for it: choose **Enroll MOK** and type that password. Only disable Secure Boot if the USB refuses to boot.

---

### **Step 4: Boot from the USB Drive**
1. Insert the bootable USB drive into your computer.
2. Restart the system and press the **Boot Menu key** (F12, F9, Esc, or as per your motherboard).
3. Select the bootable USB drive from the list (pick the one with **UEFI** in its name if you see two).
4. Choose **Try or Install Ubuntu** and press **Enter**.

---

### **Step 5: Language, Keyboard and Wi-Fi**
1. Choose your **language** and **keyboard layout**.
2. Connect to Wi-Fi if you can (optional, but it lets the installer download updates and drivers).
3. Click **Next** after each screen.

---

### **Step 6: Try or Install Ubuntu**
1. You will see two options:
   - **Try Ubuntu** – Runs Ubuntu without installing it.
   - **Install Ubuntu** – Proceeds with the installation.
2. Choose **Install Ubuntu**, then **Interactive installation**.

---

### **Step 7: Choose Apps and Drivers**
1. Select **Default selection** for apps (or **Extended selection** if you want more apps out of the box).
2. Check **Install third-party software for graphics and Wi-Fi hardware** and **Download and install support for additional media formats**.
3. Click **Next**.

---

### **Step 8: Choose Installation Method**
You will see options like **Install Ubuntu alongside Windows Boot Manager**, **Erase disk and install Ubuntu**, and **Manual installation**.

1. Select **Manual installation** (for manual partitioning). Never pick **Erase disk**, that deletes Windows.
2. Click **Next**.

---

### **Step 9: Create Partitions for Ubuntu**
Only use the **Free space** (the unallocated space from Step 1). Don't delete or format any Windows partition, including the small **EFI System Partition** (FAT32). Ubuntu reuses it for its bootloader.

Create three partitions:

1. **Boot Partition**
   - Select **Free Space** and click **+** (Add).
   - Assign **512MB to 1GB** for the boot partition.
   - Choose **Ext4** as the filesystem type.
   - Set **Mount Point** as `/boot`.
   - Click **OK**.

2. **Swap Partition**
   - Select **Free Space** and click **+** (Add).
   - Allocate **swap size** (equal to or twice your RAM size).
   - Choose **Use as** → **Swap Area**.
   - Click **OK**.

3. **Root Partition**
   - Select **Free Space** and click **+** (Add).
   - Allocate remaining space for root (`/`).
   - Choose **Ext4** as the filesystem type.
   - Set **Mount Point** as `/`.
   - Click **OK**.

The `/boot` and swap partitions are optional. If you skip them, Ubuntu keeps `/boot` on the root partition and creates a swap file for you. Only the root (`/`) partition is required.

Under **Device for boot loader installation**, pick the whole disk where Windows is installed (for example `/dev/sda` or `/dev/nvme0n1`).

---

### **Step 10: Create User Account**
1. Enter your **name**, **computer name**, **username**, and **password**.
2. Click **Next**.

---

### **Step 11: Select Timezone**
1. Choose your region/time zone.
2. Click **Next**.

---

### **Step 12: Review and Install**
1. Check the summary. Make sure no Windows partition is being formatted.
2. Click **Install**.
3. Wait for the process to complete (it may take 10-30 minutes).

---

### **Step 13: Restart the System**
1. Once the installation is completed, click **Restart Now**.
2. Remove the bootable USB when prompted.
3. Press **Enter**.

---

### **Step 14: Choose Ubuntu at Boot**
1. When your system reboots, you will see a **GRUB menu**.
2. Select **Ubuntu** to boot into Ubuntu.
3. If you want to boot into Windows, choose **Windows Boot Manager**.

If the computer goes straight into Windows without showing GRUB, go into the BIOS boot order and move **ubuntu** above **Windows Boot Manager**.

---

## Conclusion
Congratulations! You have successfully dual-booted Ubuntu alongside Windows. You can switch between Windows and Ubuntu anytime by selecting the option in the boot menu.
