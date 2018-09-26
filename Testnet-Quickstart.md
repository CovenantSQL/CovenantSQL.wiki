# Testnet Quickstart 

## Download CovenantSQL Tools

Please download v0.0.1 release tools on [github](https://github.com/CovenantSQL/CovenantSQL/releases/tag/v0.0.1).

## Generate Configuration File with `idminer` to Connect Testnet

```bash
$ idminer -tool confgen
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

After running `idminer`, it will generate a configured file on `./conf`.

## Get Your PTC on Faucet

The faucet address: [CovenantSQL Testnet Faucet](https://testnet.covenantsql.io/).

## Create Database Using `cli`

```bash
$ covenantcli -config conf/config.yaml -create 1
INFO[0000]
### Public Key ###
039bc931161383c994ab9b81e95ddc1494b0efeb1cb735bb91e1043a1d6b98ebfd
### Public Key ###
  caller="privatekeystore.go:116 crypto/kms.InitLocalKeyPair"
INFO[0000] the newly created database is: covenantsql://0e9103318821b027f35b96c4fd5562683543276b72c488966d616bfe0fe4d213  caller="main.go:297 main.main"
```

Here, `1` refers that *one* node will be created for this database. `covenantsql://...` is a database address which is used by SDK and `cli` to locate the database on blockchain.

## Document of `cli` and SDK

- `cli` document: [CovenantSQL/README.md at feature/faucet · CovenantSQL/CovenantSQL · GitHub](https://github.com/CovenantSQL/CovenantSQL/blob/feature/faucet/cmd/cli/README.md)
- SDK document: [CovenantSQL/README.md at feature/faucet · CovenantSQL/CovenantSQL · GitHub](https://github.com/CovenantSQL/CovenantSQL/blob/feature/faucet/client/README.md)
- SDK Demos: [CovenantSQL/client/_example at feature/faucet · CovenantSQL/CovenantSQL](https://github.com/CovenantSQL/CovenantSQL/tree/feature/faucet/client/_example)

## SQLChain Explorer

Currently the database on testnet is permissionless. Which means that if you know the DSN (address) of database, you can retrieve all modification history of the database and blocks information on blockchain through [Explorer](https://explorer.dbhub.org). 

For more technique details of testnet, please visit:
> [TestNet Release Notes](https://github.com/CovenantSQL/CovenantSQL/wiki/Release-Notes)