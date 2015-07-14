# Table of contents
* The necessity of map-reduce
* * Example
* The interface
  * The evaluator `eval`
  * Evaluator arguments
  *  Interfaces to create `on_neighbors_impl`
     * `on_neighbors`
     * `on_cells` and `on_edges`
     * `Accessor::neighbors`
     * An additional interface
  * Example


The structure of the computation is like the cosmo-like stencil structure. There is a part specifying stencil operators and a part that specify the computation. The computation is specified with the same interface as the cosmo-like stencils (potentially with different performance related keywords if they will not apply, like caches and such). So the stencil operator it the main part that changes from the cosmo-like part.

The stencil operator is made of two parts: 1) the description of the interface and declaration of the names of the accessors, 2) the operator _body_. Here an example. After I will describe the specific interface for the accessor used to iterate on neighbors.

# The necessity of map-reduce
When iterating on neighbor values, a final result is computed by mean of a (associative and most likely commutative) reduction operation. When iterating on neighbors of neighbors, the computation is slightly different. There will be reductions on value at the bottom, like in the previous case. The results of these reductions are values that are associated to the location type from which the neighbors were accessed. These location types have fields associated with, and a _map_ function is used to combine the result of the reduction with those values.

For example: support we want to iterate, from a cell on field _X_ , to the neighboring edges of field _Y_, and from each of these edges to the corresponding neighboring cells of field _Z_. The first operation is, for each candidate edge in _Y_, access the neighboring cells in _Z_ run a reduction on cell values. Now, for each of those edges in _Y_ we have now a value which is the result of the reduction. Let's call that value _w_. The _map_ function will take the value in the corresponding place in _Z_ and _w_ and produce another value _v_, that will be reduced again to get a single result for the cell in _X_, that was our starting point.

## Example

```cpp
struct nested_stencil {
    typedef accessor<0, trapezoid_2D::cells> out;
    typedef accessor<1, trapezoid_2D::cells> in;
    typedef accessor<2, trapezoid_2D::edges> edges0;
    typedef accessor<3, trapezoid_2D::edges> edges1;

    template <typename GridAccessors>
    void
    operator()(GridAccessors /*const*/& eval/*, region*/) const {
        auto ff = [](const double _in, const double _res) -> double
            {
                return _in+_res+1;
            };
        auto gg = [](const double _in, const double _res) -> double
            {
                return _in+_res+2;
            };
        auto reduction = [](const double _in, const double _res) -> double
            {
                return _in+_res+3;
            };

        eval(out()) = eval(reduce_on_edges(reduction, 0.0, 
             map(gg, edges0(), edges1::reduce_on_cells(ff, 0.0, in()))));
    }
};
```

I'm explaining the `accessor` intreface later, before I'll go into the mechanism to execute reductions on neighbors.

#The interface

## The evaluator `eval`
The _evaluator_ passed to the stencil operator body has two main interface, one to access the current value and another to access neighbors and executing reductions on them.

The interface to access values is quite simple:

```cpp
template <int Index, typename LocationType, typename Radius>
value_type& operator()(accessor<Index,LocationType,Radius> const& ) const;
```

The interface to access neighbors has two overloads, one for accessing direct neighbors and one for accessing neighbors of neighbors, recursively. The the interface to access a single accessor is needed just as an optimization/syntactic sugar. Here the prototypes:

```cpp
template <typename ValueType
          , typename LocationTypeT
          , typename Reduction
          , typename MapF
          , typename ...Arg0
          >
double operator()(on_neighbors_impl<ValueType
                                    , LocationTypeT
                                    , Reduction
                                    , map_function<MapF
                                                   , LocationTypeT
                                                   , Arg0...>> onneighbors) const {

template <typename ValueType
          , typename LocationTypeT
          , typename Reduction
          , int I
          , typename L
          >
double operator()(on_neighbors_impl<ValueType
                                   , LocationTypeT
                                   , Reduction
                                   , accessor<I,L>> onneighbors) const {
```

## Evaluator arguments
The overloads take one argument that is `on_neighbors_impl`. Their interfaces are as follow. **The user will not construct `on_neighbors_impl` directly. They are instantiated by user level interfaces**

```cpp
/**
    ValueType: the type of elements that will be returned by the 
               reduction operation on neighbors
    Accessor:  the accessor which is associated to a data field 
               and provide access to data
    Operation: the binary operation to compute the reduction 
               around neighbors, or a pair map-reduction if 
               iterating on neighbors of neighbors (i.e., Nested
               is not void)
    Nested:    if not void nor unspecified, it specify another 
               on_neighbors_impl to iterate over.
*/
template <typename ValueType, typename Accessor,
          typename Operation, typename Nested = void>
struct on_neighbors_impl {
    using accessor = Accessor;
    using function = Operation;
    using location_type = typename accessor::location_type;
    using value_type = ValueType;
    
    /** Require the reduction function and the initial value
        to accumulate result from
    */
    on_neighbors_impl(const function l, value_type value);
};

template <typename F1, typename F2>
struct make_mapreduce {
    using map_type = F1;
    using reduce_type = F2;
};

template <typename ValueType,
          typename Accessor,
          typename MapReduce, /* This should be of 
                                 type make_mapreduce */
          typename __NestedValueType, /* double `_` for indicating 
                                         this is not used directly
                                         here */
          typename __NestedAccessor,
          typename __NestedOperator
          typename __NestedNext>
struct on_neighbors_impl<ValueType,
                         Accessor,
                         MapReduce,
                         on_neighbors_impl<__NestedValueType,
                                           __NestedAccessor,
                                           __NestedLambda,
                                           __NestedNext> 
                        >
{
    using accessor = Accessor;
    using next_accessor = on_neighbors_impl<__NestedValueType,
                                            __NestedAccessor,
                                            __NestedLambda,
                                            __NestedNext>;
    using map_function = typename MapReduce::map_type;
    using reduce_function = typename MapReduce::reduce_type;
    using location_type = typename accessor::location_type;
    using value_type = ValueType;
    
    /** Both a map and a reduce functions are needed, as long
        as an initial value for the reduction
    */
    on_neighbors_impl(map_function m, reduce_function r,
                      next_accessor ng, value_type value);
    
    /** Returns the next on_neighbors_impl to proceed to the 
        next level of neighbors */
    next_accessor next() const;
};
```

## Interfaces to create `on_neighbors_impl`
To access neighbors, user can use different interfaces, which can be mixed in a same operator function and even in a same _stencil expression_ (new term?)

### `on_neighbors`

There are two overloads that take accessors or `on_neighbors_impl` instances generated by other calls.

```cpp
/** First option: Iterate over neighbors and a data field
    in the location type of the Accessor
*/
template <typename Accessor, typename Lambda, typename ValueType>
on_neighbors_impl<ValueType, Accessor, Lambda, void>
on_neighbors(Accessor, Lambda l, ValueType initial);

/** Second option: Iterate ober neighbors of neighbors applying 
                   the map function to the result of the neighbor 
                   reduction before applying the reduction on the values
*/
template <typename ValueType,
          typename Accessor,
          typename __Accessor,
          typename __Operation,
          typename __ValueType,
          typename Map,
          typename Reduce,
          typename __Rest>
on_neighbors_impl<ValueType,
                  Accessor,
                  make_mapreduce<Map, Reduce>,
                  on_neighbors_impl<__ValueType,
                                    __Accessor,
                                    __Operation,
                                    __Rest>
                 >
on_neighbors(Accessor, Map l, 
             on_neighbors_impl<__ValueType,
                               __Accessor,
                               __Operation,
                               __Rest> nested_guy,
             Reduce reduce, ValueType initial);
```

### `on_cells` and `on_edges`

These are very similar to the previous one, with the difference that a static assert will stop compilation if the Accessor location_type, is not the same as the one specified in the function name (either _cells_ for `on_cells` and _edges_ for `on_edges`).

Not showing code here, it's just the same as above with different function names.

### `Accessor::neighbors`

The accessor is defined as a class with three template arguments: 
* an integer index, to map accessors to data fields
* a location type, to indicate what location type the data field is referring to
* a radius, to indicate how many neighbors (recursively) will be accessed on the corresponding data field. This information will be used to determine temporary storage types and halo sizes. _Not implemented yet_.

```cpp
template <int I, typename LocationType, typename Radius>
struct accessor {
    using this_type = accessor<I, LocationType>;
    using location_type = LocationType;
    static const int value = I;
    
    ...
};
```

The `accessor` which is then bound to a data field, have interfaces to specify which values to access. In the cosmo-like stencils, the interface was quite rich, for instance you could have said `eval(accessor(+1, -1, 0))` to access to an offset. In this initial prototype, the accessor can only access directly the value he is over by an interface like `eval(accessor())`.

On the other hand, accessors can access neighbors and execute reductions (and maps) on neighbors. To access neighbor values the interface is

```cpp
template <typename ValueType, typename Lambda>
static
accessor<...>::on_neighbors_impl<ValueType, this_type, Lambda>
neighbors(Lambda l, ValueType initial) {
    return on_neighbors_impl<ValueType, this_type, Lambda>(l, initial);
}
```

The following is the interface to access neighbors of neighbors 
```cpp
template <typename ValueType,
          typename Map,
          typename Reduce,
          typename __ValueType,
          typename __Accessor,
          typename __Lambda
          typename __Nested>
static
on_neighbors_impl<ValueType
                  , this_type
                  , make_mapreduce<Map, Reduce>
                  , on_neighbors_impl<__ValueType, __Accessor,
                                      __Lambda, __Nested> >
accessor<...>::neighbors(Map l,
                         on_neighbors_impl<__ValueType,
                                           __Accessor,
                                           __Lambda,
                                           __Nested> nested_guy,
                         Reduce reduce,
                         ValueType initial);
```

### An additional interface
Additionally another interface is possible, which uses `operator()`. this is a shorter version of `accessor::neighbors`.

```cpp
    template <typename ValueType, typename Lambda>
    on_neighbors_impl<ValueType, this_type, Lambda>
    accessor<...>operator()(Lambda l, ValueType initial) const;
 
    template <typename ValueType,
              typename Map,
              typename Reduce,
              typename __ValueType,
              typename __Accessor,
              typename __Lambda>
    on_neighbors_impl<ValueType
                      , this_type
                      , make_mapreduce<Map, Reduce>
                      , on_neighbors_impl<__ValueType, __Accessor, __Lambda>
                      >
    accessor<...>::operator()(Map l,
               on_neighbors_impl<__ValueType, __Accessor, __Lambda> nested_guy,
               Reduce reduce,
               ValueType initial) const;
```

## Example

```cpp
struct stencil_on_edges_cells {
    typedef accessor<0, trapezoid_2D::cells> out;
    typedef accessor<1, trapezoid_2D::cells> in;
    typedef accessor<3, trapezoid_2D::edges> in_edges;

    template <typename GridAccessors>
    void
    operator()(GridAccessors /*const*/& eval/*, region*/) const {
        auto nested_reduction = [](const double _in, const double _res) -> double
            {std::cout << "#"; return _in+_res;};
        auto map = [](const double _in, const double _from_neighbors) -> double
            {std::cout << "."; return _in+_from_neighbors;};
        auto top_reduction = [](const double _in, const double _res) -> double
            {std::cout << "+"; return _in+_res;};

        /**
           Interface that do not check if the location types are correct
         */
        eval(out()) = eval(on_neighbors
                            (in_edges(), 
                             map, 
                             on_neighbors(in(), nested_reduction, 0.0), 
                             top_reduction, 0.0 ));

        /**
           This interface checks that the location types are compatible 
           with the accessors
         */
        eval(out()) = eval(on_edges
                            (in_edges(), map, 
                             on_cells(in(), nested_reduction, 0.0), 
                             top_reduction, 0.0));

        /**
           This interface cannot mistake the location types, since 
           they are incoded in the accessor types ones
         */
        eval(out()) = eval(in_edges::neighbors
                            (map, 
                             in::neighbors(nested_reduction, 0.0), 
                             top_reduction, 0.0));

        /**
           You can mix interfaces!
         */
        eval(out()) = eval(in_edges()(map, 
                           in::neighbors(nested_reduction, 0.0),
                           top_reduction, 0.0));

    }
};

```