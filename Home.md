CYBEX技术文档中所涉及的所有名词，均可以在右侧目录下找到对应解释。

> 注意：CYBEX基于著名的区块链解决方案BitShares及其底层的石墨烯区块链库升级扩展而来，因此，技术文档中的部分将直接引用Bitshares的现有石墨烯技术文档，所有引用内容将会直接链接至原文档并注明出处。

## 开发接入

### API文档

* 调用及通知
  * [HTTP及Websocket调用](https://github.com/CybexDex/cybex-node-doc/wiki/HTTP及Websocket调用)
  * [数据库通知](https://github.com/CybexDex/cybex-node-doc/wiki/数据库通知)
  
* 区块链API
  * 数据库API
     * [对象](https://github.com/CybexDex/cybex-node-doc/blob/master/database-api/objects.md)
     * [区块和事务](https://github.com/CybexDex/cybex-node-doc/blob/master/database-api/blocks-and-transactions.md)
     * [区块链全局](https://github.com/CybexDex/cybex-node-doc/blob/master/database-api/globals.md)
     * [账户](https://github.com/CybexDex/cybex-node-doc/blob/master/database-api/accounts.md)
     * [余额](https://github.com/CybexDex/cybex-node-doc/blob/master/database-api/balances.md)
     * [资产](https://github.com/CybexDex/cybex-node-doc/blob/master/database-api/assets.md)
     * [市场/喂价](https://github.com/CybexDex/cybex-node-doc/blob/master/database-api/markets-feeds.md)
     * [见证人节点](https://github.com/CybexDex/cybex-node-doc/blob/master/database-api/witnesses.md)
     * [理事会成员](https://github.com/CybexDex/cybex-node-doc/blob/master/database-api/committee-members.md)
  * 账户历史API
  * 加密API
  * 网络广播API
  * 网络节点API

* 区块对象及标识
  * [对象及ID](https://github.com/CybexDex/cybex-node-doc/wiki/区块链对象及ID)

### 操作结构及数据类型

* [操作结构](https://github.com/CybexDex/cybexjs/blob/master/serializer/src/operations.js)
  * [常用操作 (by Bitshares)](https://bitshares.org/doxygen/group__operations.html)
  * 常用操作说明

* [数据类型](https://github.com/CybexDex/cybexjs/blob/master/serializer/src/types.js)

### 库

* [Python库](https://github.com/CybexDex/cybex-node-doc/tree/master/transaction/python)

* [JavaScript库](https://github.com/CybexDex/cybex-node-doc/wiki/JavaScript库)

## 应用场景

### 已经发行的通证
接入CYBEX网络并通过DEX交易所提升自身流动性
* [成为CYBEX网关](https://github.com/CybexDex/cybex-node-doc/wiki/成为CYBEX网关)
* 开发指南

### 加密数字货币钱包
使用CYBEX链上资产为用户提供传统支付服务
* 运行并使用CLI-Wallet
* 开发指南

***

The glossary of terms in CYBEX technical documentation is provided on the right.

> Notes: CYBEX built on and extended from the well-known BitShares and its underlying Graphene Blockchain Library. Several parts of CYBEX technical documentations will refer to the available and accessible Graphene docs. All the reference will be linked to the original articles and indicate the sources.

## INTEGRATION GUIDE

### API Guide

* Calls and Notifications
  * [HTTP and Websocket Calls](https://github.com/CybexDex/cybex-node-doc/wiki/HTTP-and-Websocket-Calls)
  * [Database Notifications](https://github.com/CybexDex/cybex-node-doc/wiki/Database-Notifications)

* Blockchain APIs
  * Database API
    * [Objects](https://github.com/CybexDex/cybex-node-doc/blob/master/database-api/objects.md)
    * [Blocks and transactions](https://github.com/CybexDex/cybex-node-doc/blob/master/database-api/blocks-and-transactions.md)
    * [Globals](https://github.com/CybexDex/cybex-node-doc/blob/master/database-api/globals.md)
    * [Accounts](https://github.com/CybexDex/cybex-node-doc/blob/master/database-api/accounts.md)
    * [Balances](https://github.com/CybexDex/cybex-node-doc/blob/master/database-api/balances.md)
    * [Assets](https://github.com/CybexDex/cybex-node-doc/blob/master/database-api/assets.md)
    * [Markets/feeds](https://github.com/CybexDex/cybex-node-doc/blob/master/database-api/markets-feeds.md)
    * [Witnesses](https://github.com/CybexDex/cybex-node-doc/blob/master/database-api/witnesses.md)
    * [Committee members](https://github.com/CybexDex/cybex-node-doc/blob/master/database-api/committee-members.md)
  * Account History API
  * Crypto API
  * Network Broadcast API
  * Network Nodes API

* Blockchain Objects and Identifiers
  * [Objects and IDs](https://github.com/CybexDex/cybex-node-doc/wiki/Blockchain-Objects-and-Identifiers)

### Operations and Types

* [Operations](https://github.com/CybexDex/cybexjs/blob/master/serializer/src/operations.js)
  * [Core Operations (by Bitshares)](https://bitshares.org/doxygen/group__operations.html)
  * Core Operation Introduction

* [Types](https://github.com/CybexDex/cybexjs/blob/master/serializer/src/types.js)

### Libraries

* Python Library

* JavaScript Library
  * [JavaScript Websocket Library(by Bitshares)](https://github.com/bitshares/bitsharesjs-ws)
  * [JavaScript Library(by Bitshares)](https://github.com/bitshares/bitsharesjs)

## USE CASES

### Established Altcoins and Tokens
interact with CYBEX network and make use of DEX to increase liquidity
* [Become a CYBEX Gateway (by Daniel Larimer)](http://bytemaster.github.io/update/2014/12/18/Benefits-of-Being-a-BitShares-Gateway/#)
* Integration Instructions

### Cryptocurrency Wallets
make use of the assets of CYBEX network as a traditional payment solutions
* Run and Use Cli-Wallet
* Integration Instructions