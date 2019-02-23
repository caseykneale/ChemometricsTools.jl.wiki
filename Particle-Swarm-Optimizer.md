This code was originally intended for internal use only, but it's completely reusable code. This package has a built in particle swarm optimizer with the needed functionality to optimize tricky functions.

## API

#### Bounds(dims)
A constructor that will create a bounds object that has a minimum dimension of zeros and a maximum of ones.

#### Bounds(lower, upper, dims) 
A constructor that will create a bounds object with repeated minimum and maximum values of length dims. 

#### Particle(ProblemBounds, VelocityBounds)
This creates a uniformly randomly distributed particle object for PSO.

#### PSO(fn, Bounds, VelRange, Particles,tolerance = 1e-6, maxiters = 1000, InertialDecay = 0.5, PersonalWeight = 0.5, GlobalWeight = 0.5, InternalParams = nothing)
PSO runs a particle swarm optimization on the function fn using predefined constraints. The internal params flag allows us to optimize functions that accept two parameters.
