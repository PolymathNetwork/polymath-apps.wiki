A high-level description of how the different interactions with the Polymath Network.

# How Polymath works
Polymath is composed of two big parts:
  * **[Polymath Network (Back-end)][polymath-core]:** Smart contracts on the [Ethereum](https://ethereum.org/) network which implement Polymath's proposed standard called [ST-20][st-20].
  * **[Polymath Apps] (Front-end):** WebApps and services that interact with the Polymath Network.

**The Back-end** lives inside the [polymath-core][polymath-core] repository, which holds all the [smart contracts][smart-contract] that implement the logic of the network. Contracts themselves are compliant with Ethereum's token standard, [ERC-20]. *confirm: is ST-20 an extension of ERC-20?*

**The Front-end** is composed of different web apps and services that exist outside the blockchain and its main goal is to provide a way to interact with [the Back-end][polymath-core]. Theoretically speaking, one could never use the [Front-end] and still be able to fully interact with the [the Back-end][polymath-core], for instance, [check this article](https://polymath.zendesk.com/hc/en-us/articles/360008710753-Manually-Creating-a-Security-Token-with-MyEtherWallet) explaining how to do this from [My Ether Wallet](https://www.myetherwallet.com/) (note that the article explains the steps after the ticker has been reserved, but even this can be done manually).

These are two main interactions with the Polymath Network:
* [Create and issue a Security Token (ST)](#creating-a-security-token)
* [Invest in a Security Token Offering](#investing-in-a-security-token)


[polymath-core]: https://github.com/PolymathNetwork/polymath-core#polymath-core
[polymath-apps]: https://github.com/PolymathNetwork/polymath-apps
[st-20]: https://github.com/PolymathNetwork/polymath-core#the-st-20-interface
[smart-contract]: 