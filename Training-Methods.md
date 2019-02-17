# API
### SplitByProportion(X,Y, Proportion = 0.5)
Splits the data in X and Y randomly by the Proportion given. This method returns a 2-Tuple of 2-Tuples which have the following form: ``` ((TrainX,TrainY),(ValidateX,ValidateY)

### VenetianBlinds(X,Y)
Splits the data into even and odd pairs. This method returns a 2-Tuple of 2-Tuples which have the following form: ``` ((TrainX,TrainY),(ValidateX,ValidateY)

### VenetianBlinds(X)
The same as VenetianBlinds(X,Y) but for one array, and returns a 2-Tuple.

#### Shuffle( X, Y )
Shuffles the X and Y data without replacement returns a 2-Tuple of the shuffled set.

#### Shuffle!( X, Y )
Shuffles the X and Y data without replacement in place. Meaning this alters the order of the data in memory and this function does not return anything.


#### KennardStone(X, TrainSamples; distance = "euclidean")
Performs kennard stone sampling from the samples in X, using N (TrainSamples) training samples. The distance measure can be "euclidean" or "manhattan". An example image of randomly sampling a 2-D gaussian is given below,

![KenStone](https://raw.githubusercontent.com/caseykneale/ChemometricsTools/master/images/KS.png)


#### KFoldsValidation(K, x, y) 
Returns a KFoldsValidation iterator with K folds. Note that the iterator returns a 2-Tuple of 2-Tuples which have the following form: ``` ((TrainX,TrainY),(ValidateX,ValidateY)

Because it's an iterator it can be used in for loops, see the tutorial below for two pragmatic examples.

#### LeaveOneOut(x,y) 
A wrapper for KFoldsValidation where K is the number of observations in x and y.

***

# Tutorial:
There are a few built-in's to make training models a snap. Philosophically I decided, that making wrapper functions to perform Cross Validation is not fair to the end-user. There are many cases where we want specialized CV's but we don't want to write nested for-loops that run for hours then debug them... Similarly, most people don't want to spend their time hacking into rigid GridSearch objects, or scouring stack exchange / package documentation. Especially when it'd be easier to write an equivalent approach that is self documenting from scratch. Instead, I used Julia's iterators to make K-Fold validations convenient, below is an example Partial Least Squares Regression CV.

```julia
#Split our data into two parts one 70% one 30%
((TrainX,TrainY),(TestX, TestY)) = SplitByProportion(x, yprop, 0.7);
#Preprocess it
MSC_Obj = MultiplicativeScatterCorrection(TrainX);
TrainX = MSC_Obj(TrainX);
TestX = MSC_Obj(TestX);
#Begin CV!
LatentVariables = 22
Err = repeat([0.0], LatentVariables);
#Note this is the Julian way to nest two loops
for Lv in 1:LatentVariables, (Fold, HoldOut) in KFoldsValidation(20, TrainX, TrainY)
    PLSR = PartialLeastSquares(Fold[1], Fold[2]; Factors = Lv)
    Err[Lv] += SSE( PLSR(HoldOut[1]), HoldOut[2] )
end
scatter(Err, xlabel = "Latent Variables", ylabel = "Cumulative SSE", labels = ["Error"])
BestLV = argmin(Err)
PLSR = PartialLeastSquares(TrainX, TrainY; Factors = BestLV)
RMSE( PLSR(TestX), TestY )
```
![20folds](https://raw.githubusercontent.com/caseykneale/ChemometricsTools/master/images/CV.png)

That's great right? but, hey that was kind of slow. Knowing what we know about ALS based models, we can do the same operation in linear time with respect to latent factors by computing the most latent variables first and only recomputing the regression coefficients. An example of this is below,

```julia
Err = repeat([0.0], 22);
Models = []
for Lv in 22:-1:1
    for ( i, ( Fold, HoldOut ) ) in enumerate(KFoldsValidation(20, TrainX, TrainY))
        if Lv == 22
            push!( Models, PartialLeastSquares(Fold[1], Fold[2]; Factors = Lv) )
        end
        Err[Lv] += SSE( Models[i]( HoldOut[1]; Factors = Lv), HoldOut[2] )
    end
end
```
This approach is ~5 times faster on a single core( < 2 seconds), pours through 7Gb less data, and makes 1/5th the allocations (on this dataset at least). If you wanted you could distribute the inner loop (using Distributed.jl) and see drastic speed ups!