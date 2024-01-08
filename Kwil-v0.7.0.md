Outlined here is what we should be building towards for Kwil v0.7.0. Most of this is already in development.

## Off-Chain Credits

Kwil users should be able to credit accounts based on events emitted from EVM chains. This should be done using our new validator txs, and should for all intents and purposes be considered a test implementation of our oracle system. We will not release the full oracle system this release, since we need to be open source.

The oracle should be very simple. It should listen to an event on an EVM chain, and update a Kwil account based on the event. We will only support one event signature, such as:

```solidity
event Credit(address _from, uint256 _amount)
```

We should create an exchange rate from Kwil native gas to the passed amount, since we keep user balances as int64. This can either be enforced in solidity (in which case the event signature would pass an int64), or in the oracle.

The Kwil network needs to have the smart contract address and chain ID of the target smart contract as a consensus parameter. It should also allow node operators to pass an eth provider (infura / alchemy endpoint) as a config.

## Postgres

Kwil will switch to using Postgres as the database engine. Using Postgres will enable us to use TOAST, as well as will allow us to achieve a lot of our other functional goals this year (schema migrations, cross-db atomicity).

For this release, our primary goal for Postgres should simply be to get it as the core engine, so that we can make these future improvements later.

## PL/kSQL (name WIP)

I only recently realized this, but we will need to have a basic procedural language that launches with Postgres. This is because we cannot use custom functions, and therefore will need to break our `ERROR()` functionality.

For this release, we need to support the basic ability to conditionally raise errors, as it is commonly used by our users. This would therefore need to include:
- [variable declaration (user-defined, and query result)](<https://www.postgresql.org/docs/current/plpgsql-declarations.html>)
- [if/then/else/case control structures](<https://www.postgresql.org/docs/current/plpgsql-control-structures.html>)
- [raising exceptions](<https://www.postgresql.org/docs/current/plpgsql-errors-and-messages.html>)

We should try to keep our initial version of this as simple as possible; we need to replace the functionality we are losing with `ERROR`, and otherwise we should hold-off on other more complex features.