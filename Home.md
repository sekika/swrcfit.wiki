# swrcfit wiki

## Features in [developing code](https://github.com/sekika/swrcfit)
* [[Drawing graph with gnuplot]]
* Read $HOME/.swrcfitrc and ./setting.txt first
* Multiple setting files (up to 3)
* Simple output mode

## Question
* [Here](https://github.com/sekika/swrcfit/issues?q=is%3Aissue+label%3Aquestion)

## Issue
### Supressing CONVERGENCE NOT ACHIEVED
* UNSODA 4800 (Loam) with bimodal model:  CONVERGENCE NOT ACHIEVED! in DB model. How to supress output? In the SWRC Fit web, the output was commented out. [This trick](http://stackoverflow.com/questions/8260619/how-can-i-suppress-the-output-of-a-command-in-octave) did not work.
* Maybe just to edit the source code of [leasqr.m](http://sourceforge.net/p/octave/optim/ci/default/tree/inst/leasqr.m). Removing the following line from leasqr.m (`grep -v "CONVERGENCE NOT ACHIEVED"`) is a final resort.
```
 if (~cvg) disp(' CONVERGENCE NOT ACHIEVED! '); endif
```
* Or simply invoking swrcfit with `swrcfit filename | grep -v CON` would be enough.
