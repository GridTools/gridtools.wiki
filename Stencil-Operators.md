# Stencil Operators

*Stencil operators* are the equivalent of _functors_ in regular C++
 code, or they may be considered to be the _GridTools functions_. They
 are assumed to have no side-effects. As fuctions they have an
 _interface_ and an _implementation_. The interface informs both the caller,
 on the order and types of arguments that have to be passed to it, and
 the implementation, on the names and types of the symbols available
 to it.

The stencil operator specifies the computation to be performed in each
point in the [Iteration Space](iteration space) of the stencil
computation (see [stencil composition documentation]). In the
implementation, a point of the [Iteration Space](iteration space) at
which the stencil operator is called is referred to as *point of
evaluation*.

A stencil operator is a `class`, or a `struct`, with the following
public properties:

- A list of *accessors types* that are associated to the
  [Data Field](data field)s the stencil operator will access in its
  implementation.
- An `arg_list` listing all the accessors types defined above
- A set of *static template member functions* named `Do`, also
  referred to as _`Do` methods_. To run on GPUs the function should
  also be a [GT_FUNCTION](`GT_FUNCTION`).

See the [Stencil Operators#Example](end of this Section for an example).

## Stencil Operator Interface

### Accessor type

There are two kind of accessors: regular and _global_. Regular
accessors, or simply *accessors*, indicate an access to a
regular [Data Field](data field) of a grid. *global accessors* indicates that the
data to be referred does not participate in the iteration and always
_point_ to a same *read only* datum to be used in the operator.

An *accessor type* is a `using` statement with this form

```c++
using name = accessor<I, intent, [location_type,] extent, N>;
```
or
```c++
using name = global_accessor<I>;
```

- `name` is the name associated to the accessor and will be used in the
  implementation of the stencil operator. *Note:* _accessors names are
  technically optional, since their types can be substituted in all
  occurrences of their names. It is anyway part of the GridTools syntax,
  since a version not using them would be largely unreadable and very
  difficult to manage._

- `I` is an integer index. The indices of the accessors in a given
  stencil operartors *must* be ranging from 0 to N-1, where N is the
  number of accessors used by the stencil operator. No index can be
  replicated. If these rules are not followed the compilation
  fails. This is the last argument provided to global accessors.

- `intent` indicates the type of access the stencil operator makes to
  the data associated to the accessor. Possible extents are
  -- `enumtype::in` to specify *read-only* access
  -- `enumtyoe::inout` to specify *read-write* access. The `extent`
  for `inout`must be made of all zeros (see next points)

- `location_type` indicate in which location the accessor is assumed
  to access data. This is only needed when using *irregular grids* and
  cannot be specified for regular grids. Reference to
  [Irregular Grids](irregular grids documentation) for further
  details.

- `extent` defines the maximum offsets at which the implementation
  will access data around the point of evaluation. Extents are
  templates that takes a list of pairs of integer numbers. Every pair
  identify a dimension of the iteration space. The first number (<=0)
  indicates the offset in the direction of *decreasing* indices (also
  called *minus direction*), while the second (>=0) indicates the
  offset in the direction of *increasing* indices (also called *plus
  direction*). For example `extent< -1,1, 0,2, -2,1 >` specifies an
  access of one element in the direction of decreasing indices (-1)
  and one in the direction of increasing indices (+1) in the first
  dimension; two elements in the plus direction (+2) and no elements
  in the minus direction (0) in the second dimension, and finally two
  elements in the minus direction and one in the plus for the third
  dimension. All the numbers are *defaulted to 0*, so that `extent<>`is
  a valid extent. `extent<>` is also the default extent of an accessor
  and can be omitted if the last template argument takes also the
  default value (see next point). *Note:* _An extent with smaller
  offsets that the ones the implementation is using will result in a
  runtime error, while extents bigger that the one actually accessed
  by the implementation will result in performance loss._

- `N` identifies the number of dimensions of the [Data Field](data
  field). By default this value is set to 3. *Note:* _See
  [Advanced Access Specification](Advanced Access Specification) for
  more techniques to access data into a data field, especially of
  there are more that 3 dimensions._

### arg_list
The `arg_list` is a `using` statement like the following

```c++
using arg_list = accessor_list< _accessors_ >;
```

where `_accessors_` is a comma separated list of all the accessors
specified before. *Note:* _this is necessary since C++ cannot infer
what types have been defined as accessors._

### Do method
  The `Do` methods takes two(2) arguments, the
  type of the first one is the template type and it is usually called
  `Eval`. The second argument of the `Do` is a *vertical region*,
  discussed in ???. Multiple versions of the `Do` can be defined in
  the same stencil operator with different vertical region. *Note:*
  _there cannot be a _gaps_ in the vertical regions of a given stencil
  operator. If an operator is not defined in a given region, which is
  in the middle of other regions used, then it must be defined anyway
  and left empty._

## Example

```c++
    struct flx_function {

        using out = accessor< 0, enumtype::inout >;
        using in  = accessor< 1, enumtype::in, extent< 0, 1, 0, 0 > >;
        using lap = accessor< 2, enumtype::in, extent< 0, 1, 0, 0 > >;

        using arg_list = accessor_list< out, in, lap > arg_list;

        template < typename Evaluation >
        GT_FUNCTION static void Do(Evaluation const &eval, x_flx) {
            eval(out()) = eval(lap(1, 0, 0)) - eval(lap(0, 0, 0));
            if (eval(out()) * (eval(in(1, 0, 0)) - eval(in(0, 0, 0))) > 0) {
                eval(out()) = 0.;
            }
        }
    };
```

## Implementation

The implementation is specified in the body of the `Do` methods. The
stencil operators can have other member functions that can be called
from the `Do` methods. [Stencil-Operators#do-methods](The interface of
the `Do` methods) has been already discussed in the previous section.
In this Section we describe [Stencil-Operators#Using-eval](how data
can be accessed) and [Stencil-Operators#Calling-other-operators](how
other operators) can be called from within the `Do`'s body to perform
a computation.

## Using eval

## Calling other operators
