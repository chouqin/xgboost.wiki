### Brief
Here we introduce how to use XGBoost to accomplish regression and binary classification tasks. In XGBoost we use negative log likelihood as the binary classification loss function, so the loss of binary classification is the same as logistic regression. If tree booster is used in regression tasks, the XGBoost will run the classic gradient boosting regression tree model. 

### Demo
Here we demonstrate how to use XGBoost to accomplish a regression task. The path of the regression and binary classification demo is at **xgboost/demo/mushroom**, and the script runexp.sh can be used to run the demo. Here we use [mushroom dataset](https://archive.ics.uci.edu/ml/datasets/Mushroom) from UCI machine learning repository. We use the [tree booster](https://github.com/tqchen/xgboost/wiki/Tree-Booster) and negative log-likehood as objective in our setting. This indicates that we accomplish our task using classic [gradient boosting regression tree](https://statweb.stanford.edu/~jhf/ftp/stobst.pdf)(GBRT), which is a promising method for regression and classification. First we will transform the dataset into classic [Libsvm](http://www.csie.ntu.edu.tw/~cjlin/libsvm/) format and split the data into training set and test set by running:

```
python mapfeat.py
python mknfold.py agaricus.txt 1
```
Then two files, 'agaricus.txt.train' and 'agaricus.txt.test' will be generated for experiments
XGBoost's data format is the same as Libsvm's for running regression and binary classification tasks for convenience. 

Then we can run the training process:
```
../../xgboost mushroom.conf
```

mushroom.conf is the configuration for experiment, each line containing the [attribute]=[value] configuration:

```
# General Parameters
booster_type = 0
loss_type = 2

# Tree Booster Parameters
bst:tree_maker=2
bst:eta=1.0
bst:gamma=1.0
bst:min_child_weight=1   
bst:max_depth=3 

# Regression Parameters
num_round=2
save_period=0
data = "agaricus.txt.train"
eval[test] = "agaricus.txt.test"
test:data =  "agaricus.txt.test"      
```

The complete parameter setting is described [here](https://github.com/tqchen/xgboost/wiki/Parameters#regression-and-binary-classification-parameters). For GBRT, we should set three parts of parameters including [general parameters](https://github.com/tqchen/xgboost/wiki/Parameters#general-parameters), [tree booster parameters](https://github.com/tqchen/xgboost/wiki/Parameters#parameter-for-tree-booster) and [regression parameters](https://github.com/tqchen/xgboost/wiki/Parameters#regression-and-binary-classification-parameters). Except putting the parameters in the configuration file, we can set them by passing them as arguments as blow:

```
../../xgboost mushroom.conf bst:max_depth=6
```
This means that the parameter bst:max_depth will be set as 6 rather than 3 in the conf file.

After training, we can use the output model to get the prediction of the test data
```
../../xgboost mushroom.conf task=dump model_in=0003.model name_dump=dump.raw.txt 
../../xgboost mushroom.conf task=dump model_in=0003.model fmap=featmap.txt name_dump=dump.nice.txt
```