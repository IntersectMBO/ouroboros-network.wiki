# Overview

The `byron-proxy` project contains a library and two executables: `byron-proxy` and `validator`. 

## byron-proxy

This executable is capable of running a Byron diffusion layer (from `cardano-sl`), a Shelley chain sync server on full blocks (from `cardano-ledger`), and optionally a client to download blocks from one but not both of another `byron-proxy` (or any process running its versioned and mux'd chain sync protocol over TCP) or a Byron peer. The configurations are as follows:

- Shelley server, no client (will not download any blocks).
- Shelley server and Shelley client (no Byron server or client).
- Shelley server, Byron server, Shelley client (Byron peers may download from this peer).
- Shelley server, Byron server, Byron client (Byron peers may download from this peer, will download from Byron peer).

If the Byron server is up, the tip of chain will be announced every 10 seconds to Byron peers. Without this, Byron peers would never download from the `byron-proxy` unless they were in recovery mode (very far behind).

Downloaded blocks are written to an immutable database and an sqlite index to support lookups based on header hash (required for the implementation of a Byron server).

### Usage example:

```sh
$ byron-proxy --database-path db-byron-proxy --index-path index-byron-proxy --configuration-file ./configuration.yaml --configuration-key mainnet_full --server-host 127.0.0.1 --server-port 7777
```

An explanation of the arguments:

- `--database-path` determines where the immutable database for blocks will go. Will be created if it does not exist.
- `--index-path` is for the sqlite database which maps block header hashes to epoch and slot numbers. This is needed because the old Byron network interface always uses header hashes to identify blocks, but the new storage layer uses slot numbers. Will be created if it does not exist.
- `--configuration-file` is the path to a configuration yaml as understood by `cardano-sl`.
- `--configuration-key` is the key in the `--configuration-file` which determines the configuration to use (the yaml may contain many configurations).
- `--server-host` for the Shelley server, where versioned and mux'd chain sync is hosted.
- `--server-port` for the Shelley server.
- `--remote-host` for the Shelley server from which to download blocks (optional).
- `--remote-port` for the Shelley server from which to download blocks (optional).
- `--topology` is the path to a `cardano-sl` topology yaml file. If this is given, the Byron server will be run.

There are more arguments which come from `cardano-sl`, and have the same meaning as they do for `cardano-node`.

## validator

The `validator` will connect to a `byron-proxy` (or any process running its versioned and mux'd chain sync protocol over TCP) and download its entire chain, validating it on-line and stopping in case some blocks fails to validate. It does not store any data on disk. Every validated block will be printed to stdout, unless a `--logger-config` option is given to change this.

### Usage example:

```sh
$ ./validator --server-host 127.0.0.1 --server-port 7777 --logger-config logger-config.yaml
```

## What has been tested

Arrows point in the direction of block transit. `[a] -(p)-> [b]` means `b` downloads from `a` via protocol `p`.

#### `[proxy] -(Shelley)-> [proxy]`

#### `[mainnet] -(Byron)-> [proxy]`

#### `[local Byron] <-(Byron)- [proxy]`

#### `[local Byron] <-(Byron)- [proxy] <-(Shelley)- [proxy] <-(Byron)- [mainnet]`

#### `[validator] <-(Shelley)- [proxy]`