# xgboostæºç é˜…è¯»

## åŸºç¡€æ•°æ®ç»“æž„

### BoosterInfo
* root_index: ç”¨äºŽèŽ·å–rootï¼Œæ¯ä¸€ä¸ªæ ·æœ¬çš„root
* fold_index: åœ¨cvgradstatsé‡Œé¢è¢«ç”¨åˆ°ï¼Œç”¨äºŽk_fold cross validationã€‚

### SparseBatch

sparseçŸ©é˜µ


## Gradient Boost Tree

### TreeModel

* leaf_vector: å’ŒCVGradstatsä¸€æ ·å¤§å°ï¼Œä¿å­˜weightã€‚
* getDepth: èŽ·å–èŠ‚ç‚¹çš„æ·±åº¦ï¼Œæœ‰å¯èƒ½è·³è¿‡å³å„¿å­ï¼ˆä¸ºä»€ä¹ˆï¼Ÿï¼‰
* maxDepth: èŽ·å–æœ€å¤§çš„æ·±åº¦ï¼ŒèŽ·å–æ‰€æœ‰æ ‘çš„æœ€å¤§æ·±åº¦
* num_rootsï¼Œä¸€æ£µæ ‘æ€Žä¹ˆå¯èƒ½ä¼šæœ‰å¤šä¸ªrootã€‚

### RTreeNodeStat

* loss_chg: losså˜åŒ–ï¼ˆæ ¹æ®å½“å‰çš„splitï¼Ÿï¼‰
* sum_hess:
* base_weight: å½“å‰èŠ‚ç‚¹çš„weight?ä¸å¤ªæ˜Žç™½æ˜¯ä»€ä¹ˆï¼Œå…¶å®žä¹Ÿå°±æ˜¯è®¡ç®—å‡ºæ¥çš„å€¼ã€‚ä¹Ÿå°±æ˜¯é¢„æµ‹å€¼ã€‚
* leaf_child_cnt: å¶å­èŠ‚ç‚¹çš„ä¸ªæ•°

### Params

åŸºæœ¬çš„é…ç½®ï¼Œ åŠ ä¸Šä¸€äº›å‡½æ•°ï¼š

* min_child_weight: å’Œhessæœ‰ä»€ä¹ˆå…³ç³»ï¼Ÿ
* æ ¹æ®sum_gradå’Œsum_weightè®¡ç®—weight, loss_gainã€‚
* need_forward_search: è·Ÿdefault directionæœ‰å…³ï¼Œ need_backward_searchã€‚
* sketch_size: ä¸å¤ªæ¸…æ¥š


### GradStats

åŒ…å«sum_grad, sum_hessiançš„å¯¹ã€‚

 CVGradStatsç»§æ‰¿GradStatsï¼Œç”¨GradStatsçš„æ•°ç»„ï¼Œä¿å­˜äº†trainå’Œvalidateçš„statsã€‚

setLeafVec: æ ¹æ®trainè®¡ç®—å‡ºçš„weightï¼Œæ›´æ–°ä¸ºvecæ•°ç»„ã€‚

### SplitEntry

è®°å½•ä¸€ä¸ªsplitçš„ä¿¡æ¯ï¼š

* NeedReplaceï¼Œåˆ¤æ–­ä¸¤ä¸ªsplitå“ªä¸ªæ›´å¥½ï¼Œæ›´åå‘äºŽé€‰æ‹©split_indexæ›´ä½Žçš„ã€‚


### Updater

æ ¹æ®æ•°æ®å’Œgrad_pairï¼Œå¯¹treeè¿›è¡Œæ›´æ–°ã€‚ç›®å‰çš„Updater:

#### TreePruner

* åŒ…å«param, syncher
* updateçš„æ—¶å€™æ ¹æ®æ ‘çš„å¤§å°ç¼©æ”¾learning rateï¼ˆä¸ºä»€ä¹ˆï¼Ÿï¼‰
* é€’å½’åœ°prune treeï¼ŒæŠŠå¶å­èŠ‚ç‚¹çš„çˆ¶äº²èŠ‚ç‚¹çš„å€¼è®¾ä¸ºå¯¹åº”nodeStatså€¼* learning rateã€‚
* 

#### TreeSyncher



#### Refresher

* æ ¹æ®ç®—å‡ºæ¥çš„gpairï¼Œæ›´æ–°æ¯ä¸€ä¸ªèŠ‚ç‚¹çš„weight, loss_gainç­‰ä¿¡æ¯ã€‚ç»Ÿè®¡ä¿¡æ¯çš„æ­¥éª¤æ˜¯åˆ†å¸ƒå¼çš„ã€‚


#### ColMaker

ä¸»è¦å®ŒæˆåŠŸèƒ½çš„æ˜¯builderã€‚è°ƒç”¨builder.updateï¼Œæ¯æ¬¡æ›´æ–°ä¸€æ£µæ ‘ã€‚

* feat_index: shuffle index for feature
* position: instanceå¤„äºŽæ ‘çš„ä»€ä¹ˆä½ç½®ã€‚
* stemp, snodeä¿å­˜statsã€‚
* qexpand: ä¿å­˜éœ€è¦åˆ†éš”çš„èŠ‚ç‚¹é˜Ÿåˆ—ã€‚
* InitData: ç”³è¯·å†…å­˜ï¼Œåˆå§‹åŒ–positionã€‚
* InitNewNode: æ›´æ–°éœ€è¦è¢«åˆ’åˆ†èŠ‚ç‚¹çš„æ•°æ®ï¼Œweight, lossç­‰ã€‚


ThreadEntry: ä¸€ä¸ªthreadä¿å­˜çš„æ•°æ®

* stats, stats_extra
* last_value, first_value
* best: best split

NodeEntryï¼Œæ ‘çš„æ¯ä¸€ä¸ªèŠ‚ç‚¹ä¿å­˜ä¸€ä»½æ•°æ®ã€‚


### GBTree

* tree_info
* pred_buffer, pred_counter
* model parameter: num_pbuffer, num_output_group,  pred_buffer_size
* num_group * num_buffer * (size_leaf_vector + 1)
* 
* GBTree.DoBooståªå¤„ç†ä¸€æ¬¡è¿­ä»£

### BoostLearner

* seed, seed_per_iteration
* pred_buffer_size, prob_buffer_row
* evaluator_: evaluator set
* obj_: objective function
* preds
* gpair
* cache_:ä¿å­˜ä¸€ç³»åˆ—çš„cache entryï¼Œæœ‰ä»€ä¹ˆç”¨ï¼Ÿ
* base_score

#### CacheEntry

* mat
* buffer_offset
* num_row
