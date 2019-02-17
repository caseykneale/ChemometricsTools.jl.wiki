# API

## Voting Schemes

#### HighestVote(yhat)
Turns the highest column-wise value to a 1 and the others to zeros per row.  

#### Threshold(yhat; level = 0.5) 
For a binary vector this decides if the label is a 0 or a 1 based on it's value relative to a threshold.

#### MulticlassThreshold(yhat; level = 0.5)
Effectively does the same thing as Threshold() but per-row multicolumn.
*Warning this function can allow for no class assignments... HighestVote is preferred*

***

## Encoding Schemes

#### IsColdEncoded(Y)
Determines whether the array Y is or is not cold encoded.

#### LabelEncoding(HotOrCold)
Determins if an Array, Y, is one hot encoded, or cold encoded by it's dimensions. From this it creates a ClassificationLabel object/schema.

#### ColdToHot(Y, Schema::ClassificationLabel)
Turns a cold encoded Y vector into a one hot encoded array.

#### HotToCold(Y, Schema::ClassificationLabel)
Turns a one hot encoded Y array into a cold encoded vector.

***
## Classification Models

#### KNN(X,Y, DistanceType::String) 
Constructs a KNN classifier object from X and one hot encoded Y arrays. The DistanceType can be "euclidean" or "manhattan".
Predictions can be formed by calling the following function from the KNN object: ``` ( model::KNN )( Z; K = 1 )``` where Z is new data.

#### GaussianDiscriminant(M, X, Y; Factors = nothing)
Creates a GuassianDiscriminant from an LDA/PCA model M, using arrays X and one hot encoded Y. Returns a GaussianDiscriminant object.

Predictions can be formed by calling the following function from the GaussianDiscriminant object: ``` ( model::GaussianDiscriminant )( Z; Factors = length(model.Basis.Values) ) ```

#### MultinomialSoftmaxRegression(X, Y; LearnRate = 1e-3, maxit = 1000, L2 = 0.0)
Builds a LogisticRegression object using GradientDescent.

Predictions can be formed by calling the following function from the LogisticRegression object: ```( model::LogisticRegression )( X )```
