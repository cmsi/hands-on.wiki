# OpenMX

## インストール方法（phi＠神戸）

### FFTW3
    wget http://www.fftw.org/fftw-3.3.4.tar.gz
    tar xzf fftw-3.3.4.tar.gz
    cd fftw-3.3.4
    ./configure CC=icc --prefix=${HOME}/compile_keisan_node/fftw-3.3.4
    make
    make all


### ACML
以下より、acml-5-3-1-ifort-64bit.tgzをダウンロード

http://developer.amd.com/tools-and-sdks/cpu-development/amd-core-math-library-acml/acml-downloads-resources/
ライセンス条件が表示された後、acceptをクリックする。

    mkdir acml-5-3-1-ifort-64bit
    cd acml-5-3-1-ifort-64bit

    tar zxv ../acml-5-3-1-ifort-64bit.tgz
    tar zxf contents-acml-5-3-1-ifort-64bit.tgz
    ./install-acml-5-3-1-ifort-64bit.sh

END USER LICENSE AGREEMENTに対して、acceptをキー入力する。
ifort64_mp/にインストールされたものを使う。

フルパスは、$HOME/acml-5-3-1-ifort-64bit/ifort64_mp/lib/

### OpenMXのビルド
Makefileの書き換え
 * コンパイラ：Intel+MVAPICH2
 * fftw3とACMLのリンク：リンク時・実行時のエラー防止のため、フルパスを指定して静的にリンクする。
```
CC      = mpicc -O3 -xHOST -ip -no-prec-div -openmp -I${HOME}/fftw-3.3.4/include -I${HOME}/acml-5-3-1-ifort-   64bit/ifort64_mp/include
FC      = mpif90 -O3 -xHOST -ip -no-prec-div -openmp
LIB     = ${HOME}/fftw-3.3.4/lib/libfftw3.a ${HOME}/acml-5-3-1-ifort-64bit/ifort64_mp/lib/libacml_mp.a -lmpifort
```

## 実行テスト
### 実行ファイルのパスの通し方
openmxとxcrydenの実行ファイルにパスを通すには、以下を実行する。

    source /opt/nano/openmx/openmx_vars.sh

これは、ゲストアカウントの作成時に.bashrcに追記しておく。

### OpenMX
 * パスが通っている（/opt/nano/openmx/にあり）
```
mpirun -np 8 openmx -runtest -nt 2
```
 * 各ユーザのworkディレクトリ
```
mpirun -np 8 ./openmx -runtest -nt 2
```

### XCrysden
ファイルのありか： /opt/nano/XCrySDen-1.5.25-bin-semishared
実行コマンド：
```
xcrysden
```


## 講習会資料の置き場所

    /home/hands-on/openmx

## 準備
 * 講師の公開鍵を全ゲストアカウントに登録
 * 全ゲストアカウントにOpenMXのソース一式（ビルドしたものをコピー）を置く。
   インストールを試したい受講者は、make cleanしてからインスールしてもらう。
 * 全ゲストアカウントの計算ノードでテスト
   * OpenMX
   * XCrysden
 * 講師が作成した.datファイルを全ゲストアカウントにコピー
 * マシンをセットアップ（神戸拠点３台＋２台）
