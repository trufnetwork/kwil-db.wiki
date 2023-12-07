I have made an example document of what I think a basic oracle system may look like.

## The Oracle Interface
Let's assume this is a basic starting point for our oracle interface:

```go
// Oracle is the interface for the oracle.
type Oracle interface {
	// Start starts the oracle.
	// This would be run in a goroutine when the node starts.
	Start(ctx context.Context, rec OracleReceiver, config map[string]string) error

	// Stop stops the oracle.
	// It is called when a node is shutting down.
	Stop(ctx context.Context) error
}

// OracleReceiver is the interface that receives oracle data.
// It is implemented by Kwil, and is used by the oracle to send data to Kwil.
type OracleReceiver interface {
	// Submit submits the oracle data to Kwil.
	Submit(ctx context.Context, data *Submission) error
}

// Submission is a submission to the oracle.
type Submission struct {
	DBID string
	Action string
	Inputs []string
}
```
_we would likely want to support configurations and such, but it is a starting point_

An example implementation might look like

```go
func (e *exampleOracle) Start(ctx context.Context, rec OracleReceiver, config map[string]string) error {
	e.close = make(chan struct{})
	
	// do some configuration

	go func() {
		for {
			select {
			case <-e.close:
				return
			default:
				// do stuff
				// submit to Kwil
				err := rec.Submit(ctx, &Submission{
					DBID: "xabc",
					Action: "my_action",
					Inputs: []string{"input1", "input2"},
				})
				if err != nil {
					fmt.Println(err)
				}
			}
		}
	}()
	
	return nil
}

  

func (e *exampleOracle) Stop(ctx context.Context) error {
	close(e.close)

	return nil
}
```

## Schemas

Schemas would exist likely separately from oracles.  We would certainly create ways to have "genesis" schemas that are built into the network, but by and large an oracle can target whatever schema and action it wants.  A single oracle could even target many actions across many databases within the same event, if it so wanted.

```
action submit_from_oracle($input1, $input2) oracle {
	// do something
}
```

## Configuration

Oracles could be given configurations by node operators.  This would enable passing of environment variables, such as infura providers, api keys, etc.

config.toml
```toml
[log]  
[app]  
[oracles]
[oracles.oracle1]
rpc_url = "google.com"
[oracles.oracle2]
api_key = "abc123"
```

Configs would be scoped to each oracle, as so:

Within oracle1:
```go
func (oracle1) Start(ctx context.Context, rec OracleReceiver, config map[string]string) error {
	rpc := config["rpc_url"]
	// rpc = "google.com"

	api_key = config["api_key"]
	// api_key = nil, since we are in oracle1 and not oracle2
}
```


# Examples

## Example 1: Deposit Account Store
Deposit Account Store writes deposits to the account store.

### Oracle

```go
type depositOracle struct {
	close chan struct{}
}

func (e *depositOracle) Start(ctx context.Context, rec OracleReceiver, config map[string]string) error {
	e.close = make(chan struct{})

	chain, ok := config["chain"]
	if !ok {
		return fmt.Errorf("no chain configured for oracle")
	}

	rpc, ok := config["rpc"]
	if !ok {
		return fmt.Errorf("no rpc configured for oracle")
	}
	_ = chain
	_ = rpc

	go func() {
		for {
			select {
			case <-e.close:
				return
			default:
				// poll for new deposits

				// once received, submit to Kwil
				err := rec.Submit(ctx, &Submission{
					DBID:   "accounts",
					Action: "deposit",
					Inputs: []string{"0xdeadbeef", "100"},
				})
				if err != nil {
					fmt.Println(err)
				}
			}
		}
	}()

	return nil
}
```

## Example 2: idOS NEAR Addresses
The idOS NEAR Addresses oracle keeps a database updated with the mappings of NEAR accounts.

In addition to the oracle being included at compile time, the schema would probably either be embedded at compile time or set at runtime, uniformly across the network, for the lifetime of the network.
### Schema

```
database near_accounts;

table accounts {
	id string primary,
	implicit_address string
}

table addresses {
	id string primary,
	name string unique,
	account_id string,
	foreign_key(account_id) references accounts(id)
}

table access_keys {
	id string primary,
	public_key string unique,
	account_id string,
	foreign_key(account_id) references accounts(id)
}

// add_account gets called when a new account is used on the NEAR blockchain
action add_account($id, $id2, $addr) oracle {
	INSERT INTO accounts (id, implicit_address)
	VALUES ($id, $addr);

	// implicit addresses are also valid identifiers
	INSERT INTO addresses (id, name, account_id)
	VALUES ($id2, $addr, $id);
}

// add_address gets called each time a named address is given to an account
action add_address($id, $name, $account_id) oracle {
	INSERT INTO addresses (id, name, account_id)
	VALUES ($id, $name, $account_id);
}

// and more for removing addresses, adding access keys, etc.
```

### Oracle

The oracle might look something like:
```go
type nearOracle struct {
	close chan struct{}
}

func (e *nearOracle) Start(ctx context.Context, rec OracleReceiver, config map[string]string) error {
	e.close = make(chan struct{})

	rpc, ok := config["rpc"]
	if !ok {
		return fmt.Errorf("no rpc configured for oracle")
	}
	_ = rpc

	go func() {
		for {
			select {
			case <-e.close:
				return
			default:
				// poll for new events
				// from the chain:
				var e eventType
				var submission *Submission

				// switch based on event type
				switch e {
				case eventTypeNewAccount:
					submission = &Submission{
						DBID:   "near_accounts",
						Action: "add_account",
						Inputs: []string{"account_id_1", "address_id_1", "implicit_address"},
					}
				case eventTypeNewAddress:
					submission = &Submission{
						DBID:   "near_accounts",
						Action: "add_address",
						Inputs: []string{"address_id_2", "0xdeadbeef", "account_id_1"},
					}
				}

				// once received, submit to Kwil
				err := rec.Submit(ctx, submission)
				if err != nil {
					fmt.Println(err)
				}
			}
		}
	}()

	return nil
}
```
