# API

#### NMF(X; Factors = 1, tolerance = 1e-7, maxiters = 200)
Performs one variation of non-negative matrix factorization on Array X. 

#### SIMPLISMA(X; Factors = 1, exclude = nothing)
Performs SIMPLISMA on Array X. We can decide to exclude variables by providing them in a vector. Returns a tuple of the following form: ```(Concentraion Profile, Pure Spectral Estimates, Pure Variables) ```

### FNNLS(A, b; LHS = false, maxiters = 520)
Uses an implementation of Bro et. al's Fast-Non-Negative Least Squares on the matrix A and vector b. We can state whether to pose the problem has a left-hand size problem (LHS = true) or a right hand side problem (default).


### MCRALS(X, Cestimate, Sestimate = nothing; norm = (false, false), Factors = 1, maxiters = 20, nonnegative = (false, false) )
Performs multivariate curve resolution using alternating least squares on a matrix X using either initial Cestimates, or Sestimates. We can chose to normalize C/S by the norm 2-Tuple. Or apply nonnegativity contraints to C/S with the corresponding 2-Tuple. 