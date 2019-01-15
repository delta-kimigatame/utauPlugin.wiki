# Note
## PbStart関連


#### `void InitPbStart(string pbStart)`
#### `void InitPbStart(float pbStart)`
PBStartを初期化します．

***
#### `void SetPbStart(string pbStart)`
#### `void SetPbStart(float pbStart)`
PBStartを変更します．
変更したPBStartはUtauPlugin.Output()で出力されます．

***
#### `float GetPbStart()`
PBStartを返します．
値が定義されていない場合，初期値0を返します．

***
#### `Boolean PbStartIsChanged()`
PBStartが変更されたかを返します．
一度でもSetすればtrue,そうでなければfalse
***
#### `Boolean HasPbStart()`
PBStartがInitされていればture,されていなければfalseを返します．