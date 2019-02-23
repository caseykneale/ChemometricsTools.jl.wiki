# Preprocessing

The methods contained here are preprocessing methods, they are commonly employed ways to irreversibly transform data. These are unlike [Transformations](https://github.com/caseykneale/ChemometricsTools/wiki/Transformations) they do NOT have inverses. They can be used in pipelines, but only to transform data in one direction.

# API

#### StandardNormalVariate(X)
Applies standard normal variate scaling to each observation.
 
#### Scale1Norm(X) 
Applies 1-Norm scaling to each observation.

#### Scale2Norm(X) 
Applies 2-Norm scaling to each observation.

#### ScaleInfNorm(X)
Applies infinite norm scaling to each observation.

#### ScaleMinMax(X)
Applies min-max scaling to each observation.

#### offsetToZero(X) 
Ensures the smallest value in any given observation is 0.

#### boxcar(X; windowsize = 3, fn = mean)
Applies a function fn, to a boxcar(rolling window/moving window) of size windowsize, to each row of a 2-array.

#### FirstDerivative(X)
Finds the row-wise numerical derivative (difference between consecutive columns). This results in the loss of a column.
*Note: This operation results in the loss of a column dimension.*

#### SecondDerivative(X)
Finds the row-wise second numerical derivative (composition of 2 FirstDerivative() calls on X). 
*Note: This operation results in the loss of two column dimensions.*

#### FractionalDerivative(Y, X = 1 : length(Y); Order = 0.5)
Calculates the Grunwald-Leitnikov fractional order derivative on every row of Array Y. Array X is a vector that has the spacing between column-wise entries in X. This can be a scalar if that is constant (common in spectroscopy). Order is the fractional order of the derivative. 
*Note: This operation results in the loss of a column dimension.*

#### SavitzkyGolay(X, Delta, PolyOrder, windowsize)
Performs SavitskyGolay smoothing across every row in an Array X. The window size is the size of the convolution window, PolyOrder is the order of the polynomial, and Delta is the order of the derivative.

#### MultiplicativeScatterCorrection(X)
Performs Multiplicated Scatter Correction to remove scatter from an Array X, of spectral signatures. This function returns an MultiplicativeScatterCorrection object which can be applied to new data(Z) as follows:
```julia
msc = MultiplicativeScatterCorrection(X)
msc(Z)
```

#### OrthogonalSignalCorrection(X, Y; Factors = 1)
Performs Thomas Fearn's Orthogonal Signal Correction to an endogenous X and exogenous Y. This is commonly used in calibration transfer methods. The number of Factors are the number of orthogonal components to be removed from X. This function returns an OSC object, which can be applied to new data (Z) as follows:
```julia
osc = OrthogonalSignalCorrection(X, Y; Factors = 1)
osc(Z; Factors)
```

#### DirectStandardization(InstrumentX1, InstrumentX2; Factors = minimum(collect(size(InstrumentX1))) - 1)
Makes a Direct Standardization object to facilitate the transfer from Instrument #2 to Instrument #1 . The returned object can be used to transfer unseen data to the approximated space of instrument 1 as follows...
```julia
ds = DirectStandardization(Instrument1, Instrument2; Factors = 5)
ds(NewInstrument2)
```