---
title: "Creating a VM on Microsoft Azure"
description: "How I create an Ubuntu VM on Azure from the portal, connect to it over SSH, and delete it when I'm done."
author: "Saad"
date: 2021-08-16
tags: ["azure", "cloud", "ubuntu", "ssh"]
categories: ["DevOps"]
---

## What I Did

I needed a cloud server to test things without using my local machine. I spun up an **Ubuntu VM** on Azure and connected via SSH. Here's the process I followed.

I originally used Ubuntu 20.04, but it is now end of life, so the steps below use **Ubuntu 24.04 LTS**.

## Create the VM

1. Log in to the [Azure portal](https://portal.azure.com)
2. Search for **Virtual machines** in the top search bar and open it
3. Click **Create** → **Azure virtual machine**
4. On the **Basics** tab:
   - **Resource group**: click **Create new** and give it a name (for example `test-vm-rg`)
   - **Virtual machine name**: name the VM
   - **Region**: pick one close to you
   - **Image**: **Ubuntu Server 24.04 LTS - x64 Gen2**
   - **Size**: a small size is enough for testing
5. Under **Administrator account**:
   - **Authentication type**: **SSH public key**
   - **Username**: set a username (default is `azureuser`)
   - **SSH public key source**: **Generate new key pair**
   - **Key pair name**: give the key a name
6. Under **Inbound port rules**, choose **Allow selected ports** and select **SSH (22)** and **HTTP (80)**
7. Click **Review + create** → **Create**
8. When prompted, click **Download private key and create resource**. Keep this `.pem` file safe, you can't download it again
9. Wait for deployment, then click **Go to resource**
10. Copy the **Public IP address** from the VM overview page

## Connect via SSH

```bash
cd ~/Downloads
chmod 400 pair_key_name.pem
ssh -i pair_key_name.pem username@your_ip
```

Replace `pair_key_name.pem`, `username`, and `your_ip` with your key file, the username you set, and the VM's public IP.

Type `yes` when SSH asks about the fingerprint.

## Log Out

```bash
logout
```

## Delete Everything When Done

> [!WARNING]
> A running VM keeps costing money, and so do its disk and public IP even when the VM is stopped. Delete the resources when you finish testing.

Since everything is in one resource group, deleting that group removes the VM, disk, network, and IP together:

1. In the portal, go to **Resource groups**
2. Open your resource group (for example `test-vm-rg`)
3. Click **Delete resource group**, type the name to confirm, and click **Delete**

Or with the Azure CLI:

```bash
az group delete --name test-vm-rg
```

## Done

That's it — a running Ubuntu box in the cloud, reachable from my terminal. I use this kind of setup when I need a clean Linux environment for testing.
