[SWRC Fit](http://swrcfit.sourceforge.net/jp/) バージョン 2.0 以降のインストール方法です。
バージョン 1.3 以前のインストール方法は、[[古いユーザーマニュアル|user's manual]]を参照して下さい。

OS を選んでください。

- [Windiws](#windows)
- [Mac OS X](#mac-os-x)
- [Linux](#linux)
- [POSIX システム](#posix-システム)

## Windows
1. [Cygwin](https://www.cygwin.com/) をインスールする。
2. Cygwin をインストール中に、[パッケージ選択](http://so-zou.jp/software/tech/tool/compatibility-layer/cygwin/introduction/install.htm#package-selection) の画面で、この表のパッケージをインストールする。

  |カテゴリー|パッケージ|
  |--------|-------|
  |Devel   |make   |
  |Graphics|epstool, gnuplot, pstoedit, transfig|
  |Math    |octave, octave-optim|
  |Web     |wget   |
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

## Mac OS X
1. [Homebrew をインストールするための条件](https://github.com/Homebrew/homebrew/blob/master/share/doc/homebrew/Installation.md#requirements)を確認して、[Xcode](https://itunes.apple.com/jp/app/xcode/id497799835)をインストールする。
2. [Homebrew](http://brew.sh/index_ja.html) をインストールする。
3. [ターミナル](https://ja.wikipedia.org/wiki/%E3%82%BF%E3%83%BC%E3%83%9F%E3%83%8A%E3%83%AB_(Mac))で `java -version` を実行して、Java がインストールされているかどうかを確認する。`java: command not found` というメッセージが表示されたら、[Java の最新バージョンをダウンロード](https://www.java.com/download/)してインストールする。
4. ターミナルで `brew tap homebrew/science; brew install swrcfit` を実行する。

最新のバージョンへのアップグレードは、`brew update; brew upgrade` を実行する。

[[Gluplot でグラフを描く|drawing graph with gnuplot]]ためには、環境変数 GNUTERM を x11, qt, aqua の中から選んで設定する必要がある。たとえば、 `GNUTERM=qt` のように設定する。

## Linux
使用している[パッケージ管理システム](http://ja.wikipedia.org/wiki/%E3%83%91%E3%83%83%E3%82%B1%E3%83%BC%E3%82%B8%E7%AE%A1%E7%90%86%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0)で、octave, octave-forge または octave-optim と gnuplot をインストールする。

|ディストリビューション |インストール方法|
|-------------|-------|
|Debian, Ubuntu その他 Debian から派生したもの| sudo aptitude install octave-optim epstool transfig|
|Fedora       | sudo dnf install octave-forge gnuplot|
|Gentoo       | emerge --sync; emerge gnuplot; emerge octave; emerge octave-forge|

[swrcfit の最新バージョン](https://github.com/sekika/swrcfit/releases)をダウンロードし、アーカイブを展開して、次のコマンドを実行する。
```
./configure; sudo make install
```

SWRC Fit がインストールされたことを確認するためには、 `swrcfit swrc.txt` と実行する。

## POSIX システム
- [gnuplot](http://www.gnuplot.info/)と[octave](https://www.gnu.org/software/octave/)をインストールする。
- Octave を起動して `pkg install -forge struct optim` を実行する。
- [swrcfit の最新バージョン](https://github.com/sekika/swrcfit/releases)をダウンロードし、アーカイブを展開して、次のコマンドを実行する。
```
./configure; sudo make install
```

SWRC Fit がインストールされたことを確認するためには、 `swrcfit swrc.txt` と実行する。
