Chemometrics has some built in plot methods for some of the objects in the package. These will probably be expanded at some point, because they are easy to construct. This may be an ideal way for someone wanting to contribute to contribute.


****
## Plottable Objects

#### QQ( Y1, Y2; Quantiles = collect( 1 : 99 ) ./ 100 )
Returns an object of type QQ which contains a tuple of quantiles from Y1 and Y2. 

Can be plotted with the recipe: ```PlotChem(QQ)```

#### BlandAltman(Y1, Y2; Confidence = 1.96)
Returns a BlandAltman object that contains all the essential fields for making a BlandAltman plot between two vectors Y1 and Y2.

can be plotted with the following recipe ```PlotChem(BlandAltman)```


#### IntervalOverlay(Spectra, Intervals, Err)
Plots an overlay of errorbars with widths described by the intervals and a spectra. Useful for SIPLS.


