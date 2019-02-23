# API

#### Prediction
All RegressionModel objects can be called as functions with new data to form predictions.

#### ClassicLeastSquares( X, Y; Bias = false )
Makes a regression model of the form ```Y = AX``` with or without a bias term. Returns a CLS object.

#### RidgeRegression( X, Y, Penalty; Bias = false )
Makes a regression model of the form ```Y = AX``` penalized by the L2 norm (Penalty) with or without a bias term. Returns a CLS object.

#### KernelRidgeRegression( X, Y, Penalty; KernelParameter = 0.0, KernelType = "linear" )
Returns an KRR object. KernelParameter is the kernel hyperparameter, and the KernelType can be either "linear" or "gaussian".

#### LSSVM( X, Y, Penalty; KernelParameter = 0.0, KernelType = "linear" )
Returns an LSSVM object. KernelParameter is the kernel hyperparameter, and the KernelType can be either "linear" or "gaussian". *Note: This is KernelRidgeRegression with a Bias term...*

#### PrincipalComponentRegression(PCAObject, Y )
Takes a PCA Object, and forms regression between the scores and the Y vector. Returns a PrincipalComponentRegression object

#### PartialLeastSquares( X, Y; Factors = minimum(size(X)) - 2, tolerance = 1e-8, maxiters = 200 )
Forms a partial least squares regression model between X and Y. PLS1 and PLS2 are supported. Returns a PLS object.

#### ExtremeLearningMachine(X, Y, ReservoirSize = 10; ActivationFn = sigmoid)
Creates an extreme learning machine regression model of the form ```Y = Fn(X * Reservoir) * Coefficients```. Returns an ELM object.



#### RegressionTree(x, y; gainfn = entropy, maxdepth = 4, minbranchsize = 3)
Builds a CART object using sum of square deviations (ssd) as a partitioning method. Y must be a property vector.

Predictions can be formed by calling the following function from the CART object: ```(M::CART)(x)```