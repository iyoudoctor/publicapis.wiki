# Doctorbot API

Doctorbot API整合了知识和算法相关的接口，提供了知识检索，模型计算等等功能，文档以下将分为两个部分介绍API：知识API和分析API。

## 知识API

知识API实现了知识内容的查询、搜索等

### 实体名称/Sug搜索

本接口实现了知识实体的模糊查询，支持全匹配和前缀匹配，支持汉子、拼音以及拼音前缀，支持搜索的实体类型包括：
* 症状
* 疾病
* 化验
* 检查
* 药品

#### Http

相关参数：
* `Path`: /doctorbot/v1/knowledge/namesearch
* `Method`: __POST__
* `Content-type`: __application/json__

示例：根据名称查询症状（不包含体征）及疾病，从第0个开始返回，共返回10个。

POST内容
```javascript
{
    "name": "头痛",
    "types": [ "EntityTypeSymptom", "EntityTypeDisease" ],
    "options": {
        "symptom": {
            "types": [ "SymptomTypeSymptom" ]
        }
    },
    "start": 0,
    "size": 10
}
```

响应结果
```javascript
{
    "totalSize": 6,
    "items": [
        {
            "type": "EntityTypeSymptom",                // 类型，EntityTypeSymptom表示症状
            "name": "偏头痛",
            "symptom": {                                // 症状内容
                "friendlyName": "",                     // 症状的友好名称，用于对于生僻难理解的症状标注用户可理解的简单症状名
                "position": "头部五官",                  // 症状位置
                "type": "SymptomTypeSymptom",           // 症状类型，SymptomTypeSymptom表示症状（非体征）
                "name": "偏头痛"                         // 症状名称
            }
        },
        {
            "type": "EntityTypeDisease",                // 类型，EntityTypeDisease表示疾病
            "name": "",
            "disease": {                                // 疾病内容
                "friendlyName": "",
                "category": "",
                "icd10": "",
                "name": "偏头痛"                         // 疾病名称
            }
        },
        ...
    ],
    "size": 6,                                          // 当前结果数量
    "requestedSize": 10,
    "start": 0                                          // 当前结果开始
}

```

### 症状部位查询接口

本接口实现了症状的部位列表查询

#### Http

相关参数：
* `Path`: /doctorbot/v1/knowledge/symptom/position
* `Method`: __GET__

示例：获得症状的部位列表

响应结果：
```javascript
{
    "names": [
        "全身表现",
        "皮肤",
        "头部五官",
        "颈肩背部",
        "胸及呼吸道",
        "腹及消化道",
        "男性生殖",
        "女性生殖",
        "腰臀肛门",
        "四肢关节肌肉"
    ]
}
```

### 症状查询接口

本接口实现了症状查询功能

#### Http

相关参数：
* `Path`: /doctorbot/v1/knowledge/symptom/search
* `Method`: __POST__
* `Content-type`: __application/json__

示例：获得“皮肤”这个部位上的症状，不包含体征，从第0个开始返回，共返回10个。

POST内容
```javascript
{
    "positions": [ "皮肤" ],
    "types": [ "SymptomTypeSymptom" ],
    "start": 0,
    "size": 10
}
```

响应结果：
```javascript
{
    "symptoms": [                               // 症状列表
        {
            "friendlyName": "",
            "position": "皮肤",
            "type": "SymptomTypeSymptom",
            "name": "单纯疱疹"
        },
        ...
    ],
    "start": 0,
    "totalSize": 13,
    "requestedSize": 10,
    "size": 10
}
```

## 分析API

### 用户分析接口

本接口用于分析输入的用户信息，返回多种分析结果，支持的分析类型：
* 更多症状 - 返回用户可能的更多症状
* 建议的科室 - 返回建议用户前往的科室
* 预测疾病 - 预测用户可能的疾病
* 追问需要的化验 - 追问用户需要的化验内容
* 追问需要的检查 - 追问用户需要的检查内容
* 推荐的用药 - 推荐用户使用的药品
* 最佳行为引导 - 推荐给用户的最佳行为操作指引

#### Http

相关参数：
* `Path`: /doctorbot/v1/analyze/useranalyze
* `Method`: __POST__
* `Content-type`: __application/json__


##### 示例1

分析一个`男` `1991-10-12出生`表现`头晕` `咳嗽` `畏寒`症状的病人，推荐其适合的药品，给出第0个开始，共10个

POST内容
```javascript
{
    "targets": [ "UserAnalyzeTargetRecommendedDrugs" ],  // 推荐的用药
    "basicInfo": {
        "gender": "GenderMale",                 // 性别：GenderMale表示男，GenderFemale表示女
        // 一下年龄和出生日期可以选择只输入其中一个
        "age": 16,                              // 年龄：数值型
        "birthday": "1991-10-12T00:00:00.000Z"  // 出生日期：1991-10-12，遵循 RFC 3339 格式进行字符串序列化
    },
    "symptoms": [
        {
            "name": "头晕",
            "state": "SymptomStatePositive"     // 症状状态，SymptomStatePositive表示阳性，即用户具有这个症状
        },
        {
            "name": "咳嗽",
            "state": "SymptomStatePositive"
        },
        {
            "name": "畏寒",
            "state": "SymptomStatePositive"
        }
    ],
    "options": {
        "recommendedDrugs": {                   // 推荐用药的选项
            "start": 0,                         // 从第0个用药开始
            "size": 10,                         // 共返回10个药品
            "otcFlag": "DrugOTCFlagOTC"         // 只返回OTC药品
        }
    }
}
```

响应结果：
```javascript
{
    "recommendedDrugs": {
        "drugs": [                  // 推荐的药品列表
            {
                "reasons": [        // 推荐原因
                    {
                        "texts": [
                            "温补肾阳。用于肾阳不足所致的腰膝酸软，身冷畏寒等症。"
                        ],
                        "title": ""
                    }
                ],
                "weight": 21.156069,
                "drug": {
                    "otcFlag": "DrugOTCFlagOTC",
                    "name": "巴仙苁蓉强肾胶囊"      // 药品通用名
                }
            }
        ]
    }
}
```

##### 示例2

分析一个`女` `18岁`表现`咳嗽` `呼吸困难`症状的病人，曾经得过`肺炎`，推荐其适最佳的行为引导

POST内容
```javascript
{
    "targets": [ "UserAnalyzeTargetBestAction" ],  // 推荐最佳行为引导
    "basicInfo": {
        "gender": "GenderMale",                 // 性别：GenderMale表示男，GenderFemale表示女
        "age": 18,                              // 年龄：数值型
    },
    "symptoms": [
        {
            "name": "咳嗽",
            "state": "SymptomStatePositive"     // 症状状态，SymptomStatePositive表示阳性，即用户具有这个症状
        },
        {
            "name": "呼吸困难",
            "state": "SymptomStatePositive"
        }
    ],
    "options": {
        "bestActions": {
            "size": 2       // 返回2个最佳的行为
        }
    }
}
```

响应结果：
```javascript
{
    "bestActions": {
        "actions": [                // 推荐的行为列表
            {
                "action": [         // 推荐的行为
                    {
                        "type": "MedicalActionTypeRecommendDepartment", // 推荐的行为是建议科室
                        "recommendDepartment": {
                            "name": "呼吸科"
                        }
                    }
                ],
                "weight": 21.156069,
            },
            {
                "action": [         // 推荐的行为
                    {
                        "type": "MedicalActionTypeAskSymptom", // 推荐的行为是追问症状
                        "askSymptom": {
                            "name": "流涕"
                        }
                    }
                ],
                "weight": 18.730192,
            }
        ]
    }
}
```
