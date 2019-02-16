

# API

#### KNN(X,Y, DistanceType::String) 
Constructs a KNN classifier object from X and one hot encoded Y arrays. The DistanceType can be "euclidean" or "manhattan".
Predictions can be formed by calling the following function from the KNN object: ```julia ( model::KNN )( Z; K = 1 )``` where Z is new data.

#### GaussianDiscriminant(M, X, Y; Factors = nothing)
Creates a GuassianDiscriminant from an LDA/PCA model M, using arrays X and one hot encoded Y. Returns a GaussianDiscriminant object.

Predictions can be formed by calling the following function from the GaussianDiscriminant object: ```julia ( model::GaussianDiscriminant )( Z; Factors = length(model.Basis.Values) ) ```

#### MultinomialSoftmaxRegression(X, Y; LearnRate = 1e-3, maxit = 1000, L2 = 0.0)
Builds a LogisticRegression object using GradientDescent.

Predictions can be formed by calling the following function from the LogisticRegression object: ( model::LogisticRegression )( X )



