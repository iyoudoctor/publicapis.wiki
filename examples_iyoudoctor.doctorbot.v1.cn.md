# Doctorbot API 示例

## 知识API

知识API实现了知识内容的查询、搜索等

### 实体名称/Sug搜索

本接口实现了知识实体的模糊查询，支持全匹配和前缀匹配，支持汉子、拼音以及拼音前缀，支持搜索的实体类型包括：
* 症状
* 疾病
* 化验
* 检查
* 药品

#### Grpc

相关参数：
* `Package`: iyoudoctor.doctorbot.v1.knowledge
* `Service`: KnowledgeService
* `Method`: NameEntitySearch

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

#### Grpc

相关参数:
* `Package`: iyoudoctor.doctorbot.v1.knowledge
* `Service`: KnowledgeService
* `Method`: GetSymptomPositionList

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

#### Grpc

相关参数：
* `Package`: iyoudoctor.doctorbot.v1.knowledge
* `Service`: KnowledgeService
* `Method`: SymptomSearch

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
* 更多症状
* 建议科室
* 预测疾病
* 需要的化验
* 需要的检查
* 推荐用药

#### Grpc

相关参数：
* `Package`: iyoudoctor.doctorbot.v1.analyze
* `Service`: AnalyzeService
* `Method`: UserAnalyze

#### Http

相关参数：
* `Path`: /doctorbot/v1/analyze/useranalyze
* `Method`: __POST__
* `Content-type`: __application/json__

示例：分析一个`男``1991-10-12出生`表现`头晕``咳嗽``畏寒`症状的病人，推荐其适合的药品，给出第0个开始，共10个

POST内容
```javascript
{
    "targets": [ "UserAnalyzeTargetRecommendedDrugs" ],
    "basicInfo": {
        "gender": "GenderMale",                 // 性别：GenderMale是男，GenderFemale是女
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
                "reasons": [        // 推荐旅游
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
