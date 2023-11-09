The purpose of this page is planning and documentation of the Kwil token bridge.

A Kwil network requires accounts with balances to pay for gas when executing transaction.  The purpose of a bridge is to associate Kwil account balances with the amount of some token on another public network (an ERC20 on Ethereum to begin).

There are a few main aspects of this project:

* An escrow contract on Ethereum, to which users will deposit some ERC20 token, and from which the Kwil validators will authorize withdraws.
* A chain client in `kwild` to watch for deposit events.
* A blockchain application module or package that uses the chain client (or gets signals from it) to announce the observed events to other validators. This is done by "extending" the precommit votes with the vote extensions types and methods added in in CometBFT v0.38.
* Updates to the various components including the blockchain application and transaction types to update balances when enough validators have observed a deposit event.
* A threshold signature scheme (TSS) that is used to authorize withdraws on the escrow contract.

## Escrow Contract

...

Methods:

* `deposit`
* `authorizeWithdraw`
* `balance`
* `withdraw`
* ...

`solc` and `abigen` will create the Go bindings.  These should probably go in a `contracts` or `chains` module, since these bindings will be used by both client and server/kwild.

## Chain Client

Interface should be generic enough to apply to different chains, tokens, contracts.

Server and client will have different needs, but the concrete implementation will be very similar if not the same, which is a type that pairs an `*ethclient.Client` and an instance of the generated contract bindings.  If the same chain client type is used by both client and server (just for different methods), this may also be something to put in a top level module to share between kwild and the SDK.

...

## Vote Extensions

Vote extensions are... [refs]

### Concept of Operations

Vote extensions will be used as follows....

Tallying of deposit votes/acknowledgments from validators will involve...

On threshold (decided where and by who? e.g. in PrepareProposal they are counted, etc.)...

### Encoding

The `[]byte` of a vote extension is completely opaque to CometBFT.  Our application must define a vote extension structure, and various types.  We should look for examples, but generally speaking:

```go
type voteExtension struct {
    version uint16
    type  uint32 // or string
    typedExtension []byte
}

type tokenDepositExtension struct {
    version uint16 // or just different type
    user string // or []byte
    amt uint64
}
```

(roughly, just a concept!)

Serialization and deserialization would be fairly straightforward with the `encodings/binary` package

### Persistence

It seems like we may need to have a node store the vote extensions until they reach threshold to facilitate a validator tallying them properly.  I have read some CometBFT docs that all vote extensions get served during catch up, so maybe not needed.  More info needed here.

## Affecting Account Balance Changes

New transaction type, included in block when deposits votes reach threshold...

Nodes see the transaction, which should reference a unique event, and flush those event records.

## Withdraws from Escrow and TSS

The escrow contract has an owner/admin programmed into it.  This the account that may authorize token withdraws from the contract.

Rather than doing contract-level multi-sig in the solidity, we using a threshold signature scheme to combine multiple partial signatures in our application to produce a single signature that works natively with Ethereum transactions.

TODO: - bring over some of the info from https://github.com/kwilteam/kwil-db/issues/360#issuecomment-1787338060
 - update with latest plan using one of the binance-tss forks or taurusgroup.
 - describe distributed key gen (DKG) and signing processes.

Presently we are imagining no need to change the collective public key, but rather regenerate the private key *shares* when the validator set needs to change.

Well make a dedicate wiki page for this.