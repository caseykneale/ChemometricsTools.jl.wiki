
# API

#### PCA_NIPALS(X; Factors = minimum(size(X)) - 1, tolerance = 1e-7, maxiters = 200)
Uses the NIPALS algorithm to create a PCA object from an array X.

#### PCA(Z; Factors = minimum(size(Z)) - 1)
Uses SVD to to create a PCA object from an array X.

#### (T::PCA)(Z::Array; Factors = length(T.Values), inverse = false)
PCA objects can be used to project new data (Z) into or out of the PCA basis.

#### LDA(X, Y; Factors = 1)
Performs a Linear Discriminant Analysis on the X and one-hot encoded Y Arrays. Returns an object of type LDA.

#### ( model::LDA )( Z; Factors = length(model.Values) )
LDA objects can be used to project new data (Z) into the LDA basis.


#### ExplainedVariance(PCA/LDA)
Outputs the explained variance of the PCA or LDA transforms.

# Untested
#### CanonicalCorrelationAnalysis(A, B)
Performs canonical correlation analysis, and returns a CCA object...