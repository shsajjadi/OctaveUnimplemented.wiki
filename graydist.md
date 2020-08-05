# Compute gray weighted distance transform GWD of image.

### Usage

    T = graydist(I, mask)
    T = graydist(I, C, R)
    T = graydist(I, ind)
    T = graydist(___, method)

The image I can be a multidimensional array of non negative values.

The seed points can be provided in three ways:

- mask
A logical matrix with the same size as @var{I} that true values correspond to seed points
- C, R
Indexes of columns and rows of the seed points
- ind
Linear indexes


The return value T is a gray level image where the value of each point corresponds
 to its shortest distance to the provided seed points. If 'P' is the path between points 'a' and 'b'
the gray weighted distance corresponds to the surface area estimation under the path[1].

The cost of each step in GWD is computed as:

@`0.5 * (I(p) + I(q)) * SpatialDistance(pq)`