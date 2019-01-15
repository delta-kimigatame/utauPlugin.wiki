# Note
## PbType関連

#### `void InitPbType(string pbType)`
PBTypeを初期化します．

通常値は"5"か"OldData"のどちらかです．

***
#### `void SetPbType(string pbType)`
PBTypeを変更します．

***
#### `string GetPbType()`
PBTypeを返します．
値が定義されていない場合，初期値"5"を返します．

***
#### `Boolean PbTypeIsChanged()`
PBTypeが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse

***
#### `Boolean HasPbType()`
PBTypeがInitされていればture,されていなければfalseを返します．