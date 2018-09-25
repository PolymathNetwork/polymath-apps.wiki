This document describes how the Polymath architecture is at this point in time (Sept/2018)

# State of the codebase
Starting on September 2018, we began migrating to a monorepo structure using [Yarn Workspaces](https://yarnpkg.com/lang/en/docs/workspaces/) and [Lerna](https://github.com/lerna/lerna)

# Apps and Packages

Index:
* [@polymathnetwork/issuer](#issuer): Webapp
* [@polymathnetwork/investor](#investor): Webapp
* [@polymathnetwork/offchain](#offchain): Service
* [@polymathnetwork/js](#js): NPM Package
* [@polymathnetwork/ui](#ui): Package
* [@polymathnetwork/auth](#auth): Package
* [@polymathnetwork/shared](#shared): Development package

## Issuer

App for creating, configuring and issuing Security Tokens.

*Webapp, client-only, [Create React App, ejected](cra)*

## Investor

Template project for issuers to host their own page to offer their STO. Right now it is expected that the user clones the repository and sets it up.

*Webapp, client-only, [Create React App, ejected](cra)*

## Offchain

Service that deals with processes done outside the blockchain.

Currently deals with:
- Mailing (Sendgrid)
- Stores real life information associated to an address

*Service, Nodejs*

## UI

It seems to have been originally intended to store shared React Components, current state though
is tightly coupled with `issuer`

*Client package*

## Auth *public package*

Exports a component that deals with authorization? *TODO: confirm*

*Client package*

## JS

Utility package that attempts to simplify interaction with the Smart Contracts. It is right now working as
a web3.js wrapper. 

Note: Right now, this is not doing much in favor of development, this package has to work as an
abstraction/compatibility layer to be beneficial

*TODO: Confirm isomorphism**

*Isomorphic package*

## Shared

Package new to the monorepo, this was added to provide a place for shared code across packages.

It is also providing a fixed state of the **contracts' artifacts** and the **local blockchain** to avoid environment inconsistencies. These must be re-generated if the dependency to `polymath-core` is changed.




