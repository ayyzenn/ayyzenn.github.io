---
title: "Chef Server Setup: What I Did on Ubuntu"
description: "How I set up a Chef server, a workstation, and bootstrapped a node on Ubuntu so server configs live as code."
author: "Saad"
date: 2022-08-02
tags: ["chef", "configuration-management", "automation", "ubuntu"]
categories: ["DevOps"]
---
## Why I Looked Into Chef

Managing servers one by one doesn't scale. I set up **Chef** to store server configs as code — a Chef server, a workstation where I write recipes, and a node that pulls its config automatically.

> [!NOTE]
> I did this on **Ubuntu 18.04** using `.deb` packages and `apt`. The package versions below are the ones for 18.04. On a newer Ubuntu release, grab the matching packages from [Chef Downloads](https://www.chef.io/downloads).

> [!WARNING]
> Chef is now owned by **Progress** (Progress Chef). Chef Infra Server reached end-of-life on November 30, 2026 (the replacement is Chef 360, and [Cinc](https://cinc.sh/) keeps a free community fork going). Newer Chef Workstation releases also need a Progress Chef license key to download. Check the [Chef docs](https://docs.chef.io/) before you build anything new on it.

You need three machines (VMs are fine): the **Chef server**, a **workstation**, and a **node**. Each one should have a hostname, and they should be able to reach each other by IP.

## Chef Server

The Chef server acts as the central hub for all workstations and nodes under Chef management. Configuration changes made on workstations are pushed to the Chef server, where they are pulled by nodes using `chef-client` to apply the configurations.

### Install the Chef Server

1. Download the Chef server core package (this is the version I used for 18.04):

   ```bash
   wget https://packages.chef.io/files/stable/chef-server/13.1.13/ubuntu/18.04/chef-server-core_13.1.13-1_amd64.deb
   ```

2. Install the server:

   ```bash
   sudo dpkg -i chef-server-core_*.deb
   ```

3. Start the Chef server services and accept the license:

   ```bash
   sudo chef-server-ctl reconfigure --chef-license=accept
   ```

   This takes a few minutes. Without `--chef-license=accept` it stops and asks you to accept the license.

### Create a Chef User and Organization

To link workstations and nodes to the Chef server, create an administrator and organization with associated RSA private keys.

1. Create a `.chef` directory to store the keys:

   ```bash
   mkdir ~/.chef
   ```

2. Create a user with `chef-server-ctl`, replacing placeholders with your details:

   ```bash
   sudo chef-server-ctl user-create USER_NAME FIRST_NAME LAST_NAME EMAIL 'PASSWORD' --filename ~/.chef/USER_NAME.pem
   ```

3. List all users:

   ```bash
   sudo chef-server-ctl user-list
   ```

4. Create an organization and associate the user:

   ```bash
   sudo chef-server-ctl org-create ORG_NAME "ORG_FULL_NAME" --association_user USER_NAME --filename ~/.chef/ORG_NAME.pem
   ```

   `ORG_NAME` must be lowercase.

5. List all organizations:

   ```bash
   sudo chef-server-ctl org-list
   ```

With the Chef server installed and RSA keys generated, the workstation can now be configured.

## Chef Workstations

The Chef workstation is where recipes, cookbooks, attributes, and configurations are managed. It can be a local machine or a remote server.

### Setting Up a Workstation

1. Download Chef Workstation (this is the version I used for 18.04):

   ```bash
   wget https://packages.chef.io/files/stable/chef-workstation/0.2.43/ubuntu/18.04/chef-workstation_0.2.43-1_amd64.deb
   ```

2. Install Chef Workstation:

   ```bash
   sudo dpkg -i chef-workstation_*.deb
   ```

   Check it installed:

   ```bash
   chef -v
   ```

3. Create your Chef repository in your home directory and accept the license:

   ```bash
   cd ~
   chef generate repo chef-repo --chef-license accept
   ```

4. Make sure your workstation’s `/etc/hosts` file maps the IP addresses to the Chef server and workstation hostnames. For example:

   ```text
   192.0.2.0    chef-server.example.com    chef-server
   192.0.2.1    chef-workstation.example.com    chef-workstation
   ```

5. Create a `.chef` subdirectory within `chef-repo` to store authentication files:

   ```bash
   mkdir ~/chef-repo/.chef
   cd ~/chef-repo
   ```

### Add the RSA Private Keys

Authentication between the Chef server and workstations/nodes is performed using public-key encryption. Copy the RSA private keys from the Chef server to the workstation.

1. Generate an SSH key pair on the workstation (if you don't have one yet):

   ```bash
   ssh-keygen -t ed25519
   ```

2. Copy the workstation’s public key to the Chef server:

   ```bash
   ssh-copy-id example_user@192.0.2.0
   ```

3. Copy the `.pem` files from the Chef server to the workstation:

   ```bash
   scp example_user@192.0.2.0:~/.chef/*.pem ~/chef-repo/.chef/
   ```

4. Confirm the files were copied:

   ```bash
   ls ~/chef-repo/.chef
   ```

### Configure Knife

`knife` is the tool on the workstation that talks to the Chef server. It needs a config file that says who you are and where the server is.

1. Create `~/chef-repo/.chef/config.rb`, replacing `USER_NAME`, `ORG_NAME`, and the server hostname:

   ```ruby
   current_dir = File.dirname(__FILE__)
   log_level                :info
   log_location             STDOUT
   node_name                'USER_NAME'
   client_key               "#{current_dir}/USER_NAME.pem"
   validation_client_name   'ORG_NAME-validator'
   validation_key           "#{current_dir}/ORG_NAME.pem"
   chef_server_url          'https://chef-server.example.com/organizations/ORG_NAME'
   cookbook_path            ["#{current_dir}/../cookbooks"]
   ```

2. Fetch the Chef server's SSL certificate and check it:

   ```bash
   cd ~/chef-repo
   knife ssl fetch
   knife ssl check
   ```

3. Test the connection:

   ```bash
   knife client list
   ```

   You should see `ORG_NAME-validator` in the output.

## Bootstrap a Node

Bootstrapping a node installs the Chef client and validates the node, allowing it to pull and apply configurations from the Chef server.

1. Update the `/etc/hosts` file on the **node** to correctly identify the node, Chef server, and workstation.

2. From the **workstation**, go to your Chef repo:

   ```bash
   cd ~/chef-repo
   ```

3. Bootstrap the node, using a user on the node that has `sudo`:

   ```bash
   knife bootstrap 192.0.2.2 -U USER --sudo -P 'PASSWORD' -N nodename
   ```

   Or with an SSH key instead of a password:

   ```bash
   knife bootstrap 192.0.2.2 -U USER --sudo -i ~/.ssh/id_ed25519 -N nodename
   ```

4. Verify the node has been bootstrapped:

   ```bash
   knife client list
   knife node list
   ```

5. Add the bootstrapped node to the workstation’s `/etc/hosts` file.

For more detailed information, refer to the [Linode guide](https://www.linode.com/docs/guides/install-a-chef-server-workstation-on-ubuntu-18-04/).
