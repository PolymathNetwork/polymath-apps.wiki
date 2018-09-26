# Initialization
There is a global state that the library assumes to be in before any functionality is used. 

The state is set through `Contract.setParams()`, and will result in the following:
* A global instance of `web3` pointing to an `http` provider
* A global instance of `web3` pointing to a `websockets` provider
* An account address to be used
* A global callback `txHashCallback` - Not relevant
* A global callback `txEndCallback` - Not relevant

# Shared Contracts functionality

## Executing a transaction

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


# Contract: CappedSTOFactory
