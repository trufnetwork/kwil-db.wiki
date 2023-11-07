This page describes our production-like test environment, which is meant to be a staging area that closely resembles an actual production environment.  In particular, this means:

- multiple geographically distributed nodes
- a mix of validators and sentry nodes
- actual utilization (both continuously at some relatively tame pace, and under higher load from interactive developer testing)

## Motivation

This network has just gotten going, and there is not yet continuous deployment or automatic updating with every change that passes CI, however even manually deploying new revisions of `kwild` (or `kgw`) has benefits:

- Reproducibility of Production Issues. Combining a live network with the `stress` tool in various configurations (slow and aggressive), we can catch issues that would otherwise slip past our acceptance and integration tests.
- Quick Feedback Loop. We can catch unexpected breaking changes early. e.g. upgrading existing nodes and re-adding sentry nodes will fail if we unintentionally change consensus-critical code or parameters.
- Performance Testing.  With a realistic network scenario (multiple geographically distributed datacenters), and typical cloud VMs, we can get a better idea of what utilization patterns are actually feasible and when performance issues and resource limitations appear.
- Security Hardening.  We might not realize there are even very trivially-exploitable security issues and DoS vulnerabilities if the services are never exposed to internet traffic until release.
- Building Confidence. Releasing to production shouldn't be a blind leap, and a functional network that has survived many updates should give us assurances that we can release without major issue.

I have used GitHub webhooks in the past to do automatic updating of such service on merge to `main`/`master`, but I suspect that we would only apply automatic updating to a small set of sentry nodes. Updating the validator nodes and some of the other nodes are likely to be simple but manual tasks for now as we get a feel for how network upgrades will proceed in practice.

## Joining as a Sentry Node

Currently there are two nodes listening on their public interfaces, allowing anyone to join the network as a non-validator (sentry node). This setup is how most public blockchain networks operate, and although we are currently focusing on more controlled deployment scenarios it is helpful to:
- allow developers to join and sync freely for testing
- allow the nodes to face potential abuses that they are likely to experience in production, which includes low level DoS issues to more Kwil- or Tendermint-specific attacks

To join the network, it is necessary to edit your `config.toml` and `abci/config/genesis.json` files.

### `config.toml`

This is probably only important config if the joining node wishes to be a validator, but here are the timeouts used on the validator nodes:

```toml
#### Timeouts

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

#### `persistent_peers`

There are two listening nodes:

`persistent_peers = "89cfd3c08b69080a4390b52772f788942e60edd8@155.138.247.43:26656,a914373b223faab3a3045d249fd2ddc54a449419@65.20.100.97:26656"`

You only need one of the above nodes listed.

### `genesis.json`

<details>
  <summary>genesis.json</summary>

```json
{
  "genesis_time": "2023-10-27T20:15:45.430690728Z",
  "chain_id": "kwil-dev-0",
  "initial_height": 1,
  "app_hash": null,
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
    "without_gas_costs": true
  },
  "validators": [
    {
      "pub_key": "bbb1aae66a5c7f6272f7c4af8fe374301f206adcc158f03fc41d3608b57466f4",
      "power": 1,
      "name": "validator-0"
    }
  ]
}
```
</details>