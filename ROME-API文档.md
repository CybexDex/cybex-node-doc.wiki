CYBEX ROME的API Server可以分为两部分：1）Signer，2）api Server。用户需要在个人电脑上起Signer并且输入private key来签署交易请求。

### Signer

Signer的代码可以通过GitHub访问：https://github.com/CybexDex/cyb-signer

### API Server

API Server目前实现了以下接口：

* Reference data  
API：https://api.cybex.io/v1/refData   
类型：HTTP GET

* Position   
API：https://api.cybex.io/v1/position   
类型：HTTP GET

* Order book   
API：https://api.cybex.io/v1/orderBook   
类型：HTTP GET

* Transaction   
API：https://api.cybex.io/v1/transaction   
类型：HTTP POST

* Order status   
API：https://api.cybex.io/v1/order   
类型：HTTP GET   

* Trade   
API：https://api.cybex.io/v1/trade   
类型：HTTP GET   

API定义的yaml file可以在GitHub访问：https://github.com/CybexDex/apiExplorer/blob/master/cybex_api_server.yaml

Swagger Editor可以帮助大家更为方便的浏览，具体可以把上述文件內容放到 https://editor.swagger.io/ 进行查看。

### 示例及动态文档

* CYBEX Python API：https://github.com/CybexDex/cybex-python

* CYBEX API：https://cybexdex.github.io/apiExplorer