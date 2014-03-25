### Brief
Using XGBoost for regression is very similar to using it for binary classification. We suggest that you can see the [binary classification demo](https://github.com/tqchen/xgboost/wiki/binary_classification#Demo) first. In XGBoost if we use negative log likelihood as the loss function for regression, the training procedure is same as training binary classifier of XGBoost. 

### demo
The path of the regression demo is at [demo/regression](../blob/master/demo/regression). The dataset we used is the [computer hardware dataset from UCI repository](https://archive.ics.uci.edu/ml/datasets/Computer+Hardware). The demo for regression is almost the same as the binary classification demo, except a little difference in general parameter:
```
#general parameter
loss_type=1 #loss_type=1 means we use negative log-likelihood for regression
...
# Tree Booster Parameters
...
# Regression Parameters
...
```