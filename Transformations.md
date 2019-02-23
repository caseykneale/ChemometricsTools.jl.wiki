### Transforms
Two design choices introduced in this package are "Transformations" and "[Pipelines](https://github.com/caseykneale/ChemometricsTools/wiki/Pipelines)". Transformations are the smallest unit of a 'pipeline'. They are simply functions that have a deterministic inverse. For example if we mean center our data and store the mean vector, we can always invert the transform by adding the mean back to the data. That's effectively what transforms do, they provide to and from common data transformations used in chemometrics.

Let's start with a trivial example with faux data where a random matrix of data is center scaled and divided by the standard deviation(StandardNormalVariate):
```julia
FauxSpectra1 = randn(10,200);
SNV = StandardNormalVariate(FauxSpectra1);
Transformed1 = SNV(FauxSpectra1);
```
As can be seen the application of the StandardNormalVariate() function returns an object that is used to transform future data by the data it was created from. This object can be applied to new data as follows,
```julia
FauxSpectra2 = randn(10,200);
Transformed2 = SNV(FauxSpectra2);
```
Transformations can also be inverted (with-in numerical noise). For example,
```julia
RMSE(FauxSpectra1, SNV(Transformed1; inverse = true)) < 1e-14
RMSE(FauxSpectra2, SNV(Transformed2; inverse = true)) < 1e-14
```

We can use transformations to treat data from multiple sources the same way. This helps mitigate user-error for cases where test data is scaled based on training data, calibration transfer, etc. [Pipelines](https://github.com/caseykneale/ChemometricsTools/wiki/Pipelines) are a logical and convenient extension of transformations.

***
# API

#### Center(X): 
Acquires the mean of each column in X provided and returns a transform that will subtract those column means from any future data. 

#### Scale(X): 
Acquires the standard deviation of each column in X provided and returns a transform that will divide those column-wise standard deviation from any future data.

#### CenterScale(X):
This is a composition of Center and Scale (in that order).

#### RangeNorm(X):
Acquires the minimum and maximum of each column in X provided and returns a transform that performs the following operation ```(Z - min(X))/(max(X) - min(X))``` on any future data. This has the important effect of scaling all values observed in the range of X to be between 0 and 1 with respect to each column.

#### Logit(X):
Applies a logit transform(```log( X / (1.0 - X) )```) to every data point in the scalar/array X.

#### BoxCox(lambda) = return BoxCox(X; inverse = false) 
Creates a BoxCox transform with the desired hyperparameter lambda.
