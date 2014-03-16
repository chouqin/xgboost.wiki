## Introduction
XGBoost(short for eXtreme Gradient Boosting) is an efficient general purpose gradient boosting (tree) library. Via easy configuration, we can use different boosting models and objective functions to fit the real world data. 

## General Parameters
First we introduce some general parameters. General parameters must be set no matter which boosting model or objective function is chosen for experiments.
* num_pbuffer - size of prediction buffer, normally set to number of training instances. The buffers are used to save the prediction results of last boosting step. 
* booster_type - which booster to use. 0 means using tree boosters, 1 means using linear boosters. If booster_type is set to 0 and regression type objective is used meanwhile, xgboost is running the classic GBRT(Gradient Boosting Regression Tree). 
* silent - 1 means printing running messages, 0 means silent mode.
* bst:num_feature - feature dimension used in boosting, set to maximum dimension of the feature

## Boosters
### Tree Booster
Tree Booster partitions the data into small clusters and use the cluster index as new features to further minimize the objective functions. The partition strategy recursively partition data instances by growing a binary tree(Similar to [decision tree learning](http://en.wikipedia.org/wiki/Decision_tree_learning) process, except that decision tree learning uses the information gain or gini impurity as objective, and tree booster used specified objective), so it is called tree booster.
  
#### Parameter for Tree Booster
* bst:eta  - step size shrinkage used in update to prevents overfitting, default value 0.3. After each boosting step, we can directly get the weights of new features. and bst:eta actually shrinkage the feature weights to make the boosting process more conservative. 
* bst:gamma - minimum loss reduction required to make a further partition on a leaf node of the tree. the larger, the more conservative the algorithm will be. 
* bst:max_depth - maximum depth of the tree, default value 6
* bst:min_child_weight - minimum sum of instance weight(hessian) allowed in a child. If the tree partition step bring a leaf node with the sum of instance weight less than bst:min_child_weight, the partition will be given up. The smaller, the more conservative the algorithm will be. Default value is 1.
* bst:subsample - subsample ratio of the training instance, default 1. Setting it to 0.5 means that XGBoost randomly collected half of the data instances to grow trees and this will prevent overfitting.

### Linear Booster
Linear Booster tries to repeatedly select an original feature and further minimize the specified loss. This booster actually does not bring any new features of the data and can be regarded as a boosting-style training method for linear models.  
#### Parameter for Linear Booster
* bst:lambda  - L2 regularization term on weights, default 0
* bst:alpha   - L1 regularization term on weights, default 0
* bst:lambda_bias - L2 regularization term on bias, default 0(no L1 reg on bias because it is not important)

## Project Layout
The project have three layers, the listed files are commented headers that are useful to use code these layers.
* Booster core interface: booster/xgboost.h, booster/xgboost_data.h. 
   * Provides a interface to a single gradient boosters, all implements hides behind this interface
   * Use this interface to add new implementation boosters, or use create booster to do specific tasks
* Booster ensemble base class: booster/xgboost_gbmbase.h
   * Provides a base class that provides useful code for booster ensemble, provides the buffering scheme.
   * Use this class to create customized learner with self-defined loss function. Take class GBMBaseModel, use Predict to get predictions and calculate gradient and second order gradient, put the statistics back to DoBoost to update the model.
* Booster task wrappers(TODO): regression, rank
   * Provides direct wrapper to do specific learning tasks