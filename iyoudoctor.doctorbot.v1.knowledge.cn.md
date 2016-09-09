# iyoudoctor.doctorbot.v1.knowledge
## Enum
### EntityType
 知识实体类型

| Name | Number | Description |
| ---- | ------ | ----------- |
| EntityTypeSymptom | 0 |  症状 |
| EntityTypeDisease | 1 |  疾病 |
| EntityTypeLabItem | 2 |  化验项目 |
| EntityTypeExamItem | 3 |  检查项目 |
| EntityTypeDrug | 4 |  药品 |
### SymptomType
 症状的类型

| Name | Number | Description |
| ---- | ------ | ----------- |
| SymptomTypeSymptom | 0 |  症状 |
| SymptomTypeVitalSign | 1 |  生命体征 |
### LabItemValueType
 化验值类型定义

| Name | Number | Description |
| ---- | ------ | ----------- |
| Numeric | 0 |  数值类型 |
| Qualitative | 1 |  定性类型 |
## Message
### Symptom
 症状定义

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  唯一名称 |
| friendlyName | string |  用户友好的名字，提供给缺少医疗领域知识的普通人理解 |
| position | string |  部位 |
| type | SymptomType |  类型 |
### Disease
 疾病数据定义

| Field | Type | Description |
| ----- | ---- | ----------- |
| icd10 | string |  疾病的ICD10编码 |
| name | string |  唯一名称 |
| friendlyName | string |  用户友好的名字，提供给缺少医疗领域知识的普通人理解 |
| category | string |  分类 |
### LabItem
 化验项目定义

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  名称 |
| specimen | string |  样本 |
| category | string |  分类 |
| valueType | LabItemValueType |  值类型 |
| units | LabItemUnits |  当值类型是数值类型时，这个字段表示数值的单位，可能为空 |
| choices | [ string ] |  当值类型是定性值时，这个字段表示定性值的候选集合，可能为空 |
| numericNormalRange | LabItemNumericValueNormalRange |  数值结果的正常范围 |
| qualitativeNormalRange | LabItemQualitativeValueNormalRange |  定性结果的正常范围 |
### LabItemUnits
 化验单位定义

| Field | Type | Description |
| ----- | ---- | ----------- |
| units | [ LabItemUnit ] |  单位列表 |
| defaultUnit | string |  默认的单位 |
### LabItemUnit
 单一化验单位定义

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  名称 |
### LabItemNumericValueNormalRange
 化验项目数值类型值的正常值范围

| Field | Type | Description |
| ----- | ---- | ----------- |
| unit | string |  值的单位 |
| lower | [ float ] |  正常值范围下界（包含），该值可能为空或者包含一个数字 |
| higher | [ float ] |  正常值范围上界（包含），该值可能为空或者包含一个数字 |
### LabItemQualitativeValueNormalRange
 化验项目定性类型的正常值范围

| Field | Type | Description |
| ----- | ---- | ----------- |
| normalValues | [ string ] |  正常值集合 |
### ExamItem
 检查定义

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  名称 |
| category | string |  分类 |
| observations | [ ExamItemObservation ] |  观察结论 |
### ExamItemObservation
 检查观察结论

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  名称 |
| states | [ string ] |  状态列表 |
### Drug
 药品定义

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  药品的唯一通用名 |
| instructions | [ DrugInstruction ] |  药品说明书 |
### DrugInstruction
 药品说明书定义

| Field | Type | Description |
| ----- | ---- | ----------- |
| chapters | [ DrugInstructionChapter ] |  说明书章节 |
### DrugInstructionChapter
 药品说明书章节定义

| Field | Type | Description |
| ----- | ---- | ----------- |
| title | string |  章节标题 |
| text | string |  章节内容 |
### NameEntitySearchRequest
 实体名称搜索请求

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  搜索的名字或者Sug |
| types | [ EntityType ] |  搜索实体的类型列表 |
| options | NameEntitySearchOptions |  搜索选项 |
| start | int32 |  搜索的结果的开始位置，默认值是0 |
| size | int32 |  返回的搜索结果数，默认值是10 |
### NameEntitySearchOptions
 实体名称搜索选项

| Field | Type | Description |
| ----- | ---- | ----------- |
| symptom | NameEntitySearchSymptomOptions |  症状搜索选项 |
### NameEntitySearchSymptomOptions
 实体名称搜索的症状搜索选项

| Field | Type | Description |
| ----- | ---- | ----------- |
| types | [ SymptomType ] |  症状类型列表 |
### NameEntitySearchResponse
 实体名称搜索结果

| Field | Type | Description |
| ----- | ---- | ----------- |
| items | [ NameEntitySearchItem ] |  搜索结果项目列表 |
| start | int32 |  搜索结果起始 |
| size | int32 |  搜索结果数 |
| requestedSize | int32 |  请求的搜索结果数 |
| totalSize | int32 |  结果总数 |
### NameEntitySearchItem
 实体名称搜索结果项

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  实体的唯一名称 |
| type | EntityType |  实体类型 |
| symptom | Symptom |  症状 |
| disease | Disease |  疾病 |
| labItem | LabItem |  化验项目 |
| examItem | ExamItem |  检查项目 |
| drug | Drug |  药品 |
### GetSymptomPositionListResponse
 症状部位列表结果

| Field | Type | Description |
| ----- | ---- | ----------- |
| names | [ string ] |  部位列表 |
### SymptomSearchRequest
 症状搜索请求

| Field | Type | Description |
| ----- | ---- | ----------- |
| names | [ string ] |  搜索的名称（多个名称之间或关系） |
| positions | [ string ] |  搜索的部位（多个部位之间或关系） |
| types | [ SymptomType ] |  搜索的类型（多个类型之间或关系） |
| start | int32 |  返回的结果起始，默认是0 |
| size | int32 |  返回的结果数，默认是10 |
### SymptomSearchResponse
 症状搜索结果

| Field | Type | Description |
| ----- | ---- | ----------- |
| symptoms | [ Symptom ] |  症状列表 |
| start | int32 |  搜索结果起始 |
| size | int32 |  搜索结果数 |
| requestedSize | int32 |  请求的搜索结果数 |
| totalSize | int32 |  结果总数 |
### GetDiseaseCategoryListResponse
 疾病分类列表结果

| Field | Type | Description |
| ----- | ---- | ----------- |
| names | [ string ] |  分类列表 |
### DiseaseSearchRequest
 疾病搜索

| Field | Type | Description |
| ----- | ---- | ----------- |
| names | [ string ] |  搜索的名称（多个名称之间或关系） |
| categories | [ string ] |  搜索的分类（多个分类之间或关系） |
| start | int32 |  返回的结果起始，默认是0 |
| size | int32 |  返回的结果数，默认是10 |
### DiseaseSearchResponse
 疾病搜索结果

| Field | Type | Description |
| ----- | ---- | ----------- |
| diseases | [ Disease ] |  疾病列表 |
| start | int32 |  搜索结果起始 |
| size | int32 |  搜索结果数 |
| requestedSize | int32 |  请求的搜索结果数 |
| totalSize | int32 |  结果总数 |
### GetLabItemCategoryListResponse
 化验项目分类列表结果

| Field | Type | Description |
| ----- | ---- | ----------- |
| names | [ string ] |  分类列表 |
### LabItemSearchRequest
 化验项目搜索

| Field | Type | Description |
| ----- | ---- | ----------- |
| names | [ string ] |  搜索的名称（多个名称之间或关系） |
| categories | [ string ] |  搜索的分类（多个分类之间或关系） |
| start | int32 |  返回的结果起始，默认是0 |
| size | int32 |  返回的结果数，默认是10 |
### LabItemSearchResponse
 化验项目搜索结果

| Field | Type | Description |
| ----- | ---- | ----------- |
| labItems | [ LabItem ] |  化验项目列表 |
| start | int32 |  搜索结果起始 |
| size | int32 |  搜索结果数 |
| requestedSize | int32 |  请求的搜索结果数 |
| totalSize | int32 |  结果总数 |
### GetExamItemCategoryListResponse
 检查项目分类列表结果

| Field | Type | Description |
| ----- | ---- | ----------- |
| names | [ string ] |  分类列表 |
### ExamItemSearchRequest
 检查项目搜索

| Field | Type | Description |
| ----- | ---- | ----------- |
| names | [ string ] |  搜索的名称（多个名称之间或关系） |
| categories | [ string ] |  搜索的分类（多个分类之间或关系） |
| start | int32 |  返回的结果起始，默认是0 |
| size | int32 |  返回的结果数，默认是10 |
### ExamItemSearchResponse
 检查项目搜索结果

| Field | Type | Description |
| ----- | ---- | ----------- |
| examItems | [ ExamItem ] |  检查项目列表 |
| start | int32 |  搜索结果起始 |
| size | int32 |  搜索结果数 |
| requestedSize | int32 |  请求的搜索结果数 |
| totalSize | int32 |  结果总数 |
### DrugSearchRequest
 药品搜索

| Field | Type | Description |
| ----- | ---- | ----------- |
| names | [ string ] |  搜索的名称（多个名称之间或关系） |
| start | int32 |  返回的结果起始，默认是0 |
| size | int32 |  返回的结果数，默认是10 |
### DrugSearchResponse
 药品搜索结果

| Field | Type | Description |
| ----- | ---- | ----------- |
| drugs | [ Drug ] |  药品列表 |
| start | int32 |  搜索结果起始 |
| size | int32 |  搜索结果数 |
| requestedSize | int32 |  请求的搜索结果数 |
| totalSize | int32 |  结果总数 |
## Service
### KnowledgeService
 知识服务

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| NameEntitySearch | NameEntitySearchRequest | NameEntitySearchResponse |  根据名字搜索知识实体，比如：疾病、症状、药品等等 |
| GetSymptomPositionList | Empty | GetSymptomPositionListResponse |  获得所有症状部位列表 |
| SymptomSearch | SymptomSearchRequest | SymptomSearchResponse |  症状搜索 |
| GetDiseaseCategoryList | Empty | GetDiseaseCategoryListResponse |  获得所有疾病分类列表 |
| DiseaseSearch | DiseaseSearchRequest | DiseaseSearchResponse |  疾病搜索 |
| GetLabItemCategoryList | Empty | GetLabItemCategoryListResponse |  获得化验项目分类列表 |
| LabItemSearch | LabItemSearchRequest | LabItemSearchResponse |  化验项目搜索 |
| GetExamItemCategoryList | Empty | GetExamItemCategoryListResponse |  获得检查项目分类列表 |
| ExamItemSearch | ExamItemSearchRequest | ExamItemSearchResponse |  搜索检查项目 |
| DrugSearch | DrugSearchRequest | DrugSearchResponse |  搜索药品 |
