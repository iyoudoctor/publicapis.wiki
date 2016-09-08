# Protocol Documentation
<a name="top"/>

## Table of Contents
* [data.proto](#data.proto)
 * [UserBasicInfo](#iyoudoctor.doctorbot.v1.analyze.UserBasicInfo)
 * [UserExamItem](#iyoudoctor.doctorbot.v1.analyze.UserExamItem)
 * [UserExamItemObservation](#iyoudoctor.doctorbot.v1.analyze.UserExamItemObservation)
 * [UserLabItem](#iyoudoctor.doctorbot.v1.analyze.UserLabItem)
 * [UserSymptom](#iyoudoctor.doctorbot.v1.analyze.UserSymptom)
 * [Gender](#iyoudoctor.doctorbot.v1.analyze.Gender)
 * [SymptomState](#iyoudoctor.doctorbot.v1.analyze.SymptomState)
* [service_message.proto](#service_message.proto)
 * [MoreSymptomAnalyzeItem](#iyoudoctor.doctorbot.v1.analyze.MoreSymptomAnalyzeItem)
 * [MoreSymptomsAnalyzeResponse](#iyoudoctor.doctorbot.v1.analyze.MoreSymptomsAnalyzeResponse)
 * [MoreSymptomsOptions](#iyoudoctor.doctorbot.v1.analyze.MoreSymptomsOptions)
 * [PredictedDiseasesAnalyzeEvidence](#iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeEvidence)
 * [PredictedDiseasesAnalyzeExamItemEvidence](#iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeExamItemEvidence)
 * [PredictedDiseasesAnalyzeItem](#iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeItem)
 * [PredictedDiseasesAnalyzeLabItemEvidence](#iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeLabItemEvidence)
 * [PredictedDiseasesAnalyzeRecommendDrug](#iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeRecommendDrug)
 * [PredictedDiseasesAnalyzeRecommendTreatment](#iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeRecommendTreatment)
 * [PredictedDiseasesAnalyzeResponse](#iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeResponse)
 * [PredictedDiseasesAnalyzeSymptomEvidence](#iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeSymptomEvidence)
 * [PredictedDiseasesOptions](#iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesOptions)
 * [RecommendedDrugsAnalyzeItem](#iyoudoctor.doctorbot.v1.analyze.RecommendedDrugsAnalyzeItem)
 * [RecommendedDrugsAnalyzeResponse](#iyoudoctor.doctorbot.v1.analyze.RecommendedDrugsAnalyzeResponse)
 * [RecommendedDrugsOptions](#iyoudoctor.doctorbot.v1.analyze.RecommendedDrugsOptions)
 * [RequiredExamItemsAnalyzeItem](#iyoudoctor.doctorbot.v1.analyze.RequiredExamItemsAnalyzeItem)
 * [RequiredExamItemsAnalyzeResponse](#iyoudoctor.doctorbot.v1.analyze.RequiredExamItemsAnalyzeResponse)
 * [RequiredExamItemsOptions](#iyoudoctor.doctorbot.v1.analyze.RequiredExamItemsOptions)
 * [RequiredLabItemsAnalyzeItem](#iyoudoctor.doctorbot.v1.analyze.RequiredLabItemsAnalyzeItem)
 * [RequiredLabItemsAnalyzeResponse](#iyoudoctor.doctorbot.v1.analyze.RequiredLabItemsAnalyzeResponse)
 * [RequiredLabItemsOptions](#iyoudoctor.doctorbot.v1.analyze.RequiredLabItemsOptions)
 * [SuggestedDepartmentsAnalyzeItem](#iyoudoctor.doctorbot.v1.analyze.SuggestedDepartmentsAnalyzeItem)
 * [SuggestedDepartmentsAnalyzeResponse](#iyoudoctor.doctorbot.v1.analyze.SuggestedDepartmentsAnalyzeResponse)
 * [SuggestedDepartmentsOptions](#iyoudoctor.doctorbot.v1.analyze.SuggestedDepartmentsOptions)
 * [UserAnalyzeOptions](#iyoudoctor.doctorbot.v1.analyze.UserAnalyzeOptions)
 * [UserAnalyzeRequest](#iyoudoctor.doctorbot.v1.analyze.UserAnalyzeRequest)
 * [UserAnalyzeResponse](#iyoudoctor.doctorbot.v1.analyze.UserAnalyzeResponse)
 * [UserAnalyzeTarget](#iyoudoctor.doctorbot.v1.analyze.UserAnalyzeTarget)
* [service.proto](#service.proto)
 * [AnalyzeService](#iyoudoctor.doctorbot.v1.analyze.AnalyzeService)
* [Scalar Value Types](#scalar-value-types)

<a name="data.proto"/>
<p align="right"><a href="#top">Top</a></p>

## data.proto



<a name="iyoudoctor.doctorbot.v1.analyze.UserBasicInfo"/>
### UserBasicInfo


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| gender | [Gender](#iyoudoctor.doctorbot.v1.analyze.Gender) | optional |  |
| age | [int32](#int32) | optional |  |
| birthday | [Timestamp](#google.protobuf.Timestamp) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.UserExamItem"/>
### UserExamItem


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) | optional |  |
| observations | [UserExamItemObservation](#iyoudoctor.doctorbot.v1.analyze.UserExamItemObservation) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.analyze.UserExamItemObservation"/>
### UserExamItemObservation


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) | optional |  |
| state | [string](#string) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.UserLabItem"/>
### UserLabItem


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) | optional |  |
| specimen | [string](#string) | optional |  |
| numericValue | [float](#float) | optional |  |
| qualitativeValue | [string](#string) | optional |  |
| unit | [string](#string) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.UserSymptom"/>
### UserSymptom


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) | optional |  |
| state | [SymptomState](#iyoudoctor.doctorbot.v1.analyze.SymptomState) | optional |  |



<a name="iyoudoctor.doctorbot.v1.analyze.Gender"/>
### Gender


| Name | Number | Description |
| ---- | ------ | ----------- |
| GenderMale | 0 |  |
| GenderFemale | 1 |  |
| GenderUnknown | 2 |  |

<a name="iyoudoctor.doctorbot.v1.analyze.SymptomState"/>
### SymptomState


| Name | Number | Description |
| ---- | ------ | ----------- |
| SymptomStatePositive | 0 |  |
| SymptomStateNegative | 1 |  |
| SymptomStateUnknown | 2 |  |




<a name="service_message.proto"/>
<p align="right"><a href="#top">Top</a></p>

## service_message.proto



<a name="iyoudoctor.doctorbot.v1.analyze.MoreSymptomAnalyzeItem"/>
### MoreSymptomAnalyzeItem


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| symptom | [Symptom](#iyoudoctor.doctorbot.v1.knowledge.Symptom) | optional |  |
| weight | [float](#float) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.MoreSymptomsAnalyzeResponse"/>
### MoreSymptomsAnalyzeResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| symptoms | [MoreSymptomAnalyzeItem](#iyoudoctor.doctorbot.v1.analyze.MoreSymptomAnalyzeItem) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.analyze.MoreSymptomsOptions"/>
### MoreSymptomsOptions


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [int32](#int32) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeEvidence"/>
### PredictedDiseasesAnalyzeEvidence


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| symptoms | [PredictedDiseasesAnalyzeSymptomEvidence](#iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeSymptomEvidence) | repeated |  |
| labItems | [PredictedDiseasesAnalyzeLabItemEvidence](#iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeLabItemEvidence) | repeated |  |
| examItems | [PredictedDiseasesAnalyzeExamItemEvidence](#iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeExamItemEvidence) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeExamItemEvidence"/>
### PredictedDiseasesAnalyzeExamItemEvidence


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| examItem | [ExamItem](#iyoudoctor.doctorbot.v1.knowledge.ExamItem) | optional |  |
| observation | [UserExamItemObservation](#iyoudoctor.doctorbot.v1.analyze.UserExamItemObservation) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeItem"/>
### PredictedDiseasesAnalyzeItem


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| disease | [Disease](#iyoudoctor.doctorbot.v1.knowledge.Disease) | optional |  |
| weight | [float](#float) | optional |  |
| evidence | [PredictedDiseasesAnalyzeEvidence](#iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeEvidence) | optional |  |
| Treatment | [PredictedDiseasesAnalyzeRecommendTreatment](#iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeRecommendTreatment) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeLabItemEvidence"/>
### PredictedDiseasesAnalyzeLabItemEvidence


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| labItem | [LabItem](#iyoudoctor.doctorbot.v1.knowledge.LabItem) | optional |  |
| reason | [string](#string) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeRecommendDrug"/>
### PredictedDiseasesAnalyzeRecommendDrug


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| drug | [Drug](#iyoudoctor.doctorbot.v1.knowledge.Drug) | optional |  |
| weight | [float](#float) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeRecommendTreatment"/>
### PredictedDiseasesAnalyzeRecommendTreatment


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| drugs | [PredictedDiseasesAnalyzeRecommendDrug](#iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeRecommendDrug) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeResponse"/>
### PredictedDiseasesAnalyzeResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| diseases | [PredictedDiseasesAnalyzeItem](#iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeItem) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeSymptomEvidence"/>
### PredictedDiseasesAnalyzeSymptomEvidence


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| symptom | [Symptom](#iyoudoctor.doctorbot.v1.knowledge.Symptom) | optional |  |
| state | [SymptomState](#iyoudoctor.doctorbot.v1.analyze.SymptomState) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesOptions"/>
### PredictedDiseasesOptions


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [int32](#int32) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.RecommendedDrugsAnalyzeItem"/>
### RecommendedDrugsAnalyzeItem


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| drug | [Drug](#iyoudoctor.doctorbot.v1.knowledge.Drug) | optional |  |
| weight | [float](#float) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.RecommendedDrugsAnalyzeResponse"/>
### RecommendedDrugsAnalyzeResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| drugs | [RecommendedDrugsAnalyzeItem](#iyoudoctor.doctorbot.v1.analyze.RecommendedDrugsAnalyzeItem) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.analyze.RecommendedDrugsOptions"/>
### RecommendedDrugsOptions


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [int32](#int32) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.RequiredExamItemsAnalyzeItem"/>
### RequiredExamItemsAnalyzeItem


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| examItem | [ExamItem](#iyoudoctor.doctorbot.v1.knowledge.ExamItem) | optional |  |
| weight | [float](#float) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.RequiredExamItemsAnalyzeResponse"/>
### RequiredExamItemsAnalyzeResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| examItems | [RequiredExamItemsAnalyzeItem](#iyoudoctor.doctorbot.v1.analyze.RequiredExamItemsAnalyzeItem) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.analyze.RequiredExamItemsOptions"/>
### RequiredExamItemsOptions


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [int32](#int32) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.RequiredLabItemsAnalyzeItem"/>
### RequiredLabItemsAnalyzeItem


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| labItem | [LabItem](#iyoudoctor.doctorbot.v1.knowledge.LabItem) | optional |  |
| weight | [float](#float) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.RequiredLabItemsAnalyzeResponse"/>
### RequiredLabItemsAnalyzeResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| labItems | [RequiredLabItemsAnalyzeItem](#iyoudoctor.doctorbot.v1.analyze.RequiredLabItemsAnalyzeItem) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.analyze.RequiredLabItemsOptions"/>
### RequiredLabItemsOptions


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [int32](#int32) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.SuggestedDepartmentsAnalyzeItem"/>
### SuggestedDepartmentsAnalyzeItem


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) | optional |  |
| weight | [float](#float) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.SuggestedDepartmentsAnalyzeResponse"/>
### SuggestedDepartmentsAnalyzeResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| departments | [SuggestedDepartmentsAnalyzeItem](#iyoudoctor.doctorbot.v1.analyze.SuggestedDepartmentsAnalyzeItem) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.analyze.SuggestedDepartmentsOptions"/>
### SuggestedDepartmentsOptions


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| size | [int32](#int32) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.UserAnalyzeOptions"/>
### UserAnalyzeOptions


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| moreSymptoms | [MoreSymptomsOptions](#iyoudoctor.doctorbot.v1.analyze.MoreSymptomsOptions) | optional |  |
| suggestedDepartments | [SuggestedDepartmentsOptions](#iyoudoctor.doctorbot.v1.analyze.SuggestedDepartmentsOptions) | optional |  |
| predictedDiseases | [PredictedDiseasesOptions](#iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesOptions) | optional |  |
| requiredLabItems | [RequiredLabItemsOptions](#iyoudoctor.doctorbot.v1.analyze.RequiredLabItemsOptions) | optional |  |
| requiredExamItems | [RequiredExamItemsOptions](#iyoudoctor.doctorbot.v1.analyze.RequiredExamItemsOptions) | optional |  |
| recommendedDrugs | [RecommendedDrugsOptions](#iyoudoctor.doctorbot.v1.analyze.RecommendedDrugsOptions) | optional |  |


<a name="iyoudoctor.doctorbot.v1.analyze.UserAnalyzeRequest"/>
### UserAnalyzeRequest


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| targets | [UserAnalyzeTarget](#iyoudoctor.doctorbot.v1.analyze.UserAnalyzeTarget) | repeated |  |
| options | [UserAnalyzeOptions](#iyoudoctor.doctorbot.v1.analyze.UserAnalyzeOptions) | optional |  |
| basicInfo | [UserBasicInfo](#iyoudoctor.doctorbot.v1.analyze.UserBasicInfo) | optional |  |
| symptoms | [UserSymptom](#iyoudoctor.doctorbot.v1.analyze.UserSymptom) | repeated |  |
| labItems | [UserLabItem](#iyoudoctor.doctorbot.v1.analyze.UserLabItem) | repeated |  |
| examItems | [UserExamItem](#iyoudoctor.doctorbot.v1.analyze.UserExamItem) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.analyze.UserAnalyzeResponse"/>
### UserAnalyzeResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| moreSymptoms | [MoreSymptomsAnalyzeResponse](#iyoudoctor.doctorbot.v1.analyze.MoreSymptomsAnalyzeResponse) | optional |  |
| suggestedDepartments | [SuggestedDepartmentsAnalyzeResponse](#iyoudoctor.doctorbot.v1.analyze.SuggestedDepartmentsAnalyzeResponse) | optional |  |
| predictedDiseases | [PredictedDiseasesAnalyzeResponse](#iyoudoctor.doctorbot.v1.analyze.PredictedDiseasesAnalyzeResponse) | optional |  |
| requiredLabItems | [RequiredLabItemsAnalyzeResponse](#iyoudoctor.doctorbot.v1.analyze.RequiredLabItemsAnalyzeResponse) | optional |  |
| requiredExamItems | [RequiredExamItemsAnalyzeResponse](#iyoudoctor.doctorbot.v1.analyze.RequiredExamItemsAnalyzeResponse) | optional |  |
| recommendedDrugs | [RecommendedDrugsAnalyzeResponse](#iyoudoctor.doctorbot.v1.analyze.RecommendedDrugsAnalyzeResponse) | optional |  |



<a name="iyoudoctor.doctorbot.v1.analyze.UserAnalyzeTarget"/>
### UserAnalyzeTarget


| Name | Number | Description |
| ---- | ------ | ----------- |
| UserAnalyzeTargetMoreSymptoms | 0 |  |
| UserAnalyzeTargetSuggestedDepartments | 1 |  |
| UserAnalyzeTargetPredictedDiseases | 2 |  |
| UserAnalyzeTargetRequiredLabItems | 3 |  |
| UserAnalyzeTargetRequiredExamItems | 4 |  |
| UserAnalyzeTargetRecommendedDrugs | 5 |  |




<a name="service.proto"/>
<p align="right"><a href="#top">Top</a></p>

## service.proto






<a name="iyoudoctor.doctorbot.v1.analyze.AnalyzeService"/>
### AnalyzeService


| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| UserAnalyze | [UserAnalyzeRequest](#iyoudoctor.doctorbot.v1.analyze.UserAnalyzeRequest) | [UserAnalyzeResponse](#iyoudoctor.doctorbot.v1.analyze.UserAnalyzeResponse) |  |



<a name="scalar-value-types"/>
## Scalar Value Types

| .proto Type | Notes | C++ Type | Java Type | Python Type |
| ----------- | ----- | -------- | --------- | ----------- |
| <a name="double"/> double |  | double | double | float |
| <a name="float"/> float |  | float | float | float |
| <a name="int32"/> int32 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint32 instead. | int32 | int | int |
| <a name="int64"/> int64 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint64 instead. | int64 | long | int/long |
| <a name="uint32"/> uint32 | Uses variable-length encoding. | uint32 | int | int/long |
| <a name="uint64"/> uint64 | Uses variable-length encoding. | uint64 | long | int/long |
| <a name="sint32"/> sint32 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int32s. | int32 | int | int |
| <a name="sint64"/> sint64 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int64s. | int64 | long | int/long |
| <a name="fixed32"/> fixed32 | Always four bytes. More efficient than uint32 if values are often greater than 2^28. | uint32 | int | int |
| <a name="fixed64"/> fixed64 | Always eight bytes. More efficient than uint64 if values are often greater than 2^56. | uint64 | long | int/long |
| <a name="sfixed32"/> sfixed32 | Always four bytes. | int32 | int | int |
| <a name="sfixed64"/> sfixed64 | Always eight bytes. | int64 | long | int/long |
| <a name="bool"/> bool |  | bool | boolean | boolean |
| <a name="string"/> string | A string must always contain UTF-8 encoded or 7-bit ASCII text. | string | String | str/unicode |
| <a name="bytes"/> bytes | May contain any arbitrary sequence of bytes. | string | ByteString | str |
