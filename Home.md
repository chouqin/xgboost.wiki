## General Parameters
* num_pbuffer - size of prediction buffer, used to buffer training results, normally set to number of training instances
* booster_type - which booster to use, values { 0:tree, 1: linear model }
* bst:num_feature - feature dimension used in boosting, set to maximum dimension of the feature

## Parameters for Boosters
### Boosting Regression Tree
* bst:eta  - step size(shrinkage) used in update, default value 0.3
* bst:gamma - minimum loss reduction required to make a split, the larger, the more conservative the algorithm will be
* bst:max_depth - maximum depth of the tree, default value 6
* bst:min_child_weight - minimum sum of instance weight(hessian) allowed in a child, the smaller, the more conservative the algorithm will be. default value 1
