# 概要
指定座標（ブロック単位）の位置に、指定したタイプの仕掛けパーツを設置します。

# 構文
```javascript
MainProgram.prototype.setAthleticOnMap = function(type, blockX, blockY)
```

# 引数
|引数名|型|概要|
|----|----|----|
|_type_|number （整数）|設置する仕掛けパーツのタイプ|
|_blockX_|number （整数）|設置先のX座標（ブロック単位）|
|_blockY_|number （整数）|設置先のY座標（ブロック単位）|

# 詳細
_type_には、`coin1_type`や`firebar1_type`などのパラメータで指定する値が入ります。ただし、この値は2以上264以下でなければなりません。

_blockX_、_blockY_は、ブロック単位の座標値が入ります。例えば、画面を左上端にスクロールしたとき、その画面内で最も左上の位置が(_blockX_, _blockY_)=(0, 0)です。

## typeの詳細
各_type_の値に対する、設置される仕掛けを以下の表に示します。

|type値|主な処理|概要|
|---:|----|----|
|2|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **500**, _blockX_ * 32)|乗ると落ちる|
|3|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **510**, _blockX_ * 32)|ずっと乗っていると落ちる|
|4|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **120**, _blockX_ * 32)|左回り|
|5|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **121**, _blockX_ * 32)|右回り|
|6|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **600**, _blockX_ * 32)|乗れるカイオール|
|7|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **700**, _blockX_ * 32)|ジャンプ台|
|8|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **410**, _blockX_ * 32)|上ドッスンスン|
|9|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **420**, _blockX_ * 32)|左ドッスンスン|
|10|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **430**, _blockX_ * 32)|右ドッスンスン|
|11|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **440**, _blockX_ * 32)|跳ねるドッスンスン|
|12|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **450**, _blockX_ * 32)|上がらないドッスンスン|
|13|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **460**, _blockX_ * 32)|エレベータードッスンスン 上|
|14|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **470**, _blockX_ * 32)|エレベータードッスンスン 下|
|15|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **480**, _blockX_ * 32)|上下ドッスンスン|
|16|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **481**, _blockX_ * 32)|左右ドッスンスン|
|17|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **482**, _blockX_ * 32)|ロングレンジドッスンスン|
|18|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **72**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **73**, _blockX_ * 32)|ファイヤーバー２本|
|19|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **72**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **74**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **76**, _blockX_ * 32)|ファイヤーバー３本 左回り|
|20|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **73**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **75**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **77**, _blockX_ * 32)|ファイヤーバー３本 右回り|
|21|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **85**, _blockX_ * 32)|隠しブロック|
|22|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **2000**)|右にブロック１が出る|
|23|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **2100**)|左にブロック１が出る|
|24|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **2200**)|上にハシゴが出る|
|25|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **90**, _blockX_ * 32)|シーソー|
|26|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **91**, _blockX_ * 32)|シーソー 左が下|
|27|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **92**, _blockX_ * 32)|シーソー 右が下|
|28|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **93**, _blockX_ * 32)|ブランコ|
|29|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **93**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **94**, _blockX_ * 32)|ブランコ ２個連続|
|30|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **95**, _blockX_ * 32)|スウィングバー 左|
|31|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **96**, _blockX_ * 32)|スウィングバー 右|
|32|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **78**, _blockX_ * 32)|スウィングファイヤーバー 左|
|33|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **79**, _blockX_ * 32)|スウィングファイヤーバー 右|
|34|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **2300**)|上にブロック１が出る|
|35|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **2400**)|上にブロック１が２つ出る|
|36|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **2500**)|右にブロック１が２つ出る|
|37|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **2600**)|左にブロック１が２つ出る|
|38|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **2700**)|ジャンプ台が出る|
|39|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **2800**)|トゲが出る|
|40|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **2900**)|周囲のトゲをコインに変換|
|41|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **3000**)|周囲のトゲをブロック１に変換|
|42|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **3100**)|周囲のブロック１をコインに変換|
|43|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **3200**)|周囲のブロック４を消去|
|44|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **86**, _blockX_ * 32)|お店|
|45|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **87**, _blockX_ * 32)|ヘルメットかドリルをくれる人|
|46|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **88**, _blockX_ * 32)|グレネードかジェットをくれる人|
|47|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 32, **1000**, _blockX_ * 32)|ファイヤーウォール 上へ伸びる|
|48|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1001**, _blockX_ * 32)|ファイヤーウォール 下へ伸びる|
|49|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 32, _blockY_ * 32, **1002**, _blockX_ * 32)|ファイヤーウォール 左へ伸びる|
|50|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1003**, _blockX_ * 32)|ファイヤーウォール 右へ伸びる|
|51|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1010**, _blockX_ * 32)|ファイヤーウォール 壁まで上下|
|52|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1020**, _blockX_ * 32)|ファイヤーウォール 壁まで左右|
|53|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **485**, _blockX_ * 32)|壁まで上下移動するドッスンスン|
|54|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **486**, _blockX_ * 32)|壁まで左右移動するドッスンスン|
|55|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **487**, _blockX_ * 32)|乗ると左右移動するドッスンスン|
|56|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1100**, _blockX_ * 32)|火山|
|57|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1150**, _blockX_ * 32)|逆火山|
|58|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 32, **1200**, _blockX_ * 32)|動くＴ字型|
|59|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 32, **1200**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 32, **1201**, _blockX_ * 32)|動くＴ字型 ２個連続|
|60|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1300**, _blockX_ * 32)|ロープ|
|61|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1300**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1301**, _blockX_ * 32)|ロープ ２本連続|
|62|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **610**, _blockX_ * 32)|乗れるカイオール 方向キーで移動|
|63|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 32, **1005**, _blockX_ * 32)|ファイヤーウォール 上へ速射|
|64|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1006**, _blockX_ * 32)|ファイヤーウォール 下へ速射|
|65|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 32, _blockY_ * 32, **1007**, _blockX_ * 32)|ファイヤーウォール 左へ速射|
|66|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1008**, _blockX_ * 32)|ファイヤーウォール 右へ速射|
|67|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1400**, _blockX_ * 32)|得点で開く扉|
|68|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1401**, _blockX_ * 32)|コインを全部取ると開く扉|
|69|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1402**, _blockX_ * 32)|周囲１０パーツ以内のコインを全部取ると開く扉|
|70|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1403**, _blockX_ * 32)|左１５パーツ以内の雑魚敵を全部倒すと開く扉|
|71|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1500**, _blockX_ * 32)|人間大砲 右向き|
|72|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1501**, _blockX_ * 32)|人間大砲 左向き|
|73|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1502**, _blockX_ * 32)|人間大砲 天井|
|74|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1503**, _blockX_ * 32)|人間大砲 右の壁|
|75|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1504**, _blockX_ * 32)|人間大砲 左の壁|
|76|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **701**, _blockX_ * 32)|高性能ジャンプ台|
|77|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **750**, _blockX_ * 32)|左へ飛ばすバネ|
|78|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **751**, _blockX_ * 32)|右へ飛ばすバネ|
|79|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1600**, _blockX_ * 32)|スポット処理 小|
|80|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1601**, _blockX_ * 32)|スポット処理 中|
|81|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1602**, _blockX_ * 32)|スポット処理 大|
|82|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1603**, _blockX_ * 32)|スポット処理 終了|
|83|[[mSet\|メソッド MainProgram.prototype.mSet]](_blockX_ * 32, _blockY_ * 32, **2185**)|スポット処理 範囲拡大アイテム|
|84|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1700**, _blockX_ * 32)|人食いワカメ 上へ拡大縮小|
|85|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1701**, _blockX_ * 32)|人食いワカメ 下へ拡大縮小|
|86|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1702**, _blockX_ * 32)|人食いワカメ 中央から拡大縮小|
|87|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **3300**)|ファイヤーボール 水平に飛ぶ|
|88|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **3400**)|ファイヤーボール 跳ねる|
|89|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **3500**)|ファイヤーボール ダブル|
|90|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **89**, _blockX_ * 32)|ファイヤーボールセレクトの人|
|91|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **3600**)|ブロック１破壊砲発射 右|
|92|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **3700**)|ブロック１破壊砲発射 左|
|93|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **3800**)|ブロック１破壊砲発射 上|
|94|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **3900**)|ブロック１破壊砲発射 下|
|95|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **4000**)|グレネード５発|
|96|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1800**, _blockX_ * 32)|回転するドッスンスン 左回り|
|97|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1801**, _blockX_ * 32)|回転するドッスンスン 右回り|
|98|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1850**, _blockX_ * 32)|回転する巨大ドッスンスン 左回り|
|99|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1851**, _blockX_ * 32)|回転する巨大ドッスンスン 右回り|
|100|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1900**, _blockX_ * 32)|画面内で右強制スクロール|
|101|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1901**, _blockX_ * 32)|画面内で左強制スクロール|
|102|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1902**, _blockX_ * 32)|画面内で上強制スクロール|
|103|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1903**, _blockX_ * 32)|画面内で下強制スクロール|
|104|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1904**, _blockX_ * 32)|画面内で右上強制スクロール|
|105|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1905**, _blockX_ * 32)|画面内で右下強制スクロール|
|106|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1906**, _blockX_ * 32)|画面内で左上強制スクロール|
|107|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1907**, _blockX_ * 32)|画面内で左下強制スクロール|
|108|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1908**, _blockX_ * 32)|スクロールスピードアップ|
|109|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1909**, _blockX_ * 32)|スクロールスピードダウン|
|110|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1910**, _blockX_ * 32)|画面内で全方向スクロール|
|111|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1911**, _blockX_ * 32)|画面内でスクロール停止|
|112|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1912**, _blockX_ * 32)|自分が重なると右強制スクロール|
|113|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1913**, _blockX_ * 32)|自分が重なると上強制スクロール|
|114|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1914**, _blockX_ * 32)|自分が重なると全方向スクロール|
|115|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1915**, _blockX_ * 32)|画面内で横固定縦自由スクロール|
|116|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1916**, _blockX_ * 32)|画面内で右強制縦自由スクロール|
|117|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1917**, _blockX_ * 32)|画面内で左進行用の視界|
|118|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **1918**, _blockX_ * 32)|画面内で右進行用の視界|
|119|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2000**, _blockX_ * 32)|曲線による上り坂|
|120|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2001**, _blockX_ * 32)|曲線による下り坂|
|121|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2002**, _blockX_ * 32)|曲線による上り坂 線のみ|
|122|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2003**, _blockX_ * 32)|曲線による下り坂 線のみ|
|123|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2010**, _blockX_ * 32)|乗れる円|
|124|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2011**, _blockX_ * 32)|乗れる円 大|
|125|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2020**, _blockX_ * 32)|乗れる半円|
|126|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2021**, _blockX_ * 32)|乗れる半円 線のみ|
|127|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 8, **72**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 8, **74**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 8, **76**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2100**, _blockX_ * 32)|人口太陽 左回り|
|128|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 8, **73**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 8, **75**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 8, **77**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2100**, _blockX_ * 32)|人口太陽 右回り|
|129|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 8, **2110**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 8, **2111**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 8, **2112**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 8, **2113**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 8, **2114**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2100**, _blockX_ * 32)|人口太陽 棒５本 左回り|
|130|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 8, **2120**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 8, **2121**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 8, **2122**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 8, **2123**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 8, **2124**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2100**, _blockX_ * 32)|人口太陽 棒５本 右回り|
|131|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 160, _blockY_ * 32 + 160, **2200**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 160, _blockY_ * 32 + 160, **2201**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 160, _blockY_ * 32 + 160, **2202**, _blockX_ * 32)|ファイヤーリング 左回り|
|132|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 160, _blockY_ * 32 + 160, **2210**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 160, _blockY_ * 32 + 160, **2211**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 160, _blockY_ * 32 + 160, **2212**, _blockX_ * 32)|ファイヤーリング 右回り|
|133|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2300**, _blockX_ * 32)|上下移動する半円 下から|
|134|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2301**, _blockX_ * 32)|上下移動する半円 上から|
|135|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2400**, _blockX_ * 32)|乗ると上がる半円|
|136|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2500**, _blockX_ * 32)|乗ると下がる半円|
|137|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2510**, _blockX_ * 32)|柱付きの半円|
|138|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2600**, _blockX_ * 32)|乗ると下がる円|
|139|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2610**, _blockX_ * 32)|乗ると下がる円 降りると上がる|
|140|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2700**, _blockX_ * 32)|上下移動する円 上から|
|141|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2701**, _blockX_ * 32)|上下移動する円 下から|
|142|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 160, _blockY_ * 32 + 160, **2250**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 160, _blockY_ * 32 + 160, **2251**, _blockX_ * 32)|ファイヤーリング２本 左回り|
|143|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 160, _blockY_ * 32 + 160, **2260**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 160, _blockY_ * 32 + 160, **2261**, _blockX_ * 32)|ファイヤーリング２本 右回り|
|144|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 160, _blockY_ * 32 + 160, **2252**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 160, _blockY_ * 32 + 160, **2253**, _blockX_ * 32)|ファイヤーリング２本 高速左回り|
|145|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 160, _blockY_ * 32 + 160, **2262**, _blockX_ * 32)<br>[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 160, _blockY_ * 32 + 160, **2263**, _blockX_ * 32)|ファイヤーリング２本 高速右回り|
|146|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **489**, _blockX_ * 32)|落ちるだけのドッスンスン|
|147|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **488**, _blockX_ * 32)|動かないドッスンスン|
|148|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **490**, _blockX_ * 32)|左右へ押せるドッスンスン|
|149|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **491**, _blockX_ * 32)|上へ押せるドッスンスン|
|150|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **492**, _blockX_ * 32)|その場で跳ねるドッスンスン|
|151|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2800**, _blockX_ * 32)|長いロープ|
|152|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2801**, _blockX_ * 32)|長いロープ 右から|
|153|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2802**, _blockX_ * 32)|長いロープ つかまると動く|
|154|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2803**, _blockX_ * 32)|長いロープ つかまると左から動く|
|155|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2900**, _blockX_ * 32)|左向きのトゲ４つ|
|156|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **2950**, _blockX_ * 32)|右向きのトゲ４つ|
|157|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **3000**, _blockX_ * 32 - 32)|左右へ押せるドッスンスンのゴール|
|158|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 - 32, _blockY_ * 32, **3010**, _blockX_ * 32 - 32)|左右へ押せるドッスンスンのゴール ロック機能付き|
|159|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3100**, _blockX_ * 32)|右へ一方通行|
|160|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3110**, _blockX_ * 32)|左へ一方通行|
|161|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3120**, _blockX_ * 32)|上へ一方通行|
|162|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3130**, _blockX_ * 32)|下へ一方通行|
|163|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3101**, _blockX_ * 32)|右へ一方通行 表示なし|
|164|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3111**, _blockX_ * 32)|左へ一方通行 表示なし|
|165|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3121**, _blockX_ * 32)|上へ一方通行 表示なし|
|166|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3131**, _blockX_ * 32)|下へ一方通行 表示なし|
|167|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3200**, _blockX_ * 32)|ゆれる棒|
|168|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3201**, _blockX_ * 32)|ゆれる棒 左から|
|169|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3202**, _blockX_ * 32)|ゆれる棒 広角|
|170|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3203**, _blockX_ * 32)|ゆれる棒 広角 左から|
|171|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3300**, _blockX_ * 32)|跳ねる円|
|172|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3301**, _blockX_ * 32)|跳ねる円 大|
|173|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **350**, _blockX_ * 32)|下向きワープ土管１|
|174|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **351**, _blockX_ * 32)|下向きワープ土管２|
|175|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **352**, _blockX_ * 32)|下向きワープ土管３|
|176|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **353**, _blockX_ * 32)|下向きワープ土管４|
|177|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **360**, _blockX_ * 32)|下向き土管１ 上向き１につながる|
|178|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **361**, _blockX_ * 32)|下向き土管２ 上向き２につながる|
|179|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **362**, _blockX_ * 32)|下向き土管３ 上向き３につながる|
|180|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **363**, _blockX_ * 32)|下向き土管４ 上向き４につながる|
|181|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3400**, _blockX_ * 32)|コンティニュー 残り人数のみ|
|182|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **4100**)|？ブロック コンティニュー|
|183|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **370**, _blockX_ * 32)|左向き土管１ 左右１につながる|
|184|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **371**, _blockX_ * 32)|左向き土管２ 左右２につながる|
|185|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **372**, _blockX_ * 32)|左向き土管３ 左右３につながる|
|186|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **373**, _blockX_ * 32)|左向き土管４ 左右４につながる|
|187|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **380**, _blockX_ * 32)|右向き土管１ 左右１につながる|
|188|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **381**, _blockX_ * 32)|右向き土管２ 左右２につながる|
|189|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **382**, _blockX_ * 32)|右向き土管３ 左右３につながる|
|190|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **383**, _blockX_ * 32)|右向き土管４ 左右４につながる|
|191|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3500**, _blockX_ * 32)|スイッチ 重なるとＯＮ／ＯＦＦ 周囲１０ブロック以内に影響|
|192|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3600**, _blockX_ * 32)|スイッチ ↑キーでＯＮ／ＯＦＦ 周囲１０ブロック以内に影響|
|193|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3700**, _blockX_ * 32)|スイッチ式の扉 ＯＮで開く|
|194|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3710**, _blockX_ * 32)|スイッチ式の扉 ＯＮで閉まる|
|195|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3800**, _blockX_ * 32)|スイッチ式トゲ ＯＮでブロック４|
|196|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3810**, _blockX_ * 32)|スイッチ式トゲ ＯＦＦでブロック４|
|197|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3900**, _blockX_ * 32)|スイッチ式トゲ ＯＮで消える|
|198|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3910**, _blockX_ * 32)|スイッチ式トゲ ＯＮで出現|
|199|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **4000**, _blockX_ * 32)|スイッチ式ハシゴ ＯＮで消える|
|200|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **4010**, _blockX_ * 32)|スイッチ式ハシゴ ＯＮで出現|
|201|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **4100**, _blockX_ * 32)|スイッチ式電撃バリア縦 ＯＮで消える|
|202|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **4110**, _blockX_ * 32)|スイッチ式電撃バリア縦 ＯＮで出現|
|203|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **4200**, _blockX_ * 32)|スイッチ式電撃バリア横 ＯＮで消える|
|204|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **4210**, _blockX_ * 32)|スイッチ式電撃バリア横 ＯＮで出現|
|205|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **150**, _blockX_ * 32)|スイッチ式動く床 ＯＮで上|
|206|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **151**, _blockX_ * 32)|スイッチ式動く床 ＯＮで下|
|207|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **160**, _blockX_ * 32)|スイッチ式動く床 ＯＮで右|
|208|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **161**, _blockX_ * 32)|スイッチ式動く床 ＯＮで左|
|209|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **152**, _blockX_ * 32)|スイッチ式長く動く床 ＯＮで上|
|210|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **162**, _blockX_ * 32)|スイッチ式長く動く床 ＯＮで右|
|211|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3501**, _blockX_ * 32)|スイッチ 重なるとＯＮ／ＯＦＦ 周囲５ブロック以内に影響|
|212|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3601**, _blockX_ * 32)|スイッチ ↑キーでＯＮ／ＯＦＦ 周囲５ブロック以内に影響|
|213|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **4200**)|？ブロック ＯＮの動作 周囲１０ブロック以内に影響|
|214|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **4300**)|？ブロック ＯＦＦの動作 周囲１０ブロック以内に影響|
|215|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **4400**)|？ブロック ＯＮの動作 周囲５ブロック以内に影響|
|216|[[hSet\|メソッド MainProgram.prototype.hSet]](_blockX_, _blockY_, **4500**)|？ブロック ＯＦＦの動作 周囲５ブロック以内に影響|
|217|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3502**, _blockX_ * 32)|連動スイッチ 重なるとＯＮ／ＯＦＦ マップ全体に影響 同スイッチへ連動|
|218|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **3602**, _blockX_ * 32)|連動スイッチ ↑キーでＯＮ／ＯＦＦ マップ全体に影響 同スイッチへ連動|
|219|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **4300**, _blockX_ * 32)|スイッチ式ファイヤーバー 上から左|
|220|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **4301**, _blockX_ * 32)|スイッチ式ファイヤーバー 上から右|
|221|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **4302**, _blockX_ * 32)|スイッチ式ファイヤーバー 左から上|
|222|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **4303**, _blockX_ * 32)|スイッチ式ファイヤーバー 右から上|
|223|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **4304**, _blockX_ * 32)|スイッチ式ファイヤーバー 左から下|
|224|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **4305**, _blockX_ * 32)|スイッチ式ファイヤーバー 右から下|
|225|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **4306**, _blockX_ * 32)|スイッチ式ファイヤーバー 下から左|
|226|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **4307**, _blockX_ * 32)|スイッチ式ファイヤーバー 下から右|
|227|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **4310**, _blockX_ * 32)|スイッチ式ファイヤーバー 右から左回り|
|228|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **4311**, _blockX_ * 32)|スイッチ式ファイヤーバー 左から右回り|
|229|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **4312**, _blockX_ * 32)|スイッチ式ファイヤーバー 右から右回り|
|230|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **4313**, _blockX_ * 32)|スイッチ式ファイヤーバー 左から左回り|
|231|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **4314**, _blockX_ * 32)|スイッチ式ファイヤーバー 上から左回り|
|232|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **4315**, _blockX_ * 32)|スイッチ式ファイヤーバー 上から右回り|
|233|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **4316**, _blockX_ * 32)|スイッチ式ファイヤーバー 下から右回り|
|234|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32 + 16, _blockY_ * 32 + 16, **4317**, _blockX_ * 32)|スイッチ式ファイヤーバー 下から左回り|
|235|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **4400**, _blockX_ * 32)|スイッチ式ブロック ＯＮで消える|
|236|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **4410**, _blockX_ * 32)|スイッチ式ブロック ＯＮで出現|
|237|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 32, **4500**, _blockX_ * 32)|スイッチ式動くＴ字型 ＯＮで左|
|238|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 32, **4501**, _blockX_ * 32)|スイッチ式動くＴ字型 ＯＮで右|
|239|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 32, **4502**, _blockX_ * 32)|スイッチ式速く動くＴ字型 ＯＮで左|
|240|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 32, **4503**, _blockX_ * 32)|スイッチ式速く動くＴ字型 ＯＮで右|
|241|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 32, **4510**, _blockX_ * 32)|スイッチ式動くＴ字型 ＯＮで左から上|
|242|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 32, **4511**, _blockX_ * 32)|スイッチ式動くＴ字型 ＯＮで上から左|
|243|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 32, **4512**, _blockX_ * 32)|スイッチ式動くＴ字型 ＯＮで右から上|
|244|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32 + 32, **4513**, _blockX_ * 32)|スイッチ式動くＴ字型 ＯＮで上から右|
|245|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **4600**, _blockX_ * 32)|ＫＥＹ１|
|246|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **4610**, _blockX_ * 32)|ＫＥＹ２|
|247|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **4700**, _blockX_ * 32)|ＫＥＹ１で開く扉|
|248|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **4701**, _blockX_ * 32)|ＫＥＹ２で開く扉|
|249|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **4800**, _blockX_ * 32)|ＫＥＹ１ 落ちる|
|250|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **4801**, _blockX_ * 32)|ＫＥＹ２ 落ちる|
|251|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **4702**, _blockX_ * 32)|ＫＥＹ１が３つで開く扉|
|252|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **4703**, _blockX_ * 32)|ＫＥＹ２が３つで開く扉|
|253|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **5000**, _blockX_ * 32)|乗ると壊れるブロック|
|254|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **4900**, _blockX_ * 32)|ＫＥＹ１が３つでＯＮの動作の人 周囲１０ブロック以内に影響|
|255|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **4910**, _blockX_ * 32)|ＫＥＹ２が３つでＯＮの動作の人 周囲１０ブロック以内に影響|
|256|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **5200**, _blockX_ * 32)|スイッチ式ブロック縦 ＯＮで消える|
|257|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **5210**, _blockX_ * 32)|スイッチ式ブロック縦 ＯＮで出現|
|258|[[tSet\|メソッド MainProgram.prototype.tSet]](_blockX_ * 32, _blockY_ * 32, **1190**, _blockX_ * 32 - 512 - 32 - 32)|ファイヤーボール等で破壊 ＯＮの動作 周囲１０ブロック以内に影響|
|259|[[tSet\|メソッド MainProgram.prototype.tSet]](_blockX_ * 32, _blockY_ * 32, **1191**, _blockX_ * 32 - 512 - 32 - 32)|ファイヤーボール等で破壊 ＯＮの動作 周囲５ブロック以内に影響|
|260|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **5100**, _blockX_ * 32)|しっぽで破壊 ＯＮの動作 周囲１０ブロック以内に影響|
|261|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **5101**, _blockX_ * 32)|しっぽで破壊 ＯＮの動作 周囲５ブロック以内に影響|
|262|[[aSet\|メソッド MainProgram.prototype.aSet]](_blockX_ * 32, _blockY_ * 32, **5300**, _blockX_ * 32)|得点でグレネードを売る人|
|263|map_data_option[_blockX_][_blockY_] = true|下キーで降りられる上り坂 背景レイヤー表示時は透明|
|264|map_data_option[_blockX_][_blockY_] = true|下キーで降りられる下り坂 背景レイヤー表示時は透明|
