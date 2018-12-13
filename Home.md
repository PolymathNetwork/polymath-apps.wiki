# Polymath Apps Wiki

This wiki contains information about the different apps and packages in this repository, as well as other related topics.

# Polymath
Polymath is composed of two big parts:
  * **[Back-end][polymath-core]:** [Smart contracts][smart-contract] on the [Ethereum](https://ethereum.org/) network.
  * **[Front-end][polymath-apps]:** WebApps and services that interact with the back-end.

**The Back-end** lives inside the [polymath-core][polymath-core] repository, which holds all the smart contracts that implement the logic of the network.

[Here's a video of the Back-end's architecture](https://www.dropbox.com/s/1ped8xfpxljg094/Polymath%20Core%202.0.0%20Architecture%20Video_v2.mp4?dl=0)

**The Front-end** is a group of web apps and services that exist outside of the blockchain, their main goal is to provide a way to interact with the back-end. Theoretically speaking, one could completely avoid using the front-end and still be able to fully interact with the back-end. For instance, [check this article](https://polymath.zendesk.com/hc/en-us/articles/360008710753-Manually-Creating-a-Security-Token-with-MyEtherWallet) explaining how to do this from [My Ether Wallet](https://www.myetherwallet.com/) (note that the article explains the steps after the ticker has been reserved, but even this can be done manually).

# This Wiki's Sections

* [Interactions with the Polymath Network](https://github.com/PolymathNetwork/polymath-apps/wiki/Interactions-with-the-Polymath-Network): Descriptions of the interactions users perform with the network through our apps.
* [Smart Contracts][smart-contract]: A detailed description of the public methods and properties of the Smart Contracts
* [Apps and Packages](https://github.com/PolymathNetwork/polymath-apps/wiki/Apps-and-Packages): A list of the different packages that live in this repository
* [General Knowledge](https://github.com/PolymathNetwork/polymath-apps/wiki/General-Knowledge): General information about the Ethereum, and Development for the Ethereum Network.


[polymath-core]: https://github.com/PolymathNetwork/polymath-core
[polymath-apps]: https://github.com/PolymathNetwork/polymath-apps
[st-20]: https://github.com/PolymathNetwork/polymath-core#the-st-20-interface
[erc-20]: https://theethereum.wiki/w/index.php/ERC20_Token_Standard
[smart-contract]: https://github.com/PolymathNetwork/polymath-apps/wiki/Smart-Contracts
[sto]: https://github.com/PolymathNetwork/polymath-apps/wiki/Glossary#sto
[security token]: https://github.com/PolymathNetwork/polymath-apps/wiki/Glossary#security-token