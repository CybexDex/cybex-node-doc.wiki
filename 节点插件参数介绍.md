### 插件1

名称：account_history  
作用：提供账户历史记录相关查询  
参数：
* track-account 设置跟踪哪些账号，可以指定多次。例如track-account = "1.2.100"
* partial-operations 只有设置了track-account的账号的相关操作保存。例如partial-operations=true
* max-ops-per-account 为每个账号保存多少条记录。 例如max-ops-per-account=500

### 插件2
名称：market_history  
作用：提供市场行情历史信息查询  
参数：  
* bucket-size 设置跟踪哪些k线，以秒为计时单位，可设置多个。例如bucket-size = [60,300] 表示追踪1分钟和5分钟k线
* max-order-his-records-per-market 设置为每个交易对最多保存多少条成交记录， 默认1000条。
* max-order-his-seconds-per-market 设置为每个交易对最多保存多少秒的成交记录，默认259200秒。

### 插件3
名称：snapshot    
作用：提供数据库全量快照    
参数：
* snapshot-at-block 设置在第几个区块时快照
* snapshot-at-time 设置在哪个时刻快照
* snapshot-to 设置快照文件的文件名

### 插件4
名称：delayed_node    
作用：提供基于不可逆区块的数据库查询功能    
参数：  
* trusted-node 设置上连节点作为区块获取节点。例如trusted-node="127.0.0.1:8090"