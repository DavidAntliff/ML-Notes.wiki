## Numpy Arrays vs Matrices

Numpy arrays are [recommended](https://docs.scipy.org/doc/numpy-dev/user/numpy-for-matlab-users.html#array-or-matrix-which-should-i-use) over Numpy matrices, however there some aspects to be aware of.

### Shape (R,) vs (R, 1)

Numpy arrays are by default simpler than matrices, and it is not uncommon to have an array with shape (R,). Unfortunately this can cause problems when treating the array as a matrix, as it is not considered an equivalent shape to (R,1). You can use `np.reshape()` to create a new view of the array that is of shape (R,1).

[Discussion](https://stackoverflow.com/questions/22053050/difference-between-numpy-array-shape-r-1-and-r).

This is particularly relevant to functions such as `np.ones(k)` that return an array of shape (k,) and will typically need to be reshaped to (k, 1) to be usable with other arrays.

A parameter of `-1` can be used with `np.reshape()` to automatically detect existing lengths along a dimension:

    np.reshape(np.ones(3), (-1, 1))  # creates array of shape (3,1)

### Joining Arrays

There are several functions for joining arrays in numpy, and none are quite as simple as MATLAB.

* `np.stack((X, Y), axis)` requires both `X` and `Y` to be identical shape. The resulting array has a new dimension. This is probably not what you want.
* `np.vstack((X, Y))` and `np.hstack((X, Y))` are deprecated specialisations of `np.stack()`.
* `np.concatenate((X, Y), axis)`  requires that `X` and `Y` have the same length along the concatenation axis.
* `np.c_[X, Y]` adds `Y` as new columns to `X`. Both arrays must have the same length along the row axis.
* `np.r_[X, Y]` adds `Y` as new rows to `X`. Both arrays must have the same length along the column axis.

## Standard Deviation

MATLAB's `std()` function uses the _unbiased_ estimator (N-1) whereas `np.std()` uses the _biased_ estimator by default (N). To make them equivalent (unbiased), use `np.std(X, ddof=1)`.