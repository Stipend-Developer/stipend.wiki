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
- [Masternode Collateral Maturation Time](#masternode-collateral-maturation-time)
- [Optimizing Staking Inputs](#optimizing-staking-inputs)
- [Masternode Statuses](#masternode-errors)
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

***

### Is My Masternode Running?

***

### Where Are My Rewards?

***

## Wallet and Daemon