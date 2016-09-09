This is the wiki page of iyoudoctor public apis. This wiki is also available in [中文（CN）](https://github.com/iyoudoctor/publicapis/wiki/%E4%B8%BB%E9%A1%B5)

# Introduction

Public APIs defines the data contracts and service interfaces of all iyoudoctor public services, including:

* Data contract definitions
* Service interface definitions
* Documentation generation tool
* Client stub codes generation tool

# API Call

All apis are based on google protobuf3 / grpc framewok. All services support both grpc http 2.0 approach and json http1.0/1.1 approach.

Document list:

* [Knowledge base API](https://github.com/iyoudoctor/publicapis/wiki/iyoudoctor.doctorbot.v1.knowledge.en) - Provide diseases, drugs and other knowledge entities CRUD APIs
* [Diagnose and predict API](https://github.com/iyoudoctor/publicapis/wiki/iyoudoctor.doctorbot.v1.analyze.en) - Predict the disease according to the provided user basic info, lab test results etc..


# Encryption and authorization
