[SWRC Fit](http://swrcfit.sourceforge.net/jp/) バージョン 2.0 以降のインストール方法です。
バージョン 1.3 以前のインストール方法は、[[古いユーザーマニュアル|user's manual]]を参照して下さい。

## OS ごとのインストール方法

### Windows
1. [Cygwin](https://www.cygwin.com/) をインスールする。
2. Cygwin をインストール中に、[パッケージ選択](http://so-zou.jp/software/tech/tool/compatibility-layer/cygwin/introduction/install.htm#package-selection) の画面で、 `octave` と `octave-optim`、 `gnuplot`、 `make` そして `wget` をインストールする。
3. Cygwin を起動する。[端末エミュレータ](http://ja.wikipedia.org/wiki/%E7%AB%AF%E6%9C%AB%E3%82%A8%E3%83%9F%E3%83%A5%E3%83%AC%E3%83%BC%E3%82%BF)の [mintty](https://code.google.com/p/mintty/) が立ち上がる。この端末で、これからのインストール作業及び SWRC Fit の実行をする。
4. [SWRC Fit の最新リリース](https://github.com/sekika/swrcfit/releases)を、端末で `wget (tar.gz ファイルのURL)` としてダウンロードする。そして、 `tar xfvz (ダウンロードしたファイル)`、 `cd (展開したパッケージのディレクトリ)`、 `./configure; make install` でインストールができる。この4番目の手順を、一括して次のコマンドで実行出来る。
```
wget http://seki.webmasters.gr.jp/swrc/install.txt; sh install.txt
```

ダウンロードしたディレクトリで `swrcfit swrc.txt` とすることで、インストールが成功したかどうかをチェック出来る。

```
octave: X11 DISPLAY environment variable not set
octave: disabling GUI features
```

というメッセージが表示されるのは、グラフを表示できる環境にないということであり、グラフを表示する必要がないのであれば、気にしないで構わない。この状態ではグラフが表示されないが、[[グラフを描く|drawing graph with gnuplot]]ためには、
[Cygwin/X をインストール](http://x.cygwin.com/docs/ug/setup.html)して、 `startx` あるいは `startxwin` を実行する。

### Mac OS X
1. [Homebrew をインストールするための条件](https://github.com/Homebrew/homebrew/blob/master/share/doc/homebrew/Installation.md#requirements)を確認しておくこと。[Xcode](https://itunes.apple.com/jp/app/xcode/id497799835)をインストールする。
2. [Homebrew](http://brew.sh/index_ja.html) をインストールする。
3. [ターミナル](https://en.wikipedia.org/wiki/Terminal_(OS_X))で `java -version` を実行して、Java がインストールされているかどうかを確認する。`java: command not found` というメッセージが表示されたら、[Java の最新バージョンをダウンロード](https://www.java.com/download/)してインストールする。
4. ターミナルで次のコマンドを実行する。 `brew tap homebrew/science`
5. `brew install swrcfit` を実行する。

最新のバージョンへのアップグレードは、`brew update; brew upgrade` を実行する。

[[Gluplot でグラフを描く|drawing graph with gnuplot]]ためには、環境変数 GNUTERM を x11, qt, aqua の中から選んで設定する必要がある。たとえば、 `GNUTERM=qt` のように設定する。

### Linux
使用している[パッケージ管理システム](http://ja.wikipedia.org/wiki/%E3%83%91%E3%83%83%E3%82%B1%E3%83%BC%E3%82%B8%E7%AE%A1%E7%90%86%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0)で、octave, octave-forge または octave-optim と gnuplot をインストールする。

|ディストリビューション |インストール方法|
|-------------|-------|
|Debian, Ubuntu その他 Debian から派生したもの| aptitude install octave-optim|
|Fedora       | yum install octave-forge gnuplot|
|Gentoo       | emerge --sync; emerge gnuplot; emerge octave; emerge octave-forge|

[swrcfit の最新バージョン](https://github.com/sekika/swrcfit/releases)をダウンロードし、アーカイブを展開して、次のコマンドを実行する。
```
./configure; sudo make install
```

SWRC Fit がインストールされたことを確認するためには、 `swrcfit swrc.txt` と実行する。

## 補足情報
### GNU Octave とパッケージ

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

### インストールスクリプトが実行していること

After octave and necesssary package are installed, install swrcfit as follows.

* Edit the first line of swrcfit, `#!/usr/bin/octave -qf`, to the path where octave is installed.
* Copy to wherever the path is set, such as /usr/local/bin or /usr/bin.

`./configure; make install` installs man page and invokes `Install.sh` script, which tries to automatically do the job so far. It first checks if Octave is installed, and install swrcfit to `/usr/local/bin`. If it is invoked with `./Install.sh DIR`, swrcfit is installed to `DIR`. After that, the script runs swrcfit with sample data and checks if it is identical to sample result. If it is not, it tries to install optim package from octave forge. If it is not successful, it tries to get necessary files directly from sourceforge by wget command.