This page describes our production-like test environment, which is meant to be a staging area that closely resembles an actual production environment.  In particular, this means:

- multiple geographically distributed nodes
- a mix of validators and sentry nodes
- actual utilization (both continuously at some relatively tame pace, and under higher load from interactive developer testing)

OK, just show me how to [connect as a peer node](#joining-as-a-sentry-node) or [use the end-user RPC service](#accessing-as-an-end-user).

## Deployed Version

`v0.8-pre` @ [2b56177bbc5a64afa5fa6cc290e34370883606af](https://github.com/kwilteam/kwil-db/commit/2b56177bbc5a64afa5fa6cc290e34370883606af)

## Motivation

This network has just gotten going, and there is not yet continuous deployment or automatic updating with every change that passes CI, however even manually deploying new revisions of `kwild` (or `kgw`) has benefits:

- Reproducibility of Production Issues. Combining a live network with the `stress` tool in various configurations (slow and aggressive), we can catch issues that would otherwise slip past our acceptance and integration tests.
- Quick Feedback Loop. We can catch unexpected breaking changes early. e.g. upgrading existing nodes and re-adding sentry nodes will fail if we unintentionally change consensus-critical code or parameters.
- Performance Testing.  With a realistic network scenario (multiple geographically distributed datacenters), and typical cloud VMs, we can get a better idea of what utilization patterns are actually feasible and when performance issues and resource limitations appear.
- Security Hardening.  We might not realize there are even very trivially-exploitable security issues and DoS vulnerabilities if the services are never exposed to internet traffic until release.
- Building Confidence. Releasing to production shouldn't be a blind leap, and a functional network that has survived many updates should give us assurances that we can release without major issue.

I have used GitHub webhooks in the past to do automatic updating of such service on merge to `main`/`master`, but I suspect that we would only apply automatic updating to a small set of sentry nodes. Updating the validator nodes and some of the other nodes are likely to be simple but manual tasks for now as we get a feel for how network upgrades will proceed in practice.

## Accessing as an End User

**NOTE:** Gas is enabled on this network presently. You will need to get funds from the faucet at http://3.80.52.120:3000/  You may then transfer funds between accounts with the `kwil-cli account transfer` command.  See the `account balance` command as well.

Use the network via the HTTP RPC service on port 8080.

We may add a kgw for testing as well, but presently the nodes RPC services are the only way to access the network.

## Joining as a Sentry Node

Currently there are two nodes listening on their public interfaces, allowing anyone to join the network as a non-validator (sentry node). This setup is how most public blockchain networks operate, and although we are currently focusing on more controlled deployment scenarios it is helpful to:
- allow developers to join and sync freely for testing
- allow the nodes to face potential abuses that they are likely to experience in production, which includes low level DoS issues to more Kwil- or Tendermint-specific attacks

To join the network, it is necessary to edit your `config.toml` and `genesis.json` files.

### `config.toml`

#### `seeds`

We now use the `seeds` setting to connect instead of the `persistent_peers` to connect.  Edit your config and remove `persistent_peers` and add:

`seeds = "03717d5317c76941f2b05738343fdddc3f932141@3.80.52.120:16656"`

For reference you are likely to see connections with the following nodes:
- `643af2a0462cea175047c4b8a18817dd9429bb0b@3.80.52.120:26656`
- `a914373b223faab3a3045d249fd2ddc54a449419@3.72.232.3:26656`

#### Timeouts

This is probably only important config if the joining node wishes to be a validator, but here are the timeouts used on the validator nodes:

```toml
[chain.consensus]

# How long we wait for a proposal block before prevoting nil
timeout_propose = "3s"

# How long we wait after receiving +2/3 prevotes for “anything” (ie. not a single block or nil)
timeout_prevote = "2s"

# How long we wait after receiving +2/3 precommits for “anything” (ie. not a single block or nil)
timeout_precommit = "2s"

# How long we wait after committing a block, before starting on the new
# height (this gives us a chance to receive some more precommits, even
# though we already have +2/3).
timeout_commit = "6s"
```

### `genesis.json`

Use _exactly_ this in your genesis.json:

```json
{
  "genesis_time": "2024-05-12T03:44:12.602687229Z",
  "chain_id": "kwil-chain-10",
  "initial_height": 1,
  "app_hash": null,
  "alloc": {
    "307045762e0d74bd8e7196151b950df73d4feea4": 1234567890000000000000000000000,
    "4ac6d06721e51ca5ded3470893aec1d9f48fc834": 9876543210,
    "997ccd99f95ae68327609938b62201caad61227bb3c5e04e0bedf529d5e306c9": 100000000000000000000000,
    "dc18f4993e93b50486e3e54e27d91d57cee1da07": 1234567890000000000000000
  },
  "consensus_params": {
    "block": {
      "max_bytes": 6291456,
      "max_gas": -1
    },
    "evidence": {
      "max_age_num_blocks": 100000,
      "max_age_duration": 172800000000000,
      "max_bytes": 1048576
    },
    "version": {
      "app": 0
    },
    "validator": {
      "pub_key_types": [
        "ed25519"
      ],
      "join_expiry": 14400
    },
    "without_nonces": false,
    "without_gas_costs": false
  },
  "validators": [
    {
      "pub_key": "997ccd99f95ae68327609938b62201caad61227bb3c5e04e0bedf529d5e306c9",
      "power": 1,
      "name": "validator-0"
    }
  ]
}
```
