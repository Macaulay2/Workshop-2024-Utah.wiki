Group leaders can edit this wiki page to provide a description and background for their projects.

### Complexes of sheaves
**Leader: Keller VandeBogert (Notre Dame)**

### CYTools
**Leaders: Liam McAllister (Cornell) and Mike Stilmman (Cornell)**

### Derived categories of CY complete intersections and singularity categories

**Leader: Michael Brown (Auburn)**

### GL Invariants
**Leader: Hunter Simper (Utah)**

### Number fields
**Leader: Karl Schwede (Utah)**

### Radical algorithms
**Leader: David Eisenbud (Berkeley)**

The goal of our group will be to create a package to implement and benchmark the algorithms described in sections 3-10 of the attached short paper by Craig Huneke. It would be important for the members of the group to have read the paper, at least in first approximation, in advance of our meeting.

["Finding nilpotents with Wolmer Vasconcelos" by Craig Huneke](https://drive.google.com/file/d/1MDETCXQCvF4k8Sg_EuaSCqNj3KUPIkkr/view?usp=sharing)

### Ruled Surfaces
**Leader: Devlin Mallory (Utah)**

## Toric Varieties
**Leader: Gregory G. Smith (Queen's)**

The general goal of the "toric variety working group" will be to improve the functionality of the existing NormalToricVarieties package.  Some specific ideas are detailed below. We hope to find tasks that appeal to everyone in the group—we will almost surely subdivide into smaller subgroups. Here are a few concrete features that should be implemented:
1. Provide a general constructor for a normal toric variety that takes a list of line bundles on some normal toric variety and returns a new normal toric variety representing the projectivization of the direct sum of line bundles.  This method should also construct the canonical toric morphism from the new toric variety to the underlying one; see Proposition 7.3.3. in Cox-Little-Schenck for more details.
2. Provide constructors for all smooth projective toric varieties having Picard rank 3 following Batyrev's paper "On the classification of smooth projective toric varieties"; see Theorems 5.7 and 6.6.
3. Provide better methods for working with linear series on projective toric varieties.  One should be able to compute the homogeneous coordinate ring of the associated image in projective space (and the corresponding projective variety) easily and efficiently.  For an equivariant linear series, one should also be able to obtain the corresponding toric morphism easily.
4. Provide methods for constructing the toric morphisms associated to faces in the nef cone for a projective toric variety; see Subsection 15.4 in Cox-Little-Schenck.

Are their other routines that would facilitate your personal research activities?  Are there features that would make using this package more convenient?
