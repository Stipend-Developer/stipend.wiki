# Support/FAQ

This page primarily contains answers to common issues and questions that people have posed throughout the coin's life. If you can't find an answer to your question, let us know on our Discord: https://discord.gg/5JJgTwd

***

## Masternode Setup Guide

The following sections outlines the steps necessary to build a hot/cold Masternode setup on a VPS/Desktop wallet. If you're having problems with the setup process, consult the FAQ regarding Masternodes [here](masternode-support)

**Contents**
- [Setting up Desktop Wallet](#setting-up-desktop-wallet)
- [Setting up VPS](#setting-up-vps)
- [Masternode Configuration](#masternode-configuration)
- [Starting Masternode](#starting-masternode)

***

### Setting up Desktop Wallet

First sent 5000 SPD exactly to a newly created address, in one input. If the amount set is not 5000 SPD, then you won't be able to create your Masternode. Next, wait for at least 600 confirmations on that transaction, as it needs to mature before being accepted by the network. Once both these prerequisites are fulfilled, go to "Help", "Debug Window", and "Console". Type the following commands and follow the instructions shown below:

    masternode genkey
    masternode outputs

The first command will output a random key. Save this key and remember it for later, as you'll need it when setting up the VPS. The second command will output a string, an example shown below:

    "08ae46075bad8d8a581f4280c05b171999c5c563f01ea2c59d5e424063ddec9d" : "0"

The first part of the string refers to the 5000 SPD transaction, the second part refers to the output index of the transaction. Save both of these, you'll also need them later when creating the Masternode.

### Setting up VPS

For this part of the guide, you'll need a VPS server. This guide is not going to include how to configure a swap file, as such perhaps the best, most stable server to create a Masternode on is Vultr's $10 monthly VPS, running Ubuntu. This guide is going to assume that you're running the Vultr server suggested. 

Once you've created a server and SSHed into it correctly, you'll need to initialize a daemon process. You can do so in two ways:

- Precompiled Daemon

      sudo apt-get update
      sudo apt-get install wget libdb5.3++ libboost-all-dev unzip
      sudo wget https://github.com/Stipend-Developer/stipend/releases/download/4.0.0.1/precompiled-daemon-4.0.0.1.zip
      sudo unzip precompiled-daemon-4.0.0.1.zip
      sudo rm precompiled-daemon-4.0.0.1.zip

- Self-Compiled Daemon

      sudo apt-get update
      sudo apt-get install dh-autoreconf build-essential libtool autotools-dev autoconf automake libssl-dev libboost-all-dev libevent-dev bsdmainutils libminiupnpc-dev libprotobuf-dev protobuf-compiler libqrencode-dev software-properties-common libgmp3-dev git nano
      sudo apt-get install libdb5.3++ libboost-all-dev
      sudo git clone https://github.com/Stipend-Developer/stipend.git
      cd stipend
      sudo chmod +x ./compile-daemon.sh
      sudo ./compile-daemon.sh

Once the daemon is compiled/downloaded, you'll need to create the conf file and populate it with the information gathered from the "[Setting up Desktop Wallet](#setting-up-desktop-wallet)" portion of the guide. Enter the following commands:

- Precompiled Daemon

      sudo ./stipendd --daemon
      cd ~/.stipend
      sudo nano stipend.conf

  Now enter the following in the conf file:

      rpcuser=user
      rpcpassword=password
      server=1
      listen=1
      daemon=1
      staking=0
      masternode=1
      masternodeaddr=IP:46978
      masternodeprivkey=GENKEY

  Replace the "IP" with the IP address of the server, and the "GENKEY" with the key generated from the "masternode genkey" output explained in "[Setting up Desktop Wallet](#setting-up-desktop-wallet)."

- Self-Compiled Daemon     

      cd ~/stipend/src
      sudo ./stipendd --daemon
      cd ~/.stipend
      sudo nano stipend.conf
