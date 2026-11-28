# ITA06 -- Machine Learning

# Input and Output -- Lab Programs

> Sample inputs and outputs for all 20 experiments. For dataset-based
> programs, the input is the named sample dataset.

## EXP 1 -- FIND-S Algorithm

**Input**

``` text
Sunny Warm Yes
Sunny Warm Yes
Rainy Cold No
Sunny Warm Yes
```

**Output**

``` text
Final Hypothesis: ['Sunny', 'Warm']
```

## EXP 2 -- Candidate Elimination Algorithm

**Input**

``` text
Sunny Warm Yes
Sunny Cold Yes
Rainy Cold No
```

**Output**

``` text
Specific Boundary: ['Sunny', '?']
General Boundary: [['Sunny', '?']]
```

## EXP 3 -- Decision Tree Using ID3

**Input**

``` text
Weather = 0
```

**Output**

``` text
Prediction: [0]
```

## EXP 4 -- Artificial Neural Network Using Backpropagation

**Input**

``` text
0 0
0 1
1 0
1 1
```

**Output**

``` text
Predictions: [0 1 1 0]
```

## EXP 5 -- K-Nearest Neighbours (KNN)

**Input**

``` text
2 2
```

**Output**

``` text
Prediction: ['A']
```

## EXP 6 -- Naive Bayes with Confusion Matrix

**Input**

``` text
Iris dataset (150 samples)
```

**Output**

``` text
Confusion Matrix:
[[10  0  0]
 [ 0  9  0]
 [ 0  1 10]]

Accuracy: 0.9666666666666667
```

## EXP 7 -- Logistic Regression

**Input**

``` text
Study hours = 5
```

**Output**

``` text
Prediction: [1]
```

## EXP 8 -- Linear Regression

**Input**

``` text
X = 6
```

**Output**

``` text
Prediction: [12.]
```

## EXP 9 -- Linear and Polynomial Regression

**Input**

``` text
X = 6
```

**Output**

``` text
Linear Prediction: [28.]
Polynomial Prediction: [36.]
```

## EXP 10 -- Expectation Maximization Algorithm

**Input**

``` text
1, 2, 3, 8, 9, 10
```

**Output**

``` text
Cluster 1: 1, 2, 3
Cluster 2: 8, 9, 10
```

*Note: Cluster numbers may be swapped by the algorithm.*

## EXP 11 -- Credit Score Classification

**Input**

``` text
Age = 35
Income = 70000
```

**Output**

``` text
Credit Score: ['High']
```

## EXP 12 -- Iris Flower Classification Using KNN

**Input**

``` text
5.1, 3.5, 1.4, 0.2
```

**Output**

``` text
Flower: setosa
```

## EXP 13 -- Car Price Prediction

**Input**

``` text
Year = 2023
```

**Output**

``` text
Car Price: [750000.]
```

## EXP 14 -- House Price Prediction

**Input**

``` text
House Area = 2000
```

**Output**

``` text
House Price: [4000000.]
```

## EXP 15 -- Iris Flower Classification Using Naive Bayes

**Input**

``` text
5.1, 3.5, 1.4, 0.2
```

**Output**

``` text
Flower: setosa
```

## EXP 16 -- Comparison of Classification Algorithms

**Input**

``` text
Iris dataset
```

**Output**

``` text
KNeighborsClassifier Accuracy: 1.0
DecisionTreeClassifier Accuracy: 1.0
```

## EXP 17 -- Mobile Price Prediction

**Input**

``` text
RAM = 4 GB
Battery = 5000 mAh
```

**Output**

``` text
Price Range: ['Medium']
```

## EXP 18 -- Perceptron Based IRIS Classification

**Input**

``` text
5.1, 3.5, 1.4, 0.2
```

**Output**

``` text
Prediction: Setosa
```

## EXP 19 -- Naive Bayes Classification for Bank Loan Prediction

**Input**

``` text
Age = 40
Income = 75000
```

**Output**

``` text
Loan Status: ['Yes']
```

## EXP 20 -- Future Sales Prediction

**Input**

``` text
Month = 6
```

**Output**

``` text
Future Sales: [6000.]
```
