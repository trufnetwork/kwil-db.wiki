# v0.8

## Major Priorities

#### Kuneiform Upgrades
###### Kuneiform Changes
- Strong typing for inputs
- Defined returns
- Public and Private tables
###### Procedural Language
- Variable declarations
- If/elseif/else
- For loops
- Basic arithmetic (we need to ensure that division is deterministic)
###### New Types
- BLOB: equivalent of Golang's []byte
- uint256: for storing token information from smart contracts
- uuid: for primary keys. users are currently storing them as 36 char strings
- boolean
- some sort of fixed point variable (this is a major feature request from truflation)
#### Pricing
- Functions for estimating query cost, in which statistics can be passed
- Statistics tracking for tables
- Basic pricing for procedural language

#### Snapshots
* Protocol for snapshotting information from the database
* Network migrations via snapshots
* Network sync via snapshots
## Minor Priorities

- System-Wide Strong Typing
- Network recovery tools (`kwil-admin`)
- gRPC -> JSON RPC (potentially major?)
- DB access optimizations, particularly around voting
- Improved error handling for parsers, database