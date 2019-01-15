# Note
## Vibrato関連


#### `void InitVibrato()`
#### `void InitVibrato(string vibrato)`
ビブラートを初期化します．

引数がない場合，pもvも空のListを作成します．

stringが与えられた場合，","で区切って以下の通りSetします．
p1,p2,p3,v1,v2,v3,v4,(使わない),p4,p5,v5

ただし，","で分割後の値の数が7つに満たない場合，
pは0でvは100で初期化します．

p4,p5,v5については省略可能です．
***
#### `void SetVibrato(string vibrato)`
ビブラートを変更します．

個別の値を編集したい場合[Note.Vibrato](Vibrato)のプロパティを使います．
***
#### `string GetVibrato()`
"Length,Cycle,Depth,FadeInTime,FadeOutTime,Phase,Height,0"の形で
値を返します．


個別の値を取得したい場合[Note.Vibrato](Vibrato)のプロパティを使います．
***
#### `Boolean VibratoIsChanged()`
ビブラートが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse

***
#### `Boolean HasVibrato()`
ビブラートがInitされていればture,されていなければfalseを返します．