# iyoudoctor.doctorbot.v1.analyze
## Enum
### Gender
 Gender

| Name | Number | Description |
| ---- | ------ | ----------- |
| GenderMale | 0 |  Male |
| GenderFemale | 1 |  Female |
| GenderUnknown | 2 |  Unknown |
### SymptomState
 The state of symptom

| Name | Number | Description |
| ---- | ------ | ----------- |
| SymptomStatePositive | 0 |  Positive |
| SymptomStateNegative | 1 |  Negative |
| SymptomStateUnknown | 2 |  Unknown |
### UserAnalyzeTarget
 The user analyze target

| Name | Number | Description |
| ---- | ------ | ----------- |
| UserAnalyzeTargetMoreSymptoms | 0 |  More symptoms, always be used when asking user to provide more information |
| UserAnalyzeTargetSuggestedDepartments | 1 |  Suggested departments |
| UserAnalyzeTargetPredictedDiseases | 2 |  Predicted diseases |
| UserAnalyzeTargetRequiredLabItems | 3 |  Required lab items for further diagnosis |
| UserAnalyzeTargetRequiredExamItems | 4 |  Required exam items for further diagnosis |
| UserAnalyzeTargetRecommendedDrugs | 5 |  Recommend drugs |
## Message
### UserBasicInfo
 The user basic info

| Field | Type | Description |
| ----- | ---- | ----------- |
| gender | Gender |  The gender |
| age | int32 |  The age |
| birthday | Timestamp |  Birthday, use RFC 3339 format to serialize to string (e.g. 1972-01-01T10:00:20.021Z) |
### UserSymptom
 The user symptom

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  The name |
| state | SymptomState |  The state |
### UserLabItem
 The user lab item

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  The name |
| specimen | string |  The specimen |
| numericValue | float |  The numeric value |
| qualitativeValue | string |  The qualitative value |
| unit | string |  The unit name. A necessary field when this is a numeric value |
### UserExamItem
 The user exam item

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  The name |
| observations | [ UserExamItemObservation ] |  The observations |
### UserExamItemObservation
 The exam item observations

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  The name |
| state | string |  The state |
### MoreSymptomsOptions
 The options of more symptoms

| Field | Type | Description |
| ----- | ---- | ----------- |
| size | int32 |  The return result size, 1 by default |
### SuggestedDepartmentsOptions
 The options of suggested departments

| Field | Type | Description |
| ----- | ---- | ----------- |
| size | int32 |  The return result size, 5 by default |
### PredictedDiseasesOptions
 The options of predicted disease

| Field | Type | Description |
| ----- | ---- | ----------- |
| size | int32 |  The return result size, 10 by default |
### RequiredLabItemsOptions
 The options of required lab item

| Field | Type | Description |
| ----- | ---- | ----------- |
| size | int32 |  The return result size, 10 by default |
### RequiredExamItemsOptions
 The options of required exam items

| Field | Type | Description |
| ----- | ---- | ----------- |
| size | int32 |  The return result size, 10 by default |
### RecommendedDrugsOptions
 The options of recommended drugs

| Field | Type | Description |
| ----- | ---- | ----------- |
| size | int32 |  The return result size, 10 by default |
### UserAnalyzeRequest
 The request of user analyze

| Field | Type | Description |
| ----- | ---- | ----------- |
| targets | [ UserAnalyzeTarget ] |  The analyze target |
| options | UserAnalyzeOptions |  The options |
| basicInfo | UserBasicInfo |  The user basic info |
| symptoms | [ UserSymptom ] |  The user symptoms |
| labItems | [ UserLabItem ] |  The user lab items |
| examItems | [ UserExamItem ] |  The user exam items |
### UserAnalyzeOptions
 The options of user analyze

| Field | Type | Description |
| ----- | ---- | ----------- |
| moreSymptoms | MoreSymptomsOptions |  The more symptoms options |
| suggestedDepartments | SuggestedDepartmentsOptions |  The suggested department options |
| predictedDiseases | PredictedDiseasesOptions |  The predicted diseases options |
| requiredLabItems | RequiredLabItemsOptions |  The required lab items options |
| requiredExamItems | RequiredExamItemsOptions |  The required exam items options |
| recommendedDrugs | RecommendedDrugsOptions |  The recommended drugs options |
### MoreSymptomsAnalyzeResponse
 The analyze response of more symptoms

| Field | Type | Description |
| ----- | ---- | ----------- |
| symptoms | [ MoreSymptomAnalyzeItem ] |  The symptoms |
### MoreSymptomAnalyzeItem
 The analyze response item of more symptoms

| Field | Type | Description |
| ----- | ---- | ----------- |
| symptom | Symptom |  The symptom |
| weight | float |  The weight, fall in range [0.0, 1.0] |
### SuggestedDepartmentsAnalyzeResponse
 The analyze response of suggestedDepartments

| Field | Type | Description |
| ----- | ---- | ----------- |
| departments | [ SuggestedDepartmentsAnalyzeItem ] |  The departments |
### SuggestedDepartmentsAnalyzeItem
 The analyze response item of suggestedDepartments

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  The name |
| weight | float |  The weight, fall in range [0.0, 1.0] |
### PredictedDiseasesAnalyzeResponse
 The analyze response of predicted diseases

| Field | Type | Description |
| ----- | ---- | ----------- |
| diseases | [ PredictedDiseasesAnalyzeItem ] |  The diseases |
### PredictedDiseasesAnalyzeItem
 The analyze response item of predicted diseases

| Field | Type | Description |
| ----- | ---- | ----------- |
| disease | Disease |  The disease |
| weight | float |  The weight, fall in range [0.0, 1.0] |
| evidence | PredictedDiseasesAnalyzeEvidence |  The evidence |
| Treatment | PredictedDiseasesAnalyzeRecommendTreatment |  The treatment |
### PredictedDiseasesAnalyzeEvidence
 The analyze evidence of predicted disease

| Field | Type | Description |
| ----- | ---- | ----------- |
| symptoms | [ PredictedDiseasesAnalyzeSymptomEvidence ] |  The symptom evidence |
| labItems | [ PredictedDiseasesAnalyzeLabItemEvidence ] |  The lab item evidence |
| examItems | [ PredictedDiseasesAnalyzeExamItemEvidence ] |  The exam item evidence |
### PredictedDiseasesAnalyzeSymptomEvidence
 The analyze symptom of predicted disease

| Field | Type | Description |
| ----- | ---- | ----------- |
| symptom | Symptom |  The symptom |
| state | SymptomState |  The state |
### PredictedDiseasesAnalyzeLabItemEvidence
 The analyze lab item of predicted disease

| Field | Type | Description |
| ----- | ---- | ----------- |
| labItem | LabItem |  The lab item |
| reason | string |  The reason |
### PredictedDiseasesAnalyzeExamItemEvidence
 The analyze exam item of predicted disease

| Field | Type | Description |
| ----- | ---- | ----------- |
| examItem | ExamItem |  The exam item |
| observation | UserExamItemObservation |  The user exam item observation |
### PredictedDiseasesAnalyzeRecommendTreatment
 The recommended treatment of predicted disease

| Field | Type | Description |
| ----- | ---- | ----------- |
| drugs | [ PredictedDiseasesAnalyzeRecommendDrug ] |  The recommended drugs for the predicted disease |
### PredictedDiseasesAnalyzeRecommendDrug
 The recommended drug of predicted disease

| Field | Type | Description |
| ----- | ---- | ----------- |
| drug | Drug |  The drug |
| weight | float |  The weight, fall in range [0.0, 1.0] |
### RequiredLabItemsAnalyzeResponse
 The response of required lab item

| Field | Type | Description |
| ----- | ---- | ----------- |
| labItems | [ RequiredLabItemsAnalyzeItem ] |  The lab items |
### RequiredLabItemsAnalyzeItem
 The response item of required lab item

| Field | Type | Description |
| ----- | ---- | ----------- |
| labItem | LabItem |  The lab item |
| weight | float |  The weight, fall in range [0.0, 1.0] |
### RequiredExamItemsAnalyzeResponse
 The response of required exam item

| Field | Type | Description |
| ----- | ---- | ----------- |
| examItems | [ RequiredExamItemsAnalyzeItem ] |  The exam items |
### RequiredExamItemsAnalyzeItem
 The response of required exam item

| Field | Type | Description |
| ----- | ---- | ----------- |
| examItem | ExamItem |  The exam item |
| weight | float |  The weight, fall in range [0.0, 1.0] |
### RecommendedDrugsAnalyzeResponse
 The response of recommended drugs

| Field | Type | Description |
| ----- | ---- | ----------- |
| drugs | [ RecommendedDrugsAnalyzeItem ] |  The drugs |
### RecommendedDrugsAnalyzeItem
 The response item of recommended drugs

| Field | Type | Description |
| ----- | ---- | ----------- |
| drug | Drug |  The drug |
| weight | float |  The weight, fall in range [0.0, 1.0] |
### UserAnalyzeResponse
 The response of user analyze

| Field | Type | Description |
| ----- | ---- | ----------- |
| moreSymptoms | MoreSymptomsAnalyzeResponse |  The more symptoms analyze response |
| suggestedDepartments | SuggestedDepartmentsAnalyzeResponse |  The suggested department analyze response |
| predictedDiseases | PredictedDiseasesAnalyzeResponse |  The predicted diseases analyze response |
| requiredLabItems | RequiredLabItemsAnalyzeResponse |  The required lab items analyze response |
| requiredExamItems | RequiredExamItemsAnalyzeResponse |  The required exam items analyze response |
| recommendedDrugs | RecommendedDrugsAnalyzeResponse |  The recommended drugs analyze response |
## Service
### AnalyzeService
 The analyze service

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| UserAnalyze | UserAnalyzeRequest | UserAnalyzeResponse |  Do user analyze |
