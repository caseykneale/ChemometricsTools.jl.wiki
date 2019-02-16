# Metrics

Many performance metrics are built in to ChemometricsTools for evaluating the results of regressions, classifications, clustering methods, etc. They are all pretty standard, and if you are unaware of what they are, google will resolve such confusion. However, the full API is provided here.

## API


***

### Classification Metrics:

#### MulticlassStats(Y, GT, schema; Microaverage = true)
Returns a dictionary of multiclass or binary class classification statistics between a predicted Y encoding and a ground truth (GT) record for the data. The schema for the encoding must also be provided. Micro averaging or macro averaging can be selected. 

The dictionary returned contains the following entries: "ConfusionMatrix", "TP", "FP", "TN", "FN", "Sensitivity", "Specificity", "Precision", "Recall", "Accuracy", "FMeasure", "FAR", "FNR"

***

### Clustering Metrics
#### TotalClusterSS( Clustered::ClusterModel )
Takes a ClusterModel output and returns the total sum of squares for the clustering.
#### WithinClusterSS( Clustered::ClusterModel )
Takes a ClusterModel output and returns the within cluster sum of squares.
#### BetweenClusterSS( Clustered::ClusterModel )
Takes a ClusterModel output and returns the between cluster sum of squares.

***

### Regression Metrics:
Regression metrics are unanimously computed from a true vector (Y) and a predicted vector (Yhat).
#### ME( y, yhat ) 
Calculates the mean error.

#### MAE( y, yhat ) 
Calculates the mean absolute error.

#### MAPE( y, yhat ) 
Calculates the mean absolute percent error.

#### SSE( y, yhat ) 
Calculates the sum of squared errors.

#### MSE( y, yhat ) 
Calculates the mean sum of squared errors.

#### RMSE( y, yhat ) 
Calculates the root mean sum of squared errors

#### PercentRMSE( y, yhat )
Calculates the percent root mean squared errors

#### SSTotal( y ) 
Calculates the total sum of squares

#### SSReg( y, yhat ) 
Calculates the regression sum of squares

#### SSRes( y, yhat ) 
Calculates the residual sum of squares

#### RSquare( y, yhat ) 
Calculates the R square statistics

#### PearsonCorrelationCoefficient(y, yhat) 
Calculates the Pearson correlation coefficient.


   