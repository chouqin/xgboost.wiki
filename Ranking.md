### Introduction
XGBoost supports accomplishing ranking tasks. In ranking scenario, data are often grouped and we need the [group information file](https://github.com/tqchen/xgboost/wiki/Input-Data-Format#group-input-format) to specify ranking tasks. The model used in XGBoost for ranking is the LambdaRank.

### Lambda Rank
[LambdaRank](http://research.microsoft.com/pubs/68133/lambdarank.pdf) is a popular learning to rank model. It can be used to optimize different evaluation criterion such as [NDCG](http://en.wikipedia.org/wiki/NDCG) or [MAP](http://en.wikipedia.org/wiki/Mean_average_precision). 
For using different objectives in LambdaRank, we need to specify the ranking objective in the configuration:
```
...
objective="lambdarank:ndcg"
...
```
The configuration above means that we use LambdaRank to optimize the NDCG criterion in ranking task. More description about the objectives are [here](https://github.com/tqchen/xgboost/wiki/Parameters#task-parameters).