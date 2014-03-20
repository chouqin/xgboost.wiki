## General Parameters
First we introduce some general parameters. General parameters must be set no matter which boosting model or objective function is chosen for experiments.
* num_pbuffer - size of prediction buffer, normally set to number of training instances. The buffers are used to save the prediction results of last boosting step. 
* booster_type - which booster to use. 0 means using tree boosters, 1 means using linear boosters. The details about different boosters are described [here](https://github.com/tqchen/xgboost/wiki#boosters). 
* silent - 1 means printing running messages, 0 means silent mode.
* bst:num_feature - feature dimension used in boosting, set to maximum dimension of the feature
