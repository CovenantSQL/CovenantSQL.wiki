## 0. Download CovenantSQL Tools

Please download v0.0.1 release tools on [github](https://github.com/CovenantSQL/CovenantSQL/releases/tag/v0.0.1).

## 1. Generate config file with `idminer` to connect TestNet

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

After running `idminer`, it will generate a configured file in `./conf`.

## 2. Generate wallet address from private key

Private key can be found in `./conf`.

```bash
$ idminer -tool addrgen -private ./conf/private.key
Enter master key(default: ""):
⏎
wallet address: 4jXvNvPHKNPU8Sncz5u5F5WSGcgXmzC1g8RuAXTCJzLsbF9Dsf9
```

## 3. Get your PTC on Faucet

The faucet address: [CovenantSQL Testnet Faucet](https://testnet.covenantsql.io/).

## 4. Create database using `CLI`

```bash
$ covenantcli -config conf/config.yaml -create 1
INFO[0000]
### Public Key ###
039bc931161383c994ab9b81e95ddc1494b0efeb1cb735bb91e1043a1d6b98ebfd
### Public Key ###
  caller="privatekeystore.go:116 crypto/kms.InitLocalKeyPair"
INFO[0000] the newly created database is: covenantsql://0e9103318821b027f35b96c4fd5562683543276b72c488966d616bfe0fe4d213  caller="main.go:297 main.main"
```

Here, `1` refers that *one* node will be created for this database. `covenantsql://...` is a database address which is used by SDK and CLI to locate the database on the blockchain.

## 5. Documents of CLI and SDK

After creating a database, there are some documents and examples to help you build an application with our database.

- CLI Document: [CLI README.md](https://github.com/CovenantSQL/CovenantSQL/blob/feature/faucet/cmd/cli/README.md)
- SDK Document: [SDK README.md](https://github.com/CovenantSQL/CovenantSQL/blob/feature/faucet/client/README.md)
- SDK Demos: [SDK Demos](https://github.com/CovenantSQL/CovenantSQL/tree/feature/faucet/client/_example)

## 6. SQLChain Explorer

Currently, the database on TestNet is permissionless. Which means that if you know the DSN (address) of a database, you can retrieve all modification history of the database and blocks information on blockchain through [SQLChain Explorer](https://explorer.dbhub.org). 

For more technique details of testnet, please visit:

> [TestNet Release Notes](https://github.com/CovenantSQL/CovenantSQL/wiki/Release-Notes)