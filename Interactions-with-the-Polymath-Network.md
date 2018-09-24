A high-level description of how the different interactions with the Polymath Network.

# How Polymath works
Polymath is composed of two big parts:
  * **[Back-end][polymath-core]:** [Smart contracts][smart-contract] on the [Ethereum](https://ethereum.org/) network which implement Polymath's proposed standard called [ST-20][st-20].
  * **[Front-end][polymath-apps]:** WebApps and services that interact with the back-end.

**The Back-end** lives inside the [polymath-core][polymath-core] repository, which holds all the smart contracts that implement the logic of the network. Smart contracts themselves are compliant with Ethereum's token standard, [ERC-20](). *confirm: is ST-20 an extension of ERC-20?*

**The Front-end** is a group of web apps and services that exist outside of the blockchain, their main goal is to provide a way to interact with the back-end. Theoretically speaking, one could completely avoid using the front-end and still be able to fully interact with the back-end. For instance, [check this article](https://polymath.zendesk.com/hc/en-us/articles/360008710753-Manually-Creating-a-Security-Token-with-MyEtherWallet) explaining how to do this from [My Ether Wallet](https://www.myetherwallet.com/) (note that the article explains the steps after the ticker has been reserved, but even this can be done manually).

These are the main interactions with the Polymath Network:
* [Authenticating](#authenticating)
* [Create and issue a Security Token (ST)](#creating-a-security-token)
* [Invest in a Security Token Offering](#investing-in-a-security-token)

# General concepts

- Accounts
- Contracts
- Transactions, signing them, etc
- Faucet

## Contracts
Autonomous agents that run pieces of code when they receive a message/transaction

## Accounts
Has the following attributes:
- Nonce: Counter used to make sure each transaction is only processed once
- Balance: Account's current ether balance
- Contract code: ? (if present)
- Storage: ?

**Externally-owned accounts: (User accounts)**
- Has no code
- One can only send messages from this type of accounts by creating and signing a transactions

**Contract-owned accounts: (Controlled by code)**

- Its code activates any time it receives a message / transaction
- Incur a cost whenever you use them
- Can read/write to internal storage
- Send messages



## Transaction 
Signed data package that stores a message to be sent from an Externally-owned Account

Main attributes:
- Recipient
- Signature identifying the sender
- Amount of Ether to transfer from sender to recipient

## Gas
Cost of executing a transaction, proportional to resources consumed by the transaction

## Message
Virtual objects that exist only in Ethereum's execution environment. They are sent from
one contract to another

Main attributes:
* Sender
* Recipient
* Amount of ether to transfer alongside the message
* Data (optional)

# Authenticating


Steps:
  1. *TODO: Define who can do this*

# Creating and Issuing a Security Token

*TODO: Define who can do this*

Steps:
  1. Reserving a Ticker
  1. Contacting a Provider (optional) 
  1. Creating the [Security Token][security-token]
  1. Whitelisting Addresses *TODO: Is this atomic?, can be re-done post STO Scheduling*
  1. Minting Security Tokens
  1. Configuring STO ([Security Token Offering][sto]) *TODO: Attaching modules?*
  1. Deploying and Scheduling your STO

# Investing in an STO
  1. *TODO: steps*

[polymath-core]: https://github.com/PolymathNetwork/polymath-core
[polymath-apps]: https://github.com/PolymathNetwork/polymath-apps
[st-20]: https://github.com/PolymathNetwork/polymath-core#the-st-20-interface
[smart-contract]: https://github.com/PolymathNetwork/polymath-apps/wiki/Glossary#smart-contract
[sto]: https://github.com/PolymathNetwork/polymath-apps/wiki/Glossary#sto
[security token]: https://github.com/PolymathNetwork/polymath-apps/wiki/Glossary#security-token