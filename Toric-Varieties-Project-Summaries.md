This page contains brief summaries of the projects worked on by the Toric Varieties Group in the Utah 2024 workshop. Each section may also include status updates from each of the days summarizing what was worked on.

## Toric Varieties Project: (1) New Constructor for $\mathbb{P}(\mathscr{O}_X(D_1) \ldots \mathscr{O}_X(D_r))$

Proposition 7.3.3 in Cox, Little, Schenck tells us how to construct the fan for a toric variety from the projectivization of the locally free sheaf of rank $r+1, \mathscr{O}_X(D_0) + \mathscr{O}_X(D_1) + \ldots + \mathscr{O}_X(D_r)$, for Cartier divisors $D_0, D_1, \ldots, D_r$.

01 June 2024: (Eduardo Torres Dávila, Nathaniel Gallup, Will Gilroy). We want to build a new constructor for Normal Toric Varieties in M2 which takes a list of divisors as input and outputs a normal toric variety, using the above idea. One of the current constructors takes a two lists of integers: one specifying the fan and another specifying the cones from the fan. And so we only need to compute the fan and the cones using Prop 7.3.3 in Cox, Little, Schenck.

Aside from outlining our approach, we spend our time reading subsection "Toric Projective Bundles", Proposition 7.3.3, and Example 7.3.4 in Cox, Little, Schenck. This involved writing down the minimal generators and primitive divisors for P^1, understanding how the projectivization of line bundles work, and then constructing the fan and cones from the divisors D_0 = 0D_p0 + 0D_p0, D_1 = 0D_p0 + muD_p1.

## Toric Varieties Project: Toric Linear Series

Our goals are to implement a ToricLinearSeries type supporting construction from monomials, from toric divisors, and polytopes. As well as functions to check that the linear series is basepoint free/very ample. And we want to to construct the map from a linear series as well as the ideal for the image.  

01 June 2024: (Griffin Edwards, Prajwal Samal, Noah Solomon, Jay Yang) Today we discussed what the data of a toric linear series is and implemented a basic constructor taking a list of monomials and giving a toric linear series in M2. We plan on implementing isWelldefined to check that the list defines a valid linear series.  

## Batyrev classification for smooth, complete toric varieties with Picard rank $3$
Members: Anna Natalie Chlopecki, Sean Grate, Thiago Holleben, Zhengning Hu, Rohan Joshi

_Following the classification given by Batyrev ["On the classification of smooth projective toric varieties"], we hope to implement a constructor for such varieties. However, this classification says that all such toric varieties arise from such a construction, but it does not necessarily claim that the construction will always yield such a toric variety. We intend to also investigate if that direction is viable._

**01 June 2024**: We started to read through the paper and understand the underlying math, and then got more comfortable after trying a few examples by hand. We determined that it might be good to split into two teams and work in parallel: one team (Thiago, Zhengning, Rohan) to implement a constructor, and the other team (Anna and Sean) to compute and verify more examples for tests. A key insight is that the construction seems to appear as the kernel of a matrix, but it is unclear if this is truly the construction; namely, the kernel of the matrix _seems_ to give the ray generators of a corresponding toric variety.

**02 June 2024**: The constructor team created a minimal working constructor. The input is a composition of $d+3$ of length $5$, followed by two lists determining the coefficients that appear in the matrix construction of the toric variety. The kernel idea from the previous day is the bulk of the machinery used in the construction. Along with computing the ray generators, the maximal cones can be found, and so a normal toric variety can be constructed.

We also tried to compute more examples by hand, but working backwards (without assuming the matrix construction works) is quite a bit harder than expected.

**03 June 2024**: Some bugs in the matrix construction were fixed, so now `batyrevConstructor` should be working as intended. Because of this fix, two tests have been added that have been verified by hand to work. This leaves a couple of goals in mind for the future:
- add more tests with more exotic examples
- document functions
- show that the matrix construction always works, or find the parameters needed so that the output is valid
- implement a similar constructor, but for the case of $3$ primitive collections