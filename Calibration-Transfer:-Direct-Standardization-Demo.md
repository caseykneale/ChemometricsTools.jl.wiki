## Direct Standardization Demo
The point of this demo is to basically show off that ChemometricsTools contains some base methods for Calibration Transfer. If you don't know what that is, it's basically the subset of Chemometrics that focuses on transfer learning data collected on one instrument to another. This saves time and money for instruments that need to be calibrated but perform routine analysis'. 

This demo uses the 2002 pharmaceutical shoot-out data and predicts upon the first property value(pretty sure its API content).

First let's look at our linear sources of variation to get a feel for the data,
```julia 
pca = PCA(calib1; Factors = 20);
plot(cumsum(ExplainedVariance(pca)), title = "Scree plot", xlabel = "PC's", ylabel = "Variance Explained")
```
Looks like after ~5 factors we have garbage w.r.t X decompositions, good to know. So I'd venture to guess 15 Latent Variables for a PLS-1 regression is more than a good enough cut-off for cross-validaiton.

```julia 
MaxLvs = 15
Err = repeat([0.0], MaxLvs);
Models = []
for Lv in MaxLvs:-1:1
    for ( i, ( Fold, HoldOut ) ) in enumerate(KFoldsValidation(10, calib1, caliby))
        if Lv == MaxLvs
            push!( Models, PartialLeastSquares(Fold[1], Fold[2]; Factors = Lv) )
        end
        Err[Lv] += SSE( Models[i]( HoldOut[1]; Factors = Lv), HoldOut[2] )
    end
end

scatter(Err, xlabel = "Latent Variables", ylabel = "Cumulative SSE", labels = ["Error"])
```

Great looks like we can get by with 5-8 LV's. Let's fine tune our Latent Variables based on the hold out set to make our final PLSR model.

```julia 
PLSR1 = PartialLeastSquares(calib1, caliby; Factors = 8);
for vLv in 5:8
    println("LV: ", vLv)
    println("RMSEV: ", RMSE(PLSR1(valid1; Factors = vLv), validy))
end
```
Kind of hacky, but it works fine, we see that 7 factors is optimal so that's what we'll use from here on

#So that wasn't fancy at all, but hey, it looks like 7 LV's does best on the hold out set.
println("RMSEP: ", RMSE(PLSR1(tst1; Factors = 7), tsty))

#So why do we need to do a calibration transfer?
#Same chemical, same type of measurement, even the same wavelengths recorded.
#Hah, learn basic analytical chemistry, or better yet
#Do the naive thing, apply this model to the measurements on instrument 2.
#See what error you get..
println("RMSEP: ", RMSE(PLSR1(tst2; Factors = 7), tsty))


#And the prediction error is reasonable, alright....
#Now for some calibration transfer!

#Let's find the optimal number of DirectStandardization Factors
#to include in our model

#This should be very fast because we have a hold out set, so we can do this with slower more concise code
Factors = 1:15
Err = repeat([0.0], length(Factors));
for F in Factors
    DS2to1 = DirectStandardization(calib1, calib2; Factors = F);
    cds2to1 = DS2to1(valid2; Factors = F)
    Err[F] = RMSE( PLSR1(cds2to1; Factors = 7), validy )
end

scatter(Err, title = "Transfered Model Validation Error", xlabel = "Latent Factors",
        ylabel = "RMSE", labels = ["Error"])

OptimalDSFactor = argmin(Err)
DS2to1 = DirectStandardization(calib1, calib2; Factors = OptimalDSFactor);
tds2to1 = DS2to1(tst2; Factors = OptimalDSFactor);


#Looks like 9 LVs is pretty good. Lets see how the transferred model compares on the prediction set!
println("RMSEP: ", RMSE(PLSR1(tds2to1; Factors = 7), tsty))
