---
title: "VoIP with Asterisk: My Home Phone Setup on Ubuntu"
description: "How I set up a small home VoIP system on Ubuntu with Asterisk as the server and Twinkle as the softphone."
author: "Saad"
date: 2022-08-02
tags: ["voip", "asterisk", "ubuntu", "linux"]
categories: ["Others"]
---
## What I Built

I set up a home VoIP system using **Asterisk** as the server and **Twinkle** as the softphone client. Everything here runs on **Ubuntu** — same network, two extensions, calls between machines.

## How VoIP Works

VoIP sends your voice as data over the internet instead of through a phone line. Cheaper than landlines, especially for long-distance — that's why I tried it.

## Asterisk as the Server

**Asterisk** is the PBX — it handles call routing between extensions. I compiled it from source on Ubuntu.

> [!NOTE]
> I originally built Asterisk 18 with `sip.conf`. Asterisk 18 is end of life, and the old `chan_sip` driver (which reads `sip.conf`) was removed in Asterisk 21. This guide uses **Asterisk 22 LTS** and **PJSIP** (`pjsip.conf`), which is what current Asterisk uses.

## Installing Asterisk

### Quick Option: Install from apt

If you don't need the latest version, Ubuntu has Asterisk in its `universe` repository (Ubuntu 24.04 ships Asterisk 20, Ubuntu 26.04 ships Asterisk 22). This skips Steps 1 to 5:

```bash
sudo apt update
sudo apt install -y asterisk
sudo systemctl enable --now asterisk
```

Then jump to [Step 6](#step-6-configure-asterisk). The config files are in the same place (`/etc/asterisk/`).

Or build it from source, which is what I did:

## Step 1: Update the System

Here's what I ran:
```bash
sudo apt update && sudo apt upgrade -y
```

## Step 2: Install Essential Dependencies

Asterisk requires a bunch of dependencies to function properly. Install them all in one go:
```bash
sudo apt install -y gnupg2 software-properties-common git curl wget \
    libnewt-dev libssl-dev libncurses5-dev autoconf subversion \
    libsqlite3-dev build-essential libjansson-dev libxml2-dev pkg-config \
    libtool uuid-dev
```

## Step 3: Install DAHDI and LibPRI (Optional)

You only need DAHDI and LibPRI if you have physical telephony cards (analog or T1/E1 lines). For a SIP-only setup like this one, **skip this step**. If you do need them, they are now on GitHub:
```bash
cd /usr/src/
sudo git clone https://github.com/asterisk/dahdi-linux.git && \
cd dahdi-linux && sudo make && sudo make install

cd /usr/src/
sudo git clone https://github.com/asterisk/dahdi-tools.git && \
cd dahdi-tools && sudo autoreconf -i && sudo ./configure && \
sudo make install && sudo make install-config && sudo dahdi_genconf modules

cd /usr/src/
sudo git clone https://github.com/asterisk/libpri.git && \
cd libpri && sudo make && sudo make install
```

## Step 4: Install Asterisk

Now for the main event—installing Asterisk itself. Download the latest Asterisk 22 release:
```bash
cd /usr/src/
sudo wget https://downloads.asterisk.org/pub/telephony/asterisk/asterisk-22-current.tar.gz
sudo tar xzf asterisk-22-current.tar.gz
cd asterisk-22.*/
```

Install the remaining prerequisites (and MP3 support for music on hold), then configure:
```bash
sudo contrib/scripts/get_mp3_source.sh
sudo contrib/scripts/install_prereq install
sudo ./configure
```

Pick the modules to build. `chan_pjsip` is enabled by default. If you ran the MP3 script, enable `format_mp3` under **Add-ons**. Then choose **Save & Exit**:
```bash
sudo make menuselect
```

Build and install (`-j2` uses 2 CPU cores, use `-j$(nproc)` for all of them):
```bash
sudo make -j2
sudo make install && sudo make samples && sudo make config && sudo ldconfig
```

## Step 5: Create Asterisk User

It's best to run Asterisk under a dedicated user:
```bash
sudo adduser --system --group --home /var/lib/asterisk --no-create-home --gecos "Asterisk PBX" asterisk
sudo usermod -a -G dialout,audio asterisk
sudo chown -R asterisk: /var/{lib,log,run,spool}/asterisk /usr/lib/asterisk /etc/asterisk
sudo chmod -R 750 /var/{lib,log,run,spool}/asterisk /usr/lib/asterisk /etc/asterisk
```

Tell Asterisk to run as that user. In `/etc/default/asterisk`, uncomment and set:
```ini
AST_USER="asterisk"
AST_GROUP="asterisk"
```

And in `/etc/asterisk/asterisk.conf`, uncomment and set:
```ini
runuser = asterisk
rungroup = asterisk
```

## Step 6: Configure Asterisk

The sample files from `make samples` are long. Back them up and start with clean ones:
```bash
sudo mv /etc/asterisk/extensions.conf /etc/asterisk/extensions.conf.sample
sudo mv /etc/asterisk/pjsip.conf /etc/asterisk/pjsip.conf.sample
```

### `extensions.conf`

Edit the `extensions.conf` file:
```bash
sudo nano /etc/asterisk/extensions.conf
```

Add the following. Extension `100` plays a test message, and `6001`/`6002` call each other:
```ini
[from-internal]
exten = 100,1,Answer()
same = n,Wait(1)
same = n,Playback(hello-world)
same = n,Hangup()

exten = 6001,1,Dial(PJSIP/6001,20)
exten = 6002,1,Dial(PJSIP/6002,20)
```

### `pjsip.conf`

Edit the `pjsip.conf` file:
```bash
sudo nano /etc/asterisk/pjsip.conf
```

Add these configurations (each extension needs an `endpoint`, an `auth` with the password, and an `aor`):
```ini
[transport-udp]
type=transport
protocol=udp
bind=0.0.0.0

[6001]
type=endpoint
context=from-internal
disallow=all
allow=ulaw
auth=6001
aors=6001

[6001]
type=auth
auth_type=userpass
username=6001
password=temp123

[6001]
type=aor
max_contacts=1

[6002]
type=endpoint
context=from-internal
disallow=all
allow=ulaw
auth=6002
aors=6002

[6002]
type=auth
auth_type=userpass
username=6002
password=temp123

[6002]
type=aor
max_contacts=1
```

Use a stronger password than `temp123` if the server is reachable from outside your home network.

## Step 7: Configure Firewall for Asterisk

Don't forget to allow VoIP traffic through the firewall (5060 for SIP, 10000-20000 for the audio):
```bash
sudo ufw allow 5060/udp
sudo ufw allow 10000:20000/udp
```

## Step 8: Start Asterisk

Everything is set! Enable and start Asterisk, then open its console:
```bash
sudo systemctl enable --now asterisk
sudo systemctl status asterisk
sudo asterisk -rvvv
```

Inside the console, check that both extensions are loaded:
```text
pjsip show endpoints
```

They show as `Unavailable` until a softphone registers. Type `exit` to leave the console.

## Installing Twinkle (Softphone)

To test our Asterisk setup, install the Twinkle softphone:
```bash
sudo apt install -y twinkle
```

### Configuring Twinkle
1. Open Twinkle and select "Wizard".
2. Enter a profile name.
3. Fill out the configuration form: user name `6001`, domain = the IP address of the Asterisk server, and `temp123` as the password, as set in `pjsip.conf`.
4. Save and confirm the settings.
5. Use the main menu to place calls. Dial `100` to hear the test message.

For testing, install Twinkle on a second system and configure it with `6002` instead of `6001`. Ensure both clients are on the same network. Then dial `6002` from the first one.

---

That's it! You now have a working VoIP setup using Asterisk and Twinkle.
