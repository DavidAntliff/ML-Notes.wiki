Sometimes it's useful to transfer data from Python to MATLAB/Octave or vice versa.

## Python to Octave

In some cases it is useful to copy data in Python to Octave. In Python, this data is likely to be in a `np.ndarray` (array) structure.

### Copy & Paste

You can use `x.tolist()` to print a Python numpy array in a format that can be pasted into the Octave REPL. However this only seems to work properly for one-dimensional arrays. Attempting to do this with matrices or multidimensional arrays does not work properly.

### Export & Import

This works for all numpy arrays. In Python, save the array to a file:

    np.savetxt('x.mat', x)

Then load into Octave with:

    x = load('x.mat')

In Octave 3.x, the `.mat` extension is implied if omitted. In some version of Octave 4.x the filename must be specified precisely. It's probably wise to be explicit and use the precise filename.

## Octave to Python

To export an Octave matrix to Python, first export it as a `.mat` file:

    save data.mat x -ascii

Then import into Python with:

    x = np.loadtxt('data.mat')
