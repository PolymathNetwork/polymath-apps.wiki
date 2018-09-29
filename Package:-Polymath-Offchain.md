# Package's Concerns

This package implements a NodeJS service that handles operations and data stored outside the blockchain.

*Completed features:*

- Handles authentication by generating random codes which the user has to sign
- Pairs the users email address to his ethereum address via email confirmation
- Sends emails to providers in the Polymath ecosystem when issuers apply for their services
- Sends emails to issuers when certain key transactions regarding their Security Token are completed

*Works in progress:*

- Create notices to send to the dApps regarding updates and relevant information
- Create new Polymath ecosystem service providers in the database

# Modules

## Models

The service makes use of the following models:

### AuthCode

This model represents a pairing between an Ethereum address and a randomly generated hex string (Verification Code) for authentication purposes via signing.

#### Schema

- code: `string` randomly generated hex string
- address: `string` issuer's Ethereum address

### EmailPIN

This model represents the status of an email confirmation. It is used to check if an issuer entered the correct PIN (sent to his email) in order to associate his email to his Ethereum address.

#### Schema

- pin: `string` randomly generated hex string
- email: `string` issuer's email
- address: `string` issuer's Ethereum address
- isConfirmed: `boolean` whether the issuer already confirmed his email
- createdAt: `Date` date of creation
- updatedAt: `Date` date of last update

### Notice

This model represents an important piece of information that Polymath wants to deliver to the users of the dApps.

#### Schema

- type: `string` type of notice (`error` | `warning` | `info`)
- scope: `string` users that should receive this notice (`issuers` | `investors` | `all`)
- title: `string` notice title
- content: `string`: notice description
- isOneTime: `boolean`: whether the notice should appear only once or every time a user logs in
- isValid: `boolean`: whether the notice should still be shown

### Provider

This model represents a service provider in the Polymath ecosystem.

#### Schema

- id: `number` provider identifier

*CONTINUE HERE*

### User

#### Schema

## Utils

### Sig

#### Exported functions

### Emails

#### Exported functions

## Routes

### Authentication

#### GET `/auth/:address`

#### POST `/auth`

### Emails

#### POST /email/new

#### POST /email/confirm

### Providers

#### POST /providers/apply

### Notices

#### GET /notice/:scope

## Email Components (React)

TODOS:

- Implement an endpoint to create new providers
- Deprecate use of 'id' in the provider schema (use mongo ids instead)
- Implement an endpoint to create new notices
- Use polymath-js for interacting with the blockchain (waiting until it is rewritten)
- Make AuthCode and EmailPIN documents expirable
- Rewrite sig utility (it appears to have unnecessary code)
