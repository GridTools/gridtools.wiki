# Other grid structures

A _grid_ is the representation of the space where the dehinition of the problem is. The grid is in general a graph. The topology of the graph is a key element in the performance of a stencil application (we define a stencil here as a function of a node and a neighborhood of it a certain size). If the grid is completely _unstructured_ then the graph has to be represented using one of the general graph representations such as adjacency list. If the graph has a structure, there may be a more compact way of representing it. What we are interested in is a hierarchy of types of representations of increasing complexity (_a la_ Kolmogorov). We are especially interested in graphs which structure can be described with a constant number of bits, or slightly more, such as a logarithmic number of bits of the graph size (number of nodes). Other representations, I argue, would be declared _unstructured_ in our context of _structured stencil computations_ (block structured computations will be defined from these ones).

![Conventions](https://github.com/eth-cscs/gridtools/blob/master/docs/diagrams/Structures/Slide1.PNG)

