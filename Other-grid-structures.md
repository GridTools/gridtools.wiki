# Other grid structures

[[Prototype code]]

(code example in https://gist.github.com/mbianco/8354b83d901939c42019 )

A _grid_ is the representation of the space where the dehinition of the problem is. The grid is in general a graph. The topology of the graph is a key element in the performance of a stencil application (we define a stencil here as a function of a node and a neighborhood of it a certain size). If the grid is completely _unstructured_ then the graph has to be represented using one of the general graph representations such as adjacency list. If the graph has a structure, there may be a more compact way of representing it. What we are interested in is a hierarchy of types of representations of increasing complexity (_a la_ Kolmogorov). We are especially interested in graph in which the description of the neighborhood of a node can be described by very short descriptions. There are two examples below here in the figure. In the first one, the regular multidimensional array, the neighborhood of a node can be described using the strides along the dimensions, which turns out to take a constant amount of information (well, actually it should take takes O(D^2 log n), D is the number of dimensions (if we don't take it a constant), and n is the size of the dimensions, but for us it will be contained in a `int`). In the second example, we need one stride and a bit computed from the node identifier to determine if the neighborhood is oriented upward or downward. It should be noted that the bit required from the node ID must be computed by the node ID. In the case of multidimensional array this is not necessary, so it seems the triangular grid is on another complexity class, so to speak, and seems to require a different interface to iterate through the neighbors of a node. The example should show this.

In the worst case, the neighborhood of a node must be described with the full adjacency list for each node, which imply a complexity (for each node) proportional to the number of neighbors. The latter cases represent, I argue, would be declared _unstructured grids_ in our context, in which we are interested in _structured stencil computations_ (block structured computations will be defined from these ones).

![Conventions](https://github.com/eth-cscs/gridtools/blob/master/docs/diagrams/Structures/Slide1.PNG)

In the figure above we can see two examples in which the nodes of the graph are stored in a linear array even though we are storing a logical 2D array or a grid made of triangles. Given the index of a node in the 2D array case, we can access the neighbors using some offsets that depend only on the dimensions of the grid, as a function like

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

This is a 3D example, in which each node has 6 neighbors, and based on the neighbor index it will pick a proper offset to provide in the output (if the indices are provided in sequence as 0, 1, 2, 3, 4, 5 then the output will be 1, -1, a, -a, b, -b, where 'a' and 'b' are pre-computed values given to the class).

In the case of triangular grid example, the problem is slightly more complex, since the neighbors of a node depend on the node index. We actually need only a parity bit of the node, and we pass it, for instance as a sign value in the following code:

    struct triangular_offsets {
        int m_offset[3];
        static const int n_neighbors = 3;
        triangular_offsets(int a) {
            m_offset[0] = 1;
            m_offset[1] = -1;
            m_offset[2] = a;
        }
    
        int offset(int neighbor_index, int sign) const {
            return sign*m_offset[neighbor_index];
        }
    };

This argument has to be passed from outside, and this seems to indicate that this function has an intrinsic higher complexity that the previous one. Now the question is: can we design a generic infrastructure to be able to specify pairs of storages and structures in order to have clean interface to run stencil applications on different structures?