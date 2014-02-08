## General Parameters
* num_pbuffer - size of prediction buffer, used to buffer results in training
* booster_type - which booster to use, values { 0:tree, 1: linear model }
* bst:num_feature - feature dimension used in boosting

## Parameters for Boosters
### Boosting Regression Tree
* bst:eta  - step size(shrinkage) used in update
* bst:gamma - minimum loss reduction required to make a split, the larger, the more conservative the algorithm will be
* bst:max_depth - maximum depth of the tree
* bst:min_child_weight - minimum sum of instance weight(hessian) allowed in a child, the smaller, the more conservative the algorithm will be
