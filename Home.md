# Welcome to the Applied-ML-Predicting-Severity-of-Road-Accidents-in-the-UK wiki!

This repo deals with the classification problem of predicting the severity of accidents in the uk as fatal, serious and slight. Traditional ML models like SVM, Logistic regression, Random forest classifier and Decision tree classifier have been applied on the 70% dataset to predict the 30% dataset.

Below is the table that shows the results of traditional ML models and feed forward neural network model.


![results table](https://github.com/naresh-macharam/Applied-ML-Predicting-Severity-of-Road-Accidents-in-the-UK/assets/170352876/e48b3c45-270b-4ce6-9c6e-60c3fceec42d)

Traditional Machine Learning:
The best model in traditional machine learning is the SVM with rbf Kernel, achieving both train and test accuracy of 75%, followed by decision tree classifier with 75% accuracy.

Neural Networks: The best neural network model is the Feedforward Neural Network with the following parameters: activation function softmax for input layers and sigmoid for output layers, loss function sparse_categorical_crossentropy, batch size 32, epochs 10, hidden layers 16, and input layers 64. This model achieved both train and test accuracy of 75%.