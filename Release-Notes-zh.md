## v0.0.3 Release Note

[完整的****Changelog](https://github.com/CovenantSQL/CovenantSQL/compare/v0.0.2...v0.0.3)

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