## Introduction
XGBoost(short for eXtreme Gradient Boosting) is an efficient general purpose gradient boosting (tree) library. Via easy configuration, we can use different boosting models and objective functions to fit the real world data. 

## General Parameters
First we introduce some general parameters. General parameters must be set no matter which boosting model or objective function is chosen for experiments.
* num_pbuffer - size of prediction buffer, normally set to number of training instances. The buffers are used to save the prediction results of last boosting step. 
* booster_type - which booster to use. 0 means using tree boosters, 1 means using linear boosters. The details about different boosters are described [here](https://github.com/tqchen/xgboost/wiki/Boosters). 
* silent - 1 means printing running messages, 0 means silent mode.
* bst:num_feature - feature dimension used in boosting, set to maximum dimension of the feature

## Boosters
* [Tree Booster](https://github.com/tqchen/xgboost/wiki/Tree-Booster)
* [Linear Booster](https://github.com/tqchen/xgboost/wiki/Linear-Booster)

## Models
* [Regression and Binary Classification](https://github.com/tqchen/xgboost/wiki/Regression-and-Binary-Classification)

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