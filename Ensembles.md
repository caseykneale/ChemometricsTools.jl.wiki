## API

#### MakeIntervals( columns, intervalsizes)
Creates intervals of a given size. If an array/tuple of interval sizes is provided an array of intervals is returned.

#### stackedweights(ErrVec; power = 2)
Reciprocally weights a vector of errors to the desired power. The default is the weighting scheme used in SIPLS.

#### RandomForest(x, y, mode = :classification; gainfn = entropy, trees = 50,
                        maxdepth = 10,  minbranchsize = 5,
                        samples = 0.7, maxvars = nothing)

Creates a classification (mode = :classification) or a regression (mode = :regression) random forest model. The gain function can be entropy or gini for classification or ssd for regression. If the number of maximumvars is not provided it will default to sqrt(variables) for classification or variables/3 for regression. 

The returned object can be used for inference by calling new data on the object as a function.