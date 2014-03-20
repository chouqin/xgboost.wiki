Here we introduce how to use XGBoost to accomplish regression and binary classification tasks. In XGBoost we use negative log likelihood as the binary classification loss function, so the loss of binary classification is the same as logistic regression. If tree booster is used in regression tasks, the XGBoost will run the classic gradient boosting regression tree model. 

### Demo
The path of the regression and binary classification demo is at xgboost/demo/mushroom, and the script runexp.sh can be used to run the demo. Here we use [mushroom dataset](https://archive.ics.uci.edu/ml/datasets/Mushroom) from UCI machine learning repository to demostrate regression task. First we will transform the dataset into classic [Libsvm](http://www.csie.ntu.edu.tw/~cjlin/libsvm/) format and split the data into training set and test set by running:

```
python mapfeat.py
python mknfold.py agaricus.txt 1
```

XGBoost's data format is the same as Libsvm's in running regression and binary classification tasks. 



The complete parameter setting is described [here](https://github.com/tqchen/xgboost/wiki/Parameters#regression-and-binary-classification-parameters)