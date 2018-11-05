**网关是一个能够加快价值进出CYBEX网络的可信任交易方。为实现这个目的，网关发行可赎回的借据（以下简称IOU），作为CYBEX区块链上的可替代可分割资产。**

由网关发行的IOU可以在CYBEX网络内的交易中产生作用，并有网关负责承兑至持有人的外部网络账户。网关通过将外部资产（如比特币或在其他主链发行的通证）引入CYBEX网络，起到了进出CYBEX网络的桥梁作用。

因此，网关的工作主要包含以下几个方面：

1）`创建资产`，即CYBEX内盘IOU；    
2）`发行资产`，将IOU发放至网关CYBEX账户；    
3）接收用户外部资产，将对应外部资产的内盘IOU`转账`至用户CYBEX账户；    
4）回收用户CYBEX账户内盘IOU，`转账`相应的外部资产至用户外部账户。    

其中，3、4）相当于用户发起的充值、提现操作。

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
| max_supply | share_type | Y | 最大发行量，所有发行操作的资产总和不能大于该值 | 由于总量无法修改，CYBEX也不支持发行符号相同的资产，建议将该参数设置的越大越好，如10000000000000，以便应对外部资产持续增加带来的内盘资产需求。 |
| market_fee_percent | uint16_t | Y | 交易手续费 | 使用该资产进行交易时，除了交易操作本身的手续费外，是否需要额外收取手续费。手续费以交易额的百分比计算，如20，表示交易额的20%为手续费 |
| max_market_fee | share_type | Y | 交易手续费上限 |  |
| issuer_permissions | uint16_t | Y | 发行人在发行操作后，可以对哪些权限进行调整 | 详见下表“asset_issuer_permission_flags” |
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
| override_authority  | bool | Y | 是否允许资产发行人在未征得持有人同意的情况下，强制将资产从A账户转账至B账户 |  |
| transfer_restricted  | bool | Y | 是否强制资产发行人参与每笔交易，即每次转账操作中必须有一方为资产发行人 |  |
| disable_force_settle | bool | Y | 是否禁用强制清算 |  |
| global_settle | bool | Y | 是否允许全局清算 |  |
| disable_confidential | bool | Y | 是否禁用隐私交易 |  |
| witness_fed_asset | bool | Y | 是否由见证人节点喂价 |  |
| committee_fed_asset | bool | Y | 是否由委员会喂价 |  |

**core_exchange_rate参数**

| **参数** | **类型** | **必填** | **描述** | **示例** |
| --- | --- | --- | --- | --- |
| base | asset | Y | 基准资产信息 |  |
| amount | share_type | Y | 汇率计算的分母 | 10 |
| asset_id | asset_id_type | Y | 基准资产ID，通常设置为CYBEX的核心资产，即CYB | 1.3.0 |
| quote | asset | Y | 新建资产信息 |  |
| amount | share_type | Y | 汇率计算的分子 | 10 |
| asset_id | asset_id_type | Y | 新建资产ID，即当前资产的ID | 1.3.0 |

**python示例**

```
from grapheneapi import GrapheneClient
import json

perm = {}
perm["charge_market_fee"] = 0x01
perm["white_list"] = 0x02
perm["override_authority"] = 0x04
perm["transfer_restricted"] = 0x08
perm["disable_force_settle"] = 0x10
perm["global_settle"] = 0x20
perm["disable_confidential"] = 0x40
perm["witness_fed_asset"] = 0x80
perm["committee_fed_asset"] = 0x100

class Config():
    wallet_host           = "localhost"
    wallet_port           = 8092
    wallet_user           = ""
    wallet_password       = ""

if __name__ == '__main__':
    graphene = GrapheneClient(Config)

    permissions = {"charge_market_fee" : True,
                   "white_list" : True,
                   "override_authority" : True,
                   "transfer_restricted" : True,
                   "disable_force_settle" : True,
                   "global_settle" : True,
                   "disable_confidential" : True,
                   "witness_fed_asset" : True,
                   "committee_fed_asset" : True,
                   }
    flags       = {"charge_market_fee" : False,
                   "white_list" : False,
                   "override_authority" : False,
                   "transfer_restricted" : False,
                   "disable_force_settle" : False,
                   "global_settle" : False,
                   "disable_confidential" : False,
                   "witness_fed_asset" : False,
                   "committee_fed_asset" : False,
                   }
    permissions_int = 0
    for p in permissions :
        if permissions[p]:
            permissions_int += perm[p]
    flags_int = 0
    for p in permissions :
        if flags[p]:
            flags_int += perm[p]
    options = {"max_supply" : 10000,
               "market_fee_percent" : 0,
               "max_market_fee" : 0,
               "issuer_permissions" : permissions_int,
               "flags" : flags_int,
               "core_exchange_rate" : {
                   "base": {
                       "amount": 10,
                       "asset_id": "1.3.0"},
                   "quote": {
                       "amount": 10,
                       "asset_id": "1.3.1"}},
               "whitelist_authorities" : [],
               "blacklist_authorities" : [],
               "whitelist_markets" : [],
               "blacklist_markets" : [],
               "description" : "My fancy description"
               }

    tx = graphene.rpc.create_asset("nathan", "SYMBOL", 3, options, {}, True)
    print(json.dumps(tx, indent=4))
```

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

资产进出CYBEX网络的过程，需要通过[transfer](https://bitshares.org/doxygen/structgraphene_1_1chain_1_1transfer__operation.html)操作实现`网关账户`和`用户账户`的双向转账功能。操作参数如下：

| **参数**   | **类型**   | **必填**   | **描述**   | **示例**   | 
|:----|:----|:----|:----|:----|
| fee   | asset   | Y   | 手续费   |    | 
|     amount   | share_type   | Y   | 手续费金额   | 55   | 
|     asset_id   | asset_id_type   | Y   | 资产ID   | 1.3.0   | 
| from   | account_id_type   | Y   | 付款账户ID   | 1.2.37471   | 
| to | account_id_type | Y | 收款账户ID | 1.2.83 | 
| amount   | asset   | Y   | 转账   |    | 
|     amount   | share_type   | Y   | 转账金额   | 10000   | 
|     asset_id | asset_id_type | Y | 资产ID | 1.3.0 | 
| memo   | memo_data   | N   | 备注   |    | 
| extension   | extension_type   | N   | 扩展字段   |    | 

用户发起充值、提现操作后，网关需要根据操作上链的结果，执行后续流程。例如：用户将外部资产抵押给网关后，网关将IOU从网关CYBEX账户转账至用户CYBEX账户，基于到账情况，网关对该笔充值订单的状态进行更新。

### 其他可选

* 注册CYBEX账户

用户（包括网关账户）可以通过CYBEX前端页面或者水龙头服务进行CYBEX账户注册，也可以由网关获取前置应用场景的信息，代用户完成账户注册。

CYBEX为所有第三方提供了一个公共的[水龙头服务模板](https://github.com/CybexDex/CybexFaucet)，第三方可以选择直接使用公共水龙头，或者参考该模板的实现方式，基于前置应用加入自定义的逻辑。