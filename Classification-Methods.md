# API

## Voting Schemes

#### HighestVote(yhat)
Returns the column for each row that has the highest value(a one cold encoding).  

#### HighestVoteOneHot(yhat)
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

#### GaussianNaiveBayes(X,Y)
Builds a GaussianNaiveBayes object using the classic algorithm with log likelihoods.

Predictions can be formed by calling the following function from the GaussianNaiveBayes object: ``` (gnb::GaussianNaiveBayes)(X)```

#### ClassificationTree(x, y; gainfn = entropy, maxdepth = 4, minbranchsize = 3)
Builds a CART object using either gini or entropy as a partioning method. Y must be a one hot encoded 2-Array.

Predictions can be formed by calling the following function from the CART object: ```(M::CART)(x)```

***
## Tutorial:
There's also a bunch of tools for changes of basis such as: principal components analysis, linear discriminant analysis, orthogonal signal correction, etc. With those kinds of tools we can reduce the dimensions of our data and make classes more separable. So separable that trivial classification methods like a Gaussian discriminant can get us pretty good results. Below is an example analysis performed on mid-infrared spectra of strawberry purees and adulterated strawberry purees (yes fraudulent food items are a common concern).

![Raw](https://raw.githubusercontent.com/caseykneale/ChemometricsTools/master/images/fraud_analysis_raw.png)

*Use of Fourier transform infrared spectroscopy and partial least squares regression for the detection of adulteration of strawberry purées. J K Holland, E K Kemsley, R H Wilson*


```julia
snv = StandardNormalVariate(Train);
Train_pca = PCA(snv(Train);; Factors = 15);

Enc = LabelEncoding(TrnLbl);
Hot = ColdToHot(TrnLbl, Enc);

lda = LDA(Train_pca.Scores , Hot);
classifier = GaussianDiscriminant(lda, TrainS, Hot)
TrainPreds = classifier(TrainS; Factors = 2);
```
![LDA of PCA](https://raw.githubusercontent.com/caseykneale/ChemometricsTools/master/images/lda_fraud_analysis.png)

Cool right? Well, we can now apply the same transformations to the test set and pull some multivariate Gaussians over the train set classes to see how we do identifying fraudulent puree's,

```julia
TestSet = Train_pca(snv(Test));
TestSet = lda(TestSet);
TestPreds = classifier(TestS; Factors  = 2);
MulticlassStats(TestPreds .- 1, TstLbl , Enc)
```
If you're following along you'll get ~92% F-measure. Not bad. You may also notice this package has a nice collection of performance metrics for classification, regression, and clustering. Anyways, I've gotten 100%'s with more advanced methods but this is a cute way to show off some of the tools currently available.
