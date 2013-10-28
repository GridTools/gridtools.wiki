## Introduction
This document introduces a prototype code used for the development of a new stencil library. The prototype is based on an interval concept, which allows the library user to split an axis of the stencil application domain into arbitrary intervals. Using these intervals it shall be possible to define interval specific stencil update functions.
The prototype uses splitters in order to sub-divide an axis. Splitters are ordered positions defined at compile-time. Note that splitters only define an order but not yet an absolute position. At runtime the splitters are placed at an absolute position, in between two axis positions. Due to this staggered placement it is easier to define loop direction independent intervals.
Given the splitters we define levels, which specify a position at an offset relative to a splitter. The offset is a small positive or negative integral value limited by a predefined maximum, e.g. 3. The zero offset is undefined as the splitters are not placed in between two axis positions.
Given two levels we define closed intervals, which specify a loop direction independent range on the axis. See Figure 1 for an example interval definition. Note that intervals are always defined in axis direction, meaning the “from level” is placed before the “to level” in axis direction.

[[images/image001.png]]

_Figure 1 splitters, levels and intervals_

Figure 1 shows an axis divided by three splitters and an interval spanning the range [5, 15]. Note that there are N * (N-1) / 2 intervals with N being the total number of levels. 
In order to simplify the implementation the prototype internally represents all levels using a unique integer index. 
Given a level (splitter and offset) we can compute an index as splitter times number of offsets per splitter plus offset index. The offset index is defined by a mapping of the offset values in a positive and continuous range, i.e. the offsets [-2, -1, 1, 2] are mapped to the offset indexes [0, 1, 2, 3]. 
Given an index we can compute a level by dividing the index by the number of offsets per splitter. The result corresponds to the level splitter while the remainder corresponds to the offset index which can be mapped back to a level offset.

Note that the FunctorDoMethods.cpp for test purposes converts an integer range into levels and back into indexes resulting in the following output:

`Index: 0        Level(0, -3)`

`Index: 1        Level(0, -2)`

`Index: 2        Level(0, -1)`

`Index: 3        Level(0, 1)`

`Index: 4        Level(0, 2)`

`Index: 5        Level(0, 3)`

`Index: 6        Level(1, -3)`

`Index: 7        Level(1, -2)`

`Index: 8        Level(1, -1)`

`Index: 9        Level(1, 1)`

`Index: 10       Level(1, 2)`

`Index: 11       Level(1, 3)`

`Index: 12       Level(2, -3)`

`Index: 13       Level(2, -2)`

`Index: 14       Level(2, -1)`

`Index: 15       Level(2, 1)`

`Index: 16       Level(2, 2)`

`Index: 17       Level(2, 3)`

`Index: 18       Level(3, -3)`

`Index: 19       Level(3, -2)`

## Interval Specific Do Methods

The stencil library user will define its update functions using functor objects with interval specific Do methods. The Do method overloads allow defining an interval specific update function for certain sub domains:

[[images/image002.png]]

_Listing 1 functors with interval specific Do method overloads_

Note that the functors in the listing define Do method overloads for boundary levels as well as for larger axis sub domains.
In order to avoid inconsistencies we define the following rules:
- The Do method intervals shall not overlap
- The Do method intervals shall be continuous, i.e. gaps are not allowed
As the Do method overloads are continuous we can use them in order to compute the loop bounds. Essentially we want to loop from the first Do method interval “from level” to the last Do method interval “to level”.

## Loop Interval Computation

Given one or more functors the loop interval computation prepares the stencil library loop execution. Figure 2 illustrates the loop interval computation algorithm, which computes a list of maximal size loop intervals such that there is a unique set of Do method overloads per loop interval. Using these loop intervals the actual loop execution is a simple iteration over all intervals, executing a nested loop over all functors for each interval. Thanks to the loop interval definition we can work with the same set of Do method overloads on the full loop interval.

[[images/image003.png]]

_Figure 2 loop interval computation algorithm (Do method overloads in black; computed loop intervals in red)_

Note that the algorithm assumes that it is possible to query all Do method overloads of a functor.
The loop interval computation performs the following steps:
1. Compute a Do method overload list for each functor
2. Compute a loop interval list using the functor Do method lists
3. Compute a vector of functor Do method overload pairs for every loop interval

## Do Method Overloads

In order to compute a list of all functor Do method overloads, we iterate over all intervals and store the ones which have a corresponding functor Do method overload. Additionally we can check if the functor follows our rules, i.e. the intervals do not overlap.
The Do method overload algorithm works on the following inputs:
- Functor – Functor object
- Axis – Maximal interval used for the Do method overload search
The following pseudo code  implements the Do method overload algorithm:
