## Overview

### Introduction

- Bezier curves are entirely determined by a sequence of four points. Thus, we need not think about Bezier curves at all: we merely need to represent N sets of 4 two-dimensional points. (4 points for cubic Bezier curves, two-dimensional for being on the plane).

### Challenges

In no particular order:

1. It is important to note that N is variable. Ideally, we would like the data structure (and the network architecture) to accommodate arbitrarily large N.
2. The data structure must be small. E.g. the adjacency matrix scales as N^2, which is unacceptably large even for reasonable glyphs.
3. The data structure must resolve the "intersection problem". In a few words, the problem is that Bezier curves that intersect must have terminal control points that are _exactly the same_. This is more than just an exercise in pedantry, or some condition that is ideally but not necessarily satisfied: if such intersection control points are merely approximately equal, this will result in an unrenderable graphic (think of some ink-filling algorithm). Ideally, we would like the data structure to inherently resolve this problem.

### Lessons Learned

1. The "intersection problem" is only a problem for on-curve control points. We can tolerate some error in non-identical off-curve control points, since that merely results in a slightly different-looking glyph. Errors in the on-curve control point, however, can lead to unrenderable glyphs.
2. This means we can treat on- and off-curve control points differently! For example, consider a two-step generation process: first we generate the on-curve control points (with some special intersection properties), and then we generate the off-curve control points (which need not have any special intersection properties at all).
3. One data structure that captures this intersection information is the adjacency matrix. However, that is too large (scales as N^2). We should consider looking into other representations of discrete graphs. However, separate from just having this intersection information, we still need some way to force the _coordinates themselves_ to be equal.

## Example Data Structures

1. Adjacency matrix and coordinates (Nikola and Karol's).
    - Shape = [N, N, 3] (N = number of control points)
    - [:, :, 0] is the N x N adjacency matrix. Control points are "adjacent" if they belong to the same Bezier curve.
    - [i, :, 1] and [i, :, 2] are the x- and y-coordinates of the i'th control point, respectively.
    1. Too big, and scales quadratically with the number of control points. Notice the redundancy in this data structure: the coordinates are repeated along the second axis. Recall our discussion of "shunting" the main diagonal to the top, and how this was not possible due to counter spaces.
    2. But contains the adjacency matrix, which offers one resolution to the intersection problem.
2. Dense representation (with some lexicographical tagging?)
    - Shape = [3, N] (N = number of control points.)
    - [0, i] and [1, i] are the x- and y-coordinates of the i'th control point, respectively.
    - [2, i] is an integer indicating the intersection properties of the i'th control point... somehow???
    1. Not fleshed out entirely: specifying the intersection properties is _critical_.
3. Representation in terms of closed shapes (Curro's)
    - Shape = [M, 4N-1, 3]. (M = number of closed shapes, N = number of Bezier curves. We assume the last on-curve control point is the same as the first one.)
    - The 3 dim contains the (x, y) coordinates of the control points while the last element is binary for an end of shape signal.
    - A "T" for example would have all the but the first row of the first dimension contain 1s in the end of of shape signal to say there is only one shape.
    1. We can increasingly regularize in groups of 4 to punish complex shapes.
    2. We'd also regularize the number of shapes (M dim) since glyphs with 1 or 2 curves are most common.