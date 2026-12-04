---
title: "SSH: How I Connect to Remote Servers"
description: "How I install SSH on Arch and Ubuntu, connect to a remote machine, and set up key login so I skip the password."
author: "Saad"
date: 2021-08-14
tags: ["ssh", "ubuntu", "arch-linux", "linux"]
categories: ["DevOps"]
---

## Why I Use SSH

SSH is how I control another machine from my terminal. I use it to manage servers, copy files, and run commands on remote systems without sitting in front of them.

For Windows remote desktop you use RDP. For Linux, SSH is the standard.

## How SSH Works (Short Version)

- **Client** — on your laptop (where you type)
- **Server** — on the remote machine (what you connect to)

You run `ssh user@ip`, enter your password (or use a key), and you get a shell on the remote box.

## Install the SSH Client

Check if you already have it:

```bash
ssh
```

If you see usage info, you're set. If not:

**Ubuntu:**

```bash
sudo apt update
sudo apt install openssh-client
```

**Arch Linux:**

```bash
sudo pacman -S openssh
```

## Install the SSH Server

The machine you want to connect **to** needs the server package.

On that remote machine, test:

```bash
ssh localhost
```

If it fails, install the server:

**Ubuntu:**

Ubuntu desktop does **not** ship with the SSH server installed — you have to add it yourself. It starts automatically after install.

```bash
sudo apt update
sudo apt install openssh-server
```

If the `ufw` firewall is on, allow SSH:

```bash
sudo ufw allow ssh
```

**Arch Linux:**

```bash
sudo pacman -S openssh
sudo systemctl enable --now sshd
```

Check it's running:

```bash
# Arch
sudo systemctl status sshd

# Ubuntu (the service is called ssh)
sudo systemctl status ssh
```

To connect, you also need the server's IP address. Run this on the remote machine:

```bash
ip a
```

## Connect

From your local machine:

```bash
ssh your_username@host_ip_address
```

First time you connect, it asks you to trust the server's fingerprint. Type `yes`.

## Real Example From My Setup

I sometimes SSH from my Arch machine to an Ubuntu VM:

```bash
ssh ubuntu@192.168.1.80
```

And the other way:

```bash
ssh ayysaad@192.168.1.20
```

Swap the username and IP for your own setup.

## Log In With a Key Instead of a Password

Typing the password every time gets old. An SSH key fixes that.

1. Create a key on your **local** machine (press Enter to accept the default path; a passphrase is optional but a good idea):

   ```bash
   ssh-keygen -t ed25519
   ```

2. Copy the public key to the remote machine:

   ```bash
   ssh-copy-id your_username@host_ip_address
   ```

3. Connect again. It should log you in without asking for the account password:

   ```bash
   ssh your_username@host_ip_address
   ```

> [!CAUTION]
> Only ever share the `.pub` file. The private key (`~/.ssh/id_ed25519`) never leaves your machine.

## Save Hosts in ~/.ssh/config

So I don't have to remember IPs, I can give each machine a short name in `~/.ssh/config`:

```text
Host ubuntu-vm
    HostName 192.168.1.80
    User ubuntu
    IdentityFile ~/.ssh/id_ed25519
```

Now this is enough:

```bash
ssh ubuntu-vm
```

## Copy Files

`scp` copies files over SSH. From local to remote:

```bash
scp file.txt your_username@host_ip_address:~/
```

From remote to local:

```bash
scp your_username@host_ip_address:~/file.txt .
```

## Quick Reference

| Task | Ubuntu | Arch Linux |
| ---- | ------ | ---------- |
| Install client | `sudo apt install openssh-client` | `sudo pacman -S openssh` |
| Install server | `sudo apt install openssh-server` | `sudo pacman -S openssh` |
| Enable server | starts automatically | `sudo systemctl enable --now sshd` |
| Connect | `ssh user@ip` | `ssh user@ip` |
| Key login | `ssh-copy-id user@ip` | `ssh-copy-id user@ip` |
