The feature of [SWRC Fit](https://github.com/sekika/swrcfit/) to draw graph with gnuplot is under development. It is now only available in the developing code available from github master repository. It requires that octave is installed in your system so that gnuplot can be properly used.

## Cheking if gnuplot is properly installed
In your Octave shell, type
```
plot(sqrt(0:100))
```
and see if you can see a figure of y=x^(1/2) from x=0 to 100. If you can see it, it is properly installed and you can use the plot feature of swrcfit. If you cannot, there are 3 possibility.

1. Gnuplot is not installed in your system.
2. Octave is not installed to use gnuplot.
3. Environmental variable is not set to use proper terminal.

For example, when you install octave on Mac with homebrew, environmental variable GNUTERM should be set (confirm by typing `brew cat octave | grep GNUTERM`).

I am not verifying all the possible environment. If you have information on installing octave to use gnuplot, please add information directly here.

## Setting of plot
Setting of plot can be written in the setting file.
