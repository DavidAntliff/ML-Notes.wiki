## Assertions

Assertions are useful for writing unit tests. Although it's possible to assert equality like this:

    assert(X == [1 ; 2 ; 3]);

This is unreliable when floating point numbers are involved. A direct way to compare two matrices within a tolerance `eps` (epsilon) is:

    assert(abs(X - [1 ; 2 ; 3]) < eps);

Where `eps` is typically `1e-4` or smaller depending on the tolerance required.

You could also use a drop-in function like [isalmost()](http://au.mathworks.com/matlabcentral/fileexchange/15816-isalmost?focused=5091040&tab=function).

## Colouring Multiple Plots

Using `hold on` allows multiple plots to be drawn on the same figure (axes). However the use of `hold on` disables automatic cycling of plot colours, resulting in each plot having the same colour:

    x = linspace(0, 2*pi, 100);
    hold on;
    for i = 1:10
      plot(x, sin(x / i), 'LineWidth', 2);
    end

[[images/colouring_multiple_plots_1.png]]

Of course colours can be manually specified with the format parameter, e.g. `-r` however this is problematic when programmatically drawing multiple plots.

Instead, a colormap and index can be used:

    col = hsv(10);
    x = linspace(0, 2*pi, 100);
    hold on;
    for i = 1:10
      plot(x, sin(x / i), 'LineWidth', 2, 'color', col(i,:));
    end

[[images/colouring_multiple_plots_2.png]]

## Plot Legend from Numerical Data

If you are iterating through an array of numerical values and creating plots for each one, it can be useful to combine varying colour with a useful plot legend. Unfortunately the default labels for a legend are 'dataX' which may not be very useful. Although labels can be specified manually, this is problematic when constructing plots programmatically.

Try this technique instead:

    values = [ 0.3 0.5 0.9 1.0 1.5]
    col = hsv(10);
    x = linspace(0, 2*pi, 100);
    i = 0;

    hold on;
    for k = values
      i = i + 1;
      plot(x, sin(x / k), 'LineWidth', 2, 'color', col(i,:));
    end

    legendCell = cellstr(num2str(values', '%-d'));
    legend(legendCell);

[[images/legend.png]]
