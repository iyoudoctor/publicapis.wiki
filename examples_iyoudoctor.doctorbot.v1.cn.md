# Doctorbot API

Doctorbot API整合了知识和算法相关的接口，提供了知识检索，模型计算等等功能，文档以下将分为两个部分介绍API：知识API和分析API。

## 知识API

知识API实现了知识内容的查询、搜索等

### 实体名称/Sug搜索

本接口实现了知识实体的模糊查询，支持全匹配和前缀匹配，支持汉字、拼音以及拼音前缀，支持搜索的实体类型包括：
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

##化验相关API

化验相关API提供了获取化验样本列表和根据样本名称获取化验项列表的API

### 化验分类查询接口

#### Http

相关参数：
* `Path`: /doctorbot/v1/knowledge/labitem/category
* `Method`: __GET__

示例：获取全部的化验分类列表，返回分类名称的列表。

响应结果
```javascript
{
  "names": [
    "静脉血",
    "尿液",
    "创面分泌物",
    "精液"
  ]
}

```

### 化验项查询接口

本接口实现了根据样本对化验项的查询

#### Http

相关参数：
* `Path`: /doctorbot/v1/knowledge/labitem/search
* `Method`: __POST__
* `Content-type`: __application/json__

示例：根据化验样本名称获取包含该样本的化验项名称，从第0个开始返回，共返回10个。

POST内容
```javascript
{
    "categories": [ "静脉血"],           //化验样本
    "start": 0,
    "size": 10
}
```

响应结果：
```javascript
{
  "labItems": [                         // 化验项列表
    {
      "name": "A(AA)",
      "specimen": "静脉血"
    },
    {
      "name": "EGFR S7681",
      "specimen": "静脉血"
    },
  ],
  "size": 10,
  "requestedSize": 10,
  "totalSize": 1618
}
```

##检查相关API

检查相关API提供了获取检查类型列表和根据检查类型获取具体检查项列表的API

### 检查类型查询接口

#### Http

相关参数：
* `Path`: /doctorbot/v1/knowledge/examitem/category
* `Method`: __GET__

示例：获取全部的检查类型列表，返回检查类型名称的列表。

响应结果
```javascript
{
  "names": [
    "针吸细胞学检查",
    "肺部（高分辨率）CT",
    "胸部X线平片",
    "肺功能检查",
    "胸部（高分辨率）CT",
    "标准多导睡眠图（PSG）"
  ]
}

```

### 检查项查询接口

本接口实现了根据检查类型对检查项的查询

#### Http

相关参数：
* `Path`: /doctorbot/v1/knowledge/examitem/search
* `Method`: __POST__
* `Content-type`: __application/json__

示例：根据检查类型名称获取具体的检查项名称，从第0个开始返回，共返回10个。

POST内容
```javascript
{
    "categories": [ "胸部X线平片"],     //检查类型名称列表
    "start": 0,
    "size": 10
}
```

响应结果：
```javascript
{
  "examItems": [
    {
      "name": "肺纹理增粗",
      "category": "胸部X线平片"
    },
    {
      "name": "空洞",
      "category": "胸部X线平片"
    },
    {
      "name": "气胸",
      "category": "胸部X线平片"
    }
  ],
  "size": 8,
  "requestedSize": 10,
  "totalSize": 8
}
```

### Wiki接口

本接口用于获取化验, 检查, 疾病, 症状, 药品的百科内容.

#### Http

相关参数:
* Path: /doctorbot/v1/knowledge/wiki
* Method: __POST__
* Content-type: __application/json__

#### 示例

获取药品"板蓝根颗粒" 的百科内容

POST内容
```javascript
{
	"type": "EntityTypeDrug",  //获取药品的百科, 其他可选值: EntityTypeDisease(疾病), EntityTypeSymptom(症状), EntityTypeLabItem(化验指标), EntityTypeExamItem(检查项目)等
	"name": "板蓝根颗粒"        //获取的实体名称
}
```
响应结果:
```javascript
{
  "wiki": {
    "sections": [
      {
        "key": "化学名"
      },
      {
        "key": "成分",
        "value": "板蓝根。"
      },
      {
        "key": "剂型"
      },
      {
        "key": "适应症",
        "value": "清热解毒，凉血利咽。用于肺胃热盛所致的咽喉肿痛、口咽干燥；急性扁桃体炎见上述证候者。"
      },
      {
        "key": "禁忌症",
        "value": "尚不明确。"
      },
      {
        "key": "注意事项",
        "value": "1.忌烟酒、辛辣、鱼腥食物。\n2.不宜在服药期间同时服用滋补性中药。\n3.糖尿病患者及有高血压、心脏病、肝病、肾病等慢性病严重者应在医师指导下服用。\n4.儿童、孕妇、哺乳期妇女、年老体弱、脾虚便溏者应在医师指导下服用。\n5.扁桃体有化脓或发热体温超过38.5℃的患者应去医院就诊。\n6.服药3天症状无缓解，应去医院就诊。\n7.对本品过敏者禁用，过敏体质者慎用。\n8.本品性状发生改变时禁止使用。\n9.儿童必须在成人监护下使用。\n10.请将本品放在儿童不能接触的地方。\n11.如正在使用其他药品，使用本品前请咨询医师或药师。"
      }
    ]
  }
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

接口中`targets`字符串数组用于表示本次分析的分析目标，定义如下：
* UserAnalyzeTargetMoreSymptoms - 更多症状
* UserAnalyzeTargetSuggestedDepartments - 建议的科室
* UserAnalyzeTargetPredictedDiseases - 预测疾病
* UserAnalyzeTargetRequiredLabItems - 需要的化验
* UserAnalyzeTargetRequiredExamItems - 需要的检查
* UserAnalyzeTargetRecommendedDrugs - 推荐的用药
* UserAnalyzeTargetBestAction - 最佳行为分析

#### Http

相关参数：
* `Path`: /doctorbot/v1/analyze/useranalyze
* `Method`: __POST__
* `Content-type`: __application/json__

#### POST字段

* targets - 分析目标
* options - 参数选项
* basicInfo - 用户基本信息
* symptoms - 用户的症状、体征
* vitalSign - 用户的生命体征信息
* diseases - 用户所患疾病
* labItems - 用户的化验结果
* examObservations - 用户的检查结果

所有字段的详细定义请参阅API Spec(_未完成_)

#### 示例1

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

#### 示例2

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
    "diseases": [
        {
            // 注意：以下两个字段只需要提供一个即可，优先使用icd10
            "icd10": "J18.901",                  // 疾病ICD10编码：肺炎的ICD编码
            "name": "肺炎"                        // 疾病名称：肺炎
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

#### 示例3

分析一个`27岁`表现`头晕` `头胀` `心悸`症状的病人，收缩压`118`，舒张压`70`，预测其疾病。

POST内容
```javascript
{
	"targets": [ "UserAnalyzeTargetPredictedDiseases" ],
	"basicInfo": {
		"age": {
			"year": 27
		}
	},
	"symptoms": [
		{
			"name": "头晕",
			"state": "SymptomStatePositive"
		},
		{
			"name": "头胀",
			"state": "SymptomStatePositive"
		},
		{
			"name": "心悸",
			"state": "SymptomStatePositive"
		}
	],
	"vitalSign": {
		"diastolicBloodPressure": 70,
		"systolicBloodPressure": 118
	}
}
```

响应结果：
```javascript
{
  "predictedDiseases": {
    "diseases": [
      {
        "disease": {
          "icd10": "I10xx02",
          "name": "高血压"
        },
        "weight": 0.8921934,
        "evidence": {
          "symptoms": [
            {
              "symptom": {
                "name": "心悸"
              },
              "state": "SymptomStatePositive"
            },
            {
              "symptom": {
                "name": "头晕"
              },
              "state": "SymptomStatePositive"
            },
            {
              "symptom": {
                "name": "头胀"
              },
              "state": "SymptomStatePositive"
            }
          ]
        }
      }
    ]
  }
}
```

#### 示例4

分析一个`27岁`表现`咳嗽` `气喘`症状的病人，同时检查发现`支气管激发试验阳性`，预测其：更多症状、建议就诊的科室、预测疾病、需要进行的化验、需要进行的检查以及最佳行为。

POST内容
```javascript
{
	"targets": [
		"UserAnalyzeTargetMoreSymptoms",
		"UserAnalyzeTargetSuggestedDepartments",
		"UserAnalyzeTargetPredictedDiseases",
		"UserAnalyzeTargetRequiredLabItems",
		"UserAnalyzeTargetRequiredExamItems",
		"UserAnalyzeTargetBestAction"
	],
	"basicInfo": {
		"age": {
			"year": 27
		}
	},
	"symptoms": [
		{
			"name": "咳嗽",
			"state": "SymptomStatePositive"
		},
		{
			"name": "气喘",
			"state": "SymptomStatePositive"
		}
	],
	"examObservations": [
		{
			"name": "支气管激发试验阳性",
			"state": "ExamObservationStatePositive"
		}
	]
}
```

响应结果
```javascript
{
  "moreSymptoms": {
    "symptoms": [
      {
        "symptom": {
          "name": "呼吸困难"
        },
        "weight": 0.99855804
      },
      {
        "symptom": {
          "name": "胸闷"
        },
        "weight": 0.99855804
      }
    ]
  },
  "suggestedDepartments": {
    "departments": [
      {
        "name": "呼吸内科",
        "weight": 1
      }
    ]
  },
  "predictedDiseases": {
    "diseases": [
      {
        "disease": {
          "icd10": "J45.901",
          "name": "支气管哮喘"
        },
        "weight": 0.99855804,
        "evidence": {
          "symptoms": [
            {
              "symptom": {
                "name": "咳嗽"
              },
              "state": "SymptomStatePositive"
            },
            {
              "symptom": {
                "name": "气喘"
              },
              "state": "SymptomStatePositive"
            }
          ],
          "examObservations": [
            {
              "observation": {
                "name": "支气管激发试验阳性"
              },
              "state": "ExamObservationStatePositive"
            }
          ]
        }
      },
      {
        "disease": {
          "icd10": "J04.101",
          "name": "气管支气管炎"
        },
        "weight": 0.7694659,
        "evidence": {
          "symptoms": [
            {
              "symptom": {
                "name": "咳嗽"
              },
              "state": "SymptomStatePositive"
            }
          ]
        }
      }
    ]
  },
  "requiredLabItems": {
    "labItems": [
      {
        "labItem": {
          "name": "淋巴细胞百分比",
          "specimen": "静脉血"
        },
        "weight": 0.7694659
      },
      {
        "labItem": {
          "name": "中性粒细胞百分比",
          "specimen": "静脉血"
        },
        "weight": 0.7694659
      },
      {
        "labItem": {
          "name": "白细胞计数",
          "specimen": "静脉血"
        },
        "weight": 0.7694659
      },
      {
        "labItem": {
          "name": "C-反应蛋白",
          "specimen": "静脉血"
        },
        "weight": 0.7694659
      }
    ]
  },
  "requiredExamItems": {
    "examItems": [
      {
        "examItem": {
          "name": "胸部X线平片"
        },
        "weight": 1.9920448
      },
      {
        "examItem": {
          "name": "肺功能检查"
        },
        "weight": 1.1361582
      },
      {
        "examItem": {
          "name": "胸部CT平扫"
        },
        "weight": 0.9069165
      }
    ]
  },
  "bestActions": {
    "actions": [
      {
        "action": {
          "type": "MedicalActionTypeDiagnose",
          "diagnose": {
            "disease": {
              "icd10": "J45.901",
              "name": "支气管哮喘"
            }
          }
        },
        "weight": 0.99855804
      }
    ]
  }
}
```
