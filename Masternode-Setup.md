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