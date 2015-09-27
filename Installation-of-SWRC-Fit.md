This is installation instruction for [SWRC Fit](http://swrcfit.sourceforge.net/) version 2.0 and higher. For version 1.3 and before, refer to older [[user's manual]].

## Installation for each OS

### Windows
1. Install [cygwin](https://www.cygwin.com/)
2. While installing cygwin, [choose cygwin packages](https://cygwin.com/cygwin-ug-net/setup-net.html#setup-packages) of `octave`, `octave-optim`, `gnuplot`, `make` and `wget`.
3. Run cygwin. [Terminal emulator](http://en.wikipedia.org/wiki/Terminal_emulator) of [mintty](https://code.google.com/p/mintty/) starts. This is where you proceed rest of the installation and running process.
4. In the terminal, download the [latest release of swrcfit](https://github.com/sekika/swrcfit/releases) by `wget (URL of the latest source code of tar.gz)`. Then `tar xfvz (downloaded file)`, `cd (directory of the unpacked package)`, and `./configure; make install`. You can run this entire 4th step by
```
wget http://seki.webmasters.gr.jp/swrc/install.txt; sh install.txt
```

Check if swrcfit is properly installed with `swrcfit swrc.txt` in the
directory of the downloaded archive.

For [[drawing graph with gnuplot]], you have to
[set up Cygwin/X](http://x.cygwin.com/docs/ug/setup.html) and run `startx` or
`startxwin`.

### Mac OS X
1. Read [requirement for homebrew](https://github.com/Homebrew/homebrew/blob/master/share/doc/homebrew/Installation.md#requirements) and install [Xcode](https://itunes.apple.com/us/app/xcode/id497799835).
2. Install [Homebrew](http://brew.sh/).
3. Check if Java is installed on your system by running this command in [terminal](https://en.wikipedia.org/wiki/Terminal_(OS_X)): `java -version`. If you get the message `java: command not found`, [download the latest version of Java](https://www.java.com/download/) and install it, because Octave requires Java.
4. Run this command in terminal: `brew tap homebrew/science; brew install swrcfit`

After installation of swrcfit with homebrew, you can always upgrade to the latest version by `brew update; brew upgrade`.

For [[drawing graph with gnuplot]], you must set the environment variable GNUTERM. You can choose from x11, qt and aqua. Set `GNUTERM=qt` for example.

### Linux
Install octave, octave-forge or octave-optim and gnuplot with
[package manager](http://en.wikipedia.org/wiki/Package_management_system)
that you are using.

|Distribution |Install|
|-------------|-------|
|Debian, Ubuntu and other Debian-based ditributions| aptitude install octave-optim|
|Fedora       | yum install octave-forge gnuplot|
|Gentoo       | emerge --sync; emerge gnuplot; emerge octave; emerge octave-forge|

Download the [latest release of swrcfit](https://github.com/sekika/swrcfit/releases),
unpack the archive, and in the archive run
```
./configure; sudo make install
```

Check if swrcfit is properly installed by `swrcfit swrc.txt` in the
directory of the downloaded archive.

## Further information
### GNU Octave and required packages

   SWRC Fit is written in GNU Octave, and therefore GNU Octave should be installed in the system. GNU Octave is a high-level language, primarily intended for numerical computations, available for downloading from the GNU Octave Website (http://www.gnu.org/software/octave/). The installation instructions are given in the Website. If you are using cygwin on Windows or some package manager, please install octave with it. GNU Octave works on various operating systems including Windows, Mac OS X, Linux and OS/2.

After installing GNU Octave, some necessary packages for running SWRC Fit, `leasqr.m` and `dfdp.m` and several other files which are used from these files should be installed from the octave-forge package (http://octave.sourceforge.net/). From octave shell, these files can be installed with `pkg install -forge struct optim`. It can be installed with several package managers, in the package name of octave-forge (all the forge packages) or octave-optim (optim package in forge package), depending on the package manager.

In case the installation of package with  `pkg install -forge struct optim` fails, download these files manually and put them in Octave loadpath. You can check loadpath by running `path` in Octave shell.

* [leasqr.m](http://sourceforge.net/p/octave/optim/ci/default/tree/inst/leasqr.m)
* [dfdp.m](http://sourceforge.net/p/octave/optim/ci/default/tree/inst/dfdp.m)
* [cpiv_bard.m](http://sourceforge.net/p/octave/optim/ci/default/tree/inst/cpiv_bard.m)
* [\__dfdp__.m](http://sourceforge.net/p/octave/optim/ci/default/tree/inst/private/__dfdp__.m)
* [\__lm_svd__.m](http://sourceforge.net/p/octave/optim/ci/default/tree/inst/private/__lm_svd__.m)
* [\__plot_cmds__.m](http://sourceforge.net/p/octave/optim/ci/default/tree/inst/private/__plot_cmds__.m)
* [\__do_user_interaction__.m](http://sourceforge.net/p/octave/optim/ci/default/tree/inst/private/__do_user_interaction__.m)

### What install script does

After octave and necesssary package are installed, install swrcfit as follows.

* Edit the first line of swrcfit, `#!/usr/bin/octave -qf`, to the path where octave is installed.
* Copy to wherever the path is set, such as /usr/local/bin or /usr/bin.

`./configure; make install` installs man page and invokes `Install.sh` script, which tries to automatically do the job so far. It first checks if Octave is installed, and install swrcfit to `/usr/local/bin`. If it is invoked with `./Install.sh DIR`, swrcfit is installed to `DIR`. After that, the script runs swrcfit with sample data and checks if it is identical to sample result. If it is not, it tries to install optim package from octave forge. If it is not successful, it tries to get necessary files directly from sourceforge by wget command.