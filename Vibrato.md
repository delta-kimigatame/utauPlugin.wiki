# Note.Vibrato
`namespace utauPlugin`

ビブラートを扱います．
***
#### `Vibarato()`
#### `Vibarato(string value)`
初期化．


|変数名|説明|初期値|
|:------------------|:-----------------------------------|---------|
|`float Length`|ビブラート長(ノート長に対する%)|65|
|`float Cycle`|ビブラートが1周するのにかかる時間(ms)|180|
|`float Depth`|ビブラートの深さ(cent)|35|
|`float FadeInTime`|フェードイン長(ビブラート長に対する%)|20|
|`float FadeOutTime`|フェードアウト長(ビブラート長に対する%)|20|
|`float Phase`|位相ずれ(%．50%で上下反転)|0|
|`float Height`|ビブラートの上下ずれ(% 100%でビブラートの底がノートの音程に，-100%で天がノートの音程に)|0|





***
#### `void Set(string value)`
","で分割し値を変更します．

***
#### `Type Get()`
"Length,Cycle,Depth,FadeInTime,FadeOutTime,Phase,Height,0"の形で
値を返します．
***
#### `Boolean IsChanged()`
一度でもSetすればtrue,そうでなければfalseを返します．
各パラメータへの代入処理もSetとして扱われます．