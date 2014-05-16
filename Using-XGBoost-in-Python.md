#### Introduction
This page will introduce XGBoost Python module, including:
* [Building and Import]()
* [Data Interface]()
* [Booster Configuration Interface]()
* [Training Interface]()
* [Prediction Interface]()

=
#### Building and Import
To use XGBoost Python interface, you need to build essential lib first. Building is easy:
```bash
cd python
make
```
To import XGBoost, you need to set XGBoost python folder into python path, like this
```python
import sys
sys.path.append('../python/')
```
Then import the module
```python
import xgboost as xgb
```

=
#### Data Interface
XGBoost python module is able to loading from libsvm txt format file, Numpy 2D array and xgboost binary buffer file. The data will be store in ```DMatrix``` object. 

* To load libsvm text format file and xgboost binary file, the usage is like
```python
dtrain = xgb.DMatrix('train.svm.txt')
dtest = xgb.DMatrix('test.svm.txt')
```
* To load numpy array into ```DMatrix```, the usage is like
```python
data = np.random.rand(5,10) # 5 entities, each contains 10 features
label = np.random.randint(2, size=5) # binary target
dtrain = xgb.DMatrix( data, label=label)
```
* To handle missing value in ```DMatrix```, you can initialize the ```DMatrix``` like:
```python
dtrain = xgb.DMatrix( data, label=label, missing = -999.0)
``` 
* Weight ?

