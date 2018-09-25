# Package's Concerns

This package is meant as a utility to interact with Polymath's Network. It is a Web3 wrapper and a very direct representation of `polymath-core`'s contracts and their methods

It provides a list of classes, each one representing a different contract.
All of them inherit from a base `Contract` class.

# Modules

## Contract
Base class from which all other contract classes inherit

### constructor
Args:
- artifact: A JSON artifact that belongs to the contract being instanced
- at?: Address belonging to the contract *TODO: Confirm*
- artifactTestnet?: *TODO: Not sure, Seems to be an alternative artifact object we can pass for certain use cases?*

Steps:
 1. Sets a getter proxy 

### _init
This method seems to be called every time the getter proxy is run. 

```
_init(at?: Address): void
```

Steps:
1. Set `this._artifact` to `this._artifactTestnet` if we are *not* in mainnet and `this._artifactTestnet` is truthy
1. try: Attempts to get an `address` by parsing JSON object set in the localStore at key `polymath.js` and get the contract name from there
  * For the way this is accessed this is no longer isomorphic, but rather strictly front-end
  * NOTE: Why do the contracts live in local storage? Or is it something else?*
  * NOTE 2: Apparently this piece of code never works because nowhere in the code is something being saved in localStorage to the key `polymath.js`
1. catch: Since the previous step probably **always fails** this always happens. Uses `at` as the `address` if passed and if not it attempts to use the address assigned to the network we are using (`Contract._params.id`)
  * If this fails it throws: `Contract is not deployed to the network <id>`
1. If `this._contract` exists and `this.address` == `address (obtained in this method)` it exits.
1. If not, it uses `this._newContract` to instance a new contract object from `web3` with `this._artifact.abi` and `this.address`

*Note: remaining low-level interactions pending*



