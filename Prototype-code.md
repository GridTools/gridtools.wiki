The structure of the computation is like the cosmo-like stencil structure. There is a part specifying stencil operators and a part that specify the computation. The computation is specified with the same interface as the cosmo-like stencils (potentially with different performance related keywords if they will not apply, like caches and such). So the stencil operator it the main part that changes from the cosmo-like part.

The stencil operator is made of two parts: 1) the description of the interface and declaration of the names of the accessors, 2) the operator _body_. Here an example. After I will describe the specific interface for the accessor used to iterate in neighbors.

```cpp
    struct stencil_on_edges_cells {
        typedef accessor<0, trapezoid_2D::cells, radius> out;
        typedef accessor<1, trapezoid_2D::cells, radius> in;
        typedef accessor<3, trapezoid_2D::edges, radius> in_edges;
        
        template <typename GridAccessors>
        void
        operator()(GridAccessors const& eval/*, region*/) const {
            auto nested_reduction = [](const double _in, const double _res) -> double
                {std::cout << "#"; return _in+_res;};
            auto map = [](const double _in, const double _from_neighbors) -> double
                {std::cout << "."; return _in+_from_neighbors;};
            auto top_reduction = [](const double _in, const double _res) -> double
                {std::cout << "+"; return _in+_res;};

            eval(out()) = eval(in_edges::neighbors(map, in::neighbors(nested_reduction, 0.0), top_reduction, 0.0));
        }
    };
```

## Accessor Intreface



