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


-------

# Authenticating with Offchain
This process allows off-chain services to verify the identity of a request's sender.
Basically: "how do I know you are the address you say you are?"

The way we authenticate the sender of a request is by sending them a `verificationCode` that the sender must sign and include along with their address. If we can retrieve their address, then we can be certain they are who they say they are.

Current steps:

  1. Client requests to `Offchain` a string called `typedName`:
    - Right now, value is hardcoded to: `Verification code from the Polymath server`
    -Receives `typedName`

  1. Client requests a verification code to [Offchain][poly-offchain]:
    * Sends it's `address`
    * Receives verification `code`

  1. Code is signed locally:
    * Code is signed by the client using `eth_signTypedData`
    * Details on how this works: [EIP-712](https://ethereum-magicians.org/t/eip-712-eth-signtypeddata-as-a-standard-for-machine-verifiable-and-human-readable-typed-data-signing/397)

  1. Signed message is sent to Offchain:
    * Sends `code`, `address` and `sig (signature)` 
    * Offchain based on these paremeters and signature retrieves the address that signed the message
    * If the address retrieved matches the one sent by the client, then the client is who it says it is
    * NOTE: We could be avoiding having to sign new codes again. 

# Creating and Issuing a Security Token

For simplicity, we will call the user trying to issue a Security Token the "issuer"

Steps: 
  1. [Reserving a Ticker](#reserving-a-ticker)
  1. Contacting a Provider (optional) 
  1. Creating the [Security Token][security-token]
  1. Whitelisting Addresses *TODO: Is this atomic?, can be re-done post STO Scheduling*
  1. Minting Security Tokens
  1. Configuring STO ([Security Token Offering][sto]) *TODO: Attaching modules?*
  1. Deploying and Scheduling your STO

## Reserving a Ticker
The first step a user must go through is reserving a the Security Token's symbol or "ticker". This is a unique identifier for the Security Token in the network. Once the ticker reservation goes through, the ticker will be reserved for a certain amount of days. After this period if the token is not deployed, it will be released and available for anyone to reserve again.

The contract that deals with ticker reservations is the `TickerRegistry`. When `SecurityTokenRegistry` receives a request to issue a Security Token, it will check if the ticker exists in the `TickerRegistry` and was reserved by the requester's address.

Current steps:
  1. Approving `POLY` spend:
  1. Call `TickerRegistry.registrationFee()` to get what the cost of registering a ticker is.
  1. Call the `TickerRegistry.approve()` method to set the required `POLY` `allowance`. [Learn about approve and allowance]()
  1. *TODO: IPFS stuff*
  1. *TODO: Geting past TickerRegistry events from blockchain*
  1. Call the `TickerRegistry.registerTicker` with:
    - `address`: The issuer's address
    - `ticker`: The ticker to reserve (example: "FOO")
    - `name`: The name of the token (example: "Foo Corp")
    - `swarmhash`: Pending.


# Investing in an STO
  1. *TODO: steps*

[polymath-core]: https://github.com/PolymathNetwork/polymath-core
[polymath-apps]: https://github.com/PolymathNetwork/polymath-apps
[st-20]: https://github.com/PolymathNetwork/polymath-core#the-st-20-interface
[smart-contract]: https://github.com/PolymathNetwork/polymath-apps/wiki/Glossary#smart-contract
[sto]: https://github.com/PolymathNetwork/polymath-apps/wiki/Glossary#sto
[security token]: https://github.com/PolymathNetwork/polymath-apps/wiki/Glossary#security-token