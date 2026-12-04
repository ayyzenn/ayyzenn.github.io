---
title: "ProFTPD on Ubuntu: Setting Up FTP"
description: "How I set up a simple ProFTPD server on Ubuntu, jailed users to their home folders, and connected with the terminal and FileZilla."
author: "Saad"
date: 2022-08-07
tags: ["proftpd", "ftp", "ubuntu", "linux"]
categories: ["Others"]
---
## What I Set Up

I needed a simple FTP server on Ubuntu for file transfers. **ProFTPD** did the job. This is my setup — on Arch, ProFTPD is in the AUR (`yay -S proftpd`), and the config file is `/etc/proftpd.conf` instead of `/etc/proftpd/proftpd.conf`.

> [!WARNING]
> Plain FTP is **not encrypted**. For anything serious, use SFTP over SSH instead.

## Installing ProFTPD
Getting ProFTPD set up is pretty simple. Just run:

```bash
sudo apt update
sudo apt install proftpd-core
```

Make sure it's running and starts on boot:

```bash
sudo systemctl enable --now proftpd
sudo systemctl status proftpd
```

## Configuring ProFTPD
Once it's installed, you'll need to tweak the config file. Open it up with:

```bash
sudo nano /etc/proftpd/proftpd.conf
```

Update the `ServerName` field to match your hostname:

```text
ServerName "test.com"
```

Also, uncomment this line to make sure users are restricted to their home directories (`~` means each user's own home):

```text
# Use this to jail all users in their homes
DefaultRoot ~
```

If you want to connect from other machines, also uncomment the passive ports line (FileZilla uses passive mode by default):

```text
PassivePorts 49152 65534
```

Once you're done, save the file, check it for mistakes, and restart ProFTPD so the changes take effect:

```bash
sudo proftpd -t
sudo systemctl restart proftpd
```

## Opening the Firewall
If `ufw` is enabled, allow the FTP port and the passive ports:

```bash
sudo ufw allow 21/tcp
sudo ufw allow 49152:65534/tcp
```

## Accessing the FTP Server
Now that everything is set up, you can connect to your FTP server from the command line. Install the `ftp` client if you don't have it:

```bash
sudo apt install ftp
```

Connect using your server's hostname or IP (`localhost` if you're on the same machine), and log in with a Linux username and password:

```bash
ftp localhost
```

To exit, just type:

```text
bye
```

## Adding a User
If you want another user to access the FTP server, you'll need to add them first. Run:

```bash
sudo adduser <username>
```

Follow the prompts—it’s fine to leave the details blank if you want.

That's all a user needs. Don't add FTP users to the `sudo` group, they don't need it. With `DefaultRoot ~`, they can log in and only see their own home directory.

## Installing FileZilla
If you prefer a GUI, you can use FileZilla. Install it with:

```bash
sudo apt install filezilla    # Ubuntu
sudo pacman -S filezilla      # Arch
```

## Connecting to Your FTP Server with FileZilla
1. Open FileZilla.
2. Enter your:
   - **Hostname or IP address**
   - **Username**
   - **Password**
   - **Port number** (default: 21)
3. Click **Quickconnect**.
4. Accept any prompts and you're good to go!

## Wrapping Up
That's it! You now have a working ProFTPD server. Whether you're using the command line or FileZilla, you can easily manage file transfers between your systems. Enjoy!
