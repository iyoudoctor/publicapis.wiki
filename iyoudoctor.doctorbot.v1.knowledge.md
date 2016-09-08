# Protocol Documentation
<a name="top"/>

## Table of Contents
* [data.proto](#data.proto)
 * [Disease](#iyoudoctor.doctorbot.v1.knowledge.Disease)
 * [Drug](#iyoudoctor.doctorbot.v1.knowledge.Drug)
 * [DrugInstruction](#iyoudoctor.doctorbot.v1.knowledge.DrugInstruction)
 * [DrugInstructionChapter](#iyoudoctor.doctorbot.v1.knowledge.DrugInstructionChapter)
 * [ExamItem](#iyoudoctor.doctorbot.v1.knowledge.ExamItem)
 * [ExamItemObservation](#iyoudoctor.doctorbot.v1.knowledge.ExamItemObservation)
 * [LabItem](#iyoudoctor.doctorbot.v1.knowledge.LabItem)
 * [LabItemNumericValueNormalRange](#iyoudoctor.doctorbot.v1.knowledge.LabItemNumericValueNormalRange)
 * [LabItemQualitativeValueNormalRange](#iyoudoctor.doctorbot.v1.knowledge.LabItemQualitativeValueNormalRange)
 * [LabItemUnit](#iyoudoctor.doctorbot.v1.knowledge.LabItemUnit)
 * [LabItemUnits](#iyoudoctor.doctorbot.v1.knowledge.LabItemUnits)
 * [Symptom](#iyoudoctor.doctorbot.v1.knowledge.Symptom)
 * [EntityType](#iyoudoctor.doctorbot.v1.knowledge.EntityType)
 * [LabItemValueType](#iyoudoctor.doctorbot.v1.knowledge.LabItemValueType)
 * [SymptomType](#iyoudoctor.doctorbot.v1.knowledge.SymptomType)
* [service_message.proto](#service_message.proto)
 * [DiseaseSearchRequest](#iyoudoctor.doctorbot.v1.knowledge.DiseaseSearchRequest)
 * [DiseaseSearchResponse](#iyoudoctor.doctorbot.v1.knowledge.DiseaseSearchResponse)
 * [DrugSearchRequest](#iyoudoctor.doctorbot.v1.knowledge.DrugSearchRequest)
 * [DrugSearchResponse](#iyoudoctor.doctorbot.v1.knowledge.DrugSearchResponse)
 * [ExamItemSearchRequest](#iyoudoctor.doctorbot.v1.knowledge.ExamItemSearchRequest)
 * [ExamItemSearchResponse](#iyoudoctor.doctorbot.v1.knowledge.ExamItemSearchResponse)
 * [GetDiseaseCategoryListResponse](#iyoudoctor.doctorbot.v1.knowledge.GetDiseaseCategoryListResponse)
 * [GetExamItemCategoryListResponse](#iyoudoctor.doctorbot.v1.knowledge.GetExamItemCategoryListResponse)
 * [GetLabItemCategoryListResponse](#iyoudoctor.doctorbot.v1.knowledge.GetLabItemCategoryListResponse)
 * [GetSymptomPositionListResponse](#iyoudoctor.doctorbot.v1.knowledge.GetSymptomPositionListResponse)
 * [LabItemSearchRequest](#iyoudoctor.doctorbot.v1.knowledge.LabItemSearchRequest)
 * [LabItemSearchResponse](#iyoudoctor.doctorbot.v1.knowledge.LabItemSearchResponse)
 * [NameEntitySearchItem](#iyoudoctor.doctorbot.v1.knowledge.NameEntitySearchItem)
 * [NameEntitySearchOptions](#iyoudoctor.doctorbot.v1.knowledge.NameEntitySearchOptions)
 * [NameEntitySearchRequest](#iyoudoctor.doctorbot.v1.knowledge.NameEntitySearchRequest)
 * [NameEntitySearchResponse](#iyoudoctor.doctorbot.v1.knowledge.NameEntitySearchResponse)
 * [NameEntitySearchSymptomOptions](#iyoudoctor.doctorbot.v1.knowledge.NameEntitySearchSymptomOptions)
 * [SymptomSearchRequest](#iyoudoctor.doctorbot.v1.knowledge.SymptomSearchRequest)
 * [SymptomSearchResponse](#iyoudoctor.doctorbot.v1.knowledge.SymptomSearchResponse)
* [service.proto](#service.proto)
 * [KnowledgeService](#iyoudoctor.doctorbot.v1.knowledge.KnowledgeService)
* [Scalar Value Types](#scalar-value-types)

<a name="data.proto"/>
<p align="right"><a href="#top">Top</a></p>

## data.proto



<a name="iyoudoctor.doctorbot.v1.knowledge.Disease"/>
### Disease


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| icd10 | [string](#string) | optional |  |
| name | [string](#string) | optional |  |
| friendlyName | [string](#string) | optional |  |
| category | [string](#string) | optional |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.Drug"/>
### Drug


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) | optional |  |
| instructions | [DrugInstruction](#iyoudoctor.doctorbot.v1.knowledge.DrugInstruction) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.DrugInstruction"/>
### DrugInstruction


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| chapters | [DrugInstructionChapter](#iyoudoctor.doctorbot.v1.knowledge.DrugInstructionChapter) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.DrugInstructionChapter"/>
### DrugInstructionChapter


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| title | [string](#string) | optional |  |
| text | [string](#string) | optional |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.ExamItem"/>
### ExamItem


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) | optional |  |
| category | [string](#string) | optional |  |
| observations | [ExamItemObservation](#iyoudoctor.doctorbot.v1.knowledge.ExamItemObservation) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.ExamItemObservation"/>
### ExamItemObservation


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) | optional |  |
| states | [string](#string) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.LabItem"/>
### LabItem


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) | optional |  |
| specimen | [string](#string) | optional |  |
| category | [string](#string) | optional |  |
| valueType | [LabItemValueType](#iyoudoctor.doctorbot.v1.knowledge.LabItemValueType) | optional |  |
| units | [LabItemUnits](#iyoudoctor.doctorbot.v1.knowledge.LabItemUnits) | optional |  |
| choices | [string](#string) | repeated |  |
| numericNormalRange | [LabItemNumericValueNormalRange](#iyoudoctor.doctorbot.v1.knowledge.LabItemNumericValueNormalRange) | optional |  |
| qualitativeNormalRange | [LabItemQualitativeValueNormalRange](#iyoudoctor.doctorbot.v1.knowledge.LabItemQualitativeValueNormalRange) | optional |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.LabItemNumericValueNormalRange"/>
### LabItemNumericValueNormalRange


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| unit | [string](#string) | optional |  |
| lower | [float](#float) | repeated |  |
| higher | [float](#float) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.LabItemQualitativeValueNormalRange"/>
### LabItemQualitativeValueNormalRange


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| normalValues | [string](#string) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.LabItemUnit"/>
### LabItemUnit


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) | optional |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.LabItemUnits"/>
### LabItemUnits


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| units | [LabItemUnit](#iyoudoctor.doctorbot.v1.knowledge.LabItemUnit) | repeated |  |
| defaultUnit | [string](#string) | optional |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.Symptom"/>
### Symptom


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) | optional |  |
| friendlyName | [string](#string) | optional |  |
| position | [string](#string) | optional |  |
| type | [SymptomType](#iyoudoctor.doctorbot.v1.knowledge.SymptomType) | optional |  |



<a name="iyoudoctor.doctorbot.v1.knowledge.EntityType"/>
### EntityType


| Name | Number | Description |
| ---- | ------ | ----------- |
| EntityTypeSymptom | 0 |  |
| EntityTypeDisease | 1 |  |
| EntityTypeLabItem | 2 |  |
| EntityTypeExamItem | 3 |  |
| EntityTypeDrug | 4 |  |

<a name="iyoudoctor.doctorbot.v1.knowledge.LabItemValueType"/>
### LabItemValueType


| Name | Number | Description |
| ---- | ------ | ----------- |
| Numeric | 0 |  |
| Qualitative | 1 |  |

<a name="iyoudoctor.doctorbot.v1.knowledge.SymptomType"/>
### SymptomType


| Name | Number | Description |
| ---- | ------ | ----------- |
| SymptomTypeSymptom | 0 |  |
| SymptomTypeVitalSign | 1 |  |




<a name="service_message.proto"/>
<p align="right"><a href="#top">Top</a></p>

## service_message.proto



<a name="iyoudoctor.doctorbot.v1.knowledge.DiseaseSearchRequest"/>
### DiseaseSearchRequest


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| names | [string](#string) | repeated |  |
| categories | [string](#string) | repeated |  |
| start | [int32](#int32) | optional |  |
| size | [int32](#int32) | optional |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.DiseaseSearchResponse"/>
### DiseaseSearchResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| diseases | [Disease](#iyoudoctor.doctorbot.v1.knowledge.Disease) | repeated |  |
| start | [int32](#int32) | optional |  |
| size | [int32](#int32) | optional |  |
| requestedSize | [int32](#int32) | optional |  |
| totalSize | [int32](#int32) | optional |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.DrugSearchRequest"/>
### DrugSearchRequest


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| names | [string](#string) | repeated |  |
| start | [int32](#int32) | optional |  |
| size | [int32](#int32) | optional |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.DrugSearchResponse"/>
### DrugSearchResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| drugs | [Drug](#iyoudoctor.doctorbot.v1.knowledge.Drug) | repeated |  |
| start | [int32](#int32) | optional |  |
| size | [int32](#int32) | optional |  |
| requestedSize | [int32](#int32) | optional |  |
| totalSize | [int32](#int32) | optional |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.ExamItemSearchRequest"/>
### ExamItemSearchRequest


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| names | [string](#string) | repeated |  |
| categories | [string](#string) | repeated |  |
| start | [int32](#int32) | optional |  |
| size | [int32](#int32) | optional |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.ExamItemSearchResponse"/>
### ExamItemSearchResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| examItems | [ExamItem](#iyoudoctor.doctorbot.v1.knowledge.ExamItem) | repeated |  |
| start | [int32](#int32) | optional |  |
| size | [int32](#int32) | optional |  |
| requestedSize | [int32](#int32) | optional |  |
| totalSize | [int32](#int32) | optional |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.GetDiseaseCategoryListResponse"/>
### GetDiseaseCategoryListResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| names | [string](#string) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.GetExamItemCategoryListResponse"/>
### GetExamItemCategoryListResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| names | [string](#string) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.GetLabItemCategoryListResponse"/>
### GetLabItemCategoryListResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| names | [string](#string) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.GetSymptomPositionListResponse"/>
### GetSymptomPositionListResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| names | [string](#string) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.LabItemSearchRequest"/>
### LabItemSearchRequest


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| names | [string](#string) | repeated |  |
| categories | [string](#string) | repeated |  |
| start | [int32](#int32) | optional |  |
| size | [int32](#int32) | optional |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.LabItemSearchResponse"/>
### LabItemSearchResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| labItems | [LabItem](#iyoudoctor.doctorbot.v1.knowledge.LabItem) | repeated |  |
| start | [int32](#int32) | optional |  |
| size | [int32](#int32) | optional |  |
| requestedSize | [int32](#int32) | optional |  |
| totalSize | [int32](#int32) | optional |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.NameEntitySearchItem"/>
### NameEntitySearchItem


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) | optional |  |
| type | [EntityType](#iyoudoctor.doctorbot.v1.knowledge.EntityType) | optional |  |
| symptom | [Symptom](#iyoudoctor.doctorbot.v1.knowledge.Symptom) | optional |  |
| disease | [Disease](#iyoudoctor.doctorbot.v1.knowledge.Disease) | optional |  |
| labItem | [LabItem](#iyoudoctor.doctorbot.v1.knowledge.LabItem) | optional |  |
| examItem | [ExamItem](#iyoudoctor.doctorbot.v1.knowledge.ExamItem) | optional |  |
| drug | [Drug](#iyoudoctor.doctorbot.v1.knowledge.Drug) | optional |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.NameEntitySearchOptions"/>
### NameEntitySearchOptions


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| symptom | [NameEntitySearchSymptomOptions](#iyoudoctor.doctorbot.v1.knowledge.NameEntitySearchSymptomOptions) | optional |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.NameEntitySearchRequest"/>
### NameEntitySearchRequest


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| name | [string](#string) | optional |  |
| types | [EntityType](#iyoudoctor.doctorbot.v1.knowledge.EntityType) | repeated |  |
| options | [NameEntitySearchOptions](#iyoudoctor.doctorbot.v1.knowledge.NameEntitySearchOptions) | optional |  |
| start | [int32](#int32) | optional |  |
| size | [int32](#int32) | optional |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.NameEntitySearchResponse"/>
### NameEntitySearchResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| items | [NameEntitySearchItem](#iyoudoctor.doctorbot.v1.knowledge.NameEntitySearchItem) | repeated |  |
| start | [int32](#int32) | optional |  |
| size | [int32](#int32) | optional |  |
| requestedSize | [int32](#int32) | optional |  |
| totalSize | [int32](#int32) | optional |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.NameEntitySearchSymptomOptions"/>
### NameEntitySearchSymptomOptions


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| types | [SymptomType](#iyoudoctor.doctorbot.v1.knowledge.SymptomType) | repeated |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.SymptomSearchRequest"/>
### SymptomSearchRequest


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| names | [string](#string) | repeated |  |
| positions | [string](#string) | repeated |  |
| types | [SymptomType](#iyoudoctor.doctorbot.v1.knowledge.SymptomType) | repeated |  |
| start | [int32](#int32) | optional |  |
| size | [int32](#int32) | optional |  |


<a name="iyoudoctor.doctorbot.v1.knowledge.SymptomSearchResponse"/>
### SymptomSearchResponse


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| symptoms | [Symptom](#iyoudoctor.doctorbot.v1.knowledge.Symptom) | repeated |  |
| start | [int32](#int32) | optional |  |
| size | [int32](#int32) | optional |  |
| requestedSize | [int32](#int32) | optional |  |
| totalSize | [int32](#int32) | optional |  |






<a name="service.proto"/>
<p align="right"><a href="#top">Top</a></p>

## service.proto






<a name="iyoudoctor.doctorbot.v1.knowledge.KnowledgeService"/>
### KnowledgeService


| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| NameEntitySearch | [NameEntitySearchRequest](#iyoudoctor.doctorbot.v1.knowledge.NameEntitySearchRequest) | [NameEntitySearchResponse](#iyoudoctor.doctorbot.v1.knowledge.NameEntitySearchResponse) |  |
| GetSymptomPositionList | [Empty](#google.protobuf.Empty) | [GetSymptomPositionListResponse](#iyoudoctor.doctorbot.v1.knowledge.GetSymptomPositionListResponse) |  |
| SymptomSearch | [SymptomSearchRequest](#iyoudoctor.doctorbot.v1.knowledge.SymptomSearchRequest) | [SymptomSearchResponse](#iyoudoctor.doctorbot.v1.knowledge.SymptomSearchResponse) |  |
| GetDiseaseCategoryList | [Empty](#google.protobuf.Empty) | [GetDiseaseCategoryListResponse](#iyoudoctor.doctorbot.v1.knowledge.GetDiseaseCategoryListResponse) |  |
| DiseaseSearch | [DiseaseSearchRequest](#iyoudoctor.doctorbot.v1.knowledge.DiseaseSearchRequest) | [DiseaseSearchResponse](#iyoudoctor.doctorbot.v1.knowledge.DiseaseSearchResponse) |  |
| GetLabItemCategoryList | [Empty](#google.protobuf.Empty) | [GetLabItemCategoryListResponse](#iyoudoctor.doctorbot.v1.knowledge.GetLabItemCategoryListResponse) |  |
| LabItemSearch | [LabItemSearchRequest](#iyoudoctor.doctorbot.v1.knowledge.LabItemSearchRequest) | [LabItemSearchResponse](#iyoudoctor.doctorbot.v1.knowledge.LabItemSearchResponse) |  |
| GetExamItemCategoryList | [Empty](#google.protobuf.Empty) | [GetExamItemCategoryListResponse](#iyoudoctor.doctorbot.v1.knowledge.GetExamItemCategoryListResponse) |  |
| ExamItemSearch | [ExamItemSearchRequest](#iyoudoctor.doctorbot.v1.knowledge.ExamItemSearchRequest) | [ExamItemSearchResponse](#iyoudoctor.doctorbot.v1.knowledge.ExamItemSearchResponse) |  |
| DrugSearch | [DrugSearchRequest](#iyoudoctor.doctorbot.v1.knowledge.DrugSearchRequest) | [DrugSearchResponse](#iyoudoctor.doctorbot.v1.knowledge.DrugSearchResponse) |  |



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
