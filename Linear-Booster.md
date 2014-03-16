Linear Booster tries to repeatedly select an original feature and further minimize the specified loss. This booster actually does not bring any new features of the data and can be regarded as a boosting-style training method for linear models.  
#### Parameter for Linear Booster
* bst:lambda  - L2 regularization term on weights, default 0
* bst:alpha   - L1 regularization term on weights, default 0
* bst:lambda_bias - L2 regularization term on bias, default 0(no L1 reg on bias because it is not important)