This is installation instruction for [SWRC Fit](http://swrcfit.sourceforge.net/) version 2.0 and higher. For version 1.3 and before, refer to older [[user's manual]].

Choose your OS.

- [Windows](#windows)
- [Mac OS X](#mac-os-x)
- [Linux](#linux)
- [POSIX systems](#posix-systems)

## Windows
1. Install [cygwin](https://www.cygwin.com/)
2. While installing cygwin, [choose cygwin packages](https://cygwin.com/cygwin-ug-net/setup-net.html#setup-packages) in this table.

  |Category|Package|
  |--------|-------|
  |Devel   |make   |
  |Graphics|epstool, gnuplot, pstoedit, transfig|
  |Math    |octave, octave-optim|
  |Web     |wget   |
3. Run cygwin. [Terminal emulator](http://en.wikipedia.org/wiki/Terminal_emulator) of [mintty](https://code.google.com/p/mintty/) starts. This is where you proceed rest of the installation and running process.
4. In the terminal, download the [latest release of swrcfit](https://github.com/sekika/swrcfit/releases) by `wget (URL of the latest source code of tar.gz)`. Then `tar xfvz (downloaded file)`, `cd (directory of the unpacked package)`, and `./configure; make install`. You can run this entire 4th steps by
 - `wget http://seki.webmasters.gr.jp/swrc/install.txt; sh install.txt`

Check if swrcfit is properly installed with `swrcfit swrc.txt` in the
directory of the downloaded archive.

For [[drawing graph with gnuplot]], you have to
[set up Cygwin/X](http://x.cygwin.com/docs/ug/setup.html) and run `startx` or
`startxwin`.

## Mac OS X
1. Read [requirement for homebrew](https://github.com/Homebrew/homebrew/blob/master/share/doc/homebrew/Installation.md#requirements) and install [Xcode](https://itunes.apple.com/us/app/xcode/id497799835).
2. Install [Homebrew](http://brew.sh/).
3. Check if Java is installed on your system by running this command in [terminal](https://en.wikipedia.org/wiki/Terminal_(OS_X)): `java -version`. If you get the message `java: command not found`, [download the latest version of Java](https://www.java.com/download/) and install it, because Octave requires Java.
4. Run this command in terminal:
 - `brew tap homebrew/science; brew install swrcfit`
 - For installing the developing version `brew tap homebrew/science; brew install --HEAD swrcfit`

When running swrcfit, if you get error message as `warning: 'leasqr' undefined near line ... column ...`, please run the following command from Terminal.

```
octave -q --eval "pkg install -forge struct optim"
```

After installation of swrcfit with homebrew, you can always upgrade to the latest version by `brew update; brew upgrade`.

For [[drawing graph with gnuplot]], you must set the environment variable GNUTERM. You can choose from x11, qt and aqua. Set `GNUTERM=qt` for example.

## Linux
Install octave, octave-forge or octave-optim and gnuplot with
[package manager](http://en.wikipedia.org/wiki/Package_management_system)
that you are using.

|Distribution |Install|
|-------------|-------|
|[Debian](https://www.debian.org/), [Ubuntu](http://www.ubuntu.com/), [Mint](http://linuxmint.com/)| sudo apt-get install octave-optim epstool transfig|
|[Fedora](https://getfedora.org/)  | sudo dnf install octave-optim|

Download the [latest release of swrcfit](https://github.com/sekika/swrcfit/releases),
unpack the archive, and in the directory of the downloaded archive, run
```
./configure; sudo make install
```

Check if swrcfit is properly installed by `swrcfit swrc.txt` in the directory of the downloaded archive.

## POSIX systems
- Install [gnuplot](http://www.gnuplot.info/) and [octave](https://www.gnu.org/software/octave/).
- Invoke octave and run `pkg install -forge struct optim`.
- Download the [latest release of swrcfit](https://github.com/sekika/swrcfit/releases),
unpack the archive, and in the directory of the downloaded archive, run
 - `./configure; sudo make install`

Check if swrcfit is properly installed by `swrcfit swrc.txt` in the directory of the downloaded archive.