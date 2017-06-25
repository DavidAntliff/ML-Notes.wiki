## Assertions

Assertions are useful for writing unit tests. Although it's possible to assert equality like this:

    assert(X == [1 ; 2 ; 3]);

This is unreliable when floating point numbers are involved. A direct way to compare two matrices within a tolerance `eps` (epsilon) is:

    assert(abs(X - [1 ; 2 ; 3]) < eps);

Where `eps` is typically `1e-4` or smaller depending on the tolerance required.

You could also use a drop-in function like [isalmost()](http://au.mathworks.com/matlabcentral/fileexchange/15816-isalmost?focused=5091040&tab=function).