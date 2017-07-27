## Numpy Arrays vs Matrices

Numpy arrays are [recommended](https://docs.scipy.org/doc/numpy-dev/user/numpy-for-matlab-users.html#array-or-matrix-which-should-i-use) over Numpy matrices, however there some aspects to be aware of.

### Shape (R,) vs (R, 1)

Numpy arrays are by default simpler than matrices, and it is not uncommon to have an array with shape (R,). Unfortunately this can cause problems when treating the array as a matrix, as it is not considered an equivalent shape to (R,1). You can use `np.reshape()` to create a new view of the array that is of shape (R,1).

[Discussion](https://stackoverflow.com/questions/22053050/difference-between-numpy-array-shape-r-1-and-r).

This is particularly relevant to functions such as `np.ones(k)` that return an array of shape (k,) and will typically need to be reshaped to (k, 1) to be usable with other arrays.

A parameter of `-1` can be used with `np.reshape()` to automatically detect existing lengths along a dimension:

    np.reshape(np.ones(3), (-1, 1))  # creates array of shape (3,1)

This is a common source of problems in Python code and care needs to be taken to ensure the correct array dimension is used. Getting it wrong isn't always obvious either.

Another trick to add a dimension is to use:

    v = np.array([1, 2, 3, 4])  # shape (4,)
    v[:, None]  # shape (4,1)

#### Column Vectors

The easiest way to write a column vector literal is to use this form:

    >>> col_vec = np.array([[ 1, 2, 3, 4]]).T
    >>> col_vec
    array([[1],
           [2],
           [3],
           [4]])

Alternatively, using the `[:, None]` trick:

    >>> col_vec = np.array([1, 2, 3, 4])[:, None]

### Joining Arrays

There are several functions for joining arrays in numpy, and none are quite as simple as MATLAB.

* `np.stack((X, Y), axis)` requires both `X` and `Y` to be identical shape. The resulting array has a new dimension. This is probably not what you want.
* `np.vstack((X, Y))` and `np.hstack((X, Y))` are deprecated specialisations of `np.stack()`.
* `np.concatenate((X, Y), axis)`  requires that `X` and `Y` have the same length along the concatenation axis.
* `np.c_[X, Y]` adds `Y` as new columns to `X`. Both arrays must have the same length along the row axis.
* `np.r_[X, Y]` adds `Y` as new rows to `X`. Both arrays must have the same length along the column axis.

## Standard Deviation

MATLAB's `std()` function uses the _unbiased_ estimator (N-1) whereas `np.std()` uses the _biased_ estimator by default (N). To make them equivalent (unbiased), use `np.std(X, ddof=1)`.

## Equivalence to fminunc

The [`fminunc`](https://octave.sourceforge.io/octave/function/fminunc.html) function in Octave performs the Broyden-Fletcher-Goldfarb-Shanno algorithm, which is (almost) equivalent to [`fmin_bfgs`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.fmin_bfgs.html#scipy.optimize.fmin_bfgs) in SciPy.

A notable difference is that the Octave function takes a function pointer to a function that returns both the cost and the gradient. The SciPy function requires separate functions. See example [here](https://github.com/DavidAntliff/ML-Notes/blob/master/ex2/ex2.py#L130). Closures or the `args` parameter can be used to provide the training set data to the function. In particular, be careful that the theta array is handled correctly - it is passed to these functions in (N,) format, and the gradient is also returned in (N,) format.

### Slicing using arrays

Numpy performs 2D array (matrix) slicing differently to Octave. For example, in Octave, you can do this:

    >> A = eye(4);
    >> A(2:3, 2:3) = 2 * ones(2, 2)
    A =
    
      1  0  0  0
      0  2  2  0
      0  2  2  0
      0  0  0  1

But indexing by arrays in numpy selects the diagonal instead:

    >>> A = np.eye(4)
    >>> A[np.arange(4), np.arange(4)]
    array([ 1.,  1.,  1.,  1.])

One way to handle this is to use an [open mesh](https://docs.scipy.org/doc/numpy/reference/generated/numpy.ix_.html):

    >>> ix = np.ix_(np.arange(4), np.arange(4))
    >>> A[ix]
    array([[ 1.,  0.,  0.,  0.],
           [ 0.,  1.,  0.,  0.],
           [ 0.,  0.,  1.,  0.],
           [ 0.,  0.,  0.,  1.]])

Then the assignment can be implemented as:

    >>> ix = np.ix_(np.arange(1, 3), np.arange(1, 3))
    >>> A[ix] = 2 * np.ones((2, 2))
    >>> A
    array([[ 1.,  0.,  0.,  0.],
           [ 0.,  2.,  2.,  0.],
           [ 0.,  2.,  2.,  0.],
           [ 0.,  0.,  0.,  1.]])

[More info](https://stackoverflow.com/a/30020227/143397).

### Norm

Octave (and MATLAB) use the L2 Norm by default (Largest Singular Value) whereas numpy [defaults](https://docs.scipy.org/doc/numpy/reference/generated/numpy.linalg.norm.html) to using the Frobenius norm on matrices (and vectors, even through the docs say otherwise). To ensure numpy uses the same L2-norm calculation:

    np.linalg.norm(X, ord=2)
