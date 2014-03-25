### Brief
XGBoost can be used for binary classification tasks by iteratively generating [boosters](https://github.com/tqchen/xgboost/wiki#boosters) to approach targets. 

### Demo
Here we demonstrate how to use XGBoost to accomplish a binary classification task. The path of the binary classification demo is at [demo/binary_classification](../blob/master/demo/binary_classification), and the script runexp.sh can be used to run the demo. Here we use [mushroom dataset](https://archive.ics.uci.edu/ml/datasets/Mushroom) from UCI machine learning repository. 


First we will transform the dataset into classic [Libsvm](http://www.csie.ntu.edu.tw/~cjlin/libsvm/) format and split the data into training set and test set by running:

```
python mapfeat.py
python mknfold.py agaricus.txt 1
```
Then two files, 'agaricus.txt.train' and 'agaricus.txt.test' will be generated as training set and test set.
XGBoost's data format is the same as Libsvm's for running binary classification for convenience, and an example of data is below:
```
1 101:1.2 102:0.03
0 1:2.1 10001:300 10002:400 
...
```
Each line represent a single instance, and in the first line '1' is the instance label,'101' and '102' are feature indices, '1.2' and '0.03' are feature values. In the binary classification case, '1' is used to indicate positive samples, and '0' is used to indicate negative samples. We also support probability values in [0,1] as label, to indicate the probability of the instance being potitive.
Then we can run the training process:
```
../../xgboost mushroom.conf
```

mushroom.conf is the configuration for both training and testing. Each line containing the [attribute]=[value] configuration:

```conf
# General Parameters, see comment for each definition
# choose the tree booster, 0: tree, 1: linear
booster_type = 0 
# choose logistic regression loss function for binary classification
loss_type = 2 

# Tree Booster Parameters
# step size shrinkage
bst:eta = 1.0 
# minimum loss reduction required to make a further partition on a leaf
bst:gamma = 1.0 
# minimum sum of instance weight(hessian) allowed in a child
bst:min_child_weight = 1 
# maximum depth of a tree
bst:max_depth = 3 

# Binary Classification Parameters
# the number of round for boosting
num_round = 2
# 0 means do not save any model except the final round model
save_period = 0 
# The path of training data
data = "agaricus.txt.train" 
# The path of validation data, used to monitor training process, here [test] sets name of the validation set
eval[test] = "agaricus.txt.test" 
# The path of test data 
test:data = "agaricus.txt.test"      
```
We use the [tree booster](https://github.com/tqchen/xgboost/wiki/Tree-Booster) and negative log-likehood as objective in our setting. This indicates that we accomplish our task using classic [gradient boosting regression tree](https://statweb.stanford.edu/~jhf/ftp/stobst.pdf)(GBRT), which is a promising method for binary classification.

The complete parameter settings and detailed desciptions are [here](https://github.com/tqchen/xgboost/wiki/Parameters#regression-and-binary-classification-parameters). For GBRT, we should set three parts of parameters including [general parameters](https://github.com/tqchen/xgboost/wiki/Parameters#general-parameters), [tree booster parameters](https://github.com/tqchen/xgboost/wiki/Parameters#parameter-for-tree-booster) and [binary classification parameters](https://github.com/tqchen/xgboost/wiki/Parameters#regression-and-binary-classification-parameters). Except putting the parameters in the configuration file, we can set them by passing them as arguments as blow:

```
../../xgboost mushroom.conf bst:max_depth=6
```
This means that the parameter bst:max_depth will be set as 6 rather than 3 in the conf file.

In this example, we use tree booster for gradient boosting. If you would like to use linear booster for regression, you can keep all the parameters except booster_type and the tree booster parameters as below:
```
# General Parameters
booster_type = 1 #choose the linear booster
...

# Change Tree Booster Parameters into Linear Booster Parameters
bst:lambda = 0.01 #L2 regularization term on weights, default 0
bst:alpha = 0.01 #L1 regularization term on weights, default 0
bst:lambda_bias = 0.01 #L2 regularization term on bias, default 0

# Regression Parameters
...
```

After training, we can use the output model to get the prediction of the test data:
```
../../xgboost mushroom.conf task=pred model_in=0003.model
```
For binary classification, the output predictions are confidence scores. This can be easily changed to binary classification result by thresholding.

Finally, XGBoost can display the models in text files and we can scan the model in an easy way:
```
../../xgboost mushroom.conf task=dump model_in=0003.model name_dump=dump.raw.txt 
../../xgboost mushroom.conf task=dump model_in=0003.model fmap=featmap.txt name_dump=dump.nice.txt
```
In this demo, the tree boosters obtained will be printed in dump.raw.txt and dump.nice.txt, and the latter one is easier to understand because of feature mapping.