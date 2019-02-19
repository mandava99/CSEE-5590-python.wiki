### Name: Mahesh Mandava
### Class ID:15 
# 1. Implementing Naive Bayesian classifier
Iris dataset is imported from local file system using a default function read_csv() in pandas.

Data is classified as Training data(80%) and testing data(20%) using train_test_split().

Classifier is created by using GaussianNB().

### Using Cross validation:

Classifier is then trained by feeding it with training data.

Predict the class label by using characteristics of the testing data.

### Evaluating the model on testing part:

This predicted value is then compared with known class label and evaluation parameters like accuracy, precision, recall are determined to calculate how the model works.
### Program and Output:
![](https://github.com/mandava99/CSEE-5590-python/blob/master/icp4/documentation/1.PNG)
# 2. Linear SVM
Iris dataset is imported from 'datasets' which is present in sklearn library.

Data is classified as Training data(80%) and testing data(20%) using train_test_split().

Linear SVM Classifier is created by using SVC(kernel = 'linear').

Classifier is then trained by feeding it with training data.

Predict the class label by using characteristics of testing data.

This predicted value is then compared with known class label and evaluation parameters like accuracy, precision, recall are determined to calculate how the model works.

Linear SVM has the better accuracy with 0.9666666666666667 than Naive bayes classifier(0.9333333333333333).

Linear SVM works better for this dataset.
### Program and Output:
![](https://github.com/mandava99/CSEE-5590-python/blob/master/icp4/documentation/2.PNG)
# 3.
### Program
![](https://github.com/mandava99/CSEE-5590-python/blob/master/icp4/documentation/3.1.PNG)
### Output
![](https://github.com/mandava99/CSEE-5590-python/blob/master/icp4/documentation/3.2.PNG)
