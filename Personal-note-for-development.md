## How to release
* [Check bug](https://github.com/sekika/swrcfit/issues?q=is%3Aopen+is%3Aissue+label%3Abug)
* `git pull`
* Write ChangeLog
* Change version parameter in swrcfit
* Change version in README.md
* Write updated feature in README.md and README.ja.md.
* `git add ChangeLog swrcfit README.md README.ja.md; git commit -m "Release"; git push origin master`
* Check files and permission with `git ls-tree HEAD`. configure, Install.sh and swrcfit = 100755, others = 100644.
* `git ls-tree HEAD | wc` => 12
* Check what was commited from [last release](https://github.com/sekika/swrcfit/releases).
```
rm `octave -q --eval path | grep / | head -n 1`/*dfdp*.m; swrcfit /usr/local/share/swrcfit/example/swrc.txt
```
 => confirm output of `error: 'dfdp' undefined`
* `brew uninstall swrcfit; brew install --HEAD swrcfit`
* `swrcfit -v`
* `swrcfit /usr/local/share/swrcfit/example/swrc.txt`
* Copy [ChangeLog](https://github.com/sekika/swrcfit/blob/master/ChangeLog) and [draft a new release](https://github.com/sekika/swrcfit/releases)
* Log in to web interface. `make swrcfit-rm` => confirm output of `error: 'dfdp' undefined`
* `make swrcfit-new`
* Check http://purl.org/net/swrc/
* At another machine, 
```
brew uninstall swrcfit; wget http://seki.webmasters.gr.jp/swrc/install.txt; sh install.txt
```
* `swrcfit -v`
* For removing old tag: `tag="v2.0-beta.6"; git tag -d $tag; git push origin :$tag`

## Stable release
* Check update of http://seki.webmasters.gr.jp/swrc/install.txt
* Check with Windows machine. [Quick install guide](https://github.com/sekika/swrcfit/blob/master/README.md#quick-installation-guide)
* Update download at sourceforge and alternative download
* Edit sourceforge web [Repository](https://github.com/sekika/swrcfit-web)
 * On jack, `ssh -t sf create` and make
* brew edit swrcfit: Change URL
* rewrite for installing manual
```
  def install
    system "./configure", "--prefix=#{prefix}"
    system "make", "install"
  end
```
* brew uninstall swrcfit; brew install swrcfit: Change sha256
* [doi tag](https://github.com/Homebrew/homebrew-science/issues/781) ready?
* brew install swrcfit
* Update [[User's manual]]
* [Send pull request](https://github.com/Homebrew/homebrew/blob/master/share/doc/homebrew/How-To-Open-a-Homebrew-Pull-Request-(and-get-it-merged).md#how-to-open-a-homebrew-pull-request-and-get-it-merged) of swrcfit.rb to homebrew/science ([History](https://github.com/Homebrew/homebrew-science/commits/master/swrcfit.rb))
* [Check pull request](https://github.com/Homebrew/homebrew-science/pulls)
* Announce at Swrcfit-release ML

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