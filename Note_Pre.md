# Note
## Pre関連


#### `void InitPre(string pre)`
#### `void InitPre(float pre)`
先行発声を初期化します．

***
#### `void SetPre(string pre)`
#### `void SetPre(float pre)`
先行発声を変更します．
変更した先行発声はUtauPlugin.Output()で出力されます．

***
#### `int GetPre()`
先行発声を返します．
値が定義されていない場合，初期値0を返します．

***
#### `Boolean PreIsChanged()`
先行発声が変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse
***
#### `Boolean PreHasValue()`
""で初期化しその後変更されていない場合falseを，

そうでない場合trueを返します．