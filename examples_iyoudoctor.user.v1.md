## 用户API

用户API提供了用户相关数据的查询、修改等功能，包括但不限于：
* 基本信息
* 家庭成员
* 问诊记录
* ...

### 创建问诊记录接口

本接口实现了问诊记录的创建保存功能。

参数说明：
* medicalType - 问诊类型，可能取值为”XBCY”或“DBWZ”，其中”XBCY”小病吃药，“DBWZ”表示大病问诊
* interrogationRecord - 大病问诊的问诊记录内容
* content - 小病吃药的记录内容

#### Http

相关参数：
* `Path`: /user/v1/mr
* `Method`: __POST__
* `Content-type`: __application/json__

示例：根据输入内容创建保存用户问诊记录。

POST内容
```javascript
{
    "record":{
        "user":{
            "gender":"男",
            "age":22
        },
        "medicalType":"DBWZ",                   //问诊类型，“XBCY”或者“DBWZ”
        "interrogationRecord":{                 //当问诊类型为“DBWZ”时，存储问诊记录相关信息.
                                                //当问诊类型为“XBCY"时，问诊记录相关信息存储在”content“字段中
            "inputContent":{                    //问诊记录中输入描述相关信息，包括生命体征、症状描述、化验以及检查结果
                "vital":{
                    "height":180,
                    "weight":65,
                    "pulse":80,
                    "temperature":37,
                    "diastolicPressure":130,
                    "systolicPressure":120
                },
                "symptoms":[
                    "头晕",
                    "咳嗽"
                ],
                "labItems":[
                    {
                        "name":"C-反应蛋白",
                        "specimen":"静脉血",
                        "result":"偏高"
                    }
                ],
                "examItems":[
                    {
                        "name":"肺功能检查",
                        "result":"正常"
                    },
                    {
                        "name":"肝功能检查",
                        "result":"正常"
                    }
                ]
            },
            "guideContent":{                   //大病问诊的诊疗指南部分，主要包含相关疾病、推荐做的化验和检查、建议的手术和药品
                "diseaseItems":[
                    {
                        "name":"高血压",
                        "weight":0.8
                    },
                    {
                        "name":"肺炎",
                        "weight":0.7
                    }
                ],
                "requiredLabItems":[
                    {
                        "name":"淋巴细胞百分比",
                        "specimen":"静脉血"
                    }
                ],
                "requiredExamItems":[
                    {
                        "name":"胸部X线平片"
                    }
                ],
                "surgeries":[
                    "肿瘤切除"
                ],
                "drugs":[
                    "醋酸钙胶囊",
                    "板蓝根"
                ]
            }
        }
    },
    "memberID":"899b6288d877fb2d1e868f94d3bc9f047b962848"
}
```

响应结果：
```javascript
{
    "id":"8f1eede72949c5b1ee5f855ed045a542035ed993"
}
```

### 根据member获取问诊记录接口

根据member获取问诊记录接口

#### Http

相关参数：
* `Path`: /user/v1/member/{member}/mr
* `Method`: __POST__
* `Content-type`: __application/json__

示例：根据member获取问诊记录接口。

POST内容
```javascript
{
    "medicalType":"DBWZ",                              //新增问诊类型
    "id":"899b6288d877fb2d1e868f94d3bc9f047b962848"
}

```

响应结果：
```javascript
{
    "records":[
        {
            "id":"8f1eede72949c5b1ee5f855ed045a542035ed993",
            "time":"2016-11-11T02:07:18.000Z",
            "user":{
                "gender":"男",
                "age":22
            },
            "medicalType":"DBWZ",
            "interrogationRecord":{
                "inputContent":{
                    "vital":{
                        "height":180,
                        "weight":65,
                        "pulse":80,
                        "temperature":37,
                        "diastolicPressure":130,
                        "systolicPressure":120
                    },
                    "symptoms":[
                        "头晕",
                        "咳嗽"
                    ],
                    "labItems":[
                        {
                            "name":"C-反应蛋白",
                            "specimen":"静脉血",
                            "result":"偏高"
                        }
                    ],
                    "examItems":[
                        {
                            "name":"肺功能检查",
                            "result":"正常"
                        },
                        {
                            "name":"肝功能检查",
                            "result":"正常"
                        }
                    ]
                },
                "guideContent":{
                    "diseaseItems":[
                        {
                            "name":"高血压",
                            "weight":0.8
                        },
                        {
                            "name":"肺炎",
                            "weight":0.7
                        }
                    ],
                    "requiredLabItems":[
                        {
                            "name":"淋巴细胞百分比",
                            "specimen":"静脉血"
                        }
                    ],
                    "requiredExamItems":[
                        {
                            "name":"胸部X线平片"
                        }
                    ],
                    "surgeries":[
                        "肿瘤切除"
                    ],
                    "drugs":[
                        "醋酸钙胶囊",
                        "板蓝根"
                    ]
                }
            }
        }
    ],
    "size":1
}

```

### 问诊记录查询接口

根据记录id查询问诊记录详细信息的接口

#### Http

相关参数：
* `Path`: /user/v1/mr/{id}
* `Method`: __GET__

示例：获取id对应的问诊记录的详细信息。

响应结果
```javascript
{
    "record":{
        "id":"8f1eede72949c5b1ee5f855ed045a542035ed993",
        "time":"2016-11-11T02:07:18.000Z",
        "user":{
            "gender":"男",
            "age":22
        },
        "medicalType":"DBWZ",
        "interrogationRecord":{
            "inputContent":{
                "vital":{
                    "height":180,
                    "weight":65,
                    "pulse":80,
                    "temperature":37,
                    "diastolicPressure":130,
                    "systolicPressure":120
                },
                "symptoms":[
                    "头晕",
                    "咳嗽"
                ],
                "labItems":[
                    {
                        "name":"C-反应蛋白",
                        "specimen":"静脉血",
                        "result":"偏高"
                    }
                ],
                "examItems":[
                    {
                        "name":"肺功能检查",
                        "result":"正常"
                    },
                    {
                        "name":"肝功能检查",
                        "result":"正常"
                    }
                ]
            },
            "guideContent":{
                "diseaseItems":[
                    {
                        "name":"高血压",
                        "weight":0.8
                    },
                    {
                        "name":"肺炎",
                        "weight":0.7
                    }
                ],
                "requiredLabItems":[
                    {
                        "name":"淋巴细胞百分比",
                        "specimen":"静脉血"
                    }
                ],
                "requiredExamItems":[
                    {
                        "name":"胸部X线平片"
                    }
                ],
                "surgeries":[
                    "肿瘤切除"
                ],
                "drugs":[
                    "醋酸钙胶囊",
                    "板蓝根"
                ]
            }
        }
    }
}
```
