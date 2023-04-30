# Machine Learning: Supervised algorithms

The model is trained using predefined input data and the expected output.

## Classification

Discrete responses. They separate elements into categories.
Example: spam emails.

### K Nearest Neighbor (KNN)

- Uses: data mining
- Techniques: euclidean distance and cosine similarity
- Pros: simple
- Cons: memory usage and prediction speed

### Support Vector Machine (SVM)

- Pros: good for 2-classes elements, simple and easy

### Neural network

- When: data incrementing and need to update the model or data changing
- Cons: hard to interpret

### Bayes classifier

- When: few data but lots of parameters, or scenarios not in data set
- Pros: easy to interpret

### Discriminant analysis

- Pros: easy to interpret, small memory usage, fast predicting

### Decission trees

- Pros: easy to interpret and modify, small memory usage
- Cons: prediction not very accurate

### Combined decission trees

- When: the predictors are categorical (discrete) or behave nonlinearly
- Cons: time consuming training

## Regression

Continuous responses.
Example: predicting temperature.

### Linear regression

- Pros: easy to interpret and fast to modify
- When: as a reference for complex regression algorithms

### Nonlinear regression

- When: data tendency is not linear
- Pros: customizable to data set

### Gaussian process regression (GPR)

- When: for interpolation of spatial data (hydrogeological data for groundwater distribution), or as a surrogate model to facilitate optimization of complex designs (automotive engines)

### SVM regresssion

- When: for high-dimensional data (where there will be a large number of predictor variables)

### Generalized linear model

- When: response variables have non-normal distributions, such as a response variable that is always expected to be positive

### Regression true

- When: predictors are categorical (discrete) or behave nonlinearly

