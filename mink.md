# k smallest elements.

### Installation
Use the following command to build mink.oct :
> mkoctfile mink.cc


### Usage

    B = mink(A, k)
    B = mink(A, k, dim)
    B = mink(___, 'ComparisonMethod', c)
    [B, I] = mink(___)

Partially sort and return _k_ smallest elements of _A_.

_A_ can be a multidimensional array.

If _dim_ is provided do computation along dimension _dim_ otherwise do along the first non singleton dimension.

_k_ should be non negative. If it is greater than or equal the size of the operating dimension full sort along the dimension.

If 'ComparisonMethod' is provided _c_ can be one of the following options:
  
- 'auto' (default)

If _A_ is complex compare elements using 'abs'. If _A_ is real do ordinary comparison. It is the default method.

- 'real'

If _A_ is complex compare elements using 'real' and for elements with equal real component use 'imag'. If _A_ is real do ordinary comparison.

- 'abs'

Use 'abs' for comparing both real and complex _A_ . In the case of complex _A_ for elements with equal absolute value use 'angle'.

In all of the methods 'nan' is assumed to be the greatest element and order of equal elements are preserved.

The return value _B_ contains the _k_ smallest elements that are sorted in ascending order.

If _I_ is requested it contains the indices of the sorted elements.