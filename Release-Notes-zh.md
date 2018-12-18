## v0.0.6 Release Note
[完整的Changelog](https://github.com/CovenantSQL/CovenantSQL/compare/v0.0.5...v0.0.6)

**主要进展**

- 我们对正在运行的数据库 Query 和网络 Session 做了生命周期绑定，确保当 Session 断开的时候相应的孤儿查询会被 Cancel
- 在数据库连接串上增加连接从服务器的选项
- CovenantSQL 现在有了一个 [Gitter 聊天室](https://gitter.im/CovenantSQL/CovenantSQL)，欢迎来交流

**进行中**

- 进行 Miner 宕机恢复的自动化严苛测试
- 纯异步化的主链逻辑
- Sharding 功能对于聚集函数支持的优化

**Bug修复:**

- 修复由于 Cloudflare.com 增加新的 DNSSEC 相关的 DNSKEY 导致 BP 初始化失败的问题

**关闭的Issues:**

- Could not run in docker based alpine image [\#134](https://github.com/CovenantSQL/CovenantSQL/issues/134)
- Quickstart cli document 404 [\#97](https://github.com/CovenantSQL/CovenantSQL/issues/97)
- Any plan to NodeJS support? [\#80](https://github.com/CovenantSQL/CovenantSQL/issues/80)

**合并的PR:**

- Add a Gitter chat badge to README.md [\#137](https://github.com/CovenantSQL/CovenantSQL/pull/137) ([gitter-badger](https://github.com/gitter-badger))
- Add DSN options to enable SQL queries on follower nodes [\#136](https://github.com/CovenantSQL/CovenantSQL/pull/136) ([ggicci](https://github.com/ggicci))
- If smux session dead, cancel the context passed to RPC through Envelope [\#133](https://github.com/CovenantSQL/CovenantSQL/pull/133) ([auxten](https://github.com/auxten))
- Add new cloudflare.com DNSKEY [\#132](https://github.com/CovenantSQL/CovenantSQL/pull/132) ([auxten](https://github.com/auxten))
- Prepare for auto bench in jenkins environment. [\#131](https://github.com/CovenantSQL/CovenantSQL/pull/131) ([laodouya](https://github.com/laodouya))

## v0.0.5 & v0.0.4 Release Note

[完整的Changelog](https://github.com/CovenantSQL/CovenantSQL/compare/v0.0.3...v0.0.5)

**主要进展**

- 我们的新版`Kayak共识引擎`实现完成，在一个引擎中支持`区块链 + 分布式并发事务 + 强/最终一致性`
  - [强一致性 Kayak](https://github.com/CovenantSQL/CovenantSQL/tree/develop/kayak)
  - [最终一致性 Xenomint](https://github.com/CovenantSQL/CovenantSQL/tree/develop/xenomint)

- 一个 FUSE 接口的，基于 CovenantSQL 的分布式文件系统的[预览版](https://github.com/CovenantSQL/CovenantSQL/tree/develop/cmd/cql-fuse)

**进行中**

- 精确到数据库列级别的 `RBAC 权限控制`，以及 `端到端`/`KeyServer 代理` 模式的加密
- 面向时序大数据的 Sharding 支持
- 优化 Xenomint 细节，继续提升性能
- FUSE 的 Bug 修复

**Bug修复:**

- Stuck in 2pc inconsistent state error [\#56](https://github.com/CovenantSQL/CovenantSQL/issues/56)
- Potential deadlock in testing [\#93](https://github.com/CovenantSQL/CovenantSQL/issues/93)

**关闭的Issues:**

- 用 cql 来查看你的钱包余额时出错 [\#111](https://github.com/CovenantSQL/CovenantSQL/issues/111)
- Where can I find covenantsql.io/covenantsql\_adapter [\#53](https://github.com/CovenantSQL/CovenantSQL/issues/53)

**合并的PR:**

- Fix table name should add space in one test case. [\#128](https://github.com/CovenantSQL/CovenantSQL/pull/128) ([laodouya](https://github.com/laodouya))
- Fix memory exhausting issue [\#127](https://github.com/CovenantSQL/CovenantSQL/pull/127) ([leventeliu](https://github.com/leventeliu))
- Add block cache pruning [\#126](https://github.com/CovenantSQL/CovenantSQL/pull/126) ([leventeliu](https://github.com/leventeliu))
- Utils/Profiler log field name wrong. [\#124](https://github.com/CovenantSQL/CovenantSQL/pull/124) ([laodouya](https://github.com/laodouya))
- Add simple Pub Sub framework and fix bug during long march [\#122](https://github.com/CovenantSQL/CovenantSQL/pull/122) ([auxten](https://github.com/auxten))
- Move client.conn.pCaller init in newConn [\#121](https://github.com/CovenantSQL/CovenantSQL/pull/121) ([auxten](https://github.com/auxten))
- Fix broken BenchmarkMinerXXX add BenchmarkMinerTwo to travis [\#120](https://github.com/CovenantSQL/CovenantSQL/pull/120) ([auxten](https://github.com/auxten))
- FUSE on CovenantSQL [\#119](https://github.com/CovenantSQL/CovenantSQL/pull/119) ([auxten](https://github.com/auxten))
- Integration bench test support on exist database file. [\#118](https://github.com/CovenantSQL/CovenantSQL/pull/118) ([laodouya](https://github.com/laodouya))
- Move HashSignVerifier definition to crypto package [\#117](https://github.com/CovenantSQL/CovenantSQL/pull/117) ([leventeliu](https://github.com/leventeliu))
- Increase project test coverage and fix bugs in kayak [\#116](https://github.com/CovenantSQL/CovenantSQL/pull/116) ([xq262144](https://github.com/xq262144))
- Fix invalid parent, and increate block producing period on main chain [\#115](https://github.com/CovenantSQL/CovenantSQL/pull/115) ([zeqing-guo](https://github.com/zeqing-guo))
- A shard chain eventual consistency implementation [\#103](https://github.com/CovenantSQL/CovenantSQL/pull/103) ([leventeliu](https://github.com/leventeliu))
- Fix loadChain failure, remove the lock in sync\(\) [\#114](https://github.com/CovenantSQL/CovenantSQL/pull/114) ([zeqing-guo](https://github.com/zeqing-guo))
- Kayak performance improvement refactor [\#112](https://github.com/CovenantSQL/CovenantSQL/pull/112) ([xq262144](https://github.com/xq262144))
- Fix index out of bound, refactor part of sqlchain code [\#110](https://github.com/CovenantSQL/CovenantSQL/pull/110) ([leventeliu](https://github.com/leventeliu))
- Support lastInsertID/affectedRows in kayak [\#109](https://github.com/CovenantSQL/CovenantSQL/pull/109) ([xq262144](https://github.com/xq262144))


## v0.0.3 Release Note

[完整的Changelog](https://github.com/CovenantSQL/CovenantSQL/compare/v0.0.2...v0.0.3)

**主要进展**

- 我们支持一个简单的MySQL二进制协议，它支持mysql-java-connector / Sequel pro / Navicat甚至Matlab！
- 性能调优
    - 从Ethereum-go把[比特币的secp256k1的C实现](https://github.com/CovenantSQL/CovenantSQL/tree/develop/crypto/secp256k1/libsecp256k1)移植到了CovenantSQL，签名验证速度提高了40％。[测试代码和结果](https://gist.github.com/auxten/7f612c197200ced21a04bbee507b3635)
   - 使用[GNTE](https://github.com/CovenantSQL/GNTE)模拟有延迟的全球网络进行Benchmark [\#105](https://github.com/CovenantSQL/CovenantSQL/pull/105)
   - 把hashicorp/yamux替换成了实现更为简单的xtaci/smux。
   - 把SQLChain中用来持久化的BoltDB换成了goLevelDB。[相关Benchmark](https://github.com/siddontang/ledisdb/wiki/Benchmark)

**进行中**

- 我们正在优化我们的`Kayak共识引擎`，在一个引擎中支持`区块链 + 分布式并发事务 + 强/最终一致性`

**Bug修复:**

- Cannot receive tokens from testnet [\#84](https://github.com/CovenantSQL/CovenantSQL/issues/84)
- Potential deadlock in testing [\#93](https://github.com/CovenantSQL/CovenantSQL/issues/93)

**关闭的Issues:**

- Command cqld -version failed without -config parameter [\#99](https://github.com/CovenantSQL/CovenantSQL/issues/99)

**合并的PR:**

- Add call stack print for Error, Fatal and Panic [\#108](https://github.com/CovenantSQL/CovenantSQL/pull/108) ([auxten](https://github.com/auxten))
- Update GNTE submodule to it's newest master [\#105](https://github.com/CovenantSQL/CovenantSQL/pull/105) ([laodouya](https://github.com/laodouya))
- Add GNTE bench test [\#102](https://github.com/CovenantSQL/CovenantSQL/pull/102) ([laodouya](https://github.com/laodouya))
- Use leveldb to instead boltdb on sqlchain [\#101](https://github.com/CovenantSQL/CovenantSQL/pull/101) ([zeqing-guo](https://github.com/zeqing-guo))
- Update Dockerfile, using go1.11 instead [\#100](https://github.com/CovenantSQL/CovenantSQL/pull/100) ([laodouya](https://github.com/laodouya))
- Replace hashicorp/yamux with xtaci/smux [\#98](https://github.com/CovenantSQL/CovenantSQL/pull/98) ([auxten](https://github.com/auxten))
- Update MySQL Adapter to support mysql-java-connector/SequelPro/Navicat [\#96](https://github.com/CovenantSQL/CovenantSQL/pull/96) ([xq262144](https://github.com/xq262144))
- Minerd performance tuning [\#95](https://github.com/CovenantSQL/CovenantSQL/pull/95) ([auxten](https://github.com/auxten))
- Update README [\#91](https://github.com/CovenantSQL/CovenantSQL/pull/91) ([foreseaz](https://github.com/foreseaz))
- Blockproducer Explorer feature including Transaction type encode/decode improvements [\#90](https://github.com/CovenantSQL/CovenantSQL/pull/90) ([xq262144](https://github.com/xq262144))