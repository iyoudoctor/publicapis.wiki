# Mercury API示例

## 药品V1 API

### 根据通用名查询药品商品列表

本接口实现了根据药品通用名查询药品商品ID列表

#### Grpc

相关参数：
* `Package`: iyoudoctor.partner.mercury.drug.v1
* `Service`: DrugService
* `Method`: GetProducts

#### Http

相关参数：
* `Path`: /partner/mercury/drug/v1/products
* `Method`: __POST__
* `Content-type`: __application/json__

示例： 获得通用名`阿司匹林肠溶片``板蓝根颗粒`商品ID列表，每个通用名最多获取20个商品名

POST内容
```javascript
{
    "commonNames": [ "阿司匹林肠溶片", "板蓝根颗粒" ],
    "size": 20
}
```

响应结果
```javascript
{
    "products": {
        "阿司匹林肠溶片": {                    // 通用名
            "products": [
                {
                    "id": "857"              // 商品ID
                },
                ...
            ]
        },
        "板蓝根颗粒": {
            "products": [
                {
                    "id": "529"
                },
                ...
            ]
        }
    }
}
```
