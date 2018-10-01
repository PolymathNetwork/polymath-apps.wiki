**Note: At the time of this writing (October 2018), this package is going under heavy refactoring and this document will soon change. The package is intended to become strictly a package that exposes generic UI components and their related code.**

# Package's Concerns
This package holds shared UI components, helpers, reducers and actions used by other apps in the workspace.

# Architecture

It exports React components, actions, reducers, images and styles.

# Modules

*Note: Since this package will change, only the most relevant modules for this stage are described in this document*

## EthNetworkWrapper
Component that will only render its children once the client is connected to the network. It also contains actions and reducers associated with tracking the network's state.

* A component can be passed through the `loading` prop to be displayed while the network is trying to connect
* A component can be passed through the `guide` prop to be displayed if the connection failed. This is currently being used to display metamask errors, like when the extension is locked

## TxModal
Component that shows a modal with information about one or many transactions. Relies heavily on its tightly-coupled state called `TxModal`.

**NOTE: For the way the state shaped, there is no way to allow two transactions to occur at the same time through this method**

### Redux State

Most of these properties are sadly being spread from the `actions` root, so watch out for that while dealing with this state as it is super fragile. Explanatory comments have been include in the code related to this state to help work with it.

```js
const defaultState = {
  titles: [], 
  successTitle: null,
  continueCode: null,
  continueRoute: null,
  continueLabel: null,
  isNoEmail: false,
  hashes: [],
  receipts: [],
  total: null,
  current: null,
  isFinished: null,
  error: null,
  headingOverride: null,
};
```

## MetamaskStatus

Being used by `EthNetworkWrapper` to display Metamask errors. This component depends on the `network` state in the redux store.


