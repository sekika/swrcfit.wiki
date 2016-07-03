## How to release
* [Check bug](https://github.com/sekika/swrcfit/issues?q=is%3Aopen+is%3Aissue+label%3Abug)
* `git pull`
* Write ChangeLog
* Change version parameter in swrcfit
* Change version in doc/en/README.md and doc/ja/README.md
* Write updated feature in doc/en/README.md and doc/ja/README.md.
* `git add ChangeLog swrcfit doc/en/README.md doc/ja/README.md; git commit -m "Release"; git push origin master`
* Check files and permission with `git ls-tree HEAD`. configure, Install.sh and swrcfit = 100755, doc = 040000, others = 100644.
* `git ls-tree HEAD | wc` => 12
* Check what was commited from [last release](https://github.com/sekika/swrcfit/releases).
```
rm `octave -q --eval path | grep / | head -n 1`/*dfdp*.m; swrcfit /usr/local/share/swrcfit/example/swrc.txt
```
 => confirm output of `error: 'dfdp' undefined`
* `brew uninstall swrcfit; brew install --HEAD swrcfit`
* `swrcfit -v`
* `swrcfit swrc.txt`
* Copy [ChangeLog](https://github.com/sekika/swrcfit/blob/master/ChangeLog) and [draft a new release](https://github.com/sekika/swrcfit/releases)
* Log in to web interface. `make swrcfit-rm` => confirm output of `error: 'dfdp' undefined`
* `make swrcfit-new`
* Check http://purl.org/net/swrc/
* At another machine, 
```
brew uninstall swrcfit; wget http://seki.webmasters.gr.jp/swrc/install.txt; sh install.txt
```
* `swrcfit -v`
* For removing old tag: `tag="v3.0-beta.3"; git tag -d $tag; git push origin :$tag`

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
* [Send pull request](https://github.com/Homebrew/brew/blob/master/share/doc/homebrew/How-To-Open-a-Homebrew-Pull-Request-(and-get-it-merged).md) of swrcfit.rb to homebrew/science ([History](https://github.com/Homebrew/homebrew-science/commits?author=sekika))
* [Check pull request](https://github.com/Homebrew/homebrew-science/pulls)
* Announce at Swrcfit-release ML
