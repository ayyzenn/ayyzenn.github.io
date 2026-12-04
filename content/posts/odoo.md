---
title: "Odoo on Ubuntu: How I Installed It"
description: "How I installed Odoo from source on Ubuntu with PostgreSQL, a Python venv and wkhtmltopdf, and ran it as a service."
author: "Saad"
date: 2022-08-11
tags: ["odoo", "erp", "ubuntu", "postgresql"]
categories: ["Others"]
---
## What I Did

I installed **Odoo** (open-source ERP) on Ubuntu for a project. These are the exact steps I ran — all `apt` commands on Ubuntu.

> [!NOTE]
> Back then I used Odoo 14.0. This guide uses **Odoo 20.0**, which needs **Python 3.12+** and **PostgreSQL 16+**. Ubuntu 24.04 or newer has both out of the box. On Ubuntu 22.04, use branch `19.0` instead of `20.0` in the clone step.

```bash
sudo apt update && sudo apt upgrade
```

## Create an Odoo User
Run this command to create a system user for Odoo:
```bash
sudo adduser --system --home /opt/odoo --group odoo
```

## Install PostgreSQL
Odoo needs PostgreSQL as its database, so install it and make sure it's running:
```bash
sudo apt install postgresql postgresql-client -y
```
```bash
sudo systemctl enable --now postgresql
```

## Create a PostgreSQL User for Odoo
Odoo won't connect as the `postgres` superuser, so create a database user with the same name as the system user:
```bash
sudo -u postgres createuser -d -R -S odoo
```

## Install Python and Build Dependencies
Odoo requires some system packages to build its Python dependencies. Install them with:
```bash
sudo apt install -y git python3-pip python3-dev python3-venv build-essential \
    libpq-dev libxml2-dev libxslt1-dev libldap2-dev libsasl2-dev libffi-dev \
    libjpeg-dev zlib1g-dev
```

## Install Other Required Packages
You'll need Node.js and npm (for `rtlcss`, used by right-to-left languages):
```bash
sudo apt install nodejs npm -y
```
```bash
sudo npm install -g rtlcss
```

## Install Wkhtmltopdf
Odoo uses Wkhtmltopdf to generate PDFs. It needs version **0.12.6** (the patched Qt build), not the one from `apt`. There is no build for Ubuntu 24.04 yet, but the Ubuntu 22.04 (jammy) package works on it:
```bash
sudo apt install -y xfonts-75dpi xfonts-base fontconfig
```
```bash
wget https://github.com/wkhtmltopdf/packaging/releases/download/0.12.6.1-3/wkhtmltox_0.12.6.1-3.jammy_amd64.deb
```
```bash
sudo apt install -y ./wkhtmltox_0.12.6.1-3.jammy_amd64.deb
```

Check it (it should say `0.12.6.1 (with patched qt)`):
```bash
wkhtmltopdf --version
```

## Set Up Logging
Create a log directory so Odoo can store its logs:
```bash
sudo mkdir /var/log/odoo
```
```bash
sudo chown odoo:odoo /var/log/odoo
```

## Install Odoo
Get Odoo from GitHub:
```bash
sudo git clone --depth 1 --branch 20.0 https://github.com/odoo/odoo /odoo/odoo-server
```

## Install Python Packages in a Virtual Environment
Newer Ubuntu doesn't let you `pip install` into the system Python, so create a venv for Odoo and install its requirements there:
```bash
sudo python3 -m venv /odoo/venv
```
```bash
sudo /odoo/venv/bin/pip install wheel
```
```bash
sudo /odoo/venv/bin/pip install -r /odoo/odoo-server/requirements.txt
```

## Set Permissions
Give Odoo ownership of its files:
```bash
sudo chown -R odoo:odoo /odoo
```

## Create a Config File
Set up Odoo's configuration:
```bash
sudo nano /etc/odoo-server.conf
```

Add this (change the `admin_passwd`, it's the master password that allows database operations like creating and deleting databases):
```ini
[options]
admin_passwd = change-this-password
db_host = False
db_port = False
db_user = odoo
db_password = False
http_port = 8069
logfile = /var/log/odoo/odoo-server.log
addons_path = /odoo/odoo-server/addons
```

Then lock down the file:
```bash
sudo chown odoo:odoo /etc/odoo-server.conf
```
```bash
sudo chmod 640 /etc/odoo-server.conf
```

## Start Odoo
Finally, let's fire it up! First a quick test run as the `odoo` user:
```bash
sudo su - odoo -s /bin/bash
```
```bash
cd /odoo/odoo-server
```
```bash
/odoo/venv/bin/python3 odoo-bin -c /etc/odoo-server.conf
```

If there are no errors in `/var/log/odoo/odoo-server.log`, stop it with `Ctrl+C` and type `exit` to go back to your normal user.

## Run Odoo as a Service
So Odoo starts on boot, create a systemd service:
```bash
sudo nano /etc/systemd/system/odoo.service
```

```ini
[Unit]
Description=Odoo
After=network.target postgresql.service

[Service]
Type=simple
User=odoo
Group=odoo
ExecStart=/odoo/venv/bin/python3 /odoo/odoo-server/odoo-bin -c /etc/odoo-server.conf
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Enable and start it:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now odoo
```

Check that it's running:
```bash
sudo systemctl status odoo
```

## Open the Firewall
If `ufw` is enabled and you want to reach Odoo from other machines, allow its port:
```bash
sudo ufw allow 8069/tcp
```

## Open Odoo
Now your Odoo instance is up and running! Open your browser and go to:
```text
http://localhost:8069
```

From another machine, use the server's IP instead of `localhost`. On the first visit, Odoo asks you to create a database: enter the master password (`admin_passwd` from the config), a database name, and your admin email and password.

If the page doesn't load, check the log:
```bash
sudo tail -f /var/log/odoo/odoo-server.log
```
