Here we introduce how to use XGBoost to accomplish regression and binary classification tasks. Here we use negative log likelihood as the binary classification loss function, so the training process of binary classification is the same as logistic regression. 

## Boosters
There are two kinds of boosters in XGBoost for regression, tree booster and linear booster

### General Parameter for Regression and Binary Classification
* base_score  - the initial prediction score of all instances
* loss_type  - the loss type for regression and binary classification tasks. 0 means using identity transformation on linear combination and square loss, 1 means using logsitic transformation and negative log-likehood loss, 2 is the same as 1, but is used for binary classification scenario. 
* eval_metric  - evaluation metrics for validation data. The setting is the same as the setting of loss_type
* use_buffer  - 
* seed  - random seed.
* num_round  - the number of round for boosting.
* save_period  - the period to save the model, setting save_period=10 means that for every 10 rounds XGBoost will save the model 
* task  - The name of the task
* data  - The path of training data
* test:data  - The path of test data
* model_in  - 
* model_out  - 
* model_dir  - 
* fmap  - 
* name_dump  - 
* name_dumppath  - 
* name_pred  - 
* dump_stats  - 
* interact:action  - 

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