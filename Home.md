# The grid tools library

For a reference on the concepts page: [Conceptessihs](wiki/Concepts)

The main objective of the project is to design and develop a set of tools for PDE solvers on
grids typically used in atmospheric and geo-sciences. We plan to extend the class of
applications for which SteLLa has been designed. This will require the development of a DESL
with some fundamental differences from SteLLa. The reason is not only that SteLLa embeds
some jargon that is COSMO specific, but also that some limitations, such as the vertical
dimension being un-partitioned, represent an impediment to the development of some of the latest
meteorological and climate modeling codes. We list below the main features of the new
envisaged redesign.

1. Eliminate the distinction SteLLa makes between stencil stages and stencil functions:
SteLLa provides two constructs to specify stencil computations: stencil stages, which are
bound to a set of inputs, and stencil functions, which behaves like regular functions to which
inputs are passed as arguments. (An example of this can be seen in the Laplace example in
secition 3.1.4, where the function needs to be wrapped into a stage in order to be used.)
Eliminating the distinction at library level (the user can still program in terms of stages if
desired) will require a unique way of handling data, thus simplifying the structure of the
library. This modification will allow the user code to be much more concise and easier to
understand.

2. Data access interfaces: Great attention will be given to the interfaces to data access,
which is performance critical. The aim in data access is to guarantee readability of the code
and efficiency of data access. Additionally supporting access control (R, W, RW), dynamic
offsets and indirect addressing will also be considered an early requirement.

3. Decomposition: SteLLa assumes that the vertical dimension (which has elements
disposed in contiguous memory locations) is not decomposed. In codes that investigate
physical systems much more isotropic than the atmosphere (e.g. computational fluid
dynamics), the “special” role of the vertical dimension is not present. The new grid tools
library will allow partitioning also the third dimension and thus the development and
experimentation of different partitioning strategies in the context of the same DSEL. This will
also allow using different memory layouts for the data.

4. Domain splitting: While removing the domain splitting from SteLLa will benefit COSMO,
(since this feature may be unnecessary as explained in the previous section), having
splitting in a general library is still a desired feature. The new tool will allow its users to
define their own sub-domains without using the jargon COSMO-specific currently used in
SteLLa. The plan is also to simplify the semantic associated with the sub-domains, thus
simplifying substantially the portion of the code associated with this feature, which is one of
the most complex parts in SteLLa.

5. Distributed memory integration: In contrast to SteLLa that focuses on single node
performance parallelizing the execution on multicore chips and GPUs, the new tool will
integrate more distributed memory constructs in its specification. At the moment, COSMO
uses the Generic Communication Layer (GCL) - developed by one of the Co-PIs of this
project - to perform the necessary communications for the distributed memory execution of
the code but it is not integrated into SteLLa. Experience has shown that the application
domain of stencils is tightly related to the prior communication (halo-update) and that
separating the two concepts can lead to error prone code. The plan is to make the new grid
tools library aware of domain decomposition, such that communication primitives would be
more tightly integrated with the grid tools library. However, the management of the
distributed memory will still be responsibility of the user. It would require runtime systems
and extremely sophisticated techniques to be able to make the new library oblivious to
distributed memory architectures (for instance it should analyze the code structure to
determine when data need to be exchanged: expression templates and static analysis of the
program would be thus necessary for optimal performance, making it very hard to compile a
complex code such as COSMO).

6. Boundary conditions: Given the generality of the new grid tools library, boundary
conditions need also to be generalized with respect to SteLLa, since they should be
specified for all boundaries (hence also in the vertical dimension) of the full application
domain, that can span multiple address spaces of a distributed memory computer. This also
will require integrating domain decomposition information into the new grid tools language.
Additionally, given the arbitrariness of boundary conditions definitions, the new tool will
support fully general boundary conditions by mean of user defined functions and conditional
execution.

7. Execution strategies: The new tool should provide multiple execution strategies to comply
with the different dependencies found in stencil applications. These execution modes will
include iterating along one direction and iterating in arbitrary order. Current SteLLa
implementation offers only the latter option. The specification of execution strategy will be
part of the DSEL provided by the tool.

8. Grids on a sphere: The medium/long term objective is the development of a set of tools for
structured and block-structured grids (where the grid is not structured but is composed of
structured portions). It is essential to design the library constructs keeping in mind the future
extensions. For this reason, it is essential to undergo a study of other data structures and
algorithms used in weather and climate codes, and potentially other application fields, to
provide a coherent environment for programming grid applications. The first target in this
respect is the study of global models using grids on a sphere. We would like to emphasize
that the final objective of the project is the development of a set of tools for structured grids
and block-structured grids, which may result in multiple libraries, whose interfaces will be as
uniform and interoperable as possible.

The new grid tools library will be developed following strictly modern software engineering princi
ples (unit testing, regression testing, defensive programming). Validation will be done both with
synthetic benchmarks as well as real test cases from applications. The latter will be chosen fro
m the current set of COSMO and ICON stencils and validated for functionality and performance.