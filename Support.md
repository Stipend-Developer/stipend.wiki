# Support/FAQ

This page primarily contains answers to common issues and questions that people have posed throughout the coin's life. If you can't find an answer to your question, let us know on our Discord: https://discord.gg/5JJgTwd

***

**Contents**
- [Staking and Masternodes](#staking-and-masternodes)
- [Wallet and Daemon](#wallet-and-daemon)

***

## Staking and Masternodes

Staking refers to the process of holding coins in your open wallet, connected to the network. Over time, your coins will "stake" in a process similar to mining, in which they'll earn SPD based on the number of coins that are staking. The more coins that are staking, the more likely that you'll get a stake over time, however the chance of you earning a reward is still random throughout. As a result, the estimated time mentioned in the wallet simply refers to the average time that you'll receive a reward by. 

A Masternode refers to the idea of putting up a specific number of coins (5000 SPD) as collateral to create a full node. This node will actively participate in the Stipend network, propagating and verifying transactions and the like. Over time, as a reward for keeping a Masternode active, you'll receive rewards paid to the collateral's address. Running a Masternode does come with some costs, though, as you must keep an active daemon process running 24/7 on an external VPS and have a verified collateral transaction that you can't interact with so long as the Masternode is running.   

***

**Contents**
- [Staking Maturation Time](#staking-maturation-time)
- [Optimizing Staking Inputs](#optimizing-staking-inputs)
- [Masternode Collateral Maturation Time](#masternode-collateral-maturation-time)
- [Masternode Statuses](#masternode-statuses)
- [Is My Masternode Running?](#is-my-masternode-running)
- [Where Are My Rewards?](#where-are-my-rewards)

***

### Staking Maturation Time

In order to ensure the security of the network, all coins in your Stipend wallet will take 24 hours to mature. If you move your coins or send a transaction that includes coins that are currently staking, those coins will have to re-mature. You can use the "Coin Control" Feature that can be enabled in your wallet's settings to pick and choose the coins sent in a transaction, ensuring that you don't accidentally interfere with your staking coins.

***

### Masternode Collateral Maturation Time

Before setting up a Masternode, you must make sure that your collateral transaction--exactly 5000 SPD--has at least 600 confirmations. Once your Masternode becomes active, however, you will receive your first reward relatively quickly. It should take ~15-18 hours for your collateral to reach the 600 confirmations.

***

### Optimizing Staking Inputs

There are a few different ways to optimize your staking. Perhaps the most convenient and beneficial way is to simply split your coins into multiple different addresses. Your wallet will do this by default over time. The point of doing this is to artificially create more inputs, all of which can find a stake at any given time. For example:

- You have a single input containing 1000 SPD in your wallet. This input can receive a single stake. When it does, the input will need to re-mature, so you will have to wait another 24 hours before the input will be able to stake again. This means that you have the ability to receive only a single stake daily.
- You have two inputs each containing 500 SPD. These two inputs each will have less coin weight than they would combined; however when one input receives a stake and needs to re-mature, the other input will still be actively trying to receive a PoS block. This means that you have the opportunity to receive two stakes daily

Using the above example, in spite of the fact that the individual with two inputs can receive two stakes daily, the individual with one input has a greater chance of finding a stake, due to a higher coin weight. If the network weight is high enough, the individual with a single input will get more stakes, simple because neither may get more than a block daily. In order to truly optimize your staking returns, experiment with multiple input sizes and see which works best with the current network weight.

***

### Masternode Statuses

0 = Your Masternode has not been processed by the network yet. This could be for a multitude of reasons, but you probably just need to start/restart it from your Desktop wallet.

1 = Your Masternode has been successfully enabled through a "hot-wallet" configuration. It is actively participating in the Stipend network, and as a result you will soon be receiving rewards. If you want to ensure that it's running, you can check to see if it's listed on our block explorer (spd.overemo.com / explorer.stipend.me).

2 = Your Masternode is configured improperly or is unable to be found by the network. This means primarily that something is wrong with your Masternode. Make sure to check over every aspect of the configuration (Privkey, TXID, Output Index), and ensure that your collateral transaction has at least 600 confirmations.

3 = Your Masternode is currently inactive.

4 = Your Masternode collateral hasn't reached the minimum of 600 confirmations. Please refer to the number of confirmations in your wallet, this typically takes ~15-18 hours.

5 = NOT USED

6 = Your Masternode port is closed.

7 = Your Masternode port is open.

8 = Your Masternode is currently syncing. You must wait for it to finish syncing before starting from your Desktop wallet.

9 = Your Masternode has been successfully enabled from a "cold-wallet" installed on a remote computer. It is actively participating in the Stipend network, and as a result you will soon be receiving rewards. If you want to ensure that it's running, you can check to see if it's listed on our block explorer (spd.overemo.com / explorer.stipend.me).

***

### Is My Masternode Running?

In order to check if your Masternode is currently running, first check to see if you can find your Masternode enabled on one of Stipend's explorers (spd.overemo.com / explorer.stipend.me). If so, then make sure if your VPS/Desktop wallet is showing the correct status. 

For those users whom implemented a "cold-wallet" configuration, go to your VPS and type "./stipendd masternode status." If your VPS shows a status of "9," then your Masternode is currently active. If your VPS shows any other status, reference this guide to each respective Masternode status to see what to do next: Click Here (#masternode-statuses)


***

### Where Are My Rewards?

***

## Wallet and Daemon