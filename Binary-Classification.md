### Brief
Using XGBoost for binary classification is very similar for regression. We suggest that you can see the [regression demo](https://github.com/tqchen/xgboost/wiki/Regression#Demo) first. In XGBoost we use negative log likelihood as the binary classification loss function, so the loss of binary classification is the same as the one in logistic regression. 

### demo
The path of the binary classification demo is at **xgboost/demo/binary_classification**. The demo for binary classification is almost the same as the regression demo, except a little difference in general parameter:
```
#general parameter
loss_type=2 #loss_type=2 means we use negative log-likelihood for binary classification
...
# Tree Booster Parameters
...
# Binary Classification Parameters
...
```