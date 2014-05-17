### Introduction
XGBoost supports accomplishing ranking tasks. In ranking scenario, data are often grouped and we need the [group information file](https://github.com/tqchen/xgboost/wiki/Input-Data-Format#group-input-format) to specify ranking tasks. The model used in XGBoost for ranking is the LambdaRank, this function is not completed. Currently, we provide pairwise rank.

### Parameters
For using different ranking objectives, user need to specify the objectives

```
...
objective="rank:pairwise"
...
```
