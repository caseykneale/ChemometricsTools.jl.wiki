Right now I'm going to chalk this section up to advanced users only... If you don't know what these parameters are you don't know the method. I don't blame you, it's a weird one, but pretty good for fast time series evaluations. I will flesh this out and add more practical stuff, I promise, just time constrained.

#### EchoStateNetwork(X, Y, Reservoir = 1000; L2 = 1e-8, alpha = 0.25, SpectralRadius = 1.00, Sparsity = 0.99, Noise = -1.00, bias = TRUE, burnin = 0)
Make an echostate network...

#### TuneRidge(Y, model::EchoStateNetwork, L2, burnin = 0 )
Retune the ridge parameter of an ESN.

#### PredictFn(model::EchoStateNetwork, X; UseLastState = true, burnin = 0)
Predict with an ESN on new data....

