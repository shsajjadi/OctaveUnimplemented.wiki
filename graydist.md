# Gray Weighted Distance transform GWD of image.

### Installation
Use the following command to build graydist.oct :
> >mkoctfile graydist.cc


### Usage

    T = graydist(I, mask)
    T = graydist(I, C, R)
    T = graydist(I, ind)
    T = graydist(___, method)

The image I can be a multidimensional array of non negative values.

The seed points can be provided in three ways:

- mask: 
A logical matrix with the same size as I that true values correspond to seed points
- C, R: 
Indexes of columns and rows of the seed points
- ind: 
Linear indexes


The return value T is a gray level image where the value of each point corresponds
 to its shortest distance to the provided seed points. If 'P' is the path between points 'a' and 'b'
the gray weighted distance corresponds to the surface area estimation under the path[1].

The cost of each step in GWD is computed as:

`0.5 * (I(p) + I(q)) * SpatialDistance(pq)`

where  I(x) is the gray value of the point x and SpatialDistance(pq) shows the spatial
distance between points p and its neighbor q.
SpatialDistance differs based on the chosen distance metric _method_ that is one of "chessboard"(default)| "cityblock" | "quasi-euclidean". In a 2D image the spatial distance between the center pixel p and its 8 neighbors is computed as:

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
sq2 1  sqt
</pre>

   where sq2 is equal to `sqrt(2)` .

The type of T is double if the type of I is double. For other input types the type of output is single.

[1] Fouard C., Gedda M. (2006) An Objective Comparison Between Gray Weighted Distance Transforms and Weighted Distance Transforms on Curved Spaces. In: Kuba A., Nyúl L.G., Palágyi K. (eds) Discrete Geometry for Computer Imagery. DGCI 2006. Lecture Notes in Computer Science, vol 4245. Springer, Berlin, Heidelberg.