# CovenantSQL Testnet Quickstart

[CovenantSQL](https://github.com/CovenantSQL/CovenantSQL/blob/develop/README.md) is a decentralized, crowdsourcing SQL database on blockchain with features:

1. **SQL**: most SQL-92 support.
1. **Decentralize**: decentralize with our consensus algorithm DH-RPC & Kayak.
1. **Privacy**: access with granted permission and Encryption Pass.
1. **Immutable**: query history in CovenantSQL is immutable and trackable.

We believe [On the next Internet, everyone should have a complete **Data Rights**](https://medium.com/@covenant_labs/covenantsql-the-sql-database-on-blockchain-db027aaf1e0e)

## 0. Download CovenantSQL Tools

Download latest release on [github](https://github.com/CovenantSQL/CovenantSQL/releases).

## 1. Generate config file with `cql-utils` to connect TestNet

```bash
$ cql-utils -tool confgen
Generating key pair...
Enter master key(press Enter for default: ""):
⏎
Private key file: conf/private.key
Public key's hex: 02296ea73240dcd69d2b3f1fb754c8debdf68c62147488abb10165428667ec8cbd
Generated key pair.
Generating nonce...
nonce: {{731613648 0 0 0} 11 001ea9c8381c4e8bb875372df9e02cd74326cbec33ef6f5d4c6829fcbf5012e9}
node id: 001ea9c8381c4e8bb875372df9e02cd74326cbec33ef6f5d4c6829fcbf5012e9
Generated nonce.
Generating config file...
Generated nonce.
```

After running `cql-utils`, it will generate a configured file in `./conf`.

## 2. Generate wallet address from private key

Private key can be found in `./conf`.

```bash
$ cql-utils -tool addrgen -private ./conf/private.key
Enter master key(default: ""):
⏎
wallet address: 4jXvNvPHKNPU8Sncz5u5F5WSGcgXmzC1g8RuAXTCJzLsbF9Dsf9
```

## 3. Get your PTC on Faucet

The faucet address: [CovenantSQL Testnet Faucet](https://testnet.covenantsql.io/).

Use `cql` to check your wallet balance:

```bash
$ cql -config conf/config.yaml -get-balance
INFO[0000] stable coin balance is: 100                   caller="main.go:246 main.main"
INFO[0000] covenant coin balance is: 0                   caller="main.go:247 main.main"
```

Here, I got **"stable coin balance is: 100"**.

If you want more PTC for a longer time testing or using, please contact [webmaster@covenantsql.io](mailto:webmaster@covenantsql.io).

## 4. Create database using `CLI`

```bash
$ cql -config conf/config.yaml -create '{"TargetMiners": ["1a7b0959bbd0d0ec529278a61c0056c277bffe75b2646e1699b46b10a90210be"]}'
INFO[0000] the newly created database is: "covenantsql://0a10b74439f2376d828c9a70fd538dac4b69e0f4065424feebc0f5dbc8b34872?use_follower=false&use_leader=true"
```

Here, `TargetMiners` includes all miners that agree to be your miners. You can get miners from [CovenantSQL Testnet Faucet](https://testnet.covenantsql.io/). After applying for PTC on Faucet, we will distribute a miner to you for testing. `covenantsql://...` is a database address which is used by SDK and CLI to locate the database on the blockchain.

## 5. Documents of CLI and SDK

After creating a database, there are some documents and examples to help you build an application with our database.

- CLI Document: [CLI README.md](https://github.com/CovenantSQL/CovenantSQL/tree/develop/cmd/cql/README.md)
- SDK Document: [SDK README.md](https://github.com/CovenantSQL/CovenantSQL/tree/develop/client/README.md)
- SDK Demos: [SDK Demos](https://github.com/CovenantSQL/CovenantSQL/tree/develop/client/_example)

## 6. SQLChain Explorer

Currently, the database on TestNet is permissionless. Which means that if you know the DSN (address) of a database, you can retrieve all modification history of the database and blocks information on blockchain through [SQLChain Explorer](https://explorer.dbhub.org). 

For more technique details of testnet, please visit:

> [TestNet Release Notes](https://github.com/CovenantSQL/CovenantSQL/wiki/Release-Notes)