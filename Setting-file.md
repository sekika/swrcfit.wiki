A sample setting file is included in the source package as `setting.txt`
([download](https://raw.githubusercontent.com/sekika/swrcfit/master/setting.txt)).
The file describes the default setting of the program; when setting
file is not specified, these default setting is used.

```
# Setting
```
The first line, "# Setting",  is a comment. It indicates that this
is a setting file. GNU Octave language ignores the rest of a line
following a sharp sign ("#").

```
mode = 1; # Unimodal model
# mode = 2; # Bimodal model
# mode = 3; # Unimodal and bimodal model
```
These lines are for setting of the mode of calculation.
When mode=1 (default), fitting of unimodal (BC, VG, and LN) models
are conducted. When mode=2, fitting of bimodal (DB and BL) models
are conducted, and when mode=3, both unimodal and bimodal models
are conducted. Therefore, if you write a setting file of
`mode = 2;`, bimodal models are used for fitting.

```
output_precision(5); # precision of the output
```
This line sets the precision of the ouput, i.e., the numbers of
[significant figures](http://en.wikipedia.org/wiki/Significant_figures)
to display. Default value is 5.

```
qsin = max(y); # initial value of qs
cqs=1; # cqs=1; qs is variable, cqs=0; qs is constant
```
These lines specify the variable &theta;<sub>s</sub>, the saturated
water content. In this program, &theta;<sub>s</sub> is shown as "qs".
Two parameters, qsin and cqs, controls how the program treats this
variable. qsin is the initial value of &theta;<sub>s</sub> and cqs
is a parameter which decides &theta;<sub>s</sub> is constant or
variable; when cqs is set as 0, &theta;<sub>s</sub> is treated as a
constant, and when cqs is 1, &theta;<sub>s</sub> is treated as a
variable. By default, initial value of &theta;<sub>s</sub>is set as
the maximum value of the soil water content, and it is set as a
variable, but it can be changed by editing this section. For example,
for setting &theta;<sub>s</sub> = 0.35 as a constant, write
`qsin=0.35; cqr=0;` in the setting file.

```
qrin = min(y); # initial value of qr
cqr=1; # cqr=1; qr is variable, cqr=0; qr is constant
# qrin=0; cqr=0; # For setting qr=0 as a constant
pqr=1; # pqr=1; qr >= 0, pqr=0; qr can be negative
```
These lines specify the variable &theta;<sub>r</sub>, the residual
water content. In this program, &theta;<sub>r</sub> is shown as "qr".
Three parameters, qrin, cqr and pqr, controls how the program treats
this variable. qrin is the initial value of &theta;<sub>r</sub>, cqr
is a parameter which decides &theta;<sub>r</sub> is constant or
variable; when cqr is set as 0, &theta;<sub>r</sub> is treated as a
constant, and when cqr is 1, &theta;<sub>r</sub> is treated as a
variable, and pqr is a variable which decides if the restriction of
&theta;<sub>r</sub> >= 0 is imposed. By default, initial value of
&theta;<sub>r</sub> is set as the minimum value of the soil water
content, and it is set as a variable with the restriction of
&theta;<sub>r</sub> >= 0, but it can be changed by writing a setting
file. For example, for seting &theta;<sub>r</sub> = 0 as a constant
value, write a setting file of `qrin=0; cqr=0;` (if you use the
distributed `setting.txt` file, remove # at the third line).
For setting &theta;<sub>r</sub> = 0.05 as a constant value, write
`qrin=0.05;` in the setting file. To disable the restriction of
&theta;<sub>r</sub> >= 0, write `pqr=0;` in setting file.

```
adv=0; # adv=1; advanced output; adv=0; normal output;
```

This line controls the output mode; the parameter adv defines how
the result is shown. The default value is adv=0, where only basic
information is shown (normal mode), and when it is changed to adv=1,
advanced information (correlation matrix and standard deviation) is
also shown as a result (advanced mode).

### New features in version 2.0

   From version 2.0, several new features are available.
   
The first feature is to draw graph. You can control if you draw a graph
on terminal or/and file, and how the graph look like, within the
setting file. Detail is described here:
https://github.com/sekika/swrcfit/wiki/Drawing-graph-with-gnuplot
   
The second feature is the option of simple output. It is controlled
with the option of
```
simple=0; # simple=1; simple output, simple=0; normal output
```
when simple=1 is set, the output is only numbers, without showing
variable names. It is therefore easy to call swrcfit from other program
and get the result to parameters.

The third feature is that swrcfit reads default setting files and
multiple setting files can also be specified. It reads setting files
in the order of

1. System default value
2. .swrcfitrc in user's home directory
3. setting.txt in current directory
4. 1st setting file specified with command line
5. 2nd setting file specified with command line
6. 3rd setting file specified with command line

The latter overwrites formers. You can write your preference in
$HOME/.swrcfitrc, and preference for special set of data files in a
directory in setting.txt, and these setting will be read without
specifying at command line parameters. You can specify up to 3 other
setting files in command line, so the usage is now

```
swrcfit DataFilename [SettingFile1] [SettingFile2] [SettingFile3]
```
For example, you can prepare a setting file pf `mode=2` in the file
name of `bimodal.txt`, and invoke the swrcfit specifying the
`bimodal.txt`. This way, you can select bimodal model only when you
want to, without rewriting setting file each time.
