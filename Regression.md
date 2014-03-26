### Introduction
Using XGBoost for regression is very similar to using it for binary classification. We suggest that you can refer to the [binary classification demo](https://github.com/tqchen/xgboost/wiki/binary-classification) first. In XGBoost if we use negative log likelihood as the loss function for regression, the training procedure is same as training binary classifier of XGBoost. 

### Tutorial
The path of the regression demo is at [demo/regression](../blob/master/demo/regression). The dataset we used is the [computer hardware dataset from UCI repository](https://archive.ics.uci.edu/ml/datasets/Computer+Hardware). The demo for regression is almost the same as the binary classification demo, except a little difference in general parameter:
```
# General parameter
# loss_type=1 means we use logistic regression, can also use 0: linear regression
loss_type=1 
...
# Tree Booster Parameters
...
# Regression Parameters
...
```

The input format is same as binary classification, except that the label is now the target regression values. When we use loss_type=1 logistic regression, the label needed to be pre-scaled into [0,1].