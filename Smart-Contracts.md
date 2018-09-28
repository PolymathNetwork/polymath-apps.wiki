The following document describes the smart contracts the Front-End interacts with and how those interactions work.

*Note (Sept, 2018): At this point in time this document is only describing the methods and properties that are used by the Front-End*

# Types
*TODO: Explain types from-to JS*

# General
The following properties and methods are available in every contract

```js
Contract {
  // The address of the Contract
  address: Address
}
```

# PolyToken

The smart contract for the POLY token. It implements the [ERC20](https://en.wikipedia.org/wiki/ERC-20) interface along with other methods.

## Methods

### allowance

*ERC20*
Gets the amount of tokens `owner` is allowing `spender` to spend on their behalf. See [approve()](#approve)

`(owner: Address, spender: Address) => allowance: Number`

### balanceOf

*ERC20*
Gets the amount of tokens `owner` has in their account

`(owner: Address) => balance: Number`

### transfer

*ERC20*
Transfers `amount` of tokens from the address who called the method to `to`

`(to: Address, amount: Number) => Success: boolean`

Emits:
- [Transfer](#transfer)

### approve

*ERC20*
Sets the `amount` of tokens the message sender allows `spender` to spend on their behalf

`(spender: Address, amount: Number) => Success: boolean`

Emits:
- [Approval](#approval)

## Unused but worth mentioning methods
* increaseApproval
* decreaseApproval

## Events

### Transfer
When [transfer()](#transfer) or [transferFrom()](#transferFrom) are executed

Values:
* `from:Address`
* `to:Address`

### Approval
When an `owner` sets an `allowance` for a `spender`

Values:
* `owner:Address`
* `spender:Address`
* `value:Number`: Amount of tokens allowed


# TickerRegistry
Saves information about ticker reservations. It allows users
to reserve their ticker symbols before actually generating their security token

## Methods

### registrationFee
Returns the fee in `POLY` that is required to reserve a ticker

`registrationFee() => fee:Number`

### registerTicker
Reserves a ticker to `owner`. Requires `allowance` of at least the registration fee in `POLY` to be approved. See [approve()](#approve) and [allowance()](#allowance)

`registerTicker(owner:Address, symbol:String, tokenName:String, swarmHash:String) => void`

Emits:
- [LogChangeExpiryLimit](#logchangeexpirylimit)

### getDetails
Returns the owner and timestamp for a given symbol (ticker)

`getDetails(symbol:String) => [address:String, timestamp:Number, tokenName:String, swarmHash:String, status:Boolean]`

### Events

### LogRegisterTicker
When a ticker gets registered

Values:
* `_owner:Address`
* `_symbol:String`
* `_name:String`
* `_swarmHash:String`
* `_timestamp:Number`

## Unused but worth mentioning methods
* isReserved

# 
