# Metrics

Many performance metrics are built in to ChemometricsTools for evaluating the results of regressions, classifications, clustering methods, etc. They are all pretty standard, and if you are unaware of what they are, google will resolve such confusion. However, the full API is provided here.

## API
### Regression Metrics:
Regression metrics are unanomously computed from a true vector (Y) and a predicted vector (Yhat).
#### ME( y, yhat ) 
Calculates the mean error.

#### MAE( y, yhat ) = ( 1.0 / size(Y)[1] ) * sum( abs.( ( y - yhat ) ) )
Calculates the mean absolute error.

#### MAPE( y, yhat ) = ( 100.0 / size(Y)[1] ) * sum( abs.( ( y - yhat ) / y ) )
Calculates the mean absolute percent error.

#### SSE( y, yhat )  = sum( (yhat .- y) .^ 2  )
Calculates the sum of squared errors.

#### MSE( y, yhat )  = SSE(y, yhat) / size(y)[1]
Calculates the mean sum of squared errors.

#### RMSE( y, yhat ) = sqrt( SSE(y, yhat) / size(y)[1] )
Calculates the root mean sum of squared errors

#### PercentRMSE( y, yhat )
Calculates the percent root mean squared errors

#### SSTotal( y )     = sum( ( y    .- StatsBase.mean( y ) ) .^ 2 )
Calculates the total sum of squares

#### SSReg( y, yhat ) = sum( ( yhat .- StatsBase.mean( y ) ) .^ 2 )
Calculates the regression sum of squares

#### SSRes( y, yhat ) = sum( ( y - yhat ) .^ 2 )
Calculates the residual sum of squares

#### RSquare( y, yhat ) = 1.0 - ( SSRes(y, yhat) / SSTotal(y) )
Calculates the R square statistics

#### PearsonCorrelationCoefficient(y, yhat) 
Calculates the Pearson correlation coefficient.

### Classification Metrics:
