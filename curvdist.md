# Weighted distance transform on curved space.

### Installation
Use the following command to build curvdist.oct :
> mkoctfile curvdist.cc


### Usage

    T = curvdist(I, mask)
    T = curvdist(I, C, R)
    T = curvdist(I, ind)
    T = curvdist(___, method)
    [T, idx] = curvdist(___)
    [T, idx, pred] = curvdist(___)

The image _I_ can be a multidimensional array of non negative values.

The seed points can be provided in three ways:

- mask: 
A logical matrix with the same size as I that true values correspond to seed points
- C, R: 
Indexes of columns and rows of the seed points
- ind: 
Linear indexes


The return value _T_ is a gray level image where the value of each point corresponds
 to its shortest distance to the provided seed points. The weighted distance on curved space corresponds to the length of the shortest geodesic path 'P' between points 'a' and 'b' [1].

The cost of each step differs based on the chosen distance metric _method_ that is one of "chessboard"(default) | "cityblock" | "quasi-euclidean".:

- "chessboard" <pre>
`abs (I(p) - I(q)) + SpatialDistance(pq)`
</pre>

- "cityblock" <pre>
`abs (I(p) - I(q)) + SpatialDistance(pq)`
</pre>

- "quasi-euclidean" <pre>
`sqrt ((I(p) - I(q))^2 + SpatialDistance(pq)^2)`
</pre>
  
   where  I(x) is the gray value of the point x and SpatialDistance(pq) shows the spatial distance between points p and its neighbor q.

SpatialDistance also differs based on the chosen distance metric. In a 2D image the spatial distance between the center pixel p and its 8 neighbors is computed as:

- "chessboard" <pre>
1 1 1
1 p 1
1 1 1
</pre>

- "cityblock" <pre>
inf 1  inf
1   p  1
inf 1  inf
</pre>

- "quasi-euclidean" <pre>
sq2 1  sq2
1   p  1
sq2 1  sq2
</pre>

   where sq2 is equal to `sqrt(2)` .

_idx_ is index of the nearest seed point.

_pred_ is the predecessor map. pred(a) is the predecessor of 'a' in the shortest paths tree (that starts from seed points). In other words 'a' is the nearest neighbor to pred(a). Its value in seed points is zero.

The type of _T_ is double if the type of _I_ is double. For other input types the type of output is single.

The type of _idx_ and _pred_ depends on the size of the image. For an image of size less than 2^32 it is 'uint32' .For larger images it is 'uint64'.

[1] Fouard C., Gedda M. (2006) An Objective Comparison Between Gray Weighted Distance Transforms and Weighted Distance Transforms on Curved Spaces. In: Kuba A., Nyúl L.G., Palágyi K. (eds) Discrete Geometry for Computer Imagery. DGCI 2006. Lecture Notes in Computer Science, vol 4245. Springer, Berlin, Heidelberg.