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
