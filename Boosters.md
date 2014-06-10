####Tree Booster
Tree Booster partitions the data into small clusters and use the cluster index as new features to further minimize the objective functions. The partition strategy recursively partition data instances by growing a binary tree(Similar to [decision tree learning](http://en.wikipedia.org/wiki/Decision_tree_learning) process, except that decision tree learning uses information gain minimization or gini impurity minimization as objective, and tree booster used specified objective), so it is called tree booster. The parameter setting of tree booster is described [here](https://github.com/tqchen/xgboost/wiki/Parameters#parameter-for-tree-booster)

####Linear Booster
Linear Booster tries to repeatedly select an original feature and further minimize the specified loss. This booster actually does not bring any new features of the data and can be regarded as a boosting-style training method for linear models. The parameter setting of linear booster is described [here](https://github.com/tqchen/xgboost/wiki/Parameters#parameter-for-linear-booster)

  