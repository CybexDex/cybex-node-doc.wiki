**网关是一个能够加快价值进出CYBEX网络的可信任交易方。为实现这个目的，网关发行可赎回的借据（以下简称IOU），作为CYBEX区块链上的可替代可分割资产。**

由网关发行的IOU可以在CYBEX网络内的交易中产生作用，并有网关负责承兑至持有人的外部网络账户。网关通过将外部资产（如比特币或在其他主链发行的通证）引入CYBEX网络，起到了进出CYBEX网络的桥梁作用。

因此，网关的工作主要包含以下几个方面：

1）创建、发行资产，即CYBEX内盘IOU；
2）接收用户外部资产，将对应外部资产的内盘IOU转账至用户CYBEX账户；
3）回收用户CYBEX账户内盘IOU，转账相应的外部资产至用户外部账户；

其中，2）3）相当于用户发起的充值、提现操作。

> 注意：CYBEX网关是一个中心化的服务，上述与CYBEX主链交互的操作之外，需要根据网关前置场景的业务逻辑，对内外盘资产的承兑汇率、交易黑白名单等进行设置。同时，为了确保内外盘资产的对应关系，建议网关设计中包含内外部审计的相关逻辑，以避免超发带来的承兑风险。

### 创建资产

创建CYBEX内盘IOU需要通过[asset_create](https://bitshares.org/doxygen/structgraphene_1_1chain_1_1asset__create__operation.html)操作实现，操作说明如下：

| **参数** | **类型** | **必填** | **描述** | **示例** |
| --- | --- | --- | --- | --- |
| fee | asset | Y | 手续费 | 详见[如何获取手续费信息](https://github.com/CybexDex/cybex-node-doc/wiki/常见问题) |
| symbol | string | Y | 资产符号，大于等于5的资产，手续费为500CYB | 为了区别各网关发布的资产，建议命名格式遵循“网关简称.资产符号”的格式，如JADE.ETH，表示瑶池创建并负责承兑的ETH |
| precision | unit8_t | Y | 资产精度，小数点后位数，填写小于等于12的正整数 | 详见[金额和价格如何表示](https://github.com/CybexDex/cybex-node-doc/wiki/常见问题) |
| common_options | asset_options | Y | 资产设置 | 详见下表“common_options参数” |
| bitasset_opts | bitasset_options | N | 智能资产设置 | 网关发行的IOU一般不使用智能资产 |
| is_prediction_market | bool | Y | 是否为预测市场 | 如果该资产为[预测市场的资产](https://github.com/CybexDex/cybex-node-doc/wiki/资产-通证)则设置为true |
| extensions | extensions_type | N | 扩展字段 |  |

**common_options参数**

| **参数** | **类型** | **必填** | **描述** | **示例** |
| --- | --- | --- | --- | --- |
| max_supply | share_type | Y | 资产供给量，即资产总量 | 99999 |
| market_fee_percent | uint16_t | Y | 交易手续费 | 使用该资产进行交易时，除了交易操作本身的手续费外，是否需要额外收取手续费。手续费以交易额的百分比计算，如20，表示交易额的20%为手续费 |
| max_market_fee | share_type | Y | 交易手续费上限 |  |
| issuer_permissions | uint16_t | Y | 发行人权限配置 | 详见下表“asset_issuer_permission_flags” |
| flags | uint16_t | Y | 当前激活的flag | 详见下表“asset_issuer_permission_flags” |
| core_exchange_rate | price | Y | 核心汇率 | 详见下表“core_exchange_rate参数” |
| whitelist_authorities | flat_set<account_id_type> | Y | 资产持有账户ID白名单 | 需要限制持有账户时使用，如1.2.4532 |
| blacklist_authorities | flat_set<account_id_type> | Y | 资产持有账户ID黑名单 | 需要排除持有账户时使用，如1.2.3442 |
| whitelist_markets | flat_set<asset_id_type> | Y | 交易对手资产ID白名单 | 需要限制交易市场时使用，如1.3.2，表示仅可以与1.3.2的资产进行交易 |
| blacklist_markets | flat_set<asset_id_type> | Y | 交易对手资产ID黑名单 | 需要排除交易市场时使用，如1.3.3，表示不能与1.3.3的资产进行交易 |
| description | string | Y | 资产描述 |  |
| extensions | extensions_type | N | 扩展字段 |  |

**asset_issuer_permission_flags**

| **参数** | **类型** | **必填** | **描述** | **示例** |
| --- | --- | --- | --- | --- |
| charge_market_fee | bool | Y | 是否设置了交易手续费 |  |
| white_list | bool | Y | 是否要求持有人加入白名单 |  |
| override_authority  | bool | Y | 是否允许资产发行人强制回收资产 |  |
| transfer_restricted  | bool | Y | 是否强制资产发行人参与每笔交易，即每次转账操作中必须有一方为资产发行人或由发行人审核同意 |  |
| disable_force_settle | bool | Y | 是否禁用强制清算 |  |
| global_settle | bool | Y | 是否允许全局清算 |  |
| disable_confidential | bool | Y | 是否禁用隐私交易 |  |
| witness_fed_asset | bool | Y | 是否由见证人节点喂价 |  |
| committee_fed_asset | bool | Y | 是否由委员会喂价 |  |

**core_exchange_rate参数**

| **参数** | **类型** | **必填** | **描述** | **示例** |
| --- | --- | --- | --- | --- |
| base | asset | Y |  |  |
| amount | share_type | Y | 汇率计算的分母 | 10 |
| asset_id | asset_id_type | Y | 基准资产ID，通常设置为CYBEX的核心资产，即CYB | 1.3.0 |
| quote | asset | Y |  |  |
| amount | share_type | Y | 汇率计算的分子 | 10 |
| asset_id | asset_id_type | Y | 新建资产ID，即当前资产的ID | 1.3.0 |

### 发行资产

创建CYBEX内盘IOU后，需要通过[asset_issue](https://bitshares.org/doxygen/structgraphene_1_1chain_1_1asset__issue__operation.html)操作进行资产发行，操作说明如下：

| **参数** | **类型** | **必填** | **描述** | **示例** |
| --- | --- | --- | --- | --- |
| fee | asset | Y | 手续费 |  |
| issuer | account_id_type | Y | 资产发行人账户ID |  |
| asset_to_issue | asset | Y | 发行的资产（包含数量、资产ID） |  |
| issue_to_account | account_id_type  | Y | 发行资产的初始归集账户，即操作执行后，本次发行的资产会由哪个账户持有。一般来说，由于网关负责承兑资产，内盘IOU的初始归集账户为网关账户 |  |
| memo | memo_data | N | 备注 |  |
| extensions | extensions_type | N | 扩展字段 |  |

### 普通转账

### 其他可选