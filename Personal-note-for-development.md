### Issues for next release
* Rewrite cgi to `octave -qf --no-window-system swrcfit`?
* Use [eval](http://www.obihiro.ac.jp/~suzukim/masuda/octave/html/octave_51.html) if = is included in the SettingFilename?
* Unlimited numbers of setting files?
* usage: swrcfit [-v] DataFile [Setting]...
* Move detailed description of setting file to wiki. Describe some examples of invoking with some setting in README.md.
* Write README.ja.md

### How to release
* Write ChangeLog
* Change version parameter in swrcfit
* Change version in README.md
* Write updated feature in README.md. If it is a stable release, rewrite the development status.
* When releasing 2.0, rewrite the section of "Running the program", for reading default setting and 3 setting files.
* `git add ChangeLog swrcfit README.md; git commit -m "Release"; git push`
* Check files and permission with `git ls-tree HEAD`. Install.sh and swrcfit = 100755, others = 100644.
* `git ls-tree HEAD | wc` => 9
```
rm `octave -q --eval path | grep / | head -n 1`/*dfdp*.m; swrcfit /usr/local/share/swrcfit/example/swrc.txt
```
 => confirm output of `error: 'dfdp' undefined`
* `brew uninstall swrcfit; brew install ---verbose --debug -HEAD swrcfit`
* `swrcfit -v`
* `swrcfit /usr/local/share/swrcfit/example/swrc.txt`
* Copy [ChangeLog](https://github.com/sekika/swrcfit/blob/master/ChangeLog) and [draft a new release](https://github.com/sekika/swrcfit/releases)
* Log in to web interface. Get the latest release and unpack.
```
sudo rm `octave -q --eval path | grep / | head -n 1`/*dfdp*.m; swrcfit ~/git/swrcfit/swrc.txt
```
 => confirm output of `error: 'dfdp' undefined`
* `sudo ./Install.sh; swrcfit -v`
* Check http://purl.org/net/swrc/
* `brew edit swrcfit`: Change URL
* `brew uninstall swrcfit; brew install swrcfit`: Change sha1
* `brew install swrcfit`
* Commit change of `/usr/local/Library/Formula/swrcfit.rb` to local homebrew-fav repository
* `git add swrcfit.rb; git commit -m "New version"; git push`
* At another machine, if homebrew/science/swrcfit.rb is used, `brew uninstall swrcfit; brew untap sekika/fav; brew install sekika/fav/swrcfit`
* if sekika/fav is used, `brew update; brew upgrade`
* `swrcfit -v`

For stable release
* Check update of http://seki.webmasters.gr.jp/swrc/install.txt
* Check with Windows machine. [Quick install guide](https://github.com/sekika/swrcfit/blob/master/README.md#quick-installation-guide)
* Update download at sourceforge and alternative download
* Edit sourceforge web
* Announce at ML
* Send pull request of swrcfit.rb to homebrew/science

### Supressing CONVERGENCE NOT ACHIEVED
* UNSODA 4800 (Loam) with bimodal model:  CONVERGENCE NOT ACHIEVED! in DB model. How to supress output? In the SWRC Fit web, the output was commented out. [This trick](http://stackoverflow.com/questions/8260619/how-can-i-suppress-the-output-of-a-command-in-octave) did not work.
* Maybe just to edit the source code of [leasqr.m](http://sourceforge.net/p/octave/optim/ci/default/tree/inst/leasqr.m). Removing the following line from leasqr.m (`grep -v "CONVERGENCE NOT ACHIEVED"`) is a final resort.
```
 if (~cvg) disp(' CONVERGENCE NOT ACHIEVED! '); endif
```
* Or simply invoking swrcfit with `swrcfit filename | grep -v CON` would be enough.

## Warning messages in octave
* "warning: X11 DISPLAY environment variable not set"
* -W option will become similar to --no-window-system option: [patch](http://hg.savannah.gnu.org/hgweb/octave/rev/8d188159ce5f) on 19 Jun 2013
* Rewriting to `#!/usr/bin/octave -qf --no-window-system` doesn't work.
* warning: print.m: epstool binary is not available. Some output formats are not available. (when using gnuplot on server)
* warning: print.m: fig2dev binary is not available. Some output formats are not available.
* warning: print.m: pstoedit binary is not available.
* `aptitude install epstool fig2ps pstoedit` => OK

## My gist
* [chmod git](https://gist.github.com/sekika/b33c9228801b27897a79)
* [HOmebrew-science update](https://gist.github.com/sekika/d3ba674ca4ca17660a32)
* [Homebrew-science change commit](https://gist.github.com/sekika/2b7800be91c9d42abcca)
