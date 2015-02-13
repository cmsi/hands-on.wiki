## XCrysDen

### 正常動作するかの確認
XCrysDenでだけで、実行できます。
```
ssh -YC psi
tar xvf xc-1.5.25-linux_x86_64-semishared.tar.gz
cd XCrySDen-1.5.25-bin-semishared/
./xcrysden
```

* メニューから、”File”→"XCrySDen Examples”→”BXSF (i.e Femi Surface) Files“
* 現れるウインドウで、２つのうちどちらかのファイルを選ぶ。
* Specify the Fermi Energyというウインドウが現れる。エネルギーの値はデフォルトのままで良いので、”OK”をクリック
* Select bandsというウインドウが現れる。１～３のうちどれかにチェックを入れ、”Selected”をクリック
* フェルミ面の図が描画されたウインドウが現れる。（添付ファイル参照）
* 大きな図をマウスで回転させる。この動きがスムーズかを確認する。
* 左側にある複数の小窓の図を選択すると、大きな図が切り替わるかも調べる。

phi@神戸では、最新のバイナリは実行エラーとなります。動いたバイナリは、以下のバージョンです。
xc-1.5.25-linux_x86_64-semishared.tar.gz
psi@柏でも、上記のバージョンの正常動作を確認しました。
さらに、以下のように、転送するデータを圧縮するオプション-Cを使ってログインすると、柏から離れた神戸からでもXCrysdenの画像の回転等がスムーズに行えることがわかりました。
ssh -YC psi

phi@神戸では、最新のバイナリは実行エラーとなります。動いたバイナリは、以下のバージョンです。
xc-1.5.25-linux_x86_64-semishared.tar.gz
psi@柏でも、上記のバージョンの正常動作を確認しました。
* XCrysdenのCygwin版は、64ビット版のCygwinでは動かなかったと記憶しています。32ビットのCygwinを用いる必要があります。
* Macだとfinkでインストールできます。（私の知る限り、MacPortsとは、ぶつかりません。）
* MateriAppsLive!はDebianなので、以下でインストールできました。
```
apt-get install xcrysden
```
