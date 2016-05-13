# Data Dependence Analysis in GridTools

A multistage stencil is a sequence of stages (internally dubbed ESFs). Each ESF is (basically) made of a stencil operator and a list of placeholders. Each placeholders is associated to the arguments in the arg_list of the stencil operator positionally, that is, as it would happen if the placeholders were passed to the stencil operator according to the arg_list. The arg_list lists accessors, and each accessor have an extent.

