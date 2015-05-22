# xgboost源码阅读

## 基础数据结构

### BoosterInfo
* root_index: 用于获取root，每一个样本的root
* fold_index: 在cvgradstats里面被用到，用于k_fold cross validation。

### SparseBatch

sparse矩阵


## Gradient Boost Tree

### TreeModel

* leaf_vector: 和CVGradstats一样大小，保存weight。
* getDepth: 获取节点的深度，有可能跳过右儿子（为什么？）
* maxDepth: 获取最大的深度，获取所有树的最大深度
* num_roots，一棵树怎么可能会有多个root。

### RTreeNodeStat

* loss_chg: loss变化（根据当前的split？）
* sum_hess:
* base_weight: 当前节点的weight?不太明白是什么，其实也就是计算出来的值。也就是预测值。
* leaf_child_cnt: 叶子节点的个数

### Params

基本的配置， 加上一些函数：

* min_child_weight: 和hess有什么关系？
* 根据sum_grad和sum_weight计算weight, loss_gain。
* need_forward_search: 跟default direction有关， need_backward_search。
* sketch_size: 不太清楚


### GradStats

包含sum_grad, sum_hessian的对。

 CVGradStats继承GradStats，用GradStats的数组，保存了train和validate的stats。

setLeafVec: 根据train计算出的weight，更新为vec数组。

### SplitEntry

记录一个split的信息：

* NeedReplace，判断两个split哪个更好，更偏向于选择split_index更低的。


### Updater

根据数据和grad_pair，对tree进行更新。目前的Updater:

#### TreePruner

* 包含param, syncher
* update的时候根据树的大小缩放learning rate（为什么？）
* 递归地prune tree，把叶子节点的父亲节点的值设为对应nodeStats值* learning rate。
* 

#### TreeSyncher



#### Refresher

* 根据算出来的gpair，更新每一个节点的weight, loss_gain等信息。统计信息的步骤是分布式的。


#### ColMaker

主要完成功能的是builder。调用builder.update，每次更新一棵树。

* feat_index: shuffle index for feature
* position: instance处于树的什么位置。
* stemp, snode保存stats。
* qexpand: 保存需要分隔的节点队列。
* InitData: 申请内存，初始化position。
* InitNewNode: 更新需要被划分节点的数据，weight, loss等。


ThreadEntry: 一个thread保存的数据

* stats, stats_extra
* last_value, first_value
* best: best split

NodeEntry，树的每一个节点保存一份数据。


### GBTree

* tree_info
* pred_buffer, pred_counter
* model parameter: num_pbuffer, num_output_group,  pred_buffer_size
* num_group * num_buffer * (size_leaf_vector + 1)
* 
* GBTree.DoBoost只处理一次迭代

### BoostLearner

* seed, seed_per_iteration
* pred_buffer_size, prob_buffer_row
* evaluator_: evaluator set
* obj_: objective function
* preds
* gpair
* cache_:保存一系列的cache entry，有什么用？
* base_score

#### CacheEntry

* mat
* buffer_offset
* num_row

