### Introduction
XGBoost supports accomplishing ranking tasks. In ranking scenario, data are often grouped and we need the [group information file](https://github.com/tqchen/xgboost/wiki/Input-Data-Format#group-input-format) to specify ranking tasks. The model used in XGBoost for ranking is the LambdaRank, this function is not yet completed. Currently, we provide pairwise rank. 

Please refer to [rank demo](https://github.com/tqchen/xgboost/tree/master/demo/rank) for example

### Parameters
The configuration setting is similar to the regression and binary classification setting,except user need to specify the objectives:

```
...
objective="rank:pairwise"
...
```
For more usage details please refer to the [binary classification demo](https://github.com/tqchen/xgboost/wiki/Binary-Classification), 