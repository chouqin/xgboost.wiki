Tree Booster partitions the data into small clusters and use the cluster index as new features to further minimize the objective functions. The partition strategy recursively partition data instances by growing a binary tree(Similar to [decision tree learning](http://en.wikipedia.org/wiki/Decision_tree_learning) process, except that decision tree learning uses the information gain or gini impurity as objective, and tree booster used specified objective), so it is called tree booster.
  
#### Parameter for Tree Booster
* bst:eta [default=0.3] 
  - step size shrinkage used in update to prevents overfitting. After each boosting step, we can directly get the weights of new features. and bst:eta actually shrinkage the feature weights to make the boosting process more conservative. 
* bst:gamma 
  - minimum loss reduction required to make a further partition on a leaf node of the tree. the larger, the more conservative the algorithm will be. 
* bst:max_depth [default=6] 
  - maximum depth of the tree
* bst:min_child_weight [default=1] 
  - minimum sum of instance weight(hessian) allowed in a child. If the tree partition step bring a leaf node with the sum of instance weight less than bst:min_child_weight, the partition will be given up. The smaller, the more conservative the algorithm will be.
* bst:subsample [default=1] 
  - subsample ratio of the training instance. Setting it to 0.5 means that XGBoost randomly collected half of the data instances to grow trees and this will prevent overfitting.