# Concepts 

**Please refer to [Concept Diagrams](Concept Diagrams) since this page reflect the old wording**

## Field
- A multidimensional array that has 
  - Interfaces to access elements and offsets “around” a certain element
  - Static and dynamic offsets should be possible, even using different interfaces
- A coordinate system with an origin, maximum and minimum coordinates for each axis
- An element of a field is a reference (possibly const) to a value in the domain

## Domain
- A list of fields with same axis dimensions and origins 
  - re-sizing and re-targeting, im/ex-plicit, are possible
- Some of the fields are const
- An “element” of a domain is a list of references at same coordinates
- Some references are const (read only)
- A domain with a single non-const field is an elementary domain
- Interface to access fields at offsets

## Elementary Stencil Function
- A functor whose body uses the access interface for stencils (TBD)
  - Currently it is an “improper” functor since it uses `Do` methods instead of `operator()`
  - Probably there’s no reason to change this
- It is defined on elements of a domain
  - Context contains the list of references
- There are several ways of defining what this should look like depending on the design of other layers and we discuss this later

## Elementary Stencil
- The application (or the code to apply) an ESF to all the elements of a (elementary?) domain
- A dependence graph (DG) can be associated to an ES, that has to be enforced for correctness. 
  - If this is the case the domain is generally not elementary (sufficient condition)
  - The execution model implies a constrain on vertical dimension only

## Multi-Stage Stencils
- A list of ESs associated to a DG (a loop-nest). 
  - Even if the ESs are on elementary domains, a MSS can need a specific DG.
- The domain is the “merging” of the individual domains
- The DG and the order implied by the list defines a new DG whose nodes are elements of domain (list)
- Application order of ESFs can be rearranged (maintaining topological ordering in DG)
- There are no boundary condition operations nor communications needed to guarantee correctness of a MSS computation
- MSSs can pass information using temporaries

## Layout Maps
- Specifies the layout of multidimensional array in decreasing stride order
- Given a coordinates system `x,y,z`
- `layout_map<2,0,1>` The 1st dimension in decreasing stride is `y`, the 2nd is z, the 3rd is x

## Splitters and Levels
- A domain has axes, each axis could be partitioned with splitters
- We partition (for now) only the last dimension (in user coordinates)
- Splitters are integer ranges, each value specify a splitter relative to the others
- No coordinates are associated to the splitters, only relative order
- Splitters lie in between grid points
- Levels indicate grid points around a splitter (..., -3, -2, -1, 1, 2, 3, ...)
- An `axis` is a list of splitters
- A region is a pair of `(<splitter, level>, <splitter, level>)`
- Elementary Stencil Functions can have methods to be executed on specific interval of iteration spaces
- More details in [Splitters and Levels](Spitters)