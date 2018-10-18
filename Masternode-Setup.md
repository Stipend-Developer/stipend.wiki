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

First sent 5000 SPD exactly to a newly created address, in one input. If the amount set is not 5000 SPD, then you won't be able to create your Masternode. Next, wait for at least 1000 confirmations on that transaction, as it needs to mature before being accepted by the network. Once both these prerequisites are fulfilled, go to "Help", "Debug Window", and "Console". Type the following commands and follow the instructions shown below:

    masternode genkey
    masternode outputs

The first command will output a random key. Save this key and remember it for later, as you'll need it when setting up the VPS. The second command will output a string, an example shown below:

    "08ae46075bad8d8a581f4280c05b171999c5c563f01ea2c59d5e424063ddec9d" : "0"

The first part of the string refers to the 5000 SPD transaction, the second part refers to the output index of the transaction. Save both of these, you'll also need them later when creating the Masternode.

***

### Setting up VPS

For this part of the guide, you'll need a VPS server. This guide is not going to include how to configure a swap file, as such perhaps the best, most stable server to create a Masternode on is Vultr's $10 monthly VPS, running Ubuntu. This guide is going to assume that you're running the Vultr server suggested. 

Once you've created a server and SSHed into it correctly, you'll need to initialize a daemon process. You can do so in two ways:

- Precompiled Daemon

      sudo apt-get update
      sudo apt-get install wget libdb5.3++ libboost-all-dev unzip
      sudo add-apt-repository ppa:bitcoin/bitcoin
      sudo apt-get update
      sudo apt-get install libdb4.8-dev libdb4.8++-dev
      sudo wget https://github.com/Stipend-Developer/stipend/releases/download/4.0.0.1/precompiled-daemon-4.0.0.1.zip
      sudo unzip precompiled-daemon-4.0.0.1.zip
      sudo rm precompiled-daemon-4.0.0.1.zip

- Self-Compiled Daemon

      sudo apt-get update
      sudo apt-get install dh-autoreconf build-essential libtool autotools-dev autoconf automake libssl-dev libboost-all-dev libevent-dev bsdmainutils libminiupnpc-dev libprotobuf-dev protobuf-compiler libqrencode-dev software-properties-common libgmp3-dev git nano
      sudo apt-get install libdb5.3++ libboost-all-dev
      sudo add-apt-repository ppa:bitcoin/bitcoin
      sudo apt-get update
      sudo apt-get install libdb4.8-dev libdb4.8++-dev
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

      addnode=185.233.105.89:46978
      addnode=185.233.105.117:46978
      addnode=185.233.105.98:46978
      addnode=185.233.105.109:46978
      addnode=185.233.104.196:46978
      addnode=94.16.122.251:46978
      addnode=185.233.104.219:46978
      addnode=185.233.106.12:46978
      addnode=185.233.106.160:46978
      addnode=185.233.106.249:46978
      addnode=185.233.107.150:46978
      addnode=94.16.123.6:46978
      addnode=185.233.107.159:46978
      addnode=185.233.107.160:46978
      addnode=185.233.107.162:46978
      addnode=185.243.8.150:46978
      addnode=185.243.8.152:46978
      addnode=185.243.8.151:46978
      addnode=185.243.8.159:46978
      addnode=185.243.8.154:46978
      addnode=94.16.116.16:46978
      addnode=94.16.116.18:46978
      addnode=94.16.116.19:46978
      addnode=94.16.116.20:46978
      addnode=94.16.116.33:46978

      addnode=[2001:0:9d38:6ab8:38f2:eba:7fb7:ef65]:46978
      addnode=[2001:0:9d38:6ab8:3ca0:1ec1:9291:c00f]:56179
      addnode=[2001:0:9d38:6ab8:3cd0:1063:b195:c78b]:46978
      addnode=[2001:0:9d38:6abd:1c03:11dd:a422:2cf7]:46978
      addnode=[2001:0:9d38:90d7:14e0:385d:4b25:fa8c]:46978
      addnode=[2001:0:9d38:90d7:3ce6:11c5:6e7e:c45a]:46978
      addnode=[2001:41d0:1008:1831::]:46978
      
      addnode=spd.overemo.com

  Replace the "IP" with the IP address of the server, and the "GENKEY" with the key generated from the "masternode genkey" output explained in "[Setting up Desktop Wallet](#setting-up-desktop-wallet)." Once this is finished, you can start the daemon:

      cd ~
      sudo ./stipendd --daemon
      sudo ./stipendd getinfo

  You'll now need to wait for the daemon to finish syncing with the network. Make sure that you have connections and the number of blocks is increasing. You may need to wait a few minutes before the daemon connects to the network. Once this is finished, you can now go and create your Masternode.

- Self-Compiled Daemon     

      cd ~/stipend/src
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

      addnode=185.233.105.89:46978
      addnode=185.233.105.117:46978
      addnode=185.233.105.98:46978
      addnode=185.233.105.109:46978
      addnode=185.233.104.196:46978
      addnode=94.16.122.251:46978
      addnode=185.233.104.219:46978
      addnode=185.233.106.12:46978
      addnode=185.233.106.160:46978
      addnode=185.233.106.249:46978
      addnode=185.233.107.150:46978
      addnode=94.16.123.6:46978
      addnode=185.233.107.159:46978
      addnode=185.233.107.160:46978
      addnode=185.233.107.162:46978
      addnode=185.243.8.150:46978
      addnode=185.243.8.152:46978
      addnode=185.243.8.151:46978
      addnode=185.243.8.159:46978
      addnode=185.243.8.154:46978
      addnode=94.16.116.16:46978
      addnode=94.16.116.18:46978
      addnode=94.16.116.19:46978
      addnode=94.16.116.20:46978
      addnode=94.16.116.33:46978

      addnode=[2001:0:9d38:6ab8:38f2:eba:7fb7:ef65]:46978
      addnode=[2001:0:9d38:6ab8:3ca0:1ec1:9291:c00f]:56179
      addnode=[2001:0:9d38:6ab8:3cd0:1063:b195:c78b]:46978
      addnode=[2001:0:9d38:6abd:1c03:11dd:a422:2cf7]:46978
      addnode=[2001:0:9d38:90d7:14e0:385d:4b25:fa8c]:46978
      addnode=[2001:0:9d38:90d7:3ce6:11c5:6e7e:c45a]:46978
      addnode=[2001:41d0:1008:1831::]:46978
      
      addnode=spd.overemo.com

  Replace the "IP" with the IP address of the server, and the "GENKEY" with the key generated from the "masternode genkey" output explained in "[Setting up Desktop Wallet](#setting-up-desktop-wallet)." Once this is finished, you can start the daemon:

      cd ~/stipend/src
      sudo ./stipendd --daemon
      sudo ./stipendd getinfo

  You'll now need to wait for the daemon to finish syncing with the network. Make sure that you have connections and the number of blocks is increasing. You may need to wait a few minutes before the daemon connects to the network. Once this is finished, you can now go and create your Masternode.

***

### Masternode Configuration

Now that the VPS is configured, go back to your Desktop. Find your Stipend data folder:

- Mac: ~/Library/Application Support/Stipend
- Windows: %APPDATA/Stipend
- Linux: ~/.stipend
 
Create a new file in Notepad or another text editor. Enter in one line:

    MN_NAME IP:46978 Priv_Key TXID Output_Index
    ex. MN1 1.1.1.1:46978 n48s69BMvVNuFUzdGfDb6SJeBqAfNP8iYTkK7z84Uq14W7KEH4 08ae46075bad8d8a581f4280c05b171999c5c563f01ea2c59d5e424063ddec9d 0

Save the file as "masternode.conf". Note that it must be a .conf file, not a .txt file or any other extension.

***

### Starting Masternode

Once everything else is completed, you can now start your Masternode. Open your wallet and go to the "Masternode" tab. Click on the "Update" button and then "Start All." You'll know if you've done everything correctly if you get a message confirming that your Masternode has started. To ensure that your Masternode has been accepted by the network, go back to your VPS and enter the following commands:

- Precompiled Daemon

      cd ~
      sudo ./stipendd masternode status

- Self-Compiled Daemon     

      cd ~/stipend/src
      sudo ./stipendd masternode status

If you get a status of "9", then everything's correct and your Masternode will run indefinitely. If you get anything else, consult "[Masternode Statuses](masternode-support#masternode-statuses)"