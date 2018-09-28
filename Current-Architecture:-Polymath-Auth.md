**NOTE: This package has been merged with `polymath-ui`**

# Package's Concerns
This package manages the network's connection state,

- Exports action types related to network
- Provides websocket urls associated to network ids
- Manages state of connection to the network: Exposes redux store and dispatches actions
- Provides web3 instance(s) through store

Has the following redux state by default:

```js
{
  isConnected: false,
  isFailed: false, 
  error: null,
  id: null,
  name: null,
  account: null,
  web3: null,
  web3WS: null,
}
```

# Modules

## PolymathAuth

### React Component (default)
Renders children or other components depending on network state

Props:
- loading: Component to display while network is connecting
- guide: Component to display when connection failed
- networks: Array of network ids that are supported?
  * This is passed to the `init` action dispatcher
- children: Array of components to render when the connection is set

## Networks
Exports utility function to get websocket url and vanity name associated to a network id

File: `src/networks`

### getNetwork (default anonymous function)

Params:
- id: Id of the network, defaults to `local`

Returns:
- Object with:
  * `name`: Vanity name for network
  * `url`: Web socket url for network


## Actions

### init (async action creator)
Initializes two web3 instances (HTTP and Websockets). Provides them through the redux store

Returns: an asyncronous *thunk* (enabled functionality by `redux-thunk`)

```
init(networks: Array<networkId:string>) => Thunk
```

Steps:
- Initialize `web3` (Web3 HTTP instance):
  1. If provider exists (Metamask/Mist) then set web3 provider to browser's provider `window.web3.currentProvider`
  1. Get network `id` from provider, if no id is defined or `> 10000` (why?) assume `localhost`
  1. If network is not known (doesn't exist in [Networks module][#networks-module]) then reject with `ERROR_NETWORK`
- Initialize `web3WS` (Web3 Websockets instance):
  1. If `process.env.REACT_APP_NODE_WS` is defined, use it as provider if not, use `url` associated to network `id`.
  This completely disregards network `id` set on browser
    * NOTE: Super error prone / short-sighted implementation
  1. If network `id` is undefined (which was previously assumed to mean `localhost`) then
  change overwrite the already-set provider for `Web3(HTTP)` to whatever `Web3WS` is set to (which means either `process.env.REACT_APP_NODE_WS` or 
  `url` associated to the network `id`, since we know this is `undefined` here, this is `localhost`)
  * NOTE: It requires two because metamask doesn't support websockets yet
  * *TODO: Check how these two instances are being juggled with in the apps*
- Set a `100ms` interval to check if selected `account` or network `id` in Metamask extension has changed
  * If there is a change, reload page
- If no `account` is set (obtained through `web3.eth.getAccounts()`) it means Metamast extension is locked. reject with `ERROR_LOCKED`
- Do a hacky fix to avoid websocket from disconnecting to infura?
  * Subscribe to `newBlockHeaders` event, if it returns an error dispatch `ERROR_DISCONNECTED`
- Dispatch [connected action](#connected) with args:
  * `id`: Network id
  * `name`: Network name, defined by [Networks module][#networks-module]
  * `account`: As selected in browser or given by provider used
  * `web3` and `web3WS`: Web3 instances

### connected (syncronous action creator)
- Sets network state as connected, `isConnected = true`
- Spread-assigns `params` to state

```
connected(params: object) => ({ type: CONNECTED, params })
```

### fail (syncronous action creator)
- Sets network state as failed `isFailed = true`, `isConnected = false`
- Sets network error as a number

```
fail(error: number) => ({ type: FAIL, error })
```

