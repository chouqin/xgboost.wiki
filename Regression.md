### Brief
XGBoost can be used for regression tasks by iteratively generating [boosters](https://github.com/tqchen/xgboost/wiki#boosters) to approach targets. 

### Demo
Here we demonstrate how to use XGBoost to accomplish a regression task. The path of the regression and binary classification demo is at **xgboost/demo/regression**, and the script runexp.sh can be used to run the demo. Here we use [mushroom dataset](https://archive.ics.uci.edu/ml/datasets/Mushroom) from UCI machine learning repository. We use the [tree booster](https://github.com/tqchen/xgboost/wiki/Tree-Booster) and negative log-likehood as objective in our setting. This indicates that we accomplish our task using classic [gradient boosting regression tree](https://statweb.stanford.edu/~jhf/ftp/stobst.pdf)(GBRT), which is a promising method for regression. First we will transform the dataset into classic [Libsvm](http://www.csie.ntu.edu.tw/~cjlin/libsvm/) format and split the data into training set and test set by running:

```
python mapfeat.py
python mknfold.py agaricus.txt 1
```
Then two files, 'agaricus.txt.train' and 'agaricus.txt.test' will be generated as training set and test set for experiments
XGBoost's data format is the same as Libsvm's for running regression for convenience. 

Then we can run the training process:
```
../../xgboost mushroom.conf
```

mushroom.conf is the configuration for experiment, each line containing the [attribute]=[value] configuration:

```
# General Parameters
booster_type = 0 #choose the tree booster
loss_type = 1 #choose negative log-likelihood as loss function for regression

# Tree Booster Parameters
bst:tree_maker=2
bst:eta=1.0 #step size shrinkage
bst:gamma=1.0 #minimum loss reduction required to make a further partition on a leaf
bst:min_child_weight=1  #minimum sum of instance weight(hessian) allowed in a child
bst:max_depth=3 #maximum depth of a tree

# Regression Parameters
num_round=2 #the number of round for boosting
save_period=0 #0 means do not save any model except the final round model
data = "agaricus.txt.train" #The path of training data
eval[test] = "agaricus.txt.test" #The path of validation data, here [test] sets name of the validation set
test:data =  "agaricus.txt.test" #The path of test data      
```

The complete parameter settings and desciptions are [here](https://github.com/tqchen/xgboost/wiki/Parameters#regression-and-binary-classification-parameters). For GBRT, we should set three parts of parameters including [general parameters](https://github.com/tqchen/xgboost/wiki/Parameters#general-parameters), [tree booster parameters](https://github.com/tqchen/xgboost/wiki/Parameters#parameter-for-tree-booster) and [regression parameters](https://github.com/tqchen/xgboost/wiki/Parameters#regression-and-binary-classification-parameters). Except putting the parameters in the configuration file, we can set them by passing them as arguments as blow:

```
../../xgboost mushroom.conf bst:max_depth=6
```
This means that the parameter bst:max_depth will be set as 6 rather than 3 in the conf file.

After training, we can use the output model to get the prediction of the test data
```
../../xgboost mushroom.conf task=pred model_in=0003.model
```

Finally, XGBoost can display the models in text files and we can scan the model in an easy way:
```
../../xgboost mushroom.conf task=dump model_in=0003.model name_dump=dump.raw.txt 
../../xgboost mushroom.conf task=dump model_in=0003.model fmap=featmap.txt name_dump=dump.nice.txt
```
In this demo, the tree boosters obtained will be printed in dump.raw.txt and dump.nice.txt, and the latter one is easier to understand with feature mapping.