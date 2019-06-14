# 概要
指定座標（ブロック単位）の位置に、指定したコードのハテナブロックを設置します。

# 構文
```javascript
MainProgram.prototype.hSet = function(blockX, blockY, code)
```

# 引数
|引数名|型|概要|
|----|----|----|
|_blockX_|number （整数）|設置先のX座標（ブロック単位）|
|_blockY_|number （整数）|設置先のY座標（ブロック単位）|
|_code_|number （整数）|設置するハテナブロックのコード|

# 詳細
_blockX_、_blockY_は、ブロック単位の座標値が入ります。例えば、画面を左上端にスクロールしたとき、その画面内で最も左上の位置が(_blockX_, _blockY_)=(0, 0)です。

このメソッドは、配列[[co_h|プロパティ MainProgram.prototype.co_h]]の要素のプロパティを書き換えます。先頭から未使用の要素（`co_h[i].c === 0`に合致する要素）を検索し、最初に見つかった要素のプロパティに、次のように引数の値を代入します。

```javascript
co_h[i].c = code;
co_h[i].x = blockX;
co_h[i].y = blockY;
```

## codeの詳細
各_code_の値に対する、ハテナブロックを叩いた時の挙動を以下の表に示します。

|code値|主な処理|挙動|
|---:|----|----|
|100|[[mSet\|メソッド MainProgram.prototype.mSet]](_blockX_ * 32, _blockY_ * 32 - 32, **2000**)|コインが1枚出る|
|200|[[mSet\|メソッド MainProgram.prototype.mSet]](_blockX_ * 32, _blockY_ * 32 - 32, **2010**)<br>[[mSet\|メソッド MainProgram.prototype.mSet]](_blockX_ * 32, _blockY_ * 32 - 32, **2020**)<br>[[mSet\|メソッド MainProgram.prototype.mSet]](_blockX_ * 32, _blockY_ * 32 - 32, **2000**)|コインが3枚出る|
|300|[[mSet\|メソッド MainProgram.prototype.mSet]](_blockX_ * 32, _blockY_ * 32 - 32, **2100**)|アイテム（ファイヤーボール）が出る|
|400|[[mSet\|メソッド MainProgram.prototype.mSet]](_blockX_ * 32, _blockY_ * 32 - 32, **2110**)|アイテム（バリア）が出る|
|500|[[mSet\|メソッド MainProgram.prototype.mSet]](_blockX_ * 32, _blockY_ * 32 - 32, **2120**)|アイテム（タイム）が出る|
|600|[[mSet\|メソッド MainProgram.prototype.mSet]](_blockX_ * 32, _blockY_ * 32 - 32, **2130**)|アイテム（ジェット）が出る|
|700|[[mSet\|メソッド MainProgram.prototype.mSet]](_blockX_ * 32, _blockY_ * 32 - 32, **2140**)|アイテム（ヘルメット）が出る|
|800|[[mSet\|メソッド MainProgram.prototype.mSet]](_blockX_ * 32, _blockY_ * 32 - 32, **2150**)|アイテム（しっぽ）が出る|
|900|[[mSet\|メソッド MainProgram.prototype.mSet]](_blockX_ * 32, _blockY_ * 32 - 32, **2160**)|アイテム（ドリル）が出る|
|1000|[[mSet\|メソッド MainProgram.prototype.mSet]](_blockX_ * 32, _blockY_ * 32 - 32, **2170**)|アイテム（グレネード）が出る|
|1100|[[mSet\|メソッド MainProgram.prototype.mSet]](_blockX_ * 32, _blockY_ * 32 - 32, **2180**)|アイテム（1UP）が出る|
|2000|[[maps\|プロパティ MainProgram.prototype.maps]].[[putBGCode\|メソッド MapSystem.prototype.putBGCode]](_blockX_ + _i_, _blockY_, **20**) (_i_=1～10)|右にブロック１が10個出る|
|2100|[[maps\|プロパティ MainProgram.prototype.maps]].[[putBGCode\|メソッド MapSystem.prototype.putBGCode]](_blockX_ - _i_, _blockY_, **20**) (_i_=1～10)|左にブロック１が10個出る|
|2200|[[maps\|プロパティ MainProgram.prototype.maps]].[[putBGCode\|メソッド MapSystem.prototype.putBGCode]](_blockX_, _blockY_ - _i_, **10**) (_i_=1～10)|上にハシゴが10個出る|
|2300|[[maps\|プロパティ MainProgram.prototype.maps]].[[putBGCode\|メソッド MapSystem.prototype.putBGCode]](_blockX_, _blockY_ - _i_, **20**) (_i_=1～10)|上にブロック１が10個出る|
|2400|[[maps\|プロパティ MainProgram.prototype.maps]].[[putBGCode\|メソッド MapSystem.prototype.putBGCode]](_blockX_, _blockY_ - _i_, **20**) (_i_=1～2)|上にブロック１が2個出る|
|2500|[[maps\|プロパティ MainProgram.prototype.maps]].[[putBGCode\|メソッド MapSystem.prototype.putBGCode]](_blockX_ + _i_, _blockY_, **20**) (_i_=1～2)|右にブロック１が2個出る|
|2600|[[maps\|プロパティ MainProgram.prototype.maps]].[[putBGCode\|メソッド MapSystem.prototype.putBGCode]](_blockX_ - _i_, _blockY_, **20**) (_i_=1～2)|左にブロック１が2個出る|
|2700|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 - 32, **700**, _blockX_ * 32)|ジャンプ台が出る|
|2800|[[maps\|プロパティ MainProgram.prototype.maps]].[[putBGCode\|メソッド MapSystem.prototype.putBGCode]](_blockX_, _blockY_ - 1, **5**)|トゲが出る|
|2900||周囲10マスのトゲをコインに変換|
|3000||周囲10マスのトゲをブロック１に変換|
|3100||周囲10マスのブロック１をコインに変換|
|3200||周囲10マスのブロック４を消去|
|3300|[[mSet\|メソッド MainProgram.prototype.mSet]](_blockX_ * 32, _blockY_ * 32 - 32, **2186**)|アイテム（水平に飛ぶファイヤーボール）が出る|
|3400|[[mSet\|メソッド MainProgram.prototype.mSet]](_blockX_ * 32, _blockY_ * 32 - 32, **2187**)|アイテム（跳ねるファイヤーボール）が出る|
|3500|[[mSet\|メソッド MainProgram.prototype.mSet]](_blockX_ * 32, _blockY_ * 32 - 32, **2188**)|アイテム（ダブルファイヤーボール）が出る|
|3600||右にブロック１破壊砲発射|
|3700||左にブロック１破壊砲発射|
|3800||上にブロック１破壊砲発射|
|3900||下にブロック１破壊砲発射|
|4000|[[mSet\|メソッド MainProgram.prototype.mSet]](_blockX_ * 32, _blockY_ * 32 - 32, **2171**)|アイテム（グレネード5発）が出る|
|4100|[[mSet\|メソッド MainProgram.prototype.mSet]](_blockX_ * 32, _blockY_ * 32 - 32, **2172**)|アイテム（コンティニュー）が出る|
|4200||周囲10マスにスイッチONの影響を与える|
|4300||周囲10マスにスイッチOFFの影響を与える|
|4400||周囲5マスにスイッチONの影響を与える|
|4500||周囲5マスにスイッチOFFの影響を与える|
