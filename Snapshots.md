Kwil 0.8 starts supporting logical snapshots of the Kwildb. Snapshots enable the below functionality:

* Accelerate the catch-up process of the new node joining a network using statesync. This results to drastically shorter times for joining a network but the block history is truncated.

* Network migrations: Start the network with the previous state with the Kwild version upgrades

## Snapshots

Snapshots can be enabled on the Kwil node by providing the below configuration in the `config.toml`

```yaml
[app.snapshots]

# Enables snapshots
enabled = true

# Path to the snapshots directory
snapshot_dir = "snapshots"

# (Multiples of) Heights at which the database is snapshotted.
snapshot_heights = 10

# Maximum number of snapshots to store on disk
max_snapshots = 3
```

### Snapshot Store

Snapshots generated are stored on the disk at the location specified above using `snapshot_dir`. Below is the strict layout of the snapshots on the disk.
```
SnapshotsDir:
    snapshot-<height1>:
	snapshot-format-0
	    header.json
	    chunks:
    	        chunk-0
		chunk-1
		...
		chunk-n

    snapshot-<height2>:
	snapshot-format-0
	    header.json
	    chunks:
		chunk-0
		chunk-1
		...
                chunk-n
```

Snapshot store only stores upto configured `max_snapshots`, when the limit is reached, the oldest snapshots are deleted to accommodate the new ones.

Kwild currently only supports snapshots of format plain-text sql logical dumps with gzip compression (Format version 0). This can be extended to support other formats in future.

### Deterministic Snapshots
 
To make snapshots deterministic at a given block height across all the nodes following precautions are taken:

* Snapshots are taken at the end of the block commit.

* Create a PostgreSQL `snapshot-id` by executing `pg_export_snapshot()` using a transaction with serializable isolation level and don't close the transaction until the snapshot is generated.

* Running `pg_dump` with the snapshot-id generated above.

* Sanitizing the logical dump by removing white spaces, SET and SELECT statements that are not required, ordering the COPY blocks deterministically. 

This ensures that the snapshots taken at a given block height are consistent and deterministic across all the nodes. 

## StateSync
