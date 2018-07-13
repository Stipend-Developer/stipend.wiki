# Support/FAQ

This page primarily contains answers to common issues and questions that people have posed throughout the coin's life. If you can't find an answer to your question, let us know on our Discord: https://discord.gg/5JJgTwd

***

## Masternode Setup Guide

The following sections outlines the steps necessary to build a hot/cold Masternode setup on a VPS/Desktop wallet. If you're having problems with the setup process, consult the FAQ regarding Masternodes [here](masternode-support)

**Contents**
- [Setting up Desktop](#setting-up-desktop)
- [Setting up VPS](#setting-up-vps)
- [Masternode Configuration](#masternode-configuration)
- [Starting Masternode](#starting-masternode)

***

### Setting up Desktop

First sent 5000 SPD exactly to a newly created address, in one input. If the amount set is not 5000 SPD, then you won't be able to create your Masternode. Next, wait for at least 600 confirmations on that transaction, as it needs to mature before being accepted by the network. Once both these prerequisites are fulfilled, go to "Help", "Debug Window", and "Console". Type the following commands and follow the instructions shown below:

    masternode genkey
    masternode outputs

The 