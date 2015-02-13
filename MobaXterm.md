## Windowsのターミナルソフト：MobaXterm

## インストール

以下のリンクより、Installer editionをダウンロードしてください。
http://mobaxterm.mobatek.net/MobaXterm_Setup_7.4.msi

（インストールが不要なPortable editionもありますが、MobaXtermを終了する度にホームディレクトリの内容が消えてしまうので、使用をおすすめしません。）

## パッケージのインストール
以下のように、Cygwinのパッケージをインストールできます。
```
apt-get install git
```

### Emacsについて
MobaXtermでは、CTRL+Xが検索窓への移動に割り当てられているので、emacsの操作に困ります。  
ですので、別ウインドウで立ち上がるxemacsを使用されるのが良いと思います。
```
apt-get install xemacs
```


## 情報

公式ページ
http://mobaxterm.mobatek.net

日本語の解説サイト
http://qiita.com/mkasahara/items/c029154b5436913b20e0

## MobaXtermを薦める理由
PuTTY、TeraTerm、Cygwinの問題点
* X Windowを使うには、Xmingをインストールする必要がある。(PuTTY, TeraTerm)
* ログインをGUIで行うので説明しづらい。(PuTTY, TeraTerm)
* ローカルPCとのファイルのやりとりが行えない。(PuTTY, TeraTerm)
* インストールに時間がかかる。(Cygwin)
* 公開鍵の形式が異なる。(PuTTY)

MobaXtermでは、上記の問題が起こらず、以下が行えることがわかりました。
* PuTTYやTeraTermと違って、起動したときの画面がローカルのPC。どこかのクラスタにログインしなくても使える。
* ホームディレクトリがWindowsのホームディレクトリと同じなので、MobaXtermとWindowsとのファイルのやりとりが容易。
* Linuxと同様に、sshコマンドがそのまま打てる。
 * ”ssh -Y”で、X Windowの転送も可能。
 * .sshディレクトリ（MobaXtermではデフォルトで作られない）を作り.ssh/configを書けば、短縮名でログイン可。
* ssh-keygen、scp、sftpコマンドも使用可能。
* Windowsのドライブがそのまま使用できる。
 * C:ドライブが/drives/cにマウントされる。
 * USBもWindowsと同様のドライブ名でマウントされる。

