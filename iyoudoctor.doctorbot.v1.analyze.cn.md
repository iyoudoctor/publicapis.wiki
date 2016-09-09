# iyoudoctor.doctorbot.v1.analyze
## Enum
### Gender
 性别

| Name | Number | Description |
| ---- | ------ | ----------- |
| GenderMale | 0 |  男 |
| GenderFemale | 1 |  女 |
| GenderUnknown | 2 |  未知 |
### SymptomState
 症状状态

| Name | Number | Description |
| ---- | ------ | ----------- |
| SymptomStatePositive | 0 |  存在该症状 |
| SymptomStateNegative | 1 |  不存在该症状 |
| SymptomStateUnknown | 2 |  不确定 |
### UserAnalyzeTarget
 用户分析目标

| Name | Number | Description |
| ---- | ------ | ----------- |
| UserAnalyzeTargetMoreSymptoms | 0 |  更多症状， 经常被用在追问用户更多信息 |
| UserAnalyzeTargetSuggestedDepartments | 1 |  建议就诊的科室 |
| UserAnalyzeTargetPredictedDiseases | 2 |  预测可能的疾病 |
| UserAnalyzeTargetRequiredLabItems | 3 |  进一步诊断需要的化验项目 |
| UserAnalyzeTargetRequiredExamItems | 4 |  进一步诊断需要的检查项目 |
| UserAnalyzeTargetRecommendedDrugs | 5 |  推荐用药 |
## Message
### UserBasicInfo
 用户基本信息

| Field | Type | Description |
| ----- | ---- | ----------- |
| gender | Gender |  性别 |
| age | int32 |  年龄 |
| birthday | Timestamp |  出生日期，采用 RFC 3339 格式进行字符串序列化（举例：1972-01-01T10:00:20.021Z） |
### UserSymptom
 用户症状

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  名称 |
| state | SymptomState |  状态 |
### UserLabItem
 用户化验项目

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  名称 |
| specimen | string |  样本 |
| numericValue | float |  数值结果（当化验项目的值类型是数值型时） |
| qualitativeValue | string |  定性结果（当化验项目的值类型是定性类型时） |
| unit | string |  化验结果单位，当化验项目是数值型时，这个字段是必要的 |
### UserExamItem
 用户检查项目

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  名称 |
| observations | [ UserExamItemObservation ] |  检查观察结论 |
### UserExamItemObservation
 检查项目观察结论

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  名称 |
| state | string |  状态 |
### MoreSymptomsOptions
 更多症状选项

| Field | Type | Description |
| ----- | ---- | ----------- |
| size | int32 |  返回的结果数，默认值是1 |
### SuggestedDepartmentsOptions
 建议科室选项

| Field | Type | Description |
| ----- | ---- | ----------- |
| size | int32 |  返回的结果数，默认值是5 |
### PredictedDiseasesOptions
 预测的疾病选项

| Field | Type | Description |
| ----- | ---- | ----------- |
| size | int32 |  返回的结果数，默认值是10 |
### RequiredLabItemsOptions
 需要的化验项目选项

| Field | Type | Description |
| ----- | ---- | ----------- |
| size | int32 |  返回的结果数，默认值是10 |
### RequiredExamItemsOptions
 需要的检查项目选项

| Field | Type | Description |
| ----- | ---- | ----------- |
| size | int32 |  返回的结果数，默认值是10 |
### RecommendedDrugsOptions
 推荐的药品选项

| Field | Type | Description |
| ----- | ---- | ----------- |
| size | int32 |  返回的结果数，默认值是10 |
### UserAnalyzeRequest
 用户分析请求

| Field | Type | Description |
| ----- | ---- | ----------- |
| targets | [ UserAnalyzeTarget ] |  分析的目标 |
| options | UserAnalyzeOptions |  选项 |
| basicInfo | UserBasicInfo |  用户基本信息 |
| symptoms | [ UserSymptom ] |  用户症状列表 |
| labItems | [ UserLabItem ] |  用户化验项目列表 |
| examItems | [ UserExamItem ] |  用户检查项目列表 |
### UserAnalyzeOptions
 用户分析选项

| Field | Type | Description |
| ----- | ---- | ----------- |
| moreSymptoms | MoreSymptomsOptions |  更多症状选项 |
| suggestedDepartments | SuggestedDepartmentsOptions |  建议科室选项 |
| predictedDiseases | PredictedDiseasesOptions |  预测疾病选项 |
| requiredLabItems | RequiredLabItemsOptions |  需要的化验项目选项 |
| requiredExamItems | RequiredExamItemsOptions |  需要的检查项目选项 |
| recommendedDrugs | RecommendedDrugsOptions |  推荐用药选项 |
### MoreSymptomsAnalyzeResponse
 更多症状分析结果

| Field | Type | Description |
| ----- | ---- | ----------- |
| symptoms | [ MoreSymptomAnalyzeItem ] |  症状列表 |
### MoreSymptomAnalyzeItem
 更多症状分析结果项目

| Field | Type | Description |
| ----- | ---- | ----------- |
| symptom | Symptom |  症状 |
| weight | float |  权重，取值范围[0.0, 1.0] |
### SuggestedDepartmentsAnalyzeResponse
 建议科室分析结果

| Field | Type | Description |
| ----- | ---- | ----------- |
| departments | [ SuggestedDepartmentsAnalyzeItem ] |  科室列表 |
### SuggestedDepartmentsAnalyzeItem
 建议科室分析结果项目

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  名称 |
| weight | float |  权重，取值范围[0.0, 1.0] |
### PredictedDiseasesAnalyzeResponse
 疾病分析结果

| Field | Type | Description |
| ----- | ---- | ----------- |
| diseases | [ PredictedDiseasesAnalyzeItem ] |  疾病列表 |
### PredictedDiseasesAnalyzeItem
 疾病分析结果项目

| Field | Type | Description |
| ----- | ---- | ----------- |
| disease | Disease |  疾病 |
| weight | float |  权重，取值范围[0.0, 1.0] |
| evidence | PredictedDiseasesAnalyzeEvidence |  分析证据 |
| Treatment | PredictedDiseasesAnalyzeRecommendTreatment |  治疗方案 |
### PredictedDiseasesAnalyzeEvidence
 预测疾病的分析依据

| Field | Type | Description |
| ----- | ---- | ----------- |
| symptoms | [ PredictedDiseasesAnalyzeSymptomEvidence ] |  症状依据列表 |
| labItems | [ PredictedDiseasesAnalyzeLabItemEvidence ] |  化验项目依据列表 |
| examItems | [ PredictedDiseasesAnalyzeExamItemEvidence ] |  检查项目依据列表 |
### PredictedDiseasesAnalyzeSymptomEvidence
 预测疾病的症状分析依据

| Field | Type | Description |
| ----- | ---- | ----------- |
| symptom | Symptom |  症状 |
| state | SymptomState |  状态 |
### PredictedDiseasesAnalyzeLabItemEvidence
 预测疾病的化验项目分析依据

| Field | Type | Description |
| ----- | ---- | ----------- |
| labItem | LabItem |  化验项目 |
| reason | string |  原因 |
### PredictedDiseasesAnalyzeExamItemEvidence
 预测疾病的检查项目分析依据

| Field | Type | Description |
| ----- | ---- | ----------- |
| examItem | ExamItem |  检查项目 |
| observation | UserExamItemObservation |  用户检查观察结果 |
### PredictedDiseasesAnalyzeRecommendTreatment
 预测的诊断的推荐治疗方案

| Field | Type | Description |
| ----- | ---- | ----------- |
| drugs | [ PredictedDiseasesAnalyzeRecommendDrug ] |  针对预测出的疾病的推荐用药 |
### PredictedDiseasesAnalyzeRecommendDrug
 预测的疾病的推荐用药

| Field | Type | Description |
| ----- | ---- | ----------- |
| drug | Drug |  药品 |
| weight | float |  权重，取值范围[0.0, 1.0] |
### RequiredLabItemsAnalyzeResponse
 需要的化验项目结果

| Field | Type | Description |
| ----- | ---- | ----------- |
| labItems | [ RequiredLabItemsAnalyzeItem ] |  化验项目列表 |
### RequiredLabItemsAnalyzeItem
 需要的化验项目结果项目

| Field | Type | Description |
| ----- | ---- | ----------- |
| labItem | LabItem |  化验项目 |
| weight | float |  权重，取值范围[0.0, 1.0] |
### RequiredExamItemsAnalyzeResponse
 需要的检查项目结果

| Field | Type | Description |
| ----- | ---- | ----------- |
| examItems | [ RequiredExamItemsAnalyzeItem ] |  检查项目列表 |
### RequiredExamItemsAnalyzeItem
 需要的检查项目结果项目

| Field | Type | Description |
| ----- | ---- | ----------- |
| examItem | ExamItem |  检查项目 |
| weight | float |  权重，取值范围[0.0, 1.0] |
### RecommendedDrugsAnalyzeResponse
 推荐用药的结果

| Field | Type | Description |
| ----- | ---- | ----------- |
| drugs | [ RecommendedDrugsAnalyzeItem ] |  药品列表 |
### RecommendedDrugsAnalyzeItem
 推荐用药的结果项目

| Field | Type | Description |
| ----- | ---- | ----------- |
| drug | Drug |  药品 |
| weight | float |  权重，取值范围[0.0, 1.0] |
### UserAnalyzeResponse
 用户分析结果

| Field | Type | Description |
| ----- | ---- | ----------- |
| moreSymptoms | MoreSymptomsAnalyzeResponse |  更多症状分析结果 |
| suggestedDepartments | SuggestedDepartmentsAnalyzeResponse |  建议科室分析结果 |
| predictedDiseases | PredictedDiseasesAnalyzeResponse |  疾病预测分析结果 |
| requiredLabItems | RequiredLabItemsAnalyzeResponse |  需要的化验项目分析结果 |
| requiredExamItems | RequiredExamItemsAnalyzeResponse |  需要的检查项目分析结果 |
| recommendedDrugs | RecommendedDrugsAnalyzeResponse |  推荐用药分析结果 |
## Service
### AnalyzeService
 分析服务

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| UserAnalyze | UserAnalyzeRequest | UserAnalyzeResponse |  分析用户状况 |
