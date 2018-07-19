# Support/FAQ

This page primarily contains answers to common issues and questions that people have posed throughout the coin's life. If you can't find an answer to your question, let us know on our Discord: https://discord.gg/5JJgTwd

***

## Daemon

Each individual piece of software connected to the Stipend network operates through an application known as the "daemon. Each instance of this application communicates with one another, forming the basis of the peer-to-peer system. They exchange data throughout the network in the form of individual transactions and are responsible for managing and interacting with the blockchain.

***

## GUI Wallet

The GUI Wallet is perhaps the most important piece of software connected to Stipend's blockchain. It is the main user-facing application that manages the private keys to your individual assets, and can be conceptualized as the "control panel" through which you interact with the blockchain in its entirety. Compiled versions of Stipend's wallets for Windows, Mac, and Linux are currently available for download [here](https://github.com/Stipend-Developer/stipend/wiki).

***

**Contents**
- [No Connections](#no-connections)
- [Where is my Data Folder?](#where-is-my-data-folder)
- [Balance Discrepancies](#balance-discrepancies)
- [Enabling Coin Control](#enabling-coin-control)
- [Updating Daemon](#updating-daemon)
- [Updating Wallet](#updating-wallet)

***

### No Connections

If you find your daemon or wallet with no connections, you'll need to manually add connections through the stipend.conf file. The easiest way to do this, and also the fastest way to sync with the network, is to use the latest release of the bootstrap. In order to learn how to apply the bootstrap, simply look over the following steps:

- Close your wallet/daemon process, if it's open
- Download the most recent bootstrap found [here](https://github.com/Stipend-Developer/stipend/releases/download/4.0.0.1/bootstrap-7_11_18.zip)
- Unzip it, and navigate to your OS's respective data directory as shown [here](#where-is-my-data-folder):
- Remove all files EXCEPT wallet.dat
- Move files from bootstrap into the data folder
- Reopen the wallet and wait a few minutes

If you still have no connections, try adding these nodes (copy and paste into stipend.conf in your data folder):
    
    addnode=45.77.103.39:46978
    addnode=149.28.61.137:46978
    addnode=207.148.29.157:46978
    addnode=45.32.1.154:46978
    addnode=149.28.55.16:46978
    addnode=149.28.48.108:46978
    addnode=45.77.156.56:46978
    addnode=149.28.225.249:46978
    addnode=149.28.59.79:46978
    addnode=45.77.159.63:46978
    addnode=45.77.152.136:46978
    addnode=64.154.38.191:46978
    addnode=149.28.52.83:46978
    addnode=8.9.36.42:46978
    addnode=45.77.207.90:46978
    addnode=140.82.11.159:46978
    addnode=149.28.230.142:46978
    addnode=8.9.8.80:46978
    addnode=149.28.236.185:46978

***

### Where is my Data Folder?

- Mac: ~/Library/Application Support/Stipend
- Windows: %APPDATA/Stipend
- Linux: ~/.stipend

***

### Balance Discrepancies

If you find your GUI wallet with a discrepancy regarding the balance, the first thing you should do in your wallet is go to "Help", then click on "Debug Window," and the Console tab. Type the word "repairwallet" (no quotes), and see if the problem resolves itself. Otherwise, you'll probably need to resync your copy of the chain, which you can do through applying the latest version of the bootstrap, as mentioned [here](#no-connections)

***

### Enabling Coin Control

In order to enable and display Coin Control, go to "Settings", then "Options", and click on the "Display" tab. Click on the checkbox next to "Display coin control features (experts only!)" and close the "Options" menu. Then go to "Send" and click on the newly created "Inputs" button.

***

### Updating Daemon

In order to update the daemon when a new version comes out, simply follow the following steps:

- Install libraries (sudo apt-get install wget unzip)
- Kill the stipendd process (sudo killall stipendd)
- Remove the old daemon (sudo rm stipendd)
- Download the new daemon (sudo wget [daemon download link])
- Unzip daemon from zip file (sudo unzip [daemon zip file])
- Start new daemon process (sudo ./stipendd --daemon)
- Check to see if it's running (sudo ./stipendd getinfo)

One-liner: 

- sudo apt-get install wget unzip; sudo killall stipendd; sleep 3; sudo rm stipendd; sudo wget https://github.com/Stipend-Developer/stipend/releases/download/4.0.0.1/precompiled-daemon-4.0.0.1.zip; sudo unzip precompiled-daemon-4.0.0.1.zip; sudo rm precompiled-daemon-4.0.0.1.zip; sudo ./stipendd --daemon; sudo ./stipendd getinfo

***

### Updating Wallet

Updating the GUI wallet is as simple as just closing the old wallet, removing it, and replacing it with the new wallet. The data folder is the same across all versions.