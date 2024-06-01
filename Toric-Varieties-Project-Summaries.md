This page contains brief summaries of the projects worked on by the Toric Varieties Group in the Utah 2024 workshop. Each section may also include status updates from each of the days summarizing what was worked on.

## Toric Varieties Project: (1) New Constructor for P(O_x(D_1) ... O_X(D_l))

Proposition 7.3.3 in Cox, Little, Schenck tells us how to construct the fan for a toric variety from the projectivization of the locally free sheaf of rank r+1 O_X(D_0) + O_X(D_1) + .. + O_X(D_r), for Cartier divisors D_0, D_1, ..., D_r.

01 June 2024: (Eduardo Davila, Nathaniel Gallup, Will Gilroy). We want to build a new constructor for Normal Toric Varieties in M2 which takes a list of divisors as input and outputs a normal toric variety, using the above idea. One of the current constructors takes a two lists of integers: one specifying the fan and another specifying the cones from the fan. And so we only need to compute the fan and the cones using Prop 7.3.3 in Cox, Little, Schenck.

Aside from outlining our approach, we spend our time reading subsection "Toric Projective Bundles", Proposition 7.3.3, and Example 7.3.4 in Cox, Little, Schenck. This involved writing down the minimal generators and primitive divisors for P^1, understanding how the projectivization of line bundles work, and then constructing the fan and cones from the divisors D_0 = 0D_p0 + 0D_p0, D_1 = 0D_p0 + muD_p1.

## Toric Varieties Project: Toric Linear Series

Our goals are to implement a ToricLinearSeries type supporting construction from monomials, from toric divisors, and polytopes. As well as functions to check that the linear series is basepoint free/very ample. And we want to to construct the map from a linear series as well as the ideal for the image.  

01 June 2024: (Griffin Edwards, Prajwal Samal, Noah Solomon, Jay Yang) Today we discussed what the data of a toric linear series is and implemented a basic constructor taking a list of monomials and giving a toric linear series in M2. We plan on implementing isWelldefined to check that the list defines a valid linear series.  