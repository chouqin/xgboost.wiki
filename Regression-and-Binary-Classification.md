Here we introduce how to use XGBoost to accomplish regression and binary classification tasks. Here we use negative log likelihood as the binary classification loss function, so the loss of binary classification is the same as logistic regression. If tree booster is used in regression tasks, the XGBoost will run the classic gradient boosting regression tree model.

### Parameter for Regression and Binary Classification
* num_round 
 - the number of round for boosting.
* base_score [ default=0.5 ]
  - the initial prediction score of all instances
* loss_type [ default=0 ] options: 0 linear regression, 1 logistic regression, 2 logistic binary classification
  - the loss type for regression and binary classification tasks. 0 means using identity transformation on linear combination and square loss, 1 means using logistic transformation and negative log-likehood loss, 2 use the same setting as 1, but is for binary classification scenario. 
* eval_metric [ default according to loss type ] options: rmse, error
  - evaluation metrics for validation data, options: rmse, error, an initial metric will be assigned according to loss_type( rmse for regression, and error for classification )
* use_buffer [ default=1 ]
 -  whether create binary buffer for text input, this normally will speedup loading when do training repeatively 
* seed [ default=0 ]
 - random number seed.

* save_period  - the period to save the model, setting save_period=10 means that for every 10 rounds XGBoost will save the model 
* task  - The name of the task
* data  - The path of training data
* test:data  - The path of test data
* model_in  - 
* model_out  - 
* model_dir  - The output directory of the saved models
* fmap  - 
* name_dump  - 
* name_dumppath  - 
* name_pred  - 
* dump_stats  - 
* interact:action  - 

### Demo