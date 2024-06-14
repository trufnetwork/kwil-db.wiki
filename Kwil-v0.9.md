# Major Priorities

## SQL Pricing

Continuing on the work done by Gavin, we need to add query pricing using logical query plans and database statistics. Currently, it seems that we have support for basic select queries, and still need to add support for aggregates, group bys, joins, and ordering. We also need a pricing plan for state changes from INSERT/UPDATE/DELETEs.

## Procedure Pricing

Currently, procedures simply generate PL/pgSQL to execute against Postgres. This means that users can execute arbitrary (and malicious) procedures that run for a very long time. Therefore, we should use Postgres extensions to allow the procedural language to run with an interpreter that can track the gas while it executes. It will also need to track the gas for any SQL queries used within the procedure.

## Long-Running Migrations

Kwil v0.8 included network migrations, which allowed for network operators to move their state from one Kwil version to the next. As Kwil networks become more mature, turning off and turning back on networks won't be a viable solution. We should support a mechanism for issuing long-running migrations, allowing networks to upgrade to newer (incompatible) network versions. I have already put together a more in-depth outline of how these mechanisms can work [here](<https://github.com/kwilteam/kwil-db/wiki/Long%E2%80%90Running-Network-Migrations>).

## Auto-Deployments

While our goal should be to have Firebird working for v0.8, we need it to be ready for users to use with v0.9. We have already discussed the requirements for this [here](<https://docs.google.com/document/d/1OHfv8S0BIJHl0nF3eriNXtfo89ZovxLeOqY6caAwv7E>).

# Minor Priorities

Below is a list of priorities for this release that are smaller lifts.

- Better logging (got dropped from last release)
- VSCode Kuneiform extension
- Testing framework for Kuneiform
- CometBFT v1.0 upgrade
- Guides (and potentially configurations) for private network deployment
- Metrics for execution, such as block execution time, block size received from comet, etc.
- Metrics on block creation / distribution for specific nodes
- JSON RPC WebSocket server (+ maybe some events)
- Fully remove REST
- Including transaction IDs for logging that follows the transaction life cycles
- Additional REST endpoints on the JSON-RPC service for monitoring