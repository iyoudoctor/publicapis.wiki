# iyoudoctor.doctorbot.v1.knowledge
## Enum
### EntityType
 The type of knowledge entity

| Name | Number | Description |
| ---- | ------ | ----------- |
| EntityTypeSymptom | 0 |  Symptom |
| EntityTypeDisease | 1 |  Disease |
| EntityTypeLabItem | 2 |  Lab item |
| EntityTypeExamItem | 3 |  Exam item |
| EntityTypeDrug | 4 |  Drug |
### SymptomType
 The type of symptom

| Name | Number | Description |
| ---- | ------ | ----------- |
| SymptomTypeSymptom | 0 |  The symptom |
| SymptomTypeVitalSign | 1 |  The vital sign |
### LabItemValueType
 The definition of lab item value type

| Name | Number | Description |
| ---- | ------ | ----------- |
| Numeric | 0 |  The value should be a numeric value |
| Qualitative | 1 |  The value should be a qualitative value |
## Message
### Symptom
 The symptom definition

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  The unique name |
| friendlyName | string |  The user friendly name, for those who don't have too much medical domain knowledge, may be empty |
| position | string |  The position name of this symptom |
| type | SymptomType |  The type of symptom |
### Disease
 The disease definition

| Field | Type | Description |
| ----- | ---- | ----------- |
| icd10 | string |  The unique icd10 code |
| name | string |  The unique name |
| friendlyName | string |  The user friendly name, for those who don't have too much medical domain knowledge, may be empty |
| category | string |  The category |
### LabItem
 The lab item definition

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  The name |
| specimen | string |  The specimen |
| category | string |  The category |
| valueType | LabItemValueType |  The value type |
| units | LabItemUnits |  The unit if value type is numeric, may be null |
| choices | [ string ] |  The choices if value type is qualitative and has a limited values, may be null |
| numericNormalRange | LabItemNumericValueNormalRange |  The numeric value normal range |
| qualitativeNormalRange | LabItemQualitativeValueNormalRange |  The qualitative value normal range |
### LabItemUnits
 The definition of lab item unit

| Field | Type | Description |
| ----- | ---- | ----------- |
| units | [ LabItemUnit ] |  All known units |
| defaultUnit | string |  The default unit |
### LabItemUnit
 The definition of single lab item unit

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  The unit name |
### LabItemNumericValueNormalRange
 The definition of the normal range of numeric value

| Field | Type | Description |
| ----- | ---- | ----------- |
| unit | string |  The unit of values |
| lower | [ float ] |  The lower value (include), this value will empty or has a single value |
| higher | [ float ] |  The higher value (include), this value will empty or has a single value |
### LabItemQualitativeValueNormalRange
 The definition of the normal range of qualitative value

| Field | Type | Description |
| ----- | ---- | ----------- |
| normalValues | [ string ] |  The normal values |
### ExamItem
 The exam definition

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  The name |
| category | string |  The category |
| observations | [ ExamItemObservation ] |  The observations |
### ExamItemObservation
 The exam item observation

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  The name |
| states | [ string ] |   The state list |
### Drug
 The drug definition

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  The unique name (the common name) |
| instructions | [ DrugInstruction ] |  The instructions |
### DrugInstruction
 The drug instruction definition

| Field | Type | Description |
| ----- | ---- | ----------- |
| chapters | [ DrugInstructionChapter ] |  Chapters |
### DrugInstructionChapter
 The drug instruction chapter definition

| Field | Type | Description |
| ----- | ---- | ----------- |
| title | string |  The title |
| text | string |  The text |
### NameEntitySearchRequest
 The request of name entity search

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  The (partial) name to search |
| types | [ EntityType ] |  The search types |
| options | NameEntitySearchOptions |  The search options |
| start | int32 |  The return result start from, 0 by default |
| size | int32 |  The return result size, 10 by default |
### NameEntitySearchOptions
 The options of name entity search

| Field | Type | Description |
| ----- | ---- | ----------- |
| symptom | NameEntitySearchSymptomOptions |  The symptom options |
### NameEntitySearchSymptomOptions
 The symptom options of name entity search

| Field | Type | Description |
| ----- | ---- | ----------- |
| types | [ SymptomType ] |  The types |
### NameEntitySearchResponse
 The response of name entity search

| Field | Type | Description |
| ----- | ---- | ----------- |
| items | [ NameEntitySearchItem ] |  The search result items |
| start | int32 |  The search result start from |
| size | int32 |  The search result items size |
| requestedSize | int32 |  the requested search result item size |
| totalSize | int32 |  The total result size |
### NameEntitySearchItem
 The name entity search result item

| Field | Type | Description |
| ----- | ---- | ----------- |
| name | string |  The unique name of this search item (for the specific entity scope) |
| type | EntityType |  The type of this search item |
| symptom | Symptom |  The symptom |
| disease | Disease |  The disease |
| labItem | LabItem |  The lab item |
| examItem | ExamItem |  The exam item |
| drug | Drug |  The drug |
### GetSymptomPositionListResponse
 The response of symptom position list

| Field | Type | Description |
| ----- | ---- | ----------- |
| names | [ string ] |  The positions |
### SymptomSearchRequest
 The request of symptom search

| Field | Type | Description |
| ----- | ---- | ----------- |
| names | [ string ] |  The names (Use logic or for names) |
| positions | [ string ] |  The positions (Use logic or for positions) |
| types | [ SymptomType ] |  The types (Use logic or for types) |
| start | int32 |  The returned result item start from, 0 by default |
| size | int32 |  The returned result item size, 10 by default |
### SymptomSearchResponse
 The response of symptom search

| Field | Type | Description |
| ----- | ---- | ----------- |
| symptoms | [ Symptom ] |  The symptoms |
| start | int32 |  The search result start from |
| size | int32 |  The search result items size |
| requestedSize | int32 |  the requested search result item size |
| totalSize | int32 |  The total result size |
### GetDiseaseCategoryListResponse
 The response of disease category list

| Field | Type | Description |
| ----- | ---- | ----------- |
| names | [ string ] |  The categories |
### DiseaseSearchRequest
 The request of disease search

| Field | Type | Description |
| ----- | ---- | ----------- |
| names | [ string ] |  The names (Use logic or for names) |
| categories | [ string ] |  The categories (Use logic or for categories) |
| start | int32 |  The returned result item start from, 0 by default |
| size | int32 |  The returned result item size, 10 by default |
### DiseaseSearchResponse
 The response of disease search

| Field | Type | Description |
| ----- | ---- | ----------- |
| diseases | [ Disease ] |  The diseases |
| start | int32 |  The search result start from |
| size | int32 |  The search result items size |
| requestedSize | int32 |  the requested search result item size |
| totalSize | int32 |  The total result size |
### GetLabItemCategoryListResponse
 The response of lab item category list

| Field | Type | Description |
| ----- | ---- | ----------- |
| names | [ string ] |  The categories |
### LabItemSearchRequest
 The request of lab item search

| Field | Type | Description |
| ----- | ---- | ----------- |
| names | [ string ] |  The names (Use logic or for names) |
| categories | [ string ] |  The categories (Use logic or for categories) |
| start | int32 |  The returned result item start from, 0 by default |
| size | int32 |  The returned result item size, 10 by default |
### LabItemSearchResponse
 The response of lab item search

| Field | Type | Description |
| ----- | ---- | ----------- |
| labItems | [ LabItem ] |  The lab items |
| start | int32 |  The search result start from |
| size | int32 |  The search result items size |
| requestedSize | int32 |  the requested search result item size |
| totalSize | int32 |  The total result size |
### GetExamItemCategoryListResponse
 The response of exam item category list

| Field | Type | Description |
| ----- | ---- | ----------- |
| names | [ string ] |  The categories |
### ExamItemSearchRequest
 The request of exam item search

| Field | Type | Description |
| ----- | ---- | ----------- |
| names | [ string ] |  The names (Use logic or for names) |
| categories | [ string ] |  The categories (Use logic or for categories) |
| start | int32 |  The returned result item start from, 0 by default |
| size | int32 |  The returned result item size, 10 by default |
### ExamItemSearchResponse
 The response of exam item search

| Field | Type | Description |
| ----- | ---- | ----------- |
| examItems | [ ExamItem ] |  The exam item entity |
| start | int32 |  The search result start from |
| size | int32 |  The search result items size |
| requestedSize | int32 |  the requested search result item size |
| totalSize | int32 |  The total result size |
### DrugSearchRequest
 The request of drug search

| Field | Type | Description |
| ----- | ---- | ----------- |
| names | [ string ] |  The names (Use logic or for names) |
| start | int32 |  The returned result item start from, 0 by default |
| size | int32 |  The returned result item size, 10 by default |
### DrugSearchResponse
 The response of drug search

| Field | Type | Description |
| ----- | ---- | ----------- |
| drugs | [ Drug ] |  The drugs |
| start | int32 |  The search result start from |
| size | int32 |  The search result items size |
| requestedSize | int32 |  the requested search result item size |
| totalSize | int32 |  The total result size |
## Service
### KnowledgeService
 The knowledge service

| Method Name | Request Type | Response Type | Description |
| ----------- | ------------ | ------------- | ------------|
| NameEntitySearch | NameEntitySearchRequest | NameEntitySearchResponse |  Do entity search by name |
| GetSymptomPositionList | Empty | GetSymptomPositionListResponse |  Get all symptom positions |
| SymptomSearch | SymptomSearchRequest | SymptomSearchResponse |  Do symptom search |
| GetDiseaseCategoryList | Empty | GetDiseaseCategoryListResponse |  Get all disease categories |
| DiseaseSearch | DiseaseSearchRequest | DiseaseSearchResponse |  Do disease search |
| GetLabItemCategoryList | Empty | GetLabItemCategoryListResponse |  Get all lab item categories |
| LabItemSearch | LabItemSearchRequest | LabItemSearchResponse |  Do lab item search |
| GetExamItemCategoryList | Empty | GetExamItemCategoryListResponse |  Get all exam item categories |
| ExamItemSearch | ExamItemSearchRequest | ExamItemSearchResponse |  Do exam item search |
| DrugSearch | DrugSearchRequest | DrugSearchResponse |  Do drug search |
