At [9m55s](https://www.coursera.org/learn/machine-learning/lecture/olRZo/unsupervised-learning) the Cocktail Party algorithm is given, as a MATLAB/Octave expression:

    [W, s, v] = svd((repmat(sum(x.*x, 1), size(x, 1), 1) .* x) .* x')

The equivalent Python is:

    from scipy.linalg import svd
    from numpy import size, sum, multiply, tile, transpose
    W, s, v = svd(multiply(multiply((tile(sum(multiply(x, x), 0), (size(x, 0), 1))), x), transpose(x)))

Note: x must be of shape (16,1) not (16,).

For example, this creates an equivalent matrix to a Matlab `16 1` matrix:

    x = np.random.randn(16, 1)                   

However this is not the same as:

    x = np.random.randn(16)

This produces a np.array that is treated like a row vector. You can call `reshape(x, (16, 10))` to create a new view of `x` that has shape `16 1`.
