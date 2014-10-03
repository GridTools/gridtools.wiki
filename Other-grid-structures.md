# Other grid structures

(code example in https://gist.github.com/mbianco/61917f519b0b6925e931 )

A _grid_ is the representation of the space where the dehinition of the problem is. The grid is in general a graph. The topology of the graph is a key element in the performance of a stencil application (we define a stencil here as a function of a node and a neighborhood of it a certain size). If the grid is completely _unstructured_ then the graph has to be represented using one of the general graph representations such as adjacency list. If the graph has a structure, there may be a more compact way of representing it. What we are interested in is a hierarchy of types of representations of increasing complexity (_a la_ Kolmogorov). We are especially interested in graphs which structure can be described with a constant number of bits, or slightly more, such as a logarithmic number of bits of the graph size (number of nodes). Other representations, I argue, would be declared _unstructured_ in our context of _structured stencil computations_ (block structured computations will be defined from these ones).

![Conventions](https://github.com/eth-cscs/gridtools/blob/master/docs/diagrams/Structures/Slide1.PNG)

In the figure above we can see two examples in which the nodes of the grap are stored in a linear array even though we are storing a logica 2D array or a grid made of triangles. Given the index of a node in the 2D array case, we can access the neighbors using some offsets that depend only on the dimensions of the grid, like a function like

    struct neighbor_offsets {
        int m_offset[3];
        static const int n_neighbors = 6;
        neighbor_offsets(int a, int b) {
            m_offset[0] = 1;
            m_offset[1] = a;
            m_offset[2] = b;
        }

        int offset(int neighbor_index) const {
            return (neighbor_index&1)?m_offset[neighbor_index>>1]:-m_offset[neighbor_index>>1];
        }
   };

