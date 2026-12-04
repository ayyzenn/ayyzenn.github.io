---
title: "Puppet with Docker: How I Tested Master and Agent"
description: "How I ran a Puppet master and a Puppet agent in two Ubuntu Docker containers and got them talking."
author: "Saad"
date: 2022-07-28
tags: ["puppet", "docker", "containers", "configuration-management"]
categories: ["DevOps"]
---
## What I Did

I wanted to try **Puppet** without dedicating two full VMs. I ran a Puppet master and agent in separate **Ubuntu Docker containers** on my machine. Docker host commands work the same on Ubuntu and Arch.

You need Docker installed and running first. I covered that in [Docker on Arch Linux and Ubuntu](/posts/dockers/).

> [!NOTE]
> I used **Puppet 7** on **Ubuntu 20.04 (focal)**, which is why the image below is `ubuntu:20.04`. Puppet 7 is end-of-life now, and Puppet's newer official packages are no longer public. The community fork **OpenVox** is a drop-in replacement: on `ubuntu:24.04` use `https://apt.voxpupuli.org/openvox9-release-ubuntu24.04.deb` instead of the Puppet repo below, and install `openvox-server` and `openvox-agent` instead of `puppetserver` and `puppet-agent`. See the [OpenVox install docs](https://voxpupuli.org/openvox/install/).

## Installing Puppet Master

1. Download the Ubuntu 20.04 image:

    ```bash
    sudo docker pull ubuntu:20.04
    ```

2. Create a container for Puppet master:

    ```bash
    sudo docker run --name puppet-master -it ubuntu:20.04
    exit
    ```

3. Start the container:

    ```bash
    sudo docker start puppet-master
    ```

4. Open the bash shell of the Puppet master container:

    ```bash
    sudo docker exec -it puppet-master bash
    ```

5. Update and upgrade the container:

    ```bash
    apt update
    apt upgrade -y
    ```

6. Install necessary tools:

    ```bash
    apt install nano inetutils-ping net-tools wget -y
    ```

7. Add the Puppet repository:

    ```bash
    wget https://apt.puppetlabs.com/puppet7-release-focal.deb
    dpkg -i puppet7-release-focal.deb
    apt update
    ```

8. Exit the container and create an image of it. I use this image later for the agent, so I don't have to repeat steps 5-7:

    ```bash
    exit
    sudo docker commit puppet-master puppet-7
    ```

9. Confirm the image creation:

    ```bash
    sudo docker images
    ```

10. Go back into the master container and install Puppet server:

    ```bash
    sudo docker exec -it puppet-master bash
    apt install puppetserver -y
    ```

11. Lower the memory Java uses for Puppet server (the default is 2 GB):

    ```bash
    nano /etc/default/puppetserver
    ```

    Replace:

    ```text
    JAVA_ARGS="-Xms2g -Xmx2g"
    ```

    With:

    ```text
    JAVA_ARGS="-Xms64m -Xmx512m"
    ```

12. Create a certificate authority:

    ```bash
    /opt/puppetlabs/bin/puppetserver ca setup
    ```

13. Start the Puppet server:

    ```bash
    service puppetserver start
    ```

14. Add Puppet to the system path:

    ```bash
    echo 'PATH=$PATH:/opt/puppetlabs/bin' >> ~/.bashrc
    source ~/.bashrc
    ```

15. Get the fully qualified domain name (FQDN) of the master. Write it down, the agent needs it:

    ```bash
    facter fqdn
    ```

16. From a **host** terminal (not inside the container), get the master container's IP address:

    ```bash
    sudo docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' puppet-master
    ```

## Installing the Puppet Agent

1. Create a container for the Puppet agent using the image from step 8:

    ```bash
    sudo docker run --name puppet-agent -it puppet-7
    exit
    ```

2. Start the Puppet agent container:

    ```bash
    sudo docker start puppet-agent
    ```

3. Open the bash shell of the Puppet agent container:

    ```bash
    sudo docker exec -it puppet-agent bash
    ```

4. Install Puppet agent:

    ```bash
    apt install puppet-agent -y
    ```

5. Add Puppet to the system path:

    ```bash
    echo 'PATH=$PATH:/opt/puppetlabs/bin' >> ~/.bashrc
    source ~/.bashrc
    ```

## Configuring Puppet Master and Puppet Agent

### Configuring the Puppet Agent

1. Edit the hosts file inside the **agent** container:

    ```bash
    nano /etc/hosts
    ```

2. Add the IP address of the Puppet master container along with its FQDN, for example:

    ```text
    172.17.0.2    <master fqdn>
    ```

3. Check the connection:

    ```bash
    ping <master fqdn>
    ```

### Configuring the Puppet Master

1. Inside the **master** container, turn on automatic signing of agent certificates:

    ```bash
    nano /etc/puppetlabs/puppet/puppet.conf
    ```

2. Add this under the `[server]` section (create the section if it isn't there):

    ```ini
    [server]
    autosign = true
    ```

3. Restart Puppet server:

    ```bash
    service puppetserver restart
    ```

> [!TIP]
> `autosign = true` is fine for a test setup like this, not for real servers. Without it, sign each agent by hand on the master with `puppetserver ca list` and then `puppetserver ca sign --certname <agent fqdn>`. The old `puppet cert` commands no longer exist.

### Test the Connection

From the **agent** container, run:

```bash
puppet agent --test --server <master fqdn>
```

If the connection is established successfully, the output should indicate no errors. On the master, `puppetserver ca list --all` should now show the agent's signed certificate.
