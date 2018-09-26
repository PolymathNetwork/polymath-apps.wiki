# Initialization
There is a global state that the library assumes to be in before any functionality is used. 

The state is set through `Contract.setParams()`, and will result in the following:
* A global instance of `web3` pointing to an `http` provider
* A global instance of `web3` pointing to a `websockets` provider
* An account address to be used
* A global callback `txHashCallback` - Not relevant
* A global callback `txEndCallback` - Not relevant

# Shared Contracts functionality

## Executing transactions
It receives an object created through a contract's method and runs it

**Preparation:**
- Receives a value that is converted to `Wei`: `this._toWei(new BigNumber(value).round(18).toString(10))`
- Calculates gas for the transaction *TODO: Pretty obscure right now*, check best practices
- Does a Dry run of the transaction, if the method returns a boolean and the boolean does not match expected value
it means the transaction failed?

** Running the transaction:**
Executes the transaction through (`method.send`).

Some reference of the current code:

*TODO: Translate into human language*
- If the transaction succeeds:
  * It waits for 2.5 seconds (?) if not on localhost
  * Runs a callback presumably indicating the process completed (regardless of receipt status)
  * if `receipt.status` === '0x0` then throws a `Transaction Failed` error
  * Resolves with the receipt
- If the transaction fails:
  * if the error includes `not mined within 50 blocks` then:
    * It will enter the following `1s` loop:
      * Attempt to get transaction receipt using txHash through `Contract._params.web3.eth.getTransactionReceipt`
      * Ignore any promise rejections for the previous request
      * If the receipt is not null (meaning request didn't reject in this iteration) check if the block number
      is bigger than 0, if so stop repeating the loop and:
        * Wait for 2.5s if not on localhost
        * Throw error if `receipt.status` is `0x0`, resolve otherwise

## Getting account address
Retrieves the client's account address being used

## Subscribing/Unsubscribing to events
1:1 use of web3's events

Note: According to comments in the code, unsubscribe throws if no subscriptions exist


# Contract: IModuleFactory

## Obtaining setup costs
Obtains the cost of attaching a given module to a Security Token

# Contract: CappedSTOFactory
Inherits from `IModuleFactory`

# Contract: CountTransferManager

## Changing holder count
Sets the maximum number of tokens that one person can hold

# Contract: CountTransferManagerFactory
* empty *

# Contract: PercentageTransferManager

## Setting max holder percentage
Sets the maximum percentage of STs from the total supply that one person can hold

*Just calls the contract method with some numerical transformations, regarding decimals*

## Changing holder percentage
- Calls the contract method with some numerical transformations: `return new BigNumber(10).toPower(16).times(n);`
- Validates input to be a valid percentage within 0 - 100

## Modifying the whitelist

Runs the transaction with the method's object but:
- Hardcodes the gasLimit to `2`: **This is being used as a multiplier if the value is less than `10`, so in reality this will make the estimated gas be double its value
- Even though it receives an `Investor` object it only uses address and `isPercentage`

## Modifying the whitelist (multi)
Used to set many people in the whitelist at the same time

* Just calls method *

## Getting the whitelist
Gets an array of objects representing entries in a whitelist 

- Gets past `LOG_MODIFY_WHITELIST` events since genesis
- Processes the logs to produce a list of investors making sure to get the latest entry for each investor

# Contract: PercentageTransferManagerFactory
Inherits from `IModuleFactory`

# Contract: PermissionManager
* empty *

# Contract: PolyToken
The POLY token

**Setup:**
This class imports what it calls `artifactTestnet`, which is simply the `PolyTokenFaucet`'s Artifact. So in `Kovan` and `Mainnet` it will use `PolyTokenFaucet` instead of `PolyToken`'s ABI

Provides the following properties:
- decimals

## Getting an address' balance
Calls method, formats output

## Getting an address' allowance
Calls method, sanitizes outpu

## Using the POLY faucet
- Throws on mainnet
- Calls method `getTokens` and does basic formatting

## Transfering to an address
Calls method, does basic formatting

## Transfering from another address
This is never used, and shouldn't it is for contract use only

## Approving allowance
Calls method, does basic formatting

## Increasing allowance approval
Calls method, does basic formatting

## Decreasing allowance approval
Calls method, does basic formatting

## Subscribing to own address' transfers
Subscribes to `TRANSFER` events twice:
- where `from` is us
- where `to` is the recipient

Fires a callback for **both** with different values depending if it is receiver's or sender's event

# Contract: Security Token

## Getting ST version
Calls method, transforms output

## Verifying transfer
Runs the Dry run only `method.call` instead of `method.send`
Returns output

## Minting tokens
Calls method

## Burning tokens
Calls method

## Getting a module by name
calls `getModuleByName` passing a `type` (number)` and transforming the name string to bytes.

## Getting a specific module
There are helpers that get specific modules for a token.
- `getPermissionManager`
- `getTransferManager`
- `getPercentageTM` => gets PercentageTransactionManager
- `getCountTM` => gets CountTransactionManager
- `getSTO` => hardcoded to get `CappedSTO` only

## Withdrawing POLY
Calls method

## Transfering the token
Calls method

## Transfering from
* never used, calls method*

## Minting (multi)
Calls method

## Getting minted amounts 
- Pulls `LOG_MINTED` events since genesis
- Pulls attached transaction manager
- Gets whitelist from transaction manager from investors who cannot buy from STO (`_canBuyFromSTO` flag `false`)
- Calculates total amount of minted tokens based on events

## Setting Capped STO
- Gets cost from CappedSTOFactory
- transfers to PolyToken the cost of setting the STO
- Hardcodes an ABI (?) and encodes the function call (`configure`)
- Calls addModule with encoded call and 1.05 gasLimit multiplier

## Setting Percentage Transfer Manager
- Gets cost from `PercentageTransferManagerFactory`
- **DOES NOT TRANSFER**, passes cost as param to `PercentageTransferManagerFactory` (?) *TODO: Verify*

## Setting a Transfer Manager
- Gets cost from the transfer manager's factory
- **DOES NOT TRANSFER**, passes cost as param to the method (?) *TODO: Verify*

# Others

**NOTE: Actual contract implementations are not covered here**