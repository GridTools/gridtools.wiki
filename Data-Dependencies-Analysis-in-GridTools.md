# Data Dependence Analysis in GridTools

A multistage stencil is a sequence of stages (internally dubbed ESFs). Each ESF is (basically) made of a stencil operator and a list of placeholders. Each placeholders is associated to the arguments in the arg_list of the stencil operator positionally, that is, as it would happen if the placeholders were passed to the stencil operator according to the arg_list. The arg_list lists accessors, and each accessor have an extent. Each accessor has also an intent, which represents the use the stencil operator is going to make of the data, either read-only or read-write.

So, given an ESF we can associate to each placeholder an extent and an intent, simply by scanning the accessors in the arg_list of the ESF.

Consider the last ESF in a multistage computation. This will have one (or more) output accessors in the arg_list of the stencil operator, so one (or more) placeholders in the list. This output will be computed by accessing the inputs within the extents that are specified in the corresponding accessors. Now, let's move to the stage just before that. Some of its inputs may be used by the last stage as inputs. This means that those outputs must be computed in a set of points that will be consumed by the next stage.



