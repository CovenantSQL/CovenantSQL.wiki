# Release Notes
## Release @2018-09-26
### TestNet 
1. Ready for CLI or SDK usage. For now, Linux & OSX supported only.
1. SQL Chain Explorer is ready.
#### TestNet Known Issues
1. Main Chain
   1. Allocation algorithm for BlockProducer and Miner is incomplete.
   1. Joining as BP or Miner is unsupported for now. _Fix@2018-10-12_
   1. Forking Recovery algorithm is incomplete.
1. Connector
   1. [Java](https://github.com/CovenantSQL/covenant-connector) and [Golang Connector](https://github.com/CovenantSQL/CovenantSQL/tree/develop/client) is ready.
   1. ĐApp support for ETH or EOS is incomplete. 
   1. Java connector protocol is based on RESTful HTTPS, change to Golang DH-RPC latter.
1. Database
   1. Cartesian product or big join caused OOM. _Fix@2018-10-12_
   1. SQL Query filter is incomplete. _Fix@2018-10-12_
   1. Forking Recovery algorithm is incomplete.
   1. Database for TestNet is World Open on [Explorer](https://explorer.dbhub.org).

***
